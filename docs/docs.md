---
title: "文档中心"
description: "ServerlessInsight 文档：安装 si CLI，使用 serverlessinsight.yml 定义云资源，了解多云支持、配置校验、部署计划与本地开发。"
---

# 文档中心

ServerlessInsight 是开源的 Serverless 应用平台，支持用代码管理基础设施（IaC）。在 `serverlessinsight.yml` 里定义函数、API、数据库和对象存储，用 `si` 校验配置，再部署到自己的云账号。

## 入门

- [了解 ServerlessInsight 适合哪些项目](/introduction)
- [安装 CLI 并部署第一个应用](/getting-started)
- [查询资源字段和可选值](/reference)

## 平台支持

页面顶部的选择器只切换文档示例。部署时，CLI 读取 YAML 中的 `provider` 来确定云厂商。

- [阿里云函数计算 FC](/getting-started.html#aliyun-fc-local) 用 API 网关把不同路径的请求转发给对应函数。你可以在本地测试健康检查接口。
- [腾讯云 SCF](/getting-started.html#tencent-scf-local) 通过函数 URL 接收请求。用 Node.js 和 curl 调试订单查询接口，看看哪些请求会返回 404。
- [火山引擎 veFaaS](/reference.html#provider) 有自己的运行时标识。从其他云平台迁移时，先核对地域和运行时。

> 配置允许选择华为云和 AWS，但 CLI 暂不支持向这两个平台部署。

## 参考与帮助

- [CLI 命令与参数](/cli)
- [常见问题](/faq)
- [函数、网关与存储的配置案例](/case-study)
- [获取支持或反馈问题](/support)

## 最小示例

这份配置引用了一个 ZIP 文件。[快速开始](/getting-started.html)介绍了如何打包并在本地测试函数。其他运行时的写法见[配置手册](/reference.html)。

```yaml
version: 0.1.0
provider:
  name: aliyun
  region: cn-hangzhou
app: hello-world
service: hello-world-api

functions:
  hello_world_fn:
    name: hello-world-fn
    code:
      runtime: nodejs18
      handler: index.handler
      path: artifacts/hello-world-api.zip
```
