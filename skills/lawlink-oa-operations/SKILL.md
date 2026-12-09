---
name: lawlink-oa-operations
version: "1.1.0"
description: "LawLink 律所OA运维：launchd/Next.js/PG16、案卷同步、HTTP+DB 读回、常见故障与生产边界。"
metadata:
  category: legal
  tags: ["lawlink", "律所OA", "OA", "案件管理", "Next.js", "运维", "launchd"]
---

> **ARCHIVE · 存档副本（2026-12-09）**：LawLink 本地部署已于 2026-12-08 退役，本地代码与构建产物已于 2026-12-09 删除，**代码唯一正本 = 本仓库**。
> 本技能保留在 PGG 技能库中作为存档，不主动调用；重装 LawLink 时先读同目录 `README.md` 的装回步骤，再按下文操作。
> 文中 `/Users/appleoppa/PGG-WIKI/lawlink/runtime/...` 等路径来自当年部署，克隆部署后按实际目录替换。

> **Absorbed legacy skill (2026-06-24):** `lawlink-operations` (was at `general/lawlink-operations/`). Cross-device Bonjour access patterns, task-pre-check red-lines, and 办案数据同步纪律 live in `references/lawlink-operations-absorbed-20260624.md`. Load that file when the trigger involves cross-device access or OA 同步 入库.


# LawLink OA Operations — 律所OA系统运维总纲

## Trigger（何时加载本技能）

用户说到以下任一关键词时立即加载：
- "LawLink" / "律所OA" / "OA系统"
- "3100 打不开" / "案卷同步进 OA" / "客户/案件台账"
- LawLink 启动/重启/排障 / Next.js 编译失败 / turbopack 卡死
- 正式办案结束后的 LawLink 入库步骤

## 系统定位

- **LawLink** = 用户的律所/团队主办案平台（独立于 PGG Archon 案卷库）。
- 路径：`/Users/appleoppa/PGG-WIKI/lawlink/`
- Fork: `appleoppa/LawLink`（upstream `lawflow-boop/LawLink`）
- HTTP：本机 `http://localhost:3100`，局域网 `http://192.168.1.4:3100`（IP 会变，实查 `ifconfig en0`）
- 数据库：本机 Homebrew PostgreSQL 16（PG16），端口 5432，用户 lawlink，数据库名 lawlink
  - **历史**：2026-06-29 前使用 Docker 容器 `lawlink-db`，现已迁移至本机 PG，释放 Colima/Docker 依赖（见 migration reference）
- 凭证：见本机 `.env` 与安全配置，**不进 MEMORY/skill/session 日志**

## Browser/session identity gate

LawLink UI 验收必须先区分浏览器实例，不得混用证据：CLI/headless `browser_navigate` 通常使用 `127.0.0.1` 或独立浏览器 profile；用户 Mac 桌面 Safari/Chrome 可能使用 `appleoppa-air.local` 或其他 origin，并拥有独立 Cookie/LocalStorage。CLI 显示 `/login` 不等于桌面浏览器未登录。

处理“用户已登录但 agent 看到登录页”时：

1. 记录浏览器类型、tab URL/origin、页面 title 和关键已登录 UI；
2. 若目标是桌面页面，优先使用 `computer_use`；桌面驱动暂不可用时，可用 macOS 原生只读 AppleScript 枚举 Safari/Chrome 的 window/tab URL/title，并在不读取秘密的前提下执行 DOM 文本/控件结构核验；
3. 不输入、读取或回显密码、token、Cookie；不把 CLI session 的 auth 结果外推到桌面 session；
4. UI 证据必须注明 instance/origin，API、数据库和 launchd 证据分别记录，不能相互冒充；
5. 临时打开的验证 tab 完成后关闭，保留用户原有 tab 和页面。

本次可复用细节见 `references/browser-session-identity-and-desktop-readback.md`。


当 `schema.prisma` 已有 model、生产库缺表，但 `_prisma_migrations` 显示对应迁移已完成时，必须读取 migration SQL 本体；若历史 migration 是空文件，禁止改写已应用 migration（会破坏 checksum/history）。远程 PR/commit 只能作为候选修复：先确认是否已合入 fork/main，并逐项比对其 SQL 与 live P2021/P2022 的真实 table/column。正确路径是：

1. 先读取 `_prisma_migrations.migration_name/checksum/finished_at/rolled_back_at`，并计算本地、canonical、active-release migration 文件 SHA-256；已应用文件必须与数据库 checksum 保持完全一致；
2. 从 live DB 到当前 schema 运行只读 `prisma migrate diff`，只提取真实缺失对象；历史日志中的错误需重新查询 live `information_schema`，已存在的列不得继续写成当前阻断；
3. 新增补偿 migration，并先在生产 schema-only 副本中应用；恢复副本时必须以目标数据库 owner 身份执行，否则 Prisma 可能因权限不可见把有列的表误判为空表；
4. 若字段可能已通过手工或其他运行路径落库，将其拆为独立 migration，并优先使用 PostgreSQL `ADD COLUMN IF NOT EXISTS`；不要把它补进已应用的缺表 migration；
5. 验证目标表、索引、外键及 post-migration Prisma diff=empty；
6. 提交远程 source 后，按 canonical/workspace/active-release 三线 hash 对齐；
7. 生产执行前 `pg_dump -Fc` 并读回大小/hash/entries，随后仅运行 `prisma migrate deploy`；
8. 最终同时验证 `_prisma_migrations` finished/checksum、Prisma Client model query、HTTP health 和服务 PID，不以“no pending migrations”单字段冒充成功。

详见 `references/schema-drift-migration-checksum-gate.md`。

