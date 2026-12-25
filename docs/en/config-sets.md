---
title: Configuration and secrets
description: Edit a shared draft, release a config set, roll back a version and read consistent snapshots in a Node.js function.
---

# Configuration and secrets

::: warning Check your CLI first
Run `si config --help`. These steps require draft support in both the CLI and Console. Older clients including v0.9.11 can activate edits immediately against older servers. Upgrade before using this workflow.
:::

## Release database settings together

Sign in with `si login` or supply `SI_API_KEY` in your environment. Run these commands from the project directory for an existing app and service. Use the hidden prompts for values. In automation, pipe values from a protected source with `--stdin` and keep command tracing off.

```bash
si config set db.host --stage prod
si config set db.username --stage prod
si config set db.password --stage prod --type secret
si config show db --stage prod
si config release db --stage prod
```

The first three commands edit the same shared draft. During review, check the scope and **all** pending changes, including edits from the Console. On a new set the first release creates v1 with all three fields. To require the exact revision you reviewed, append `--if-revision N` to the write command, replacing `N` with the revision reported by `show`. Refresh and review again on a conflict.

| Command | Effect |
| --- | --- |
| `si config list` | List sets, active versions, revisions and pending drafts. |
| `si config show db --stage prod` | Inspect active values, inherited sources and masked changes. |
| `si config set db.host --stage prod` | Add or replace one draft field. Use hidden input or `--stdin`. |
| `si config delete db.host --stage prod` | Remove a local override in the draft. |
| `si config release db --stage prod` | Activate the entire draft as the next version. |
| `si config versions db --stage prod` | List history including the active version, author, time and summary. |
| `si config rollback db --stage prod --to 1` | Activate an existing version of this set. |
| `si config discard db --stage prod` | Drop the entire shared draft. Active values and history stay intact. |

Release and rollback each target one set. Resolve a pending draft before rollback. Rolling v2 back to v1 keeps v2 in history. The next release creates v3. For old scripts, replace `release db --version 1` and `release db --version=1` with `rollback db --to 1` in the same scope. Remove `tag`. Add an explicit release after reviewing any edits intended to go live.

## Scope and references

`--stage prod` selects the prod set of the current service across regions. Omit the stage and specify `--scope service`, `--scope app` or `--scope org` for shared values. The default for a new unqualified set is service. Qualify ambiguous names. Each key resolves from the first active source in **stage → service → app → org** order. For example, release a stage host and inherit the service port. Removing the host override restores the parent host after release, if present. A rollback restores local fields and still inherits current parent values.

In the Console, leave the replacement password blank to keep an existing secret. Delete it explicitly to remove it. Copying to a new stage starts a draft with local active values. Enter new secrets or leave them out. Only active secrets count toward quota and billing. The included allowance is 20 per service. Additional secrets cost US$0.10 each per month on eligible plans.

Use `${config_sets.db.host}` and `${config_sets.db.password}` in supported deployment fields. For JSON or YAML use dotted paths such as `${config_sets.db.settings.port}`. Secret references are scalar. A missing or unauthorized reference blocks deployment. Injected environment variables and resource settings change on redeploy. `si local` writes active values to `.serverlessinsight/local-config.json`. Keep this restricted local file out of source control.

## Read a consistent snapshot

Use an adapter release that exports `/config`. Deploy with config references to provide `SI_CONFIG_TOKEN` and `SI_CONSOLE_URL`. Keep the runtime token in the function environment. It only reads released values for the bound service and stage.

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

Use `get` or `getSecret` for one field. Read related values from one `snapshot()`. A warm function may use a cached snapshot for 60 seconds by default. After expiry, the next read refreshes it. A successful refresh picks up releases and rollbacks without a redeploy. There is no background polling.

Every failed refresh clears the cache, including timeouts, network errors, rate limits, server errors and authorization failures. Reads reject during the default five-second retry delay. A cold start with invalid credentials also fails. `refresh()` forces an immediate attempt. If the token was rotated or revoked, supply a valid token and recreate the client. The SDK cannot recall values already returned to your code.
