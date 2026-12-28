---
title: "Serverless Application Examples"
description: "Explore serverless application scenarios and configuration examples, including API backends and data processing, with links to setup and reference guides."
---
# Case Studies

These Alibaba Cloud configurations cover model inference, an e-commerce API, device readings, video transcoding and transaction risk checks. Supply your own code or container image, network settings and credentials before deploying.

To run an HTTP request locally with no cloud account, try the [Tencent Cloud SCF order lookup](/en/getting-started.html#tencent-scf-local).

## Table of Contents

- [What is ServerlessInsight](#what-is-serverlessinsight)
- [Case Studies](#case-studies-1)
- [By Industry](#by-industry)
- [By Scenario](#by-scenario)
- [Submit Your Case](#submit-your-case)

## What is ServerlessInsight

[ServerlessInsight](/en/introduction) lets you manage infrastructure as code (IaC) across cloud providers. You can test functions locally and deploy an application with one CLI command. Edit the same YAML file when you need to add, change or remove resources.

## Case Studies

### 1. DeepSeek Model Deployment

GPU costs depend in part on how much traffic each model receives in development, testing and production. This example uses the ServerlessInsight CLI to deploy a DeepSeek image from Alibaba Cloud Container Registry (ACR) to Function Compute (FC) on a TESLA_8 GPU. The container listens on port 8080. The function times out after 300 seconds.

```yaml
version: 0.1.0
provider:
  name: aliyun
  region: cn-hangzhou

app: deepseek
service: deepseek-inference

functions:
  deepseek_inference:
    name: deepseek-inference
    container:
      image: registry.cn-hangzhou.aliyuncs.com/myrepo/deepseek:latest
      port: 8080
    gpu: TESLA_8
    memory: 16384
    timeout: 300
```

The first request may have to wait for the model to load. Measure cold starts separately from requests to a warm instance. Record the image size and model version with both measurements.

### 2. E-Commerce API Backend

During a promotion, order volume can grow faster than requests for user profiles. Separate packages let you update the user, order and payment functions independently. The order function gets 1024 MB of memory and the other two get 512 MB each. If you deploy across regions, check database connection counts in each region.

```yaml
version: 0.1.0
provider:
  name: aliyun
  region: cn-hangzhou

app: ecommerce
service: ecommerce-api

functions:
  user_service:
    name: user-service
    code:
      runtime: nodejs18
      handler: user.handler
      path: artifacts/user-service.zip
    memory: 512

  order_service:
    name: order-service
    code:
      runtime: nodejs18
      handler: order.handler
      path: artifacts/order-service.zip
    memory: 1024

  payment_service:
    name: payment-service
    code:
      runtime: nodejs18
      handler: payment.handler
      path: artifacts/payment-service.zip
    memory: 512

databases:
  mysql_db:
    name: mysql-db
    type: RDS_MYSQL_SERVERLESS
    version: MYSQL_8.0
    security:
      basic_auth:
        password: "${vars.db_password}"
```

Send the same payment callback twice for one order. Confirm that the database contains one payment record and that the order status changed only once.

### 3. IoT Data Processing Platform

Devices report around the clock. Separate functions let you manage real-time processing and long-term storage independently. The gateway routes requests to the ingestion function. Your application code still needs to call the processing and storage functions.

```yaml
version: 0.1.0
provider:
  name: aliyun
  region: cn-hangzhou

app: iot-platform
service: iot-data-processing

functions:
  data_ingestion:
    name: data-ingestion
    code:
      runtime: python3.9
      handler: ingest.handler
      path: artifacts/data-ingestion.zip
    timeout: 60

  data_processing:
    name: data-processing
    code:
      runtime: python3.9
      handler: process.handler
      path: artifacts/data-processing.zip
    memory: 1024

  data_storage:
    name: data-storage
    code:
      runtime: python3.9
      handler: store.handler
      path: artifacts/data-storage.zip

events:
  iot_trigger:
    name: iot-trigger
    type: API_GATEWAY
    triggers:
      - method: POST
        path: /iot/data
        backend: ${functions.data_ingestion}
```

Send the same reading twice to `POST /iot/data`. Check that the ingestion handler detects the duplicate and that the reading reaches storage only once.

### 4. Media Content Processing

Video transcoding needs more compute than thumbnail generation. Here an FFmpeg container runs on an AMPERE_16 GPU and a separate Python function creates thumbnails. The configuration also defines a standard storage bucket. Account for output file sizes and delivery regions when estimating distribution costs.

```yaml
version: 0.1.0
provider:
  name: aliyun
  region: cn-hangzhou

app: media-platform
service: media-processing

functions:
  video_transcode:
    name: video-transcode
    container:
      image: registry.cn-hangzhou.aliyuncs.com/myrepo/ffmpeg:latest
      port: 8080
    memory: 8192
    timeout: 900
    gpu: AMPERE_16

  thumbnail_gen:
    name: thumbnail-gen
    code:
      runtime: python3.9
      handler: thumbnail.handler
      path: artifacts/thumbnail-gen.zip
    memory: 1024

buckets:
  media_bucket:
    name: media-platform-bucket
    storage:
      class: STANDARD
```

Upload two different videos with the same filename. Check that their outputs have distinct object keys. Retry one job and verify that the other job’s output is intact.

### 5. Financial Risk Assessment

The risk check has to return a decision before the caller times out. This example gives a Java function 2048 MB of memory and a 30-second timeout. It also defines a VPC connection, a security group and a MySQL database. Supply your own network settings and review your security and compliance requirements before deployment.

```yaml
version: 0.1.0
provider:
  name: aliyun
  region: cn-hangzhou

app: fintech
service: risk-assessment

functions:
  risk_assessment:
    name: risk-assessment
    code:
      runtime: java11
      handler: com.example.RiskHandler
      path: artifacts/risk-assessment.zip
    memory: 2048
    timeout: 30
    network:
      vpc_id: vpc-xxx
      subnet_ids:
        - vsw-xxx
      security_group:
        name: risk-sg
        ingress:
          - TCP:10.0.0.0/8:443

databases:
  risk_db:
    name: risk-db
    type: RDS_MYSQL_SERVERLESS
    version: MYSQL_8.0
    security:
      basic_auth:
        password: "${vars.db_password}"
```

Simulate a transaction that times out and check how the caller handles a late response. Under concurrent load, include database queries in the end-to-end timings and check that transaction records stay consistent.

## By Industry

### Retail & E-Commerce
- E-Commerce API Backend
- Order Processing
- Inventory Management
- Recommendation Engine

### Financial Services
- Risk Assessment
- Payment Processing
- Invoice Generation
- Compliance Reporting

### Healthcare
- Medical Imaging
- Appointment Management
- Health Data Analytics
- Telemedicine Platform

### Gaming
- Game Backend Services
- Real-time Leaderboards
- Player Data Analytics
- Matchmaking

### Social Media
- Content Moderation
- Push Notifications
- News Feed
- User Profiling

### Manufacturing
- IoT Device Management
- Predictive Maintenance
- Supply Chain Optimization
- Quality Control

### Media & Entertainment
- Video Transcoding
- Content Distribution
- DRM
- User Behavior Analytics

### Transportation & Logistics
- Route Optimization
- Real-time Tracking
- Dispatch Systems
- Freight Calculation

## By Scenario

### API Backend

The [e-commerce API](#_2-e-commerce-api-backend) splits user, order and payment operations into separate functions. Web and mobile clients can use REST or GraphQL APIs, with a backend for each frontend if needed.

### Data Processing

The [IoT example](#_3-iot-data-processing-platform) separates ingestion, processing and storage. You can use the same division of work for batch ETL, log processing or real-time analytics.

### AI & Machine Learning

See the [DeepSeek configuration](#_1-deepseek-model-deployment) for a GPU inference service. Other inference workloads include image recognition, language processing, recommendation and prediction.

### Media Processing

The [video example](#_4-media-content-processing) splits transcoding and thumbnail generation. Related tasks include image processing, live stream processing and content moderation.

### Mobile Backend

Mobile apps can call backend functions for authentication, data storage, push notifications and file uploads.

### Event-Driven

A scheduled task can invoke a function on a timer. For uploads, database changes or queue messages, check which triggers the provider and CLI support before designing the workflow.

### Web Applications

Static sites and single-page apps can use website hosting. An online store, blog or CMS may also need an API.

## Configure and deploy an application {#start-your-serverless-journey}

### Quick Start

1. **Install CLI**
   ```bash
   npm install -g @geek-fun/serverlessinsight
   ```

2. Follow the [quick start guide](/en/getting-started) to test a function. Pick the example closest to your application and replace the sample code before deploying. Check the [configuration reference](/en/reference) for resource fields and the [CLI reference](/en/cli) for flags.
3. For help, see the [FAQ](/en/faq), [contact support](/en/support) or ask in [GitHub Discussions](https://github.com/geek-fun/serverlessinsight/discussions).

## Submit Your Case

### Submission Guidelines

Describe the workload and the problem you ran into. Include your industry and the limits of your previous setup. You can leave out company and project names.

Explain how you used ServerlessInsight and why you chose that architecture. If you measured a change in latency, cost or development time, include the figures and how you measured them. You can also share a configuration, diagram or code snippet.

### How to Submit

Open a pull request in the [case studies directory](https://github.com/geek-fun/serverlessinsight-site/tree/master/docs/case-study) or email support@wentsen.com.

### Case Template

```markdown
# Case Name

## Industry
[Your industry]

## Challenge
[Describe the challenges faced]

## Solution
[How ServerlessInsight solved the problem]

## Architecture
[Architecture description and config example]

## Results
[Quantified results and benefits]
```

### Submission Benefits

We may feature your project on the ServerlessInsight website and social channels or send you ServerlessInsight merchandise. Selected authors may also have an opportunity to speak at a technical conference.

## Resources

- [Quick Start](/en/getting-started)
- [Configuration Reference](/en/reference)
- [CLI Reference](/en/cli)
- [FAQ](/en/faq)
- [Support](/en/support)

---

Some examples use anonymized information from contributors. Results depend on the workload and environment.