## Authenticated UI Verification Boundary

For authenticated LawLink UI verification, treat browser contexts as separate security domains: a browser/API context may not inherit the user's Safari session. Never type, echo, or reuse user-supplied passwords in tools. First navigate to the target route and read back the final URL; a redirect to `/login?callbackUrl=...` is evidence of missing auth in that context, not a UI defect and not proof that another browser is logged out. If the user reports an existing desktop login, verify that desktop instance directly with `computer_use` or, on macOS when desktop driving is unavailable, native read-only Safari/Chrome AppleScript plus bounded DOM projection. Do not claim authenticated rendering until the same target browser context returns the protected page and the relevant business component is read back. See `references/authenticated-ui-session-boundary.md` and `references/browser-session-identity-and-desktop-readback.md`.

## Staging PostgreSQL Restore Boundary

When rebuilding a Home/staging LawLink database, separate the ports before any destructive SQL. Read the 5432 production readiness and small metadata/count baseline first; then start only the Home cluster on 55432, drop/create only `lawlink` there, create it with owner `lawlink`, and restore with `pg_restore --no-owner` while connected as `lawlink`. Read back table ownership and key counts on 55432, stop the staging cluster, and re-read 5432 readiness/counts. Chat confirmation does not replace the terminal destructive-operation approval gate; if the approval times out, do not retry or route around it. Preserve existing dirty source files and never use a staging restore command containing port 5432. See `references/home-staging-lawlink-restore-boundary-20260722.md` for the evidence checklist.

For Home-source Next.js typecheck/build isolation, do not run `next typegen` or link an external `node_modules` beneath canonical without a preimage/rollback plan; use a disposable snapshot with its own compatible dependency tree and verify candidate generated-file cleanliness afterward. See `references/home-staging-next-build-isolation-20260722.md` and `references/home-isolated-e2e-route-contract-and-snapshot-guard-20260722.md` for the precise rsync exclusion, physical dependency-copy, generated-file, and Next 16 params-contract gates.

Route-contract evidence discipline: Next 16 generated route validators are the authoritative contract surface for dynamic App Router handlers. Before patching, statically inventory every dynamic `route.ts` handler and inspect `.next-*/types/validator.ts`; a clean `npm run typecheck`/build does not by itself prove that all route contracts were exercised if the project’s generated-type include/exclude state is stale or incomplete. After a snapshot-only patch, rerun lint, typecheck, Prisma validation, and build, then read back the diff, generated validator, and snapshot-only status. Keep the result as reviewable evidence; never promote it to canonical or production without a separate authorization gate. See `references/disposable-route-contract-review-20260722.md`.

### Disposable route-contract closeout gate

For a user request to “收口” a disposable route-contract snapshot, treat closeout as a bounded evidence transaction, not as an open-ended test/debug session. Apply `references/disposable-snapshot-existence-and-closeout-integrity-20260722.md` before relying on any prior receipt: snapshot existence and the temporal order run → evidence readback → delete → absent verification are hard gates.

1. Capture canonical HEAD/status, protected dirty-file hashes, production plist hash, 3100/5432 readiness, and snapshot size before any deletion.
2. Preserve the minimal source diff and a redacted report under an approved existing verification/archive path; include exact command exit codes and classify `PASS`, `NOT RUN`, `BLOCKED`, and environment-only test failures separately.
3. Run the required gates in order: lint → typecheck/typegen → placeholder-URL Prisma validation → focused route-contract/static test → build. Run the full suite only when explicitly required or when it is already known to be fast; unrelated suite failures must not be “fixed” inside a disposable route patch.
4. Optional HTTP/DB smoke is a separate gate. Never use production 3100/5432 for candidate verification; if no independently authorized staging server/55432 exists, record `HTTP_DB_E2E=NOT_RUN/BLOCKED`, not PASS.
5. Delete the disposable snapshot only after the report and minimal patch have been written and read back. Then verify `snapshot_absent=true`, canonical status and protected hashes unchanged, production HTTP/launchd/DB boundaries still healthy, and no canonical/production source, `.env`, plist, or launchd state was changed.
6. If the full test command fails in unrelated suites, preserve the log and continue only with a narrower route-contract test if that gate is still valid; do not report overall PASS or silently alter test configuration to manufacture a green result.

Session-specific receipt pattern and Vitest failure classification: `references/disposable-route-contract-closeout-20260722.md`.

For post-write evidence validation, including status whitespace, manifest indexing, and literal receipt-field checks, use `references/snapshot-absent-replay-artifact-readback-20260722.md`.

### Snapshot-already-absent closeout replay

If the disposable snapshot is already absent at the first live-state check, do not recreate it merely to obtain fresh evidence and do not claim a deletion action occurred. Reuse the existing approved patch/log artifacts, independently run `git apply --check` against the untouched canonical tree, and validate preimage/postimage hashes by applying the patch only in a separately created ephemeral directory. Then write or refresh the hash manifest and final report before the final readback. The report must distinguish `snapshot_absent=true` from `deleted_this_run=true` (the latter is false when it was already absent).

For this replay shape, candidate HTTP smoke is `BLOCKED_HTTP_SMOKE` unless an independently authorized staging `.next-build` is actually present and can be started on an idle port without secrets or production DB access. A production `3100 /login` readback is a boundary check, never candidate smoke. The final boundary readback should normally include canonical/production status and protected hashes plus the authorized production-boundary probes described below; however, **the current task's tighter prohibitions always override this reference**. If the task forbids 3100, 5432, plist, or launchctl access, do not run those probes and record them as `NOT_RUN/BLOCKED`.

