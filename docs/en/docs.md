---
title: "Documentation"
description: "ServerlessInsight documentation: install the si CLI, define cloud resources in YAML, and explore provider support, deployment plans and local development."
---

# Documentation

ServerlessInsight is an open-source serverless platform that supports infrastructure as code (IaC). Define functions, APIs, databases and object storage in `serverlessinsight.yml`. Use `si` to check the configuration and deploy to your cloud account.

## Getting Started

- [When to use ServerlessInsight](/en/introduction)
- [Install the CLI and deploy your first app](/en/getting-started)
- [Look up resource fields and valid values](/en/reference)

## Platform Support

The selector at the top of the page changes the examples you see. The CLI reads `provider` from your YAML to decide where to deploy.

- [Alibaba Cloud Function Compute (FC)](/en/getting-started.html#aliyun-fc-local) can use an API gateway to route requests to different functions. Test a health check locally to see how the gateway matches a path.
- [Tencent Cloud SCF](/en/getting-started.html#tencent-scf-local) accepts HTTP requests through a function URL. Use Node.js and curl to check when an order lookup returns 404.
- [Volcengine veFaaS](/en/reference.html#provider) uses its own runtime identifiers. Check the region and runtime when moving a function from another provider.

> The configuration accepts Huawei Cloud and AWS as provider names, but the CLI cannot deploy to either yet.

## Reference & Help

- [CLI commands and options](/en/cli)
- [Frequently asked questions](/en/faq)
- [Sample configurations for functions, gateways and storage](/en/case-study)
- [Get support or send feedback](/en/support)

## Minimal Example

This configuration points to a ZIP archive. Follow the [setup guide](/en/getting-started.html) to create the archive and test the function locally. See the [configuration reference](/en/reference.html) for other runtimes.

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
