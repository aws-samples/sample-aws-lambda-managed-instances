# Java Lambda Optimization: Comparing 4 Deployment Modes

This repository provides a ready-to-deploy benchmark for comparing Spring Boot 3.4 workloads on AWS Lambda across four deployment modes:

| Mode | Description |
|------|-------------|
| **Standard Lambda** | Default Lambda execution — full JVM cold start on each new instance |
| **SnapStart** | CRaC-based snapshot restore — skips JVM boot and Spring context init |
| **Lambda Managed Instances (LMI)** | Always-warm instances with persistent JIT — no cold starts |
| **GraalVM Native Image** | Ahead-of-time compiled binary — sub-second init, no JVM |

## Use Cases

Three workloads exercise different JVM optimization dimensions:

| # | Use Case | Workload Profile | Key JVM Dimension |
|---|----------|-------------------|-------------------|
| 1 | **PDF Generation** | Query DynamoDB → render multi-page PDF → upload to S3 | CPU-intensive (string formatting, byte manipulation) |
| 2 | **Data Aggregation** | Query DynamoDB → in-memory aggregation → CSV export to S3 | Memory-intensive (large collections, streaming) |
| 3 | **API Orchestration** | Fan-out to DynamoDB + SNS + SQS in parallel → compose response | I/O + concurrency (CompletableFuture, thread pools) |

Each use case is deployable in all 4 modes with **identical business logic**.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    API Gateway                           │
├──────────┬──────────┬──────────┬────────────────────────┤
│ Standard │ SnapStart│   LMI    │    GraalVM Native      │
│  Lambda  │  Lambda  │  Lambda  │      Lambda            │
│ (JVM)    │ (CRaC)   │ (JVM)    │   (AOT binary)         │
├──────────┴──────────┴──────────┴────────────────────────┤
│              DynamoDB  ·  S3  ·  SNS  ·  SQS            │
└─────────────────────────────────────────────────────────┘
```

## Tech Stack

- **Java 21** (Amazon Corretto)
- **Spring Boot 3.4.3** with Spring Cloud Function AWS Adapter
- **AWS SDK v2** (DynamoDB Enhanced Client with `StaticTableSchema`)
- **GraalVM CE 21** for native image builds
- **SAM CLI** for deployment
- **CRaC 1.5.0** for SnapStart priming

## Project Structure

```
├── use-case-1-pdf-generation/
│   ├── src/main/java/com/aws/lmi/pdf/
│   ├── pom.xml
│   ├── template.yaml              # Standard Lambda
│   ├── template.snapstart.yaml    # SnapStart
│   ├── template.lmi.yaml          # Lambda Managed Instances
│   └── template.native.yaml       # GraalVM Native Image
├── use-case-2-data-aggregation/
│   └── (same structure)
├── use-case-3-api-orchestration/
│   └── (same structure)
└── shared/
    ├── scripts/seed-data.py       # DynamoDB data seeding
    ├── scripts/run-benchmark.sh   # Load test runner
    ├── metrics/JvmMetricsCollector.java
    └── cloudwatch-queries.md      # CW Logs Insights queries
```

## Quick Start

### Prerequisites

- Java 21 (Amazon Corretto recommended)
- Maven 3.9+
- AWS SAM CLI v1.155+ (required for LMI `AWS::Serverless::CapacityProvider`)
- Docker (for GraalVM native builds)
- AWS CLI configured with appropriate permissions
- [hey](https://github.com/rakyll/hey) for load testing

### Deploy a Use Case (Standard Lambda)

```bash
cd use-case-1-pdf-generation

# Build
export JAVA_HOME=/path/to/corretto-21
mvn clean package

# Deploy
sam deploy --template-file template.yaml \
  --stack-name ljpt-pdf-standard \
  --resolve-s3 --capabilities CAPABILITY_IAM \
  --parameter-overrides MemorySize=1024

# Seed test data
cd ../shared/scripts
python3 seed-data.py --use-case 1 --stack-name ljpt-pdf-standard