Evidence provenance must be field-level, not report-level: label each fact `fresh_replay`, `historical_reused`, or `not_run_blocked`. Never place historical PID/plist/HTTP/DB values under a heading such as “final live readback”; historical values may be retained only as explicitly stale, time-bound context and cannot prove current production health. Before closeout, compare `REPORT.md`, the JSON manifest, command receipt, and final summary for contradictions; if the compact report says HTTP/DB `NOT_RUN/BLOCKED`, any older final report claiming current HTTP 200 or listener health must be corrected or relabeled historical.

See `references/disposable-route-contract-replay-when-snapshot-absent-20260722.md` for the evidence pattern and command-level distinctions, and `references/snapshot-absent-replay-artifact-readback-20260722.md` for cross-artifact provenance validation.

### Staging HTTP/DB E2E credential and closeout gate

Perform credential-injection preflight before starting any staging service. Credentials must be supplied only through an already-approved safe environment/local-config mechanism; never read, print, copy, or log `.env` contents or secret values. If safe injection cannot be proven, mark the E2E gate `BLOCKED` and do not start the staging HTTP server. If a staging database was started during preflight, stop it in the same bounded closeout before reporting completion; never leave an auxiliary cluster running after a blocked application gate.

The receipt must be written to an existing approved evidence/archive directory. If that directory cannot be identified safely, record `RECEIPT=BLOCKED` rather than creating an unapproved evidence location. See `references/staging-http-db-e2e-credential-and-closeout-gate-20260722.md` for the read-only DB baseline, cleanup, and receipt contract.

## 启动模式纪律（最关键的红线）

| 模式 | 命令 | 用途 | 状态 |
|---|---|---|---|
| **生产** | `npm run start -- -p 3100 -H 0.0.0.0` (`NEXT_DIST_DIR=.next-build`) | 长期托管 | ✅ 唯一正确模式 |
| 开发 | `npm run dev` (`NEXT_DIST_DIR=.next-dev`) | 临时调试 | ⚠️ 仅短时手动用 |

**红线**：**禁止用 `npm run dev` 长期跑**。已知陷阱：Next.js 16 + turbopack 在 `npm run dev` 模式下遇 JSX 语法错误后会**反复重编译失败，CPU 进入 100%+ 死循环 4h+ 不退**，端口 3100 响应超时（curl 5s 全 timeout）。代码即使后来修复，turbopack 缓存中的旧版本仍卡住进程。

## launchd 托管标准

托管 plist：`~/Library/LaunchAgents/ai.pi.lawlink.plist`。当前架构是**两层入口**：

```
plist → ~/Library/Application Support/PGG/LawLink/runtime/run-lawlink.sh（宿主入口，只负责定位 release）
      → <release>/scripts/run-lawlink-with-cron.sh（监督脚本，目录自定位）
        → next start -p 3100（HTTP，带 DISABLE_CRON=1）
        → tsx src/server/cron/standalone.ts（独立调度进程）
```

关键字段：
- `Label`: `ai.pi.lawlink`
- `ProgramArguments`: `/Users/appleoppa/Library/Application Support/PGG/LawLink/runtime/run-lawlink.sh`
- `WorkingDirectory`: 当前 release 目录（`~/PGG-WIKI/lawlink/runtime/releases/<release>`）
- `EnvironmentVariables.NODE_ENV`: `production`；`NEXT_DIST_DIR`: `.next-build`
- `KeepAlive.SuccessfulExit`: false（异常退出自动重启）；`ThrottleInterval`: 10
- `StandardOutPath` / `StandardErrorPath`: `/Users/appleoppa/PGG-WIKI/lawlink/logs/lawlink.{out,err}.log`

**切换 release 只做三件事**：改宿主入口 `run-lawlink.sh` 与 plist 的 `WorkingDirectory` 里的 release 名 →
`launchctl bootout/bootstrap` → 读回 `/login` 200 + 进程树 + cron 注册只出现一次。
旧 release 目录不删，回滚＝把入口指回去。

**注意**：不要把 LawLink 并入 `pgg-batch-evolution-scheduler`（参见 pgg-archon/launchd-batch-supervisor-standard）。LawLink 是**长驻 HTTP 服务**，不是周期任务；独立 plist 是正确架构。

详细 plist 模板见 `references/lawlink-launchd-plist-template-20260624.md`。

### 备份由 launchd 驱动（2026-09-24 收口）

**背景**：数据库备份原本是应用内 node-cron 每天 02:30 跑，但本机是 MacBook，凌晨睡眠时
node-cron 直接跳过槽位且不补跑——实测 `AuditLog` 里 `%BACKUP%` 记录为 0、release 下
`backups/` 从未生成，即**数据库从未真正备份过**。

**现架构（三层，职责分开）**：

```
com.appleoppa.lawlink-backup（LaunchAgent，StartCalendarInterval 13:00）
  → ~/PGG-WIKI/lawlink/runtime/backup-lawlink.sh（包装：定位 release、同日去重、导出绝对存储目录）
    → <release>/scripts/run-database-backup.ts（CLI 入口，成功退出 0 / 失败退出 1）
      → runDatabaseBackupNow()（复用前置检查、保留数清理、审计与管理员失败通知）
```

关键约定：
- `BACKUP_CRON_ENABLED=false` 的语义是「**不要在长驻进程里注册备份定时器**」，不是「不要备份」。
  应用内注册数因此从 8 个降为 7 个（日志可读回）；CLI 入口走的是不看该开关的 `runDatabaseBackupNow()`。
