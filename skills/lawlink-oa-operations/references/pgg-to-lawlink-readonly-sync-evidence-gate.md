# PGG→LawLink 只读同步证据门禁

## Trigger

用于审计或收口 PGG 案卷成果是否已真实同步到 LawLink，尤其是同时看到以下信号时：

- LawLink launchd、HTTP、PG16 均健康；
- PGG 案卷目录存在 `LawLink-OA同步.json`；
- 但没有本轮 append-only ledger/receipt，或无法绑定 source hash、DB mutation 和 readback。

## 核心判定

必须拆开两条证据链：

1. `runtime_health`：launchd、HTTP、PG readiness、只读表计数。
2. `sync_delivery`：PGG source manifest/hash → LawLink DB mutation → DB/UI readback → append-only delivery receipt。

`runtime_health=PASS`、同步清单存在或历史 cutover receipt，均不得提升 `sync_delivery`。缺少完整绑定时必须返回：

```text
runtime_health=PASS|WATCH|BLOCKED
sync_manifest_metadata=PASS|WATCH|BLOCKED
sync_delivery=UNPROVEN
整体=WATCH/BLOCKED
```

## 只读审计流程

1. 解析 LaunchAgent，仅输出 Label、ProgramArguments、WorkingDirectory、KeepAlive、日志路径和 EnvironmentVariables 的键名；不输出环境变量值。
2. 读取 `launchctl print` 时只提取 state、pid、runs 等 allowlisted 字段，禁止转储继承环境。
3. HTTP 只记录 `/login`、`/api/auth/csrf` 的状态码和标题摘要；不输出 cookie、token 或正文。
4. PG 仅执行只读 identity/readiness/count 查询；不读取业务行、案件正文或敏感字段。
5. 对 `LawLink-OA同步.json` 只读取 schema 与文件元数据：mtime、bytes、mode、SHA-256；聚合报告数量和 schema，不输出案名、当事人或正文。
6. 搜索当前轮 ledger/receipt，并核验是否真实绑定：
   - PGG source manifest/hash；
   - LawLink runtime/source 版本；
   - 目标 DB mutation identity；
   - mutation 后 DB/UI readback；
   - 不可覆盖、带时间和哈希的 delivery receipt。
7. 任一绑定缺失时 fail closed 为 `UNPROVEN`。不要运行写同步脚本来“补证据”，除非用户另行授权真实同步。

## Rust verifier 基线

新增只读 verifier 时优先放入既有 PGG Rust crate，采用 TDD：

- `--help` 零读取、零写入；未知参数 fail closed；
- 默认只读，禁止写 SQL、修改 LawLink、plist、launchd 或生产服务；
- fixture 覆盖：健康但无 ledger、错误 schema、重复/额外证据、symlink ancestor/leaf；
- verifier 自身 receipt 与业务 sync receipt 必须分层；前者只能证明“本轮检查发生过”，不能证明同步发生过；
- verifier receipt 使用 create-new/O_EXCL、0600、fsync、同 fd readback，拒绝覆盖既有证据；
- 路径逐级拒绝 symlink，外部命令输出做 allowlist 解析；
- 输出不得包含 secret-shaped 字段、案件路径细节或正文。

## 验收

至少记录：

- RED/GREEN focused tests；
- `cargo fmt --check`；
- `cargo clippy --all-targets -- -D warnings`；
- release build 与 artifact SHA-256；
- 父级独立 live readback；
- `runtime_health` 与 `sync_delivery` 的独立结论；
- 未授权的生产同步、重启、DB 写入均未发生。

## 常见误判

- 服务 running ≠ 已同步。
- HTTP 200 ≠ 案件交付成功。
- DB 表存在或计数非零 ≠ 本轮 mutation 已发生。
- `LawLink-OA同步.json` 文件存在 ≠ DB 与 PGG 当前一致。
- verifier receipt ≠ delivery receipt。
- 历史 PASS ≠ 当前轮证明。
