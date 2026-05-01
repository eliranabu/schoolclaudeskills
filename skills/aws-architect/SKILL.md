---
name: aws-architect
description: >
  AWS CDK, Lambda, S3, CloudFront, API Gateway, and IAM patterns.
  Activate when architecting or deploying AWS infrastructure.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# AWS Architect

## When to Activate
- Architecting AWS serverless applications
- Writing AWS CDK infrastructure code
- Setting up CloudFront distributions
- Configuring IAM roles and policies

## Core Patterns

- **CDK constructs**: L1 (CloudFormation), L2 (high-level abstractions), L3 (patterns) — use L2 by default
- **Lambda sizing**: 128MB for API; 512MB-1GB for processing; ARM64 (Graviton) is 20% cheaper and faster
- **Cold start reduction**: Provisioned Concurrency for latency-critical; Lambda SnapStart for Java; keep packages small
- **S3 patterns**: Versioning + lifecycle policies; presigned URLs for direct uploads; Transfer Acceleration for global
- **CloudFront**: Cache API responses with TTL; Lambda@Edge for auth at edge; Origin Shield reduces origin load
- **API Gateway**: HTTP API (cheaper, faster) vs REST API (more features); usage plans for rate limiting
- **IAM least privilege**: Inline policies per Lambda; no wildcards on prod resources; trust policies explicitly
- **VPC design**: Public subnet (ALB, NAT), Private (Lambda, ECS), Isolated (RDS) — standard 3-tier
- **Parameter Store vs Secrets Manager**: Secrets Manager for rotated secrets; Parameter Store for config
- **Cost optimization**: Reserved capacity for predictable workloads; Spot for batch; right-size with Compute Optimizer

## Example Usage

```typescript
// AWS CDK TypeScript stack
import * as cdk from 'aws-cdk-lib';
import { aws_lambda as lambda, aws_apigatewayv2 as apigw } from 'aws-cdk-lib';
import { HttpLambdaIntegration } from 'aws-cdk-lib/aws-apigatewayv2-integrations';

export class ApiStack extends cdk.Stack {
  constructor(scope: cdk.App, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    const fn = new lambda.Function(this, 'ApiHandler', {
      runtime: lambda.Runtime.NODEJS_20_X,
      architecture: lambda.Architecture.ARM_64, // 20% cheaper
      handler: 'index.handler',
      code: lambda.Code.fromAsset('lambda'),
      memorySize: 512,
      timeout: cdk.Duration.seconds(30),
      environment: {
        DB_URL: ssm.StringParameter.valueForStringParameter(this, '/app/db-url')
      }
    });

    // Least-privilege IAM
    const table = dynamodb.Table.fromTableArn(this, 'Table', TABLE_ARN);
    table.grantReadWriteData(fn); // CDK generates precise policy

    const api = new apigw.HttpApi(this, 'HttpApi', {
      corsPreflight: {
        allowOrigins: ['https://myapp.com'],
        allowMethods: [apigw.CorsHttpMethod.GET, apigw.CorsHttpMethod.POST]
      }
    });

    api.addRoutes({
      path: '/api/{proxy+}',
      methods: [apigw.HttpMethod.ANY],
      integration: new HttpLambdaIntegration('ApiIntegration', fn)
    });
  }
}
```

## Key Principles
1. Infrastructure as Code is non-negotiable — manual console changes are not reproducible
2. Least-privilege IAM from day one — broadening permissions later is easy; tightening is painful
3. Lambda cold starts matter for user-facing APIs — use Provisioned Concurrency or ARM64 optimization
4. CloudFront in front of everything — CDN + WAF + edge auth adds security and performance
5. Cost monitoring with Budgets — set alerts at 80% of budget; serverless can surprise you