- 备份目录 `~/PGG-WIKI/lawlink/backups`（不在 release 里，切版本不会把备份甩掉），保留 14 份。
- 包装脚本带**同一天只备份一次**的守卫（`--force` 可强制）：launchd 唤醒补跑、手动补跑、
  应用内触发可能撞在同一天，没有守卫就会产生多份同日备份。
- 包装脚本从宿主入口 `run-lawlink.sh` 解析 release（单一来源），切版本自动跟随。

**坑**：生产 `lawlink.env` 里的 `APP_STORAGE_DIR` 是相对路径（`./storage`），只有监督脚本会用绝对
路径覆盖它。备份包装脚本必须显式导出绝对存储根目录，否则 `storage.tar.gz` 被**静默跳过**、
只得到数据库 dump（manifest 里会留下 `storage_path: ./storage` 这个破绽）。

**验收读回**：备份目录内 3 个文件（`database.dump` / `storage.tar.gz` / `manifest.json`）、
`pg_restore --list` 能列出 TABLE DATA、`AuditLog` 有 `DATABASE_BACKUP_CRON`、
`launchctl print` 的 `last exit code = 0`，四项齐了才算生效。

## 代码改动后重启流程

```bash
cd /Users/appleoppa/PGG-WIKI/lawlink
npm run build                                              # 生产构建到 .next-build
launchctl kickstart -k "gui/$(id -u)/ai.pi.lawlink"    # 重启服务
sleep 4
curl -s -m 5 -o /dev/null -w "%{http_code}\n" http://localhost:3100/login   # 期望 200
tail -10 logs/lawlink.err.log                              # 期望空
```

## 卡死/无响应诊断与恢复（Class-level 故障 SOP）

### 症状识别
- `curl -m 5 http://localhost:3100/` 超时返回 `code=000`
- `ps aux | grep next-server` 看到单进程 **CPU > 100%**，`ETIME` 长时间不归零
- `tail logs/lawlink.err.log` 或 `.next-dev/dev/logs/next-development.log` 看到反复编译错（JSX 语法、模块路径、ESM 解析等）

### 恢复步骤（按顺序，全部读回）
1. **备份**：DB dump + 错误日志归档到 `/Users/appleoppa/PGG-WIKI/lawlink/storage/backups/lawlink-repair-<ts>/`
   ```bash
   BKP=/Users/appleoppa/PGG-WIKI/lawlink/storage/backups/lawlink-repair-$(date +%Y%m%d-%H%M%S)
   mkdir -p "$BKP"
   pg_dump -h localhost -p 5432 -U lawlink lawlink > "$BKP/lawlink-db-before.sql"
   ```
2. **杀死卡死进程**：先 `kill -TERM <PID>`，2 秒后还在就 `kill -9 <PID>`，再确认父进程已退
3. **清缓存**：`rm -rf .next-dev`（dev 模式缓存常累积 800MB+）
4. **核对端口空闲**：`lsof -i :3100`（应空）
5. **代码 lint 验证**：`npx eslint <changed-files>`（确保语法 OK，不只看 turbopack 报错）
6. **生产构建**：`npm run build`
7. **launchd kickstart**：`launchctl kickstart -k "gui/$(id -u)/ai.pi.lawlink"`
8. **HTTP 自检**：`/`(307)、`/login`(200)、`/api/auth/csrf`(200)、局域网 IP 路径也测一次
9. **DB 业务计数读回**：`Matter / Client / User / Document / AuditLog` 计数与备份前一致

完整诊断/恢复案例见 `references/turbopack-deadlock-recovery-20260624.md`。

## node-cron missed execution：只读诊断与补偿边界

当日志出现 `NODE-CRON missed execution`，先按 `references/node-cron-missed-execution-readonly-review.md` 做 active-release-first、content-free 审查：该 warning 在 node-cron 4.2.1 表示同一 Node 进程的 heartbeat 被阻塞/CPU 饱和而越过预期槽位；库会跳过该槽位而非自动执行 job。`runWithFailureAudit` 只覆盖实际回调的异常，不能构成跨重启补偿或幂等保证。

**补偿红线**：无新依赖/无生产配置改动时，可做代码级 `noOverlap` 与窄时间窗、顺序执行、fail-closed 的提醒类补偿；禁止自动重放周报广播和 AuditLog 清理。任何 `findFirst` 后 `create` 的通知去重都不是原子幂等；若需要准确一次的跨重启交付，必须另行授权持久 ledger/唯一约束与 schema/deploy gate。

## node-cron architecture audit addendum

For a read-only review of LawLink cron, resolve the active LaunchAgent and active release before reasoning from workspace files. If `instrumentation.ts` imports `scheduler.ts` under production Node.js and the live chain is `npm run start → next-server`, classify scheduler and Next.js as the same process; a listener PID is not evidence of a separate worker. Use `references/node-cron-architecture-audit.md` for the evidence order and command pattern.

Do not call `findFirst → run/create → audit` atomic idempotency: an AuditLog index is not a uniqueness constraint, an in-memory Set protects only one process, and notification `findFirst` followed by `create` remains race-prone. During architecture review, explicitly classify startup replay of weekly broadcasts and destructive retention cleanup as unsafe until a durable ledger/unique claim exists; reminder compensation must be narrow-slot and atomically deduplicated. Focused passing tests with mocked Prisma prove only local control flow, not cross-process guarantees.

## Node-cron 长期架构收口：HTTP 与调度进程分离

当 node-cron 已经出现 missed execution，且 LawLink 仍由单体 Next.js 长驻进程托管时，15 分钟启动补偿只能是缓解，不是根治。优先把调度器移出 `next-server`，但不要把 LawLink 周期任务塞进 PGG batch scheduler，也不要为每个 cron 新建独立 plist。

推荐的最小可逆路径：

