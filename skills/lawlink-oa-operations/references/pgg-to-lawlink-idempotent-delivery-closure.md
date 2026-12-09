# PGG→LawLink 幂等同步与 Delivery Closure

## Trigger

用于用户明确授权把 PGG 案卷真实同步到 LawLink，并要求从“运行健康/历史清单”提升为当前轮可验证 delivery 的场景。

本文补充只读盘点参考；它描述授权写入后的实施和验收，不自动授予生产写权限。

## 完成定义

只有以下证据链闭合时才可返回 `sync_delivery=PROVEN`：

```text
selected source root
→ deterministic preview + aggregate source hash
→ prewrite database backup + restore listing
→ preview-driven baseline upsert
→ bounded PGG-tagged deep sync
→ target DB readback
→ reciprocal per-case manifests
→ idempotency replay
→ append-only ledger
→ independent verifier
→ create-new delivery receipt
```

服务 running、HTTP 200、历史 Matter 数量、单个 manifest 或 verifier receipt 都不能替代该链。

## 1. Source-of-record 与三线一致性

同步脚本可能同时存在于：

1. canonical source；
2. workspace/source checkout；
3. active runtime release。

先读取 active LaunchAgent 的实际 WorkingDirectory，再计算三线脚本 hash。若 importer 仍含固定案件数组，先将其改为读取 `PGG_EXTRACT_PREVIEW`，增加 `PGG_IMPORT_DRY_RUN=1`，并保留旧文件 preimage。

同步工具可能被 `.gitignore` 作为本机运营资产排除。此时必须明确：

- live 三线 hash parity 可以证明当前机器运行一致；
- 它不等于 Git 已追踪或跨机恢复已证明；
- 需要 receipt、preimage 和备份承担恢复证据，不能声称已 commit/push。

## 2. Preview 驱动的 baseline importer

安全 importer 应：

- 从 preview 解析 stable internal code、日期、序号、类别和 source path；
- 拒绝非法或重复 internal code；
- 使用 `Matter.internalCode`、`Client.internalCode` 等 schema-backed keys；
- 每案用事务 upsert Client、Matter、MatterClient、MatterMember、MatterProcedure；
- 更新 Matter JSON 时合并已有 custom values，避免 baseline 重跑抹掉 deep-sync 字段；
- dry-run 只输出案件数和 code，不连接或写数据库；
- 日志不输出密码、连接串、案卷正文或客户敏感字段。

若 workspace 没有 node_modules，不要安装依赖或创建外部 symlink。确认 active release 依赖树与脚本兼容后，可用：

```text
NODE_PATH=<active-release>/node_modules
```

执行 workspace/canonical 脚本。该方法只解决模块解析，不能替代 source/runtime hash parity。

## 3. 备份与写入边界

生产写入前必须：

- `pg_dump -Fc` 当前 live PostgreSQL；
- 将 dump 设为 0600；
- 记录 dump SHA-256、bytes 和 `pg_restore -l` entry count；
- 备份将被覆盖的 reciprocal manifests；
- 不自动执行 restore；失败后先报告当前 partial state，再按授权恢复。

Deep-sync 只能删除/重建明确带 PGG 标签或前缀的自动生成记录。人工维护记录、财务、审核状态、证据真实性和法律结论不得由同步脚本推导或覆盖。

## 4. Target readback 与稳定 hash

从同一 preview 动态计算 expected counts，再从 DB 读取 scoped actual counts。至少覆盖：

- Matter；
- PGG-tagged Document；
- Note；
- Party candidates；
- RelatedEntity；
- Task；
- TimelineEvent；
- ProcedureMemo；
- custom field definitions；
- Matter deep-sync marker 和 source-path binding。

对排序、去时钟字段后的稳定 readback projection 计算 SHA-256。不要把 `syncedAt`、`reviewedAt`、timeline now 等时间戳纳入幂等 hash，否则正常重放会制造假漂移。

## 5. 实际幂等重放

声明“幂等”前应对同一 preview 实际再执行一次完整 baseline + deep-sync + manifest 写回，并确认：

- 每类 scoped count 不增长；
- stable Matter bindings 不变化；
- mutation/readback hash 不变化；
- reciprocal manifest 数量仍等于 preview case count。

只看代码中的 upsert/deleteMany 不能证明幂等。

## 6. Manifest、ledger 与 receipt 分层

### Reciprocal manifest

每案 manifest 绑定 PGG source path、LawLink Matter ID/URL、计数和同步状态。它是双向链接，不是 delivery receipt。

### Aggregate manifest

另生成 metadata-only aggregate manifest，至少含：

- schema；
- record count；
- preview/source hash；
- target readback hash；
- 每案 stable code、Matter ID、reciprocal manifest hash。

### Append-only ledger

ledger event 至少绑定：

- strictly increasing sequence；
- event ID/time；
- source SHA-256；
- aggregate manifest SHA-256；
- DB mutation SHA-256；
- readback SHA-256；
- case/manifest count；
- backup SHA-256。

`db_mutation_sha256` 必须等于父级重新计算的 `readback_sha256`。新事件追加，禁止覆盖旧事件。

### Verifier receipt 与 delivery receipt

- verifier receipt 只证明 verifier 真实运行和安全写回；
- delivery receipt 才绑定 source、backup、scripts、mutation、readback、manifests、ledger、runtime health 和 rollback；
- 两者都应 create-new、0600、fsync、readback；
- 不得将 verifier receipt 冒充业务 delivery receipt。

## 7. UI 与认证边界

无可复用认证会话时：

- Matter URL 307 跳转 `/login?callbackUrl=...` 只证明路由和权限门禁；
- 不输入、读取或复制密码；
- authenticated matter-page render 标为 `NOT_RUN_NO_REUSABLE_AUTH_SESSION`；
- DB binding、reciprocal manifest、ledger 和 verifier 可证明数据同步，但不能冒充认证后 UI 已展示。

## 8. 最终验收字段

```text
source_cases
source_files
preview_sha256
prewrite_backup_sha256
baseline_imported
scoped_expected_counts
scoped_actual_counts
counts_match
idempotency_replay_counts_stable
idempotency_readback_hash_stable
reciprocal_manifest_count
aggregate_manifest_sha256
ledger_event_count
ledger_sha256
verifier_tests
verifier_overall
sync_delivery
runtime_health
ui_authenticated_render
rollback_available
three_line_script_hash_parity
git_tracking_boundary
```

## Pitfalls

- 用旧 importer 补不了新增 Matter，deep-sync 又静默 skip missing matter。
- 只同步 workspace/active release，没有更新 canonical source，下一次 refresh 会回退。
- active runtime 脚本更新后忘记 `node --check`、dry-run 和 source/target hash parity。
- 重放后 reciprocal manifest 的 generatedAt 改变，却继续引用第一次的 manifest hash。
- verifier 在没有真实 DB readback 的情况下仅验证自填 ledger 字段；父级仍必须独立查库并计算 stable readback hash。
- 项目 settlement 工具需要额外授权时，不要重试或绕过；保留 delivery receipt，单独报告 project-session receipt 未生成。
