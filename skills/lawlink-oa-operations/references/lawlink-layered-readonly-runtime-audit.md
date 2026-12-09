# LawLink 分层只读运行审计

## 适用场景

用户要求确认“OA、LawLink 或 OA 插件能否正常运行”，但未授权重启、构建、迁移或数据库写入时使用。

## 五层判定

必须拆开裁决，禁止由单一 HTTP 200 推导全功能正常：

1. `plugin_load`：Hermes 插件已启用，插件工具能被真实发现并调用。
2. `runtime_base`：launchd、进程、listener、公开健康端点、PG readiness 正常。
3. `schema_compatibility`：活动 Prisma schema 与目标数据库表/关键列一致。
4. `business_module_health`：实际业务代码所查询的模型、表和列存在；登录页健康不能替代已认证业务页。
5. `sync_delivery`：当前 source identity/hash → 实际同步 → 目标变化 → receipt/ledger → readback 的证据链完整。

最终输出至少分别给出这五项的 `PASS/WATCH/BLOCKED/UNPROVEN`。

## 插件真实性验证

不要只看 `hermes plugins list`：

1. `hermes plugins list --plain --no-bundled` 确认 enabled。
2. `hermes tools list` 确认对应 toolset enabled。
3. 通过插件工具发现链真实调用健康工具，例如：发现 → describe schema → call。
4. 检查插件返回的 `mutations=false`、只读/fail-closed 边界。

插件健康工具如果只探测 loopback 根路径，最多证明 adapter 可调用和 endpoint 可达，不能证明 OA 业务页面或数据库 schema 完整。

## 活动运行源与日志

- 从 LaunchAgent plist 和 `launchctl print` 读取实际 `WorkingDirectory`、runner、stdout/stderr。
- workspace 源码目录可能只是开发副本；其日志不能冒充活动 release 日志。
- 错误日志按活动进程启动时间、文件 mtime 和迁移时间分类为 `CURRENT`、`HISTORICAL_ONLY` 或 `UNRESOLVED_SCHEMA_BINDING`。
- 日志出现过缺表/缺列后，应对 live DB 做只读存在性查询；历史错误已修复与当前仍缺失必须分开报告。

## Prisma schema 兼容性只读检查

### 表级差异

1. 从活动 release 的 `prisma/schema.prisma` 提取全部 `model`。
2. 对存在 `@@map("table")` 的模型使用映射表名，否则使用模型名。
3. 从 `information_schema.tables` 读取目标库 public 表名。
4. 输出模型数、表数和 missing model/table 名称；不读取业务行内容。

### 关键列差异

- 对日志中的 Prisma `P2022`，查询 `information_schema.columns` 验证目标列当前是否存在。
- 对 `P2021`，用 `to_regclass` 或 catalog 查询验证目标表。
- 读取 `_prisma_migrations` 时只输出 migration 名、完成状态和失败/回滚计数，不打印连接串。

### 代码绑定反证

发现缺表后，继续在活动 release 源码中确认是否仍存在对应 `prisma.<model>.findMany/findFirst/count/...` 调用。只有“live DB 缺失 + 活动代码仍查询”同时成立，才能把具体业务模块判为 `BLOCKED`。

## 推荐输出语义

- `plugin_load=PASS`：插件真实工具调用成功。
- `runtime_base=PASS`：服务、端口、公开 HTTP 和数据库 readiness 正常。
- `schema_compatibility=BLOCKED`：活动代码依赖的表/列缺失。
- `business_module_health=PARTIAL`：基础页面可用，但受缺表/缺列影响的模块不可用。
- `sync_delivery=UNPROVEN`：本轮未执行同步或无当前绑定 receipt。
- `overall=PARTIAL`：禁止写成“OA 全部正常”。

## 安全边界

- 不读取或输出 `.env`、cookie、token、连接串和业务正文。
- 不用生产账号做自动登录。
- 未获授权不运行 migration、build、restart 或写 SQL。
- 只读审计发现 schema drift 后，修复应另走备份、最小 migration、目标字段/表读回和真实用户页面复验门禁。