1. 保留现有 `src/server/cron/scheduler.ts` 的任务、审计、启动补偿和幂等逻辑；新增 `src/server/cron/standalone.ts` 作为 worker 入口。
2. 将 `src/instrumentation.ts` 改为 noop，避免 Next HTTP 进程重复注册 cron。
3. 在既有 LawLink launchd wrapper 内加入 supervisor：分别启动 `next start` 和 `tsx src/server/cron/standalone.ts`；任一子进程退出则 supervisor 非零退出，由既有 `ai.pi.lawlink` 重启。
4. 先备份 active release 的 instrumentation、scheduler、wrapper；再同步 source→active release，逐文件做 SHA-256 parity。
5. 必须同时验证：scheduler focused tests、ESLint、`tsc --noEmit`、`npm run typecheck`、Prisma validate、production build、HTTP `/api/health`/`/login`、launchd state、进程树和最新 `CRON_SCHEDULER_STARTED` 审计。
6. 运行日志中历史 missed warning 必须保留；只按当前 active PID 统计新 missed execution，不能用“历史日志被清空”制造 PASS。

本次可复用的 supervisor/worker 结构和 receipt 字段见 `references/node-cron-standalone-worker-split-20260726.md`。该方案解决同进程 heartbeat 被阻塞的问题，但不等于跨重启、窗口外的准确一次投递；持久任务 ledger、唯一约束和通知投递语义仍需单独设计与验收。

### v2.0.1 起：用环境开关保持进程分离，不改上游文件

上游 v2.0.1 把 cron 注册重新放回 `src/instrumentation.ts`（带 `DISABLE_CRON` 守卫），于是「Web 进程与独立调度进程双份注册」回归。
**收口方式：不修改上游 `instrumentation.ts`，只在监督脚本里给 Web 进程加 `DISABLE_CRON=1`**
（`standalone.ts` 不读该开关，调度仍由独立进程独占）。这样既消除每作业每次跑两遍，又保持与上游零分叉。
读回判据：启动日志里 `[cron] 已注册 N 个定时作业` 只出现一次，且进程树里有独立的 `tsx standalone.ts`。

### 判断「定时任务有没有真干活」：看产物和审计，不看配置

2026-09-24 实测：备份作业配置齐全、进程也在跑，但 `AuditLog` 里 `%BACKUP%` 记录为 0，
release 目录下 `backups/` 从未生成 → 数据库从未真正备份过；根因是 MacBook 凌晨睡眠，
02:30 的槽位被 node-cron 跳过（err.log 累计 149 条 `missed execution`）。
必须可靠的周期作业（备份这类）应改由 launchd `StartCalendarInterval` 驱动——
launchd 会在唤醒后补跑错过的时点，而长驻进程内的定时器不会。

## 吸收上游大版本（fork 主线合并 + 迁移链重建 + release 切换）

上游做结构性大版本（改名重做、迁移链归档重建、schema 大改）时，按
`references/fork-upstream-major-version-absorption-20260924.md` 执行：四层现状分开盘 → 合并代价试算 →
吸收后门禁（lint/typecheck/test/build，测试要带 CI 环境变量）→ `migrate diff` 生成补偿 SQL 并手补
数据迁移 → 账本 `resolve` + `migrate status`/`migrate diff` 双清 → **单独单测全新安装** →
release 目录切换（备份/副本演练/读回/回滚路径）。

两条最容易踩的硬经验：

1. **本地遗留的修复迁移可能与新基线撞表**，老库因「已记录为应用」不暴露，干净库 `migrate deploy` 直接失败；
   升级收口必须另跑一次空库全量安装。
2. **枚举收窄时存量值不在新枚举里**，纯 DDL 会在类型转换处中断；口径去上游 `prisma/migrations-archive-*/` 找，
   并在生成 SQL 里手工前置数据迁移。

## node-cron 生产收口读回补充

当实施了有界启动补偿后，必须区分三类证据：

1. **历史日志**：旧 `NODE-CRON missed execution` 仍可保留，不能删除或重写为 PASS；
2. **当前进程**：按 launchd 读回的最新 PID 过滤，确认新 PID 是否出现 missed warning；
3. **运行加载证据**：active release 构建成功、服务重启、`CRON_SCHEDULER_STARTED` 审计记录、HTTP 200/health 和 launchd PID 必须同时读回。

父级验收不得因“当前 PID 暂无新 miss”宣称历史问题根治。应报告：有界补偿是否生效、当前 PID 是否有新 miss、历史 miss 数量是否仍保留、15分钟窗口外是否仍 WATCH，以及通知 `findFirst → create` 的非原子竞态是否仍存在。Focused Vitest、ESLint、Prisma validate 和 active release build 通过后，仍必须 restart 实际 consumer；源码文件 hash 与 active release hash 对齐才算加载链闭合。

## Next.js 16 turbopack 已知陷阱

### 陷阱 1：`webpackIgnore` 注释让 instrumentation hook 失效

**症状**：生产模式 `npm run start` 启动后，err.log 报：
```
Error: An error occurred while loading instrumentation hook:
Cannot find module '.../.next-build/server/chunks/server/cron/scheduler'
```

**根因**：`src/instrumentation.ts` 中的 `await import(/* webpackIgnore: true */ "./server/cron/scheduler")` 注释**让 Next 16 turbopack 跳过子模块打包**，但运行时仍尝试 import → 找不到 chunk。

**修复**：移除该 webpack 专用 magic comment，改为普通 `await import("./server/cron/scheduler")`，重新 `npm run build`。

### 陷阱 2：dev 模式编译错误缓存死循环
见上文"启动模式纪律"。**永远先 lint，再 dev**。

