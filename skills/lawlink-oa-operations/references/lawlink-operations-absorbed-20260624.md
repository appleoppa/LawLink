---
name: lawlink-operations
description: LawLink 律所OA系统运维与办案集成总纲——部署架构、启停/重启、已知陷阱、数据库schema、跨设备访问、办案数据同步纪律
when_to_use: 用户提到"律所OA"、"LawLink"、"OA系统"、"案件台账"、"办案平台"、"OA同步"、或对 http://localhost:3100 操作时
---

# LawLink 律所OA 运维总纲

LawLink 是苹果哥的主办案平台（fork `appleoppa/LawLink`，upstream `lawflow-boop/LawLink`）。本 skill 是处理 LawLink 任何操作的入口。

## 0. 任务前必查（红线）

**用户曾说**："这个问题你没注意到吗？我之前针对这个问题已经做了一次修复" — 任何 LawLink 相关问题修复前，**强制执行**：

1. 看 `/Users/appleoppa/.pi/workspace/LawLink/.env`（NEXTAUTH_URL、DATABASE_URL、PORT）
2. 看 `/Users/appleoppa/.pi/workspace/LawLink/next.config.mjs`（allowedDevOrigins 等历史修复）
3. 看 `git log --oneline -20` 历史 commit 找已修复主题
4. 查 `~/Library/LaunchAgents/ai.pi.lawlink*` 是否已 launchd 托管

**违反这一步 = 浪费苹果哥 token + 给错方案。**

## 1. 部署拓扑（实测固化）

| 组件 | 路径/端口 | 备注 |
|---|---|---|
| Next.js 应用 | `http://localhost:3100` | 生产模式 `npm run start` |
| Postgres DB | Docker 容器 `lawlink-db`（PG16，端口 5432） | volume `lawlink_pgdata` |
| 项目目录 | `/Users/appleoppa/.pi/workspace/LawLink` | git remote `appleoppa/LawLink` |
| launchd 托管 | `ai.pi.lawlink` | KeepAlive=true，自动重启 |
| 日志 | `/Users/appleoppa/.pi/workspace/LawLink/logs/lawlink.{out,err}.log` | |
| 局域网访问 | `http://appleoppa-air.local:3100`（Bonjour mDNS） | IP 自动跟随 |

## 2. 启停/重启（标准流程）

```bash
# 查状态
launchctl list | grep lawlink

# 重启（代码改动后必走）
cd /Users/appleoppa/.pi/workspace/LawLink
npm run build                              # 输出到 .next-build
launchctl kickstart -k gui/$UID/ai.pi.lawlink

# 看日志
tail -f /Users/appleoppa/.pi/workspace/LawLink/logs/lawlink.out.log

# HTTP 健康检查
curl -s -m 5 -o /dev/null -w "%{http_code} %{time_total}s\n" http://localhost:3100/login
# 期望: 200 ~0.01s
```

## 3. 已知陷阱（每条都踩过）

### 3.1 ⚠️ 严禁 `npm run dev`（turbopack 卡死）
- 现象：next-server PID CPU 100%+ 持续数小时不响应 HTTP，turbopack 重编译死循环
- 触发：代码包含 JSX 语法错（即使后来已修），缓存被污染
- 根治：用 `npm run start` 生产模式，launchd 托管，KeepAlive 自动重启
- 应急：`kill -9 <pid> && rm -rf .next-dev && npm run build && launchctl kickstart -k`

### 3.2 ⚠️ instrumentation.ts 不能用 `webpackIgnore`
- Next 16 + turbopack 编译 webpackIgnore 注释的 dynamic import 会丢子模块
- 报错：`ERR_MODULE_NOT_FOUND ./server/cron/scheduler`
- 修复：移除 `/* webpackIgnore: true */` 注释

### 3.3 ⚠️ NEXT_DIST_DIR 必须设
- dev 用 `.next-dev`、build/start 用 `.next-build`，否则覆盖
- 在 launchd plist 的 EnvironmentVariables 显式设置

