# Getting Started with Serverless Computing & AWS Lambda

An introductory cloud engineering project exploring serverless computing and event-driven execution on AWS (eu-north-1), pairing core Lambda concepts with a hands-on function deployment and EventBridge trigger configuration.

---

## Overview

Serverless computing lets you run application code without provisioning, patching, or managing underlying servers. With AWS Lambda, code runs on demand in response to events, scales automatically with incoming requests, and bills only for compute and execution time used.

---

## Core Concepts Covered

* Function Code & Runtime: Writing handler logic in Python backed by a managed runtime environment.
* Execution Environment: Isolated sandboxed container environments initialized on invocation.
* IAM Execution Role: Scoped permissions allowing the function to interact with AWS services and write logs.
* Configuration & Environment Variables: Passing runtime settings and resource identifiers cleanly outside application code.
* Event-Driven Routing (Amazon EventBridge): Filtering incoming events and routing matching payloads to a Lambda target.

---

## Hands-On Build Summary

* Region: eu-north-1
* Compute: AWS Lambda function (detect-and-fix-public-function) configured with Python and environment variables
* Event Routing: Amazon EventBridge subscriber (detect-public-s3-rule) filtering S3 CloudTrail events and targeting the Lambda function[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span)

---

## Screenshots & Proof of Work

### 1. EventBridge Trigger Configuration
Configured the EventBridge subscriber pattern and target pointing to the Lambda function[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span).

![EventBridge Configuration](./images/eventbridge.png)

### 2. AWS Lambda Function Snapshot
Captured the deployed Lambda function configuration and setup[span_5](start_span)[span_5](end_span).

![Lambda Function Snapshot](./images/lambda.png)

---


## Next Steps

Continuing through additional AWS Lambda workflows and event-driven architectures as part of my ongoing cloud and DevOps journey.