### 陷阱 3：Prisma 表名 PascalCase
LawLink 使用 Prisma + PascalCase 模型名 → 表名带引号。**直接写 `SELECT FROM Case` 会报 `relation "Case" does not exist`**。
正确：
```sql
-- 案件
SELECT COUNT(*) FROM "Matter";    -- 不是 Case
-- 客户
SELECT COUNT(*) FROM "Client";
-- 收案线索
SELECT COUNT(*) FROM "Intake";
-- 用户
SELECT COUNT(*) FROM "User";
```
术语映射（来自项目 AGENTS.md）：收案线索=`Intake`，正式案件=`Matter`，客户=`Client`，当事人=`Party`，费用=`FeeEntry`，期限=`Deadline`。

## 数据库操作

- **连接**：直接本机 psql: `psql -h localhost -p 5432 -U lawlink -d lawlink`
  - 注意 Homebrew PostgreSQL 16 不需要 Docker，Colima 已停止
  - 密码见本机 `.env`
- **表清单**：`\dt`
- **业务表名（PascalCase + 双引号）**：`"Matter"`、`"Client"`、`"User"`、`"Document"`、`"AuditLog"`、`"FeeEntry"`、`"Deadline"`、`"Intake"`、`"Hearing"`、`"ConflictCheck"` 等
- **重大变更前必备份**：`pg_dump -h localhost -p 5432 -U lawlink lawlink > <backup>.sql`
- **Prisma schema 改动**：先 `prisma migrate dev --create-only` 看 SQL，再 `prisma migrate deploy`（项目 AGENTS.md 第七节红线）

### Docker 残留清理
`lawlink-db` Docker 容器和 volume `lawlink_pgdata` 于 2026-06-29 已停止并标记废弃。数据已全量迁移至本机 PG，无遗留。完整迁移流程见 migration reference。

## PGG ↔ LawLink 同步纪律

正式办案完成后，**必须**把成果同步入 LawLink（用户偏好）：
1. 案件台账（`Matter` 表，含 caseNumber / parties / 案由）
2. 材料/文书索引（`Document` 表 → 关联 `Matter.id`）
3. 任务/时间线（`Task` / `Deadline` / `Hearing`）
4. 摘要 + 自定义字段（`CustomFieldDef` 已定义的扩展字段）
5. 双向链接（`MatterLink` 或自定义字段填 PGG 案件号 `PGG-MS-...` / `PGG-XS-...`）

读回验证：DB 直查 `Matter` 计数 + UI 浏览 `/matters/<id>` 渲染 HTTP 200 + 内容含案件号。

### 动态增量同步与当前轮证据链

PGG 案卷新增后，不得继续依赖硬编码案件数组。标准执行顺序为：

1. `extract-pgg-case-details.js` 从当前案卷根生成带 SHA-256 的最新 preview；
2. `import-pgg-cases.js` 读取 `PGG_EXTRACT_PREVIEW`，先用 `PGG_IMPORT_DRY_RUN=1` 核对案件数和 code，再幂等 upsert 基础 `Client/Matter/Procedure`；
3. `deep-sync-pgg-cases.js` 只重建带 `PGG深度导入` 标记的数据，禁止删除人工维护记录；
4. `write-pgg-lawlink-manifests.js` 回写每案 reciprocal manifest；
5. 对同一 preview 实际重放一次，确认内容计数与 mutation/readback hash 不增长、不漂移；
6. 生成 source preview hash、DB mutation/readback hash、append-only ledger、不可覆盖 delivery receipt，并运行 `pgg-lawlink-sync-verify`；verifier receipt 与 delivery receipt 必须分层。

workspace 源码树可能没有 `node_modules`。不得因此安装依赖；应先确认 active release 的依赖树与脚本 hash，再通过 `NODE_PATH=<active-release>/node_modules` 执行 workspace 脚本，或在备份后将已验证脚本同步到 active release。活动 release 脚本变更后必须做 source/target hash parity、`node --check` 和 preview dry-run；这类同步工具脚本不需要重启 Next.js 服务。

无可复用认证会话时，`/matters/<id>` 跳转 `/login?callbackUrl=...` 只能证明路由与权限门禁存在，不能冒充认证后业务页渲染；此时以 DB binding、reciprocal manifest、ledger 和独立 verifier 证明同步，UI authenticated render 明确标 `NOT_RUN_NO_REUSABLE_AUTH_SESSION`。

只读审计必须把 `runtime_health` 与 `sync_delivery` 分层：服务、HTTP、PG16 和同步清单健康均不能证明本轮同步。缺少 source hash → DB mutation → readback → append-only delivery receipt 的完整绑定时，保持 `sync_delivery=UNPROVEN`。具体门禁见 `references/pgg-to-lawlink-readonly-sync-evidence-gate.md`。

### PGG→LawLink source/runtime adjudication

Before any synchronization plan, resolve the source tree and active runtime separately. The extractor defaults to `/Users/appleoppa/PGG-WIKI/case-data/苹果中枢办案库`, while canonical/archive copies may exist under `PGG-WIKI/case-data`; these are not interchangeable. Record both roots, case counts, per-tree identity/hash metadata, manifest coverage, and the allowlisted write scope. A case count mismatch or a workspace-only newer case is `WATCH`, not permission to merge trees.

Treat the four local scripts as distinct capabilities: extraction is preview-only; the current basic importer should consume an explicit `PGG_EXTRACT_PREVIEW` and support `PGG_IMPORT_DRY_RUN=1`; legacy copies with a hard-coded case array are stale and must be upgraded before full-source import. Deep-sync is a destructive tagged-row rebuild rather than an all-cases atomic transaction; manifest writing mutates the PGG archive. Do not run basic/deep sync merely to manufacture evidence. First produce a preview and target mutation plan. Deep-sync is not approved when the preview contains cases without existing Matter mappings, when the source root is unresolved, or when no backup and append-only delivery receipt are available.