### 3.4 ⚠️ 端口冲突（3100 必须独立）
- 不能与 Hermes Web UI 8648 共用
- 启动前 `lsof -nP -iTCP:3100 -sTCP:LISTEN` 确认空闲或本服务自占

### 3.5 ⚠️ 路由器/Mesh 过滤 mDNS 时 `.local` 失效
- 现象：手机访问 `http://appleoppa-air.local:3100` 失败但 IP 直连 OK
- 这不是 Mac 问题，是路由器层 multicast 过滤
- 不修：用户偏好"既然手机和 mac 在同一局域网，没必要非得用手机工作" — 保持本机 `localhost:3100` 即可
- 不要自作主张写 IP 发布脚本/二维码 CLI

### 3.6 ⚠️ 防火墙首次入站需批准
- node 是非 Apple 签名，macOS firewall 首次入站会弹窗
- 错过弹窗 → 静默丢包，手机访问超时
- 检查：`/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate`
- 修复：`sudo socketfilterfw --add /usr/local/bin/node && --unblockapp /usr/local/bin/node`

## 4. 数据库 schema（关键表名，避免猜错）

```
Matter        ← 不是 Case！  案件主表
Client        客户
MatterClient  案件-客户关联
User          系统用户
Document      文书附件
Intake        收案
FeeEntry      费用条目
Deadline      期日
AuditLog      操作审计
ArchiveRecord 归档
```

常用查询：
```bash
docker exec lawlink-db psql -U lawlink -d lawlink -c \
  'SELECT COUNT(*) FROM "Matter";'
```

**凭据见本机安全配置，不进 MEMORY/skill。**

## 5. 办案数据同步纪律（用户明确偏好）

正式办案完成后 **必须** 同步入 LawLink，至少包含：
- 案件台账（Matter）
- 材料/证据索引（Document）
- 程序事项（MatterProcedure）
- 任务/期日（Deadline）
- 摘要 + 自定义字段（CustomFieldDef）
- 法律支持/审计/secondary receipt 状态
- **PGG ↔ OA 双向链接**

同步后用 DB + UI 双读回验证（不能只看 API 返回 200）。

详见 `references/lawlink-pgg-sync-checklist.md`（待补）。

## 6. 备份与回滚

修复前必备份：
```bash
BKP=/Users/appleoppa/.pi/workspace/治理/backups/lawlink-repair-$(date +%Y%m%d-%H%M%S)
mkdir -p "$BKP"
docker exec lawlink-db pg_dump -U lawlink lawlink > "$BKP/lawlink-db-before.sql"
cp /Users/appleoppa/.pi/workspace/LawLink/logs/*.log "$BKP/" 2>/dev/null
```

回滚 launchd：
```bash
launchctl bootout gui/$UID/ai.pi.lawlink
launchctl disable gui/$UID/ai.pi.lawlink
```

## 7. 用户连续修复偏好（任务结束态）

- 涉及顶栏、菜单、收案、通知、搜索等核心办案入口时，**连续修到真实浏览器点击可用**，不能停在 DOM/curl 验证
- 重启服务/清缓存时**先简短说明**正在重启及原因，避免用户误以为工作停止
- 修复完成时**立即停止**，不画蛇添足列剩余问题、不追问"要不要继续"

## 8. 关键文件索引

| 文件 | 用途 |
|---|---|
| `/Users/appleoppa/.pi/workspace/LawLink/.env` | 数据库连接、NEXTAUTH 配置 |
| `/Users/appleoppa/.pi/workspace/LawLink/next.config.mjs` | allowedDevOrigins 等运行时配置 |
| `/Users/appleoppa/.pi/workspace/LawLink/src/instrumentation.ts` | Next.js 启动 hook（cron 注册） |
| `/Users/appleoppa/.pi/workspace/LawLink/src/server/cron/scheduler.ts` | 5 个 cron 作业（周报/归档/AuditLog 清理/到期提醒/用章回填） |
| `~/Library/LaunchAgents/ai.pi.lawlink.plist` | launchd 托管定义 |
