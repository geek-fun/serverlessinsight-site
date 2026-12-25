---
title: 配置与密钥
description: 在 CLI 和控制台共同编辑草稿，按配置集发布与回滚，并在 Node.js 函数中读取一致的配置快照。
---

# 配置与密钥

::: warning 请先检查 CLI 版本
运行 `si config --help`，确认 CLI 和控制台都已支持草稿。v0.9.11 等旧客户端配合旧服务端可能让单次修改立即生效，请先升级。
:::

## 一次发布整组数据库配置

用 `si login` 登录，或在环境变量中提供 `SI_API_KEY`。在已有应用和服务的项目目录运行以下命令，按提示以隐藏方式输入值。自动化脚本可用 `--stdin` 从安全来源读取，避免开启命令跟踪。

```bash
si config set db.host --stage prod
si config set db.username --stage prod
si config set db.password --stage prod --type secret
si config show db --stage prod
si config release db --stage prod
```

前三次修改都写入同一份草稿。发布前核对作用域和**全部变更**，包括其他人在控制台保存的内容。新配置集首次发布生成包含三个字段的 v1。在写命令后加 `--if-revision N`，用 `show` 显示的修订号替换 `N`，即可限定操作只对已核对的修订生效。遇到冲突时重新查看草稿。

| 命令 | 作用 |
| --- | --- |
| `si config list` | 列出配置集、生效版本、修订号和草稿状态。 |
| `si config show db --stage prod` | 查看生效值、继承来源和脱敏后的草稿差异。 |
| `si config set db.host --stage prod` | 用隐藏输入或 `--stdin` 添加或修改一个草稿字段。 |
| `si config delete db.host --stage prod` | 在草稿中移除本层覆盖。 |
| `si config release db --stage prod` | 将整份草稿发布为新版本，立即切换生效版本。 |
| `si config versions db --stage prod` | 查看历史、生效标记、操作人、时间和说明。 |
| `si config rollback db --stage prod --to 1` | 将同一配置集的历史版本恢复为生效版本。 |
| `si config discard db --stage prod` | 丢弃整份共享草稿，保留生效值和历史。 |

一次发布或回滚只操作一个配置集。回滚前先处理已有草稿。从 v2 回滚到 v1 会保留 v2，下次发布生成 v3。旧脚本里的 `release db --version 1` 和 `release db --version=1` 都应改成相同作用域的 `rollback db --to 1`。移除 `tag`，在确认需要生效的变更后显式执行 `release`。

## 作用域与引用

`--stage prod` 指定当前服务所有地域共用的 prod 配置。共享配置可省略环境并指定 `--scope service`、`--scope app` 或 `--scope org`。未指定层级时，新建配置集默认归属服务。有同名歧义时请显式指定。每个字段按 **stage → service → app → org** 依次查找生效值。例如 prod 可以覆盖主机地址并继承服务层的端口。删除本层地址并发布后，若上层有地址则恢复继承。回滚只恢复本层内容，继承项仍取上层当前值。

在控制台编辑已有密钥时，留空保留原值，彻底移除时使用删除操作。复制到新环境会用本层生效值建立草稿，密钥需重新填写，留空则省略。只有生效版本的密钥占用配额并参与计费。每个服务含 20 个免费额度，支持超额用量的套餐每个额外密钥每月收取 0.10 美元。

在支持引用的部署字段中填写 `${config_sets.db.host}` 和 `${config_sets.db.password}`。JSON 或 YAML 可用 `${config_sets.db.settings.port}` 这样的点分路径。密钥只支持标量。引用缺失或未授权会阻止部署。注入的环境变量和资源参数需重新部署才更新。`si local` 将生效配置写入受限文件 `.serverlessinsight/local-config.json`，请勿提交该文件。

## 读取同一份快照

选择提供 `/config` 子模块的 Adapter 版本。部署包含配置引用的服务时会注入 `SI_CONFIG_TOKEN` 和 `SI_CONSOLE_URL`。运行时令牌只允许读取绑定服务与环境的生效值，请保留在函数环境中。

```ts
import { createConfigSet } from '@geek-fun/serverless-adapter/config'

const config = createConfigSet()

export async function databaseSettings() {
  const { entries } = await config.snapshot()
  const host = entries.find(item => item.key === 'db.host')
  const password = entries.find(item => item.key === 'db.password')
  if (!host || !password?.secret) throw new Error('Missing database settings')
  return { host: host.value, password: password.value }
}
```

单个字段可用 `get` 或 `getSecret`。关联字段从同一次 `snapshot()` 获取。预热实例默认缓存 60 秒，到期后的下一次读取触发刷新。成功刷新即可看到发布或回滚的结果，无需重新部署函数。SDK 不在后台轮询。

任何刷新失败都会清空缓存，包括超时、断网、限流、服务端错误和鉴权失败。默认等待 5 秒再重试，等待期间拒绝读取。冷启动时无效凭证也不能读取。`refresh()` 可立即重试。凭证被轮换或吊销后，使用有效令牌重新创建客户端。已经返回给业务代码的值无法收回。