For live audits, inspect the active LaunchAgent `WorkingDirectory`/program/log targets before comparing source hashes. An active release may be identical to the repository's sync scripts while the repository itself remains dirty; report that boundary explicitly. Use native Homebrew PostgreSQL readback when live evidence shows localhost:5432; do not copy historical Docker `docker exec lawlink-db` commands into the current execution plan without verifying the container exists. Quote Prisma PascalCase table names in SQL (`"Matter"`, `"Document"`, etc.).

A historical `LawLink-OA同步.json` proves only stale manifest metadata. It cannot prove current DB consistency, current source identity, mutation occurrence, UI readback, or delivery. The minimum safe closeout binds source tree/file hash, active script/release hash, stable target keys (`Matter.internalCode`/`firmCaseNo`), preimage backup hash, bounded mutation identity, DB readback, UI matter-page readback, and a create-new append-only receipt. If any link is absent, report `runtime_health=PASS` separately from `sync_delivery=UNPROVEN` and overall `WATCH`.

具体导入流程（处理副本/重命名/排除测试案）：参考 MEMORY 中 LawLink 索引与 `references/pgg-to-lawlink-case-import-readonly-adjudication-20260726.md`。

## 项目内部规则（来自 AGENTS.md，不重复全文）

- 技术栈：Next.js 16 + TS + shadcn/ui + Tailwind + Prisma 5 + NextAuth Credentials + PG16
- **已弃用**：Ant Design（不要再引入 `antd`）
- 角色：`ADMIN` / `PRINCIPAL_LAWYER` / `LAWYER` / `ASSISTANT` / `FINANCE`
- Matter 默认仅 `owner + members + ADMIN` 可见；`FINANCE` 看财务但不能改正文
- 改动后**必跑**：`npm run lint && npm run typecheck && npm run prisma:validate && npm run build`
- 红线（**需用户授权**）：删文件 / 改 `.env` / 改 CI / `git push/reset/rebase` / 生产部署 / `prisma migrate deploy`

## Pitfalls 索引

1. **不要假设端口在 8648**——那是 Hermes Web UI；LawLink 是 3100，**端口冲突会导致两者都挂**
2. **不要长期跑 `npm run dev`**——见上文 turbopack 死循环陷阱
3. **不要 `kill <PID>` 父进程不验证**——`npm` 包装 node，父子两层都要核对
4. **不要在 `webpackIgnore` 注释下打包**——Next 16 turbopack 与 webpack magic comment 不兼容
5. **不要直接 `SELECT FROM Case`**——表名 `"Matter"` 带引号
6. **不要把 LawLink 并入 pgg-batch-evolution-scheduler**——长驻 HTTP ≠ 周期任务，需独立 plist
7. **不要把 `chenpeng/yiqian1000` 等凭证写入 MEMORY/skill**——只放在本机 `.env`
8. **不要在故障恢复前跳过 DB 备份**——pg_dump 只需 1 秒，备份位置 `/Users/appleoppa/PGG-WIKI/lawlink/storage/backups/lawlink-repair-<ts>/`
9. **不要同时启动 Docker PG 和本机 PG**——都占 5432 端口，冲突，只能二选一
10. **不要假设迁移后还需要 `docker exec`**——所有 DB 操作现在走本机 `psql`（见 migration reference）
11. **技能 review/治理阶段按宿主实际工具面执行**——旧 Hermes 宿主曾在技能管理阶段限用 memory/skill 工具白名单（禁 shell）；该限制不适用于 Pi 宿主。在任何宿主执行前，以当前会话实际可用工具为准，不把旧宿主限制当现行规则。
12. **hermes 已退役（2026）**：涉及插件/网关证据的历史段落（如 `hermes plugins list`）只作历史参考，不得在当前宿主执行；运行态验证改用当前宿主的等效实查（如 Pi 的 `pi_mcp_status`、launchd 读回）。

## Current live-readback precedence and contradiction handling