# Test
API=$(aws cloudformation describe-stacks --stack-name ljpt-pdf-standard \
  --query 'Stacks[0].Outputs[?OutputKey==`ApiEndpoint`].OutputValue' --output text)
curl -X POST "$API" -H "Content-Type: application/json" \
  -d '{"accountId":"ACCT-1","startDate":"2026-01-01","endDate":"2026-01-31"}'
```

### Deploy with SnapStart

```bash
sam deploy --template-file template.snapstart.yaml \
  --stack-name ljpt-pdf-snapstart \
  --resolve-s3 --capabilities CAPABILITY_IAM \
  --parameter-overrides MemorySize=1024
```

### Deploy with LMI

LMI requires a VPC. Provide subnet IDs and a security group:

```bash
sam deploy --template-file template.lmi.yaml \
  --stack-name ljpt-pdf-lmi \
  --resolve-s3 --capabilities CAPABILITY_IAM \
  --parameter-overrides \
    SubnetIds=subnet-xxx,subnet-yyy \
    SecurityGroupIds=sg-zzz
```

> **Note:** LMI has a minimum `MemorySize` of 2048 MB and provisions always-on instances. Delete the stack when done to avoid ongoing charges.

### Deploy with GraalVM Native Image

```bash
# Build native binary (requires Docker)
docker run --rm --platform linux/amd64 \
  -v "$(pwd)":/project -v "$HOME/.m2":/root/.m2 -w /project \
  -e MAVEN_OPTS="-Xmx4g" --entrypoint mvn graalvm-maven:21 \
  clean package -Pnative -DskipTests

# Deploy
sam deploy --template-file template.native.yaml \
  --stack-name ljpt-pdf-native \
  --resolve-s3 --capabilities CAPABILITY_IAM
```

> **Note:** The GraalVM Docker image (`graalvm-maven:21`) must be built first. See [GraalVM Build Setup](#graalvm-build-setup) below.

### Run Load Tests

```bash
API="<your API endpoint from stack outputs>"
hey -n 500 -c 2 -q 5 -m POST -T "application/json" \
  -d '{"accountId":"ACCT-1","startDate":"2026-01-01","endDate":"2026-01-31"}' \
  "$API"
```

## GraalVM Build Setup

Build the Docker image used for native compilation:

```dockerfile
FROM container-registry.oracle.com/graalvm/community:21-ol9
RUN microdnf install -y maven findutils tar gzip && microdnf clean all
ENTRYPOINT ["mvn"]
```

```bash
docker build -t graalvm-maven:21 .
```

### Key GraalVM Adaptations

1. **`StaticTableSchema`** instead of `TableSchema.fromBean()` — DynamoDB Enhanced Client's annotation-based schema uses hidden class generation incompatible with AOT
2. **`reflect-config.json`** for model POJOs — GraalVM needs explicit reflection metadata
3. **`--initialize-at-build-time=org.slf4j,ch.qos.logback`** — logging framework init at build time
4. **Spring AOT processing** via `spring-boot-maven-plugin` `process-aot` goal

## Key Design Decisions

- **Spring Cloud Function** adapter for Lambda — single handler class works across all 4 modes
- **CRaC priming** in `beforeCheckpoint()` — exercises DynamoDB client, Jackson, and business logic before SnapStart snapshot
- **X-Ray safe degradation** — `traced()` methods catch `NoClassDefFoundError` for modes where X-Ray agent isn't available
- **`FANOUT_EXECUTOR`** (UC3) — dedicated `CachedThreadPool` for `CompletableFuture` fan-out, avoids `ForkJoinPool` contention under LMI multi-concurrency
- **EMF metrics** — each handler emits CloudWatch Embedded Metric Format JSON for custom dashboards

## Cleanup

Delete all stacks when done — especially LMI stacks which run EC2 instances continuously:

```bash
for STACK in ljpt-pdf-standard ljpt-pdf-snapstart ljpt-pdf-lmi ljpt-pdf-native; do
  aws cloudformation delete-stack --stack-name "$STACK"
done
```

## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.

## License

This library is licensed under the MIT-0 License. See the [LICENSE](LICENSE) file.
