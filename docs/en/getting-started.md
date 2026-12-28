---
title: "Getting Started"
description: "Install the ServerlessInsight CLI, configure Alibaba Cloud FC and an API gateway, or test a Tencent Cloud SCF HTTP function locally with Node.js and curl."
---

# Getting Started

Use `si` to test an Alibaba Cloud Function Compute (FC) API locally, then deploy it to your cloud account. To try a complete example without a cloud account, install the CLI and jump to the [Tencent Cloud SCF order lookup](#tencent-scf-local).

## 1. Install the CLI

Install Node.js 22.12 or later before you start.

```bash
npm install -g @geek-fun/serverlessinsight
si --version
```

Use `si` to validate your configuration, debug functions locally, and deploy or remove cloud resources.

## 2. Create a project

```bash
mkdir -p hello-world/src && cd hello-world
```

Keep the source files in `src/` and the ZIP archive in `artifacts/`.

```
hello-world/
├── artifacts/              # packaged function code (zip artifacts)
├── src/                    # source code
└── serverlessinsight.yml   # resource config (the only required file)
```

List the functions, gateways and databases your application needs in `serverlessinsight.yml`. When you run `si deploy`, the CLI creates or updates those resources in your cloud account.

## 3. Understand the configuration model

Create `serverlessinsight.yml` in the project root. Start with one Alibaba Cloud FC function. Set `version` to the configuration format version and use `provider` to select the cloud and region.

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

The CLI uses `app` and `service` as prefixes for resource names. It needs both values before it can resolve variables, so use literal strings with lowercase letters, digits and `-` only.

Under `functions`, `hello_world_fn` is the key you use to refer to the function in this file. The cloud provider uses the value of `name`. Choose either a code package (`code`) or a container image (`container`).

For a code package, fill in all three fields under `code`.

- `runtime` identifies the execution environment. Providers use different identifiers, such as `nodejs18` on Alibaba Cloud and `node20/v1` on Volcengine.
- `handler` specifies the entry point in `file.exportedFunction` format.
- `path` points to the ZIP archive in `artifacts/`.

The defaults for `memory` and `timeout` are 128 MB and 3 seconds.

The CLI supports deployments to `aliyun`, `tencent` and `volcengine`. For `huawei`, it can only generate Terraform templates. It cannot deploy to `aws` yet. The [configuration reference](/en/reference) lists supported regions and credentials for each provider.

You can add gateway routes under `events`, and data resources under `databases`, `tables` and `buckets`. Use `vars` and `stages` to share the configuration across environments.

### Give the function an HTTP entry

Append the following block to the file. Align `events` with `functions` so the API gateway can route `GET /api/*` to your function.

```yaml
events:
  gateway_event:
    name: hello-world-gateway
    type: API_GATEWAY
    triggers:
      - method: GET
        path: /api/*
        backend: ${functions.hello_world_fn}
```

The gateway matches requests by method and path. Reference the function in this file with `${functions.hello_world_fn}`. Using the key `hello_world_fn` alone causes a `bareBackendKey` error. Use a plain name only for a function that already exists in the cloud.

> For Tencent Cloud SCF, ServerlessInsight uses [`triggers.http`](#tencent-scf-local) on the function. It does not support top-level `events` for this provider.

### Test Alibaba Cloud FC and the API gateway locally {#aliyun-fc-local}

Add a health check in `src/index.js` to verify that the gateway can reach your function.

```js
exports.handler = async () => ({
  statusCode: 200,
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ service: 'hello-world-api', status: 'ok' })
})
```

Package the code and start the local server from the project root. On macOS and Linux, `zip -j` puts `index.js` at the root of the archive so the runtime can find `index.handler`. Rebuild the archive after editing the source.

```bash
mkdir -p artifacts
zip -j artifacts/hello-world-api.zip src/index.js
si validate --stage dev
si local --stage dev
```

Call the local gateway from a second terminal.

```bash
curl -i 'http://127.0.0.1:4567/api/health'
```

HTTP 200 with `{"service":"hello-world-api","status":"ok"}` confirms that the local gateway matched the route and invoked the function. Press Ctrl+C in the first terminal to stop the server.

To deploy just this API, skip to [cloud credentials](#_4-configure-cloud-credentials). The database, storage and environment snippets below are optional.

### Beyond functions: data and storage

If your app needs MySQL and object storage, declare the resources in the same file.

```yaml
databases:
  main_db:
    name: main-db
    type: RDS_MYSQL_SERVERLESS
    version: MYSQL_8.0
    cu:
      min: 0
      max: 8
    security:
      basic_auth:
        master_user: dbadmin
        password: "${vars.db_password}"

buckets:
  assets:
    name: hello-world-assets
    storage:
      class: STANDARD
```

`cu.min` and `cu.max` set the lower and upper limits on database compute capacity. Full fields and enum values for every resource are in the [Configuration Reference](/en/reference).

### Variables and environments

You can give a function more memory in production than in development. Set both values in one file and choose the environment at deployment time.

```yaml
vars:
  memory: 512

stages:
  dev:
    memory: 256
  prod:
    memory: 1024

functions:
  hello_world_fn:
    name: hello-world-fn
    code:
      runtime: nodejs18
      handler: index.handler
      path: artifacts/hello-world-api.zip
    memory: ${stages.memory}        # the current stage's memory
    environment:
      STAGE: ${ctx.stage}           # built-in context: current stage name
```

Use `${stages.*}` to read a setting for the current stage. The CLI supplies the stage name as `${ctx.stage}`. Reference your own variables with `${vars.*}` and override them at deployment time with `-p`, as in `si deploy -p db_password=xxx`. Keep passwords out of the file.

## 4. Configure cloud credentials

Set cloud credentials through environment variables. The selector at the top of the page shows Alibaba Cloud by default. Select your provider to see which variables to set.

::: platform aliyun
```bash
export ALIYUN_ACCESS_KEY_ID="your-access-key-id"
export ALIYUN_ACCESS_KEY_SECRET="your-access-key-secret"
export ALIYUN_REGION="cn-hangzhou"
```

Full variable aliases and STS session tokens are in the [Configuration Reference](/en/reference).
:::

::: platform tencent
```bash
export TENCENTCLOUD_SECRET_ID="your-secret-id"
export TENCENTCLOUD_SECRET_KEY="your-secret-key"
```

Full variable aliases and session tokens are in the [Configuration Reference](/en/reference).
:::

::: platform volcengine
```bash
export VOLCENGINE_ACCESS_KEY_ID="your-access-key-id"
export VOLCENGINE_ACCESS_KEY_SECRET="your-access-key-secret"
```

Full variable aliases and session tokens are in the [Configuration Reference](/en/reference).
:::

> On Alibaba Cloud, use a RAM user’s AccessKey. Avoid using root account credentials. Never commit keys to a repository.

## 5. Deploy

```bash
# Check the configuration for the dev stage
si validate --stage dev

# Preview changes: compares state and live resources, executes nothing
si diff --stage dev

# Deploy: shows the plan first, then applies after confirmation
si deploy --stage dev
```

The first time you run `si deploy`, the CLI creates the resources in your configuration. On subsequent runs, it compares the configuration with the state file and asks you to confirm which resources to create, update or delete. If a deployment fails partway through, the CLI keeps the resources it already created. Fix the error and retry.

## 6. Local debugging

Run `si local --stage dev` from the project directory. The CLI watches files by default. If you use a source directory, save your changes to reload the handler. If you use a ZIP archive, rebuild it first. Add `--debug` to use IDE breakpoints. The [CLI reference](/en/cli.html) covers event formats for Alibaba Cloud FC, Tencent Cloud SCF and Volcengine veFaaS.

### Test a Tencent Cloud SCF HTTP function locally {#tencent-scf-local}

The order lookup reads the ID from `event.queryString` in a Tencent Cloud SCF function URL event. It returns HTTP 200 with the order status when it finds a match and HTTP 404 for an unknown ID. Run the handler locally with Node.js and `si`.

In a new, empty directory, save the following configuration as `serverlessinsight.yml`. The public HTTP trigger lets you test anonymous requests. Run this example locally only. Deploying it would expose the endpoint to the internet.

```yaml
version: 0.1.0
provider:
  name: tencent
  region: ap-guangzhou
app: order-demo
service: order-api
functions:
  orders:
    name: order-status
    code:
      runtime: nodejs18
      handler: index.handler
      path: .
    triggers:
      http:
        auth_type: public
```

Save the handler as `index.js` next to the YAML file. It has two sample orders, one paid and one shipped.

```js
const orders = { A1024: 'paid', A1025: 'shipped' }

exports.handler = async (event) => {
  const id = event.queryString?.id
  const status = Object.hasOwn(orders, id) ? orders[id] : null
  return {
    statusCode: status ? 200 : 404,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ id, status })
  }
}
```

Use the CLI from step 1 to validate the configuration and start the server in that directory.

```bash
si validate --stage local
si local --stage local
```

In a second terminal, look up a paid order and then try an unknown order ID. Change the ID in the first request to `A1025` to look up the shipped order.

```bash
curl -i 'http://127.0.0.1:4567/si_functions/orders/status?id=A1024'
curl -i 'http://127.0.0.1:4567/si_functions/orders/status?id=A9999'
```

We checked all three responses locally with ServerlessInsight CLI 0.9.11 and Node.js 24.19.0.

| Order | HTTP | Response body |
| --- | --- | --- |
| `A1024` | 200 | `{"id":"A1024","status":"paid"}` |
| `A1025` | 200 | `{"id":"A1025","status":"shipped"}` |
| `A9999` | 404 | `{"id":"A9999","status":null}` |

If every request returns 404, check the path. The local server looks up functions by their YAML key. Using the cloud function name `order-status` in place of `orders` gives you a 404 even for a valid order.

If port 4567 is busy, run `SI_LOCALSTACK_SERVER_PORT=4568 si local --stage local` and change the port in the request URLs to 4568.

Press Ctrl+C to stop the server. If you only ran the local examples, skip the cleanup step.

## 7. Clean up

```bash
si destroy --stage dev
```

The CLI deletes resources one at a time using the state file. It refuses to delete a bucket that still contains files. Set `security.force_delete: true` temporarily only if you intend to delete everything in that bucket.

## Next Steps

- Look up resource fields and valid values in the [configuration reference](/en/reference).
- Check commands and flags in the [CLI reference](/en/cli).
- [Case Studies](/en/case-study) — real-world examples