- Historical cutover/staging reports are time-bound evidence only. Before declaring the current state, read back the live LaunchAgent plist without printing environment values, verify the active `WorkingDirectory`/program/log targets, probe `/login` and `/api/auth/csrf`, and perform read-only database identity/count checks.
- **并发/异步快照门禁**：后台 Agent 的 Matter 数、manifest 覆盖率、schema 状态和同步结论只代表其查询时刻。若委派期间可能有父级同步、其他 worker、cron 或人工操作，最终结论前必须重新读取当前 PGG 案件数、LawLink Matter 映射、manifest 修改时间和同步进程状态。冲突时保留 worker 旧快照并标注时间，但以父级 fresh readback 判定当前状态；不得把旧的“未同步”继续写成当前事实，也不得把后来出现的数据归功于只读调查 Agent。
- **权限表述分层**：发现 MCP、API、网络、文件或 GitHub 工具，只能证明调用入口存在。必须分别验证工具注册、认证状态、目标资源可见性、账号 scope、动作级审批和用户对副作用的授权；不得概括为“已有全盘/全部权限”。GitHub 只读调查授权不自动包含 push、PR、merge、release 或生产部署。
- If a historical report says `BLOCKED` but the current launchd/runtime/HTTP probes show the Home release is active, preserve both facts with provenance labels and update the conclusion from live evidence; never let an old report override current readback.
- Runtime health is not sync proof: empty or unchanged business tables do not prove PGG↔LawLink case synchronization. Keep sync/ledger/UI matter-page verification as a separate gate.
- When inspecting launchd, parse the plist or filter `launchctl print` to structural fields only; never emit inherited environment blocks because they may contain secret-shaped values.
- **Runtime-path-first audit rule:** do not assume `/Users/appleoppa/PGG-WIKI/lawlink` is the active release merely because it exists. First read the active plist's `WorkingDirectory`, `ProgramArguments`, `StandardOutPath`, and `StandardErrorPath` (without reading environment values); then verify those declared paths exist and that the 3100 listener's process chain belongs to the declared service. Label workspace-versus-active-release divergence as `WATCH` provenance, not an outage by itself.
- **Content-free log audit:** inspect the error log declared by the active plist, not a same-named workspace log. Report only regular-file status, size, modified time/age, bounded tail keyword counts (`error`, `failed`, `warn`, `fatal`, `exception`), and whether the tail is nonempty. Never print log bodies, request payloads, cookies, tokens, or business text. A nonempty or stale log is `WATCH`; it does not override live launchd/listener/HTTP/DB evidence.
- **Plugin evidence layering（历史，hermes 已退役）:** 旧流程曾用 `hermes plugins list --plain --no-bundled` 做插件读回。hermes 宿主退役后此命令不再执行；其证据分层原则（`enabled` 只证明控制面装配，浅探测只证明适配器可达，不等业务页/库完整性）仍适用于任何宿主的插件/MCP 验证。
- **Schema/business separation:** when launchd、3100、`/login`、CSRF、`/api/health` and PG readiness all pass, continue with a read-only comparison of the active release's Prisma `model`/`@@map` inventory against live `information_schema`. For historical `P2021/P2022`, verify the target table/column live and then confirm the active source still calls the affected Prisma model. Only `live DB missing + active code still queries` supports `business_module_health=BLOCKED`; fixed historical errors remain `HISTORICAL_ONLY`. See `references/lawlink-layered-readonly-runtime-audit.md`.

## 完成态门禁

LawLink 修复/部署任务声明完成前必须有：
- [ ] launchctl list 显示 `ai.pi.lawlink` 有 PID（非空）
- [ ] `logs/lawlink.err.log` 当前空（或仅历史归档残留已清）
- [ ] `curl /login` HTTP 200，渲染含 `<title>登录 — LawLink</title>`
- [ ] `curl /api/auth/csrf` HTTP 200
- [ ] `psql -h localhost -p 5432 -U lawlink -d lawlink -c 'SELECT COUNT(*) FROM "Matter"'` 返回符合预期的数字
- [ ] 进程 CPU < 20%（非死循环）

## Reference 索引

- `references/memory-compaction-lawlink-operational-index-20260627.md` — 从 MEMORY 下沉的 LawLink 主办案平台/launchd/重启/同步读回索引；MEMORY 只保留高压缩定位和同步义务。
- `references/lawlink-launchd-plist-template-20260624.md` — 完整 launchd plist 模板（生产 KeepAlive）+ bootstrap/enable/kickstart 命令序列
- `references/turbopack-deadlock-recovery-20260624.md` — Next.js 16 dev 模式 turbopack 死循环完整诊断与恢复流程（4h+ CPU 100% 真实案例）
- `references/lawlink-operations-absorbed-20260624.md` — 吸收的旧 skill 内容（跨设备/Bonjour/案卷同步纪律）
- `references/pgg-to-lawlink-case-import-readonly-adjudication-20260726.md` — 同步前 source/runtime、脚本写入范围、stable key 与只读证据分层。
- `references/pgg-to-lawlink-idempotent-delivery-closure.md` — 授权写入后的动态 importer、备份、幂等重放、三线 hash parity、ledger/verifier/delivery receipt 完整闭环。
- `references/lawlink-docker-to-native-postgres-migration-20260629.md` — Docker PG 迁移至本机 Homebrew PostgreSQL 16 完整 SOP（含桥接工具/apexagi gate 更新）
- `references/home-path-cutover-gate-20260722.md` — Home-path production cutover gate evidence pattern: tracked-source/dirty instrumentation parity, physical dependency-copy isolation, Next 16 params root-cause classification, generated-artifact cleanup, hash-only plist boundary, and rollback reporting
- `references/home-disposable-gate-replay-and-e2e-closeout-20260722.md` — clean disposable replay order, generated `tmp` exclusion, staging-only Prisma validation, and the separate HTTP/55432 E2E completion gate
- `references/disposable-route-contract-review-20260722.md` — disposable-only Next 16 dynamic route params contract inventory, static validator readback, and evidence boundary
- `references/fork-upstream-major-version-absorption-20260924.md` — **fork 吸收上游大版本全流程**（v2.0.1 实战）：四层盘点、差分生成补偿 SQL、枚举收窄/必填列/旧表替换三类手工补偿、账本 resolve 顺序、全新安装单测、release 切换与回滚、双份 cron 与备份未落地两个生产坑
- `references/lawlink-launchd-backup-job-20260924.md` — **备份改 launchd 驱动的可恢复副本**：三层结构、LaunchAgent 内容、`APP_STORAGE_DIR` 相对路径导致静默跳过文件存储的坑、`BACKUP_CRON_ENABLED` 语义边界、四项验收读回
## Skill Architecture Classification

- Fusion type: `class_level_new_skill_authorized`
- Router/category: `legal/lawlink-oa-operations`
- Governance scope: `legal-department-and-oa-platform-operations`
- Parent governance: `workflow/skill-fusion-governance`
- Action mode: 新增 class-level umbrella，不替代/合并已有 skill
