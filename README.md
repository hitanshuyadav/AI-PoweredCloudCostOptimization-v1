# AI-Powered Cloud Cost Optimization on AWS

A serverless AWS system that collects resource, cost, and utilization data, detects cost-saving opportunities with a rule engine, and uses **Amazon Bedrock** to turn each finding into a clear, human-readable recommendation delivered by email.

> **Documentation status:** items marked **Needs confirmation** are not stated in the original README and cannot be verified without the code. Check each one against your deployment and replace the note with the real value before publishing.

## Table of Contents

1. [Overview](#1-overview)
2. [Objectives and Scope](#2-objectives-and-scope)
3. [Technology Stack](#3-technology-stack)
4. [System Architecture](#4-system-architecture)
5. [How Each Component Works](#5-how-each-component-works)
6. [Execution Flow](#6-execution-flow)
7. [Repository Structure](#7-repository-structure)
8. [Prerequisites](#8-prerequisites)
9. [Configuration](#9-configuration)
10. [Deployment](#10-deployment)
11. [Verification and Testing](#11-verification-and-testing)
12. [Security](#12-security)
13. [Cost of Running This System](#13-cost-of-running-this-system)
14. [Troubleshooting](#14-troubleshooting)
15. [Cleanup](#15-cleanup)
16. [Limitations and Future Improvements](#16-limitations-and-future-improvements)

---

## 1. Overview

Cloud bills grow quietly. Idle EC2 instances, forgotten volumes, and oversized resources keep costing money until someone notices. This project runs on a schedule, inspects the AWS account, and emails specific recommendations, such as "this instance averages 4% CPU, consider a smaller type".

The workflow is:

```text
Collect → Analyze → Recommend → Explain → Store → Notify
```

**Design principle: rules decide, AI explains.** A deterministic rule engine detects each issue and calculates the estimated saving. Bedrock only writes the explanation. This keeps findings predictable and prevents the language model from inventing infrastructure decisions.

## 2. Objectives and Scope

Cloud resources generate unnecessary cost through:

- Underutilized EC2 instances
- Unattached EBS volumes
- Unused Elastic IP addresses
- Over-provisioned resources
- Unnecessary snapshots
- Unexpected service costs

| Opportunity | Documented in the original README |
|---|---|
| Underutilized EC2 (low CPU) | Yes (rule and example included) |
| Unattached EBS volumes | Data is collected (volume state and attachment); the rule is not documented |
| Unused Elastic IPs | No collector or rule documented |
| Unnecessary snapshots | No collector or rule documented |
| Over-provisioned RDS | RDS data is collected; the rule is not documented |

> **Needs confirmation:** which of these rules are implemented. List only the implemented ones as features, and move the rest to [Future Improvements](#16-limitations-and-future-improvements).

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| AWS Lambda (Python, Boto3) | Collection and recommendation logic |
| Amazon EventBridge | Scheduled trigger |
| AWS service APIs (EC2, EBS, RDS, S3) | Source of resource inventory |
| AWS Cost Explorer API | Spending data |
| Amazon CloudWatch | Utilization metrics |
| Amazon DynamoDB | Stores collected data and recommendation history |
| Amazon Bedrock | Generates the explanation text |
| Amazon SNS | Email notification |
| AWS IAM | Permissions between services |

> **Needs confirmation:** the Python runtime version, the Bedrock model ID, the AWS region, and whether an orchestrator such as Step Functions is used (see next section).

## 4. System Architecture

```mermaid
flowchart TB
    EB[Amazon EventBridge<br/>scheduled rule]
    ORCH[[Collection workflow<br/>needs confirmation]]

    subgraph Collectors[Collector Lambdas]
        RC[Resource Collector]
        CC[Cost Collector]
        MC[Metrics Collector]
    end

    API[EC2 / EBS / RDS / S3 APIs]
    CE[Cost Explorer API]
    CW[Amazon CloudWatch]

    DDB[(DynamoDB<br/>resources, costs, metrics)]
    REC[Recommendation Lambda]
    RULES[Rule engine<br/>and cost analysis]
    BR[Amazon Bedrock]
    HIST[(DynamoDB<br/>recommendation history)]
    SNS[Amazon SNS]
    MAIL([Email])

    EB --> ORCH
    ORCH --> RC
    ORCH --> CC
    ORCH --> MC
    RC --> API
    CC --> CE
    MC --> CW
    RC --> DDB
    CC --> DDB
    MC --> DDB
    DDB --> REC
    REC --> RULES
    RULES --> BR
    BR --> HIST
    BR --> SNS
    SNS --> MAIL
```

**Reading the diagram:**

1. EventBridge starts the run on a schedule.
2. Three collector Lambdas gather data in parallel from three sources.
3. All collected data is written to DynamoDB.
4. The Recommendation Lambda reads that data and applies the rules.
5. Findings (with estimated savings) go to Bedrock for a written explanation.
6. The result is stored as history and sent through SNS to email.

> **Needs confirmation:** what sits between EventBridge and the collectors (Step Functions, or EventBridge invoking each Lambda directly), and what triggers the Recommendation Lambda after collection finishes (a Step Functions step, a schedule, or a DynamoDB stream). Update the diagram to match.

## 5. How Each Component Works

### 5.1 EventBridge (trigger)

A scheduled rule (for example once a day) starts the workflow. This runs the analysis periodically with no server to maintain.

> **Needs confirmation:** the actual schedule expression.

### 5.2 Resource Collector Lambda

Uses Boto3 to discover resources:

```text
EC2   Instance ID, type, state, region, AZ, tags
EBS   Volume ID, size, state, attachment
RDS   DB identifier, instance class, engine, status
S3    Bucket information
```

It authenticates with its **IAM execution role**. No access keys are stored in the code.

### 5.3 Cost Collector Lambda

Calls the Cost Explorer API and stores spending by service, region, and date:

```text
Service        Region  Date        Usage  Cost
EC2 (example)  ...     ...         ...    $60.20
```

The figures in this README are examples, not real data.

### 5.4 Metrics Collector Lambda

Reads CloudWatch metrics such as `CPUUtilization`, `NetworkIn`, `NetworkOut`, `DiskReadOps`, and `DiskWriteOps`, and stores averages and maximums over a period. Using history avoids recommendations based on a single data point.

> **Note:** EC2 memory utilization is not available by default. It requires the CloudWatch Agent or another way of publishing memory metrics. Recommendations should always advise checking memory before resizing.

### 5.5 DynamoDB (central store)

Stores four kinds of records: resources, costs, metrics, and recommendations (recommendation ID, resource ID, type, current cost, potential saving, reason, AI explanation, status, timestamp).

> **Needs confirmation:** table names, partition and sort keys, and any TTL or retention policy.

### 5.6 Recommendation Lambda (rule engine)

Reads collected data and applies deterministic rules. Example documented rule:

```text
IF   EC2 average CPU < 10%
AND  the instance has run continuously
AND  enough historical data exists
THEN flag the instance as potentially underutilized
```

Estimated saving (example): `t3.large` at about $60/month compared with `t3.medium` at about $30/month gives about $30/month potential saving.

### 5.7 Amazon Bedrock (explanation)

The Recommendation Lambda sends structured findings (resource, type, average and maximum CPU, runtime, current cost, saving, detected issue). Bedrock returns plain-language text, for example:

```text
The instance i-123456789 appears underutilized (average CPU about 4.2%).
Evaluate whether the workload can run on a smaller instance type.
Estimated potential saving: $30/month.
Verify memory utilization and peak-load performance before changing it.
```

**Why rules plus AI?**

```text
AWS data → rule engine → opportunity + saving → Bedrock → explanation
```

The model never decides what is wasteful. It only phrases a decision the rules already made.

### 5.8 Amazon SNS (notification)

Publishes the explanation to an SNS topic with an email subscription, so the recommendation reaches the owner's inbox.

## 6. Execution Flow

1. EventBridge fires on its schedule.
2. The collector Lambdas query the EC2/EBS/RDS/S3 APIs, Cost Explorer, and CloudWatch.
3. Each collector writes its results to DynamoDB.
4. The Recommendation Lambda reads the data and runs the rules.
5. For each finding, it calls Bedrock to generate the explanation.
6. The recommendation is saved to DynamoDB history.
7. The recommendation is published to SNS, which emails the subscriber.

## 7. Repository Structure

> **Needs confirmation:** replace with the output of `tree -L 2` from the repository. The original README does not describe the file layout.

## 8. Prerequisites

- An AWS account with permission to create Lambda, EventBridge, DynamoDB, SNS, IAM, and Bedrock resources.
- **Cost Explorer enabled** in the account (it must be turned on in the console before the API returns data, and newly enabled accounts may need time before data appears).
- **Amazon Bedrock access** to the chosen model in your region. Model availability varies by region, and some models require access to be enabled first.
- AWS CLI configured locally, and Python with Boto3 for local testing.

> **Needs confirmation:** required Python version and the Bedrock model ID.

## 9. Configuration

> **Needs confirmation:** the original README does not list configuration values. Document each Lambda environment variable here, for example:

| Variable | Description | Where it comes from |
|---|---|---|
| `TABLE_NAME` (example) | DynamoDB table name | Created during deployment |
| `SNS_TOPIC_ARN` (example) | Topic for notifications | Output of SNS topic creation |
| `BEDROCK_MODEL_ID` (example) | Model used for explanations | Chosen from the Bedrock console |

Use placeholders only. Never commit account IDs, keys, or real ARNs you consider sensitive.

## 10. Deployment

> **Needs confirmation:** the original README does not say how the system is deployed (console, Terraform, SAM, or scripts). Document the real method, in this order:

1. Create the DynamoDB table(s).
2. Create the SNS topic and add an email subscription. **Confirm the subscription** by clicking the link in the email AWS sends, otherwise no notifications arrive.
3. Create the IAM execution role(s) (see [Security](#12-security)).
4. Create the Lambda functions and set their environment variables, timeout, and memory.
5. Create the EventBridge scheduled rule and connect it to the workflow.

## 11. Verification and Testing

1. Invoke the Resource Collector manually and check that items appear in DynamoDB:

   ```bash
   aws dynamodb scan --table-name <your-table-name> --max-items 5
   ```

2. Invoke the Recommendation Lambda manually (for example with a test event) and check its CloudWatch Logs.
3. Confirm an email arrives from SNS and that its content matches the stored recommendation.
4. Confirm the EventBridge rule is enabled and shows invocations on schedule.

## 12. Security

- Each Lambda uses an **IAM execution role** with only the permissions it needs. No credentials are hard-coded.
- Collectors should be **read-only** against the account.
- Separate roles per function make permissions easier to review.

**Example permissions by function (verify against your actual roles):**

| Function | Example actions |
|---|---|
| Resource Collector | `ec2:DescribeInstances`, `ec2:DescribeVolumes`, `rds:DescribeDBInstances`, `s3:ListAllMyBuckets`, DynamoDB write to its table |
| Cost Collector | `ce:GetCostAndUsage`, DynamoDB write |
| Metrics Collector | `cloudwatch:GetMetricData` or `cloudwatch:GetMetricStatistics`, DynamoDB write |
| Recommendation Lambda | DynamoDB read and write, `bedrock:InvokeModel` (scoped to the chosen model), `sns:Publish` (scoped to the topic) |

All functions also need permission to write CloudWatch Logs (the AWS managed policy `AWSLambdaBasicExecutionRole` covers this).

Prefer resource-scoped ARNs wherever the service supports them. Some actions, such as the `Describe*` calls and Cost Explorer, only support `*`.

## 13. Cost of Running This System

A cost tool should be cheap to run. Main cost sources:

- **Cost Explorer API:** each API request is billed (about $0.01 per request at the time of writing), so avoid very frequent schedules and unnecessary pagination.
- **Bedrock:** billed per token, so the number of findings per run affects cost.
- **Lambda, DynamoDB, SNS, CloudWatch Logs:** typically small at daily frequency.

Check current pricing on the AWS pricing pages before relying on these figures.

## 14. Troubleshooting

> These are common scenarios for this kind of system, not confirmed bugs in this project.

**Problem:** Cost Collector fails with `AccessDeniedException` or returns no data.
**Possible cause:** Cost Explorer is not enabled, or the role lacks `ce:GetCostAndUsage`.
**Solution:** enable Cost Explorer in the console, wait for data to populate, and attach the permission.
**Verification:** the Lambda logs show cost records and DynamoDB contains cost items.

**Problem:** Recommendation Lambda fails when calling Bedrock.
**Possible cause:** the model is not available or not enabled in the region, the model ID is wrong, or `bedrock:InvokeModel` is missing.
**Solution:** check the model ID and region, enable access, and fix the IAM policy.
**Verification:** a manual invocation returns generated text.

**Problem:** no email is received.
**Possible cause:** the SNS subscription was never confirmed, or the Lambda role lacks `sns:Publish`.
**Solution:** confirm the subscription from the AWS email and check the Lambda logs for publish errors.
**Verification:** the subscription status is `Confirmed` and a test message arrives.

**Problem:** collector Lambda times out.
**Possible cause:** many resources, unpaginated API calls, or a timeout set too low.
**Solution:** use pagination, increase timeout and memory, and process in smaller batches.
**Verification:** the Lambda finishes within its timeout and all items are stored.

**Problem:** recommendations are missing or look wrong.
**Possible cause:** not enough metric history, empty DynamoDB tables, or the rule thresholds do not match the data.
**Solution:** inspect DynamoDB contents and logs, and confirm the metrics period covers enough days.
**Verification:** a known idle test instance appears in the recommendations.

## 15. Cleanup

1. Disable or delete the EventBridge rule.
2. Delete the Lambda functions.
3. Delete the SNS subscription and topic.
4. Delete the DynamoDB tables.
5. Remove the IAM roles and policies created for the project.
6. Delete the CloudWatch log groups.

**Verify:** no scheduled invocations remain and Cost Explorer or Bedrock usage stops increasing.

## 16. Limitations and Future Improvements

- Recommendations depend on available CloudWatch history. Memory utilization needs the CloudWatch Agent.
- Add collectors and rules for unused Elastic IPs, old snapshots, and RDS rightsizing, if not already implemented.
- Add Infrastructure as Code (Terraform or SAM) for repeatable deployment.
- Add an approval or ticketing step instead of email only.
- Add alarms on Lambda failures and a dead-letter queue.
- Support multiple accounts and regions.
