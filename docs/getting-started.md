---
title: "快速开始"
description: "安装 ServerlessInsight CLI，用 YAML 配置阿里云函数计算 FC 与 API 网关，或在本地调试腾讯云 SCF 函数，用 curl 验证 HTTP 响应。"
---

# 快速开始

安装 `si` 后，你可以在本地测试阿里云函数计算 FC 的 API 网关路由，再部署到自己的云账号。如果只想在本地试试，直接看[腾讯云 SCF 订单查询示例](#tencent-scf-local)。这个示例只需两个文件，无需云账号。

## 1. 安装 CLI

请先安装 Node.js 22.12 或更高版本。

```bash
npm install -g @geek-fun/serverlessinsight
si --version
```

运行 `si` 可以校验配置、调试函数，也可以部署或销毁云资源。

## 2. 创建项目

```bash
mkdir -p hello-world/src && cd hello-world
```

把函数代码放在 `src/` 目录下，打包后将 ZIP 文件放入 `artifacts/`。

```
hello-world/
├── artifacts/              # 打包后的函数代码（zip 产物）
├── src/                    # 源代码
└── serverlessinsight.yml   # 资源配置文件（唯一必需）
```

在 `serverlessinsight.yml` 里写明应用需要的函数、网关和数据库。运行 `si deploy` 时，CLI 会按这份配置创建或更新资源。

## 3. 理解配置模型

在项目根目录新建 `serverlessinsight.yml`，先定义一个阿里云函数计算 FC 函数。`version` 指定配置格式的版本，`provider` 指定云厂商和地域。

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

这里的 `app` 和 `service` 会用作资源名称的前缀。CLI 在解析变量前就需要这两个值，因此只能填固定字符串，字符限小写字母、数字和 `-`。

在 `functions` 下，`hello_world_fn` 是配置文件里引用函数的键，`name` 是云上的函数名。函数可以使用代码包（`code`）或容器镜像（`container`），二选一。

使用代码包时，`code` 下的三个字段都要填。

- `runtime` 指定运行时。各云厂商的名称不同，例如阿里云的 `nodejs18` 和火山引擎的 `node20/v1`。
- `handler` 按 `文件.导出函数` 的格式指定入口。
- `path` 指向 `artifacts/` 目录里的 ZIP 文件。

省略 `memory` 和 `timeout` 时，默认内存为 128 MB，超时时间为 3 秒。

CLI 支持部署到 `aliyun`、`tencent` 和 `volcengine`。`huawei` 目前只能生成 Terraform 模板，`aws` 暂不支持部署。各平台支持的地域和凭证见[配置手册](/reference)。

要添加网关、数据库、表或存储桶，在同一文件中分别使用 `events`、`databases`、`tables` 和 `buckets`。多环境配置可以通过 `vars` 和 `stages` 复用。

### 给函数接一个 HTTP 入口

在文件末尾追加下面的 `events`，与 `functions` 左对齐。API 网关会把 `GET /api/*` 转发给上面的函数。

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

网关按请求方法和路径选择后端。这里要引用同一文件里的函数，所以填 `${functions.hello_world_fn}`。如果只写 `hello_world_fn`，校验会报 `bareBackendKey`。只有引用云上已部署的函数时才直接填写函数名。

> 在 ServerlessInsight 中，腾讯云 SCF 通过函数下的 [`triggers.http`](#tencent-scf-local) 创建函数 URL，不支持顶层 `events`。

### 在本地测试阿里云函数计算 FC 和 API 网关 {#aliyun-fc-local}

在 `src/index.js` 里写一个健康检查接口，测试网关能否把请求转给函数。

```js
exports.handler = async () => ({
  statusCode: 200,
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ service: 'hello-world-api', status: 'ok' })
})
```

在项目根目录打包并启动本地服务。macOS 和 Linux 上的 `zip -j` 会把 `index.js` 放到 ZIP 根目录，这样运行时才能找到 `index.handler`。修改源码后记得重新打包。

```bash
mkdir -p artifacts
zip -j artifacts/hello-world-api.zip src/index.js
si validate --stage dev
si local --stage dev
```

另开一个终端，请求本地网关的健康检查接口。

```bash
curl -i 'http://127.0.0.1:4567/api/health'
```

如果收到了 HTTP 200 和 `{"service":"hello-world-api","status":"ok"}`，说明本地网关已匹配路由并调用了函数。在第一个终端按 Ctrl+C 停止服务。

如果只想部署这个 API，可以跳到[配置云凭证](#_4-配置云凭证)。接下来的数据库、存储和多环境配置都可选。

### 函数之外：数据与存储

如果应用还需要 MySQL 和对象存储，可以在同一个文件里声明这些资源。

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

`cu.min` 和 `cu.max` 分别设置数据库算力的下限与上限。各资源类型的完整字段与枚举值见[配置手册](/reference)。

### 变量与多环境

同一个函数在开发和生产环境中可以分配不同的内存。把各环境的取值写进配置，部署时再选择环境。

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
    memory: ${stages.memory}        # 取当前 stage 的 memory
    environment:
      STAGE: ${ctx.stage}           # 内置上下文：当前 stage 名
```

`${stages.*}` 读取当前环境的配置，`${ctx.stage}` 由 CLI 提供，值是当前环境名。用 `${vars.*}` 引用自定义变量。部署时可以用 `-p` 覆盖变量值，例如 `si deploy -p db_password=xxx`。不要把密码写进配置文件。

## 4. 配置云凭证

通过环境变量提供云凭证。页面顶部默认选中阿里云，切换平台后可以查看对应的变量名。

::: platform aliyun
```bash
export ALIYUN_ACCESS_KEY_ID="your-access-key-id"
export ALIYUN_ACCESS_KEY_SECRET="your-access-key-secret"
export ALIYUN_REGION="cn-hangzhou"
```

完整变量别名与 STS 临时凭证见[配置手册](/reference)。
:::

::: platform tencent
```bash
export TENCENTCLOUD_SECRET_ID="your-secret-id"
export TENCENTCLOUD_SECRET_KEY="your-secret-key"
```

完整变量别名与 STS 临时凭证见[配置手册](/reference)。
:::

::: platform volcengine
```bash
export VOLCENGINE_ACCESS_KEY_ID="your-access-key-id"
export VOLCENGINE_ACCESS_KEY_SECRET="your-access-key-secret"
```

完整变量别名与临时凭证 Token 见[配置手册](/reference)。
:::

> 阿里云请使用 RAM 子用户的 AccessKey，避免使用主账号密钥。切勿将密钥提交到仓库。

## 5. 部署

```bash
# 检查 dev 环境的配置
si validate --stage dev

# 预览变更：对比状态与线上资源，不执行任何变更
si diff --stage dev

# 部署：先展示计划，确认后执行
si deploy --stage dev
```

首次运行 `si deploy` 时，CLI 会创建配置中的资源。再次部署时，CLI 根据状态文件和当前配置列出要创建、更新或删除的资源。确认计划后才会执行。如果部署中途失败，已创建的资源会保留，修复问题后可以重试。

## 6. 本地调试

在项目目录运行 `si local --stage dev`。CLI 默认监听文件变化。直接使用源码目录时，保存代码即可重新加载。使用 ZIP 时需要重新打包。要在 IDE 里设置断点，加上 `--debug`。阿里云 FC、腾讯云 SCF 和火山引擎 veFaaS 的事件格式见 [CLI 参考](/cli.html)。

### 腾讯云 SCF 本地调试：用 curl 测试云函数 HTTP 接口 {#tencent-scf-local}

这个接口从腾讯云 SCF 函数 URL 事件的 `event.queryString.id` 读取订单号。查到订单就返回 200 和订单状态，查不到就返回 404。

另建一个空目录，把配置保存为 `serverlessinsight.yml`。示例用 `public` 模拟匿名请求，请只在本地运行。部署到云上会公开这个接口。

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

在同一目录创建 `index.js`。这里用两条模拟数据，分别代表已付款和已发货的订单。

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

在这个目录里用第 1 步安装的 CLI 校验配置，再启动本地服务。

```bash
si validate --stage local
si local --stage local
```

另开一个终端，先查一笔已付款的订单，再试一个不存在的订单号。把第一条请求的订单号改成 `A1025`，就能查到已发货的订单。

```bash
curl -i 'http://127.0.0.1:4567/si_functions/orders/status?id=A1024'
curl -i 'http://127.0.0.1:4567/si_functions/orders/status?id=A9999'
```

我们用 ServerlessInsight CLI 0.9.11 和 Node.js 24.19.0 在本地验证了这三种响应。

| 订单号 | HTTP 状态码 | 响应正文 |
| --- | --- | --- |
| `A1024` | 200 | `{"id":"A1024","status":"paid"}` |
| `A1025` | 200 | `{"id":"A1025","status":"shipped"}` |
| `A9999` | 404 | `{"id":"A9999","status":null}` |

如果每个订单都返回 404，检查请求路径中的 `orders`。本地路由按 YAML 里的函数键查找函数，写成云上函数名 `order-status` 就会找不到。

如果端口被占用，运行 `SI_LOCALSTACK_SERVER_PORT=4568 si local --stage local`，把请求地址的端口也改为 4568。

按 Ctrl+C 停止服务。如果只运行了本地示例，可以跳过下一节。

## 7. 清理资源

```bash
si destroy --stage dev
```

CLI 会按状态文件逐个删除资源。为防止误删，存储桶里还有文件时，删除操作会失败。只有确认桶内文件都可以删除时，才临时设置 `security.force_delete: true`。

## 下一步

- 查阅[配置手册](/reference)中的资源字段和可选值。
- 在 [CLI 参考](/cli)中查找命令和参数。

- [实践案例](/case-study) — 真实场景示例