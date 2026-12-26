---
title: "Serverless 应用场景与示例"
description: "浏览 ServerlessInsight 的 API 后端、数据处理、定时任务等应用场景与配置示例，并查阅相关入门与参考文档。"
---
# ServerlessInsight 实践案例

用这五份 YAML 示例，可以在阿里云上配置模型推理、电商 API、设备数据处理、视频转码和交易风控所需的资源。部署前，请准备自己的代码包或镜像，并按需替换网络参数和密钥。

想直接在本机测试 HTTP 请求，可以用[腾讯云 SCF 订单查询示例](/getting-started.html#tencent-scf-local)。

## 目录

- [什么是 ServerlessInsight](#什么是-serverlessinsight)
- [案例列表](#案例列表)
- [按行业分类](#按行业分类)
- [按场景分类](#按场景分类)
- [提交你的案例](#提交你的案例)

## 什么是 ServerlessInsight

[ServerlessInsight](/introduction) 支持用代码管理多个云平台的基础设施（IaC）。你可以在本机调试函数，再用一条命令部署应用。以后增删或调整资源，修改同一份 YAML 即可。

## 案例列表

### 1. DeepSeek 系列模型部署管理

部署多个模型时，开发、测试和生产环境的流量差异会影响 GPU 用量和成本。这里用 ServerlessInsight CLI 把阿里云容器镜像服务（ACR）中的 DeepSeek 镜像部署到函数计算（FC），选用 TESLA_8 GPU。容器监听 8080 端口，函数超时时间为 300 秒。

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

第一次请求可能要等模型加载。分别记录冷启动和模型加载后的响应时间，比较时注明模型版本和镜像大小。

### 2. 电商平台 API 后端

促销期间，订单请求可能比用户资料查询增长得更快。用户、订单和支付服务各用一个代码包，可以分别更新。这里给订单函数分配 1024 MB 内存，另外两个函数各 512 MB。多地域部署时，还需要分别检查数据库连接数。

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

用同一个订单号发送两次支付回调。检查数据库里是否只有一条支付记录，订单状态是否只更新了一次。

### 3. 物联网数据处理平台

设备持续上报读数时，实时处理和长期存储对资源的要求不同。这里把接收、处理和存储拆成三个函数。网关只把请求发给接收函数，后续两个函数的调用顺序需要在应用代码里安排。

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

向 `POST /iot/data` 连续发送两次相同的设备读数。检查接收函数能否识别重复上报，避免同一条读数写入两次。

### 4. 媒体内容处理系统

视频转码和生成缩略图需要的算力不同。这里让 FFmpeg 容器使用 AMPERE_16 GPU 转码，缩略图交给单独的 Python 函数。配置还声明了一个标准存储桶。估算分发成本时，要把输出文件的大小和访问地区算进去。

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

上传两个文件名相同、内容不同的视频，检查转码后的文件是否使用不同的对象键。重试其中一个任务，确认另一个任务的输出没有被覆盖。

### 5. 金融风控系统

风控接口需要在交易超时前返回判断结果。这个例子为 Java 函数分配 2048 MB 内存，超时时间为 30 秒。函数接入指定的 VPC，并使用安全组。配置中还声明了一个 MySQL 数据库。网络参数需要按实际环境填写，安全与合规要求也要逐项核对。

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

用模拟交易触发超时，检查调用方如何处理迟到的结果。并发测试时，把数据库查询时间计入端到端延迟，并核对交易状态是否一致。

## 按行业分类

### 电子商务 {#🛒-电子商务}
- 电商平台 API 后端
- 订单处理系统
- 库存管理系统
- 推荐引擎

### 金融服务 {#🏦-金融服务}
- 金融风控系统
- 支付处理
- 账单生成
- 合规报告

### 医疗健康 {#🏥-医疗健康}
- 医疗影像处理
- 预约管理系统
- 健康数据分析
- 远程医疗平台

### 游戏娱乐 {#🎮-游戏娱乐}
- 游戏后端服务
- 实时排行榜
- 玩家数据分析
- 匹配系统

### 社交媒体 {#📱-社交媒体}
- 内容审核系统
- 消息推送服务
- 动态信息流
- 用户画像分析

### 制造业 {#🏭-制造业}
- IoT 设备管理
- 预测性维护
- 供应链优化
- 质量控制

### 媒体娱乐 {#🎬-媒体娱乐}
- 视频转码系统
- 内容分发
- 版权保护
- 用户行为分析

### 交通物流 {#🚗-交通物流}
- 路径优化
- 实时追踪
- 调度系统
- 运费计算

## 按场景分类

### API 后端 {#🔌-api-后端}

[电商 API 案例](#_2-电商平台-api-后端)把用户、订单和支付拆成独立的函数。Web 和移动应用可以通过 REST 或 GraphQL 调用后端，也可以各自使用独立的后端服务（BFF）。

### 数据处理 {#📊-数据处理}

[物联网案例](#_3-物联网数据处理平台)将数据接收、处理和存储拆开。批量 ETL、日志处理和实时分析也可以按这个思路组织。

### 人工智能 {#🤖-人工智能}

[DeepSeek 部署案例](#_1-deepseek-系列模型部署管理)展示了 GPU 推理服务的配置。其他推理任务包括图像识别、自然语言处理、推荐和预测。

### 媒体处理 {#📹-媒体处理}

[视频处理案例](#_4-媒体内容处理系统)分别配置转码和缩略图生成。类似任务还有图片处理、直播流处理和内容审核。

### 移动后端 {#📱-移动后端}

移动应用可以调用后端函数完成用户认证、数据存储、消息推送和文件上传。

### 事件驱动 {#🔔-事件驱动}

定时任务可以按计划调用函数。如果要响应文件上传、数据库变更或队列消息，先核对云厂商和 CLI 支持的触发器。

### Web 应用 {#🌐-web-应用}

静态网站和单页应用（SPA）可以使用网站托管。电商网站、博客或 CMS 还可能需要后端 API。

## 配置和部署应用 {#开始你的-serverless-之旅}

### 快速开始

1. **安装 CLI**
   ```bash
   npm install -g @geek-fun/serverlessinsight
   ```

2. 按[快速开始指南](/getting-started)在本地测试函数。选择与项目最接近的配置，换成自己的代码后再部署。资源字段见[配置手册](/reference)，命令参数见 [CLI 参考](/cli)。
3. 遇到问题，可以先查[常见问题](/faq)，或联系[技术支持](/support)、参与[社区讨论](https://github.com/geek-fun/serverlessinsight/discussions)。

## 提交你的案例

### 提交指南

先说说你所在的行业、应用场景，以及原来的方案在哪些地方遇到了困难。公司和项目名称可以匿名。

介绍你用 ServerlessInsight 做了什么，为什么选择这样的架构。如果测过性能、成本或开发耗时的变化，请附上数据和测量方法。也可以提供配置示例、架构图或代码片段。

### 提交方式

可以向[案例目录](https://github.com/geek-fun/serverlessinsight-site/tree/master/docs/case-study)提交 Pull Request，或发邮件至 support@wentsen.com。在线表单尚未开放。

### 案例模板

```markdown
# 案例名称

## 行业
[你的行业]

## 挑战
[描述面临的挑战]

## 解决方案
[如何使用 ServerlessInsight 解决问题]

## 架构
[架构说明和配置示例]

## 成果
[量化成果和收益]
```

### 提交福利

投稿者有机会在 ServerlessInsight 官网和社交媒体展示项目，获得项目周边。部分作者还有机会到技术大会分享实践经验。

## 资源链接

- [快速开始](/getting-started)
- [配置手册](/reference)
- [CLI 参考](/cli)
- [常见问题](/faq)
- [支持服务](/support)

---

部分示例采用了用户分享的脱敏信息，实际效果取决于工作负载和运行环境。
