# Next.js 16 turbopack 死循环诊断与恢复

> 真实案例：2026-06-24 LawLink HTTP 3100 完全无响应，next-server PID 99462 卡死 4h41m CPU 110%。
> 从问题发现到完全恢复约 20 分钟。

## 触发条件（高危场景）

满足任意 2 项即高概率复现：
1. `npm run dev`（turbopack 模式）长时间运行（> 30min）
2. 代码中存在 JSX 语法错误（即使后来修复了，turbopack 缓存中的旧版会持续编译）
3. `.next-dev` 缓存累积 > 500MB
4. 浏览器持续打开 reload 页面让 dev server 高频处理请求

## 症状识别

| 现象 | 命令 | 期望异常值 |
|---|---|---|
| HTTP 全超时 | `curl -m 5 http://localhost:3100/` | `code=000 time=5.0s size=0` |
| 进程死循环 | `ps aux \| grep next-server` | CPU > 100%，ETIME 长期增长 |
| 日志大量重复语法错 | `tail -200 .next-dev/dev/logs/next-development.log` | 同一错误反复刷出（每 2-5 秒） |
| 缓存超大 | `du -sh .next-dev` | > 500MB |
| 端口被独占但无响应 | `lsof -i :3100` | 显示 LISTEN 但 curl 不通 |

## 已验证恢复流程（按顺序，全部读回）

### Step 1: 完整备份

```bash
BKP=/Users/appleoppa/.pi/workspace/治理/backups/lawlink-repair-$(date +%Y%m%d-%H%M%S)
mkdir -p "$BKP"

# DB dump
docker exec lawlink-db pg_dump -U lawlink lawlink > "$BKP/lawlink-db-before.sql"
ls -la "$BKP/lawlink-db-before.sql"   # 应有数百 KB

# 日志归档（用于事后分析）
cp /Users/appleoppa/.pi/workspace/LawLink/.next-dev/dev/logs/next-development.log \
   "$BKP/next-development-before.log"
```

### Step 2: 杀死卡死进程

```bash
# 找 PID
ps aux | grep "next-server" | grep -v grep | awk '{print $2}'

# 优先 TERM
kill -TERM <PID>
sleep 2
ps -p <PID>   # 没退就 KILL

# 强制 KILL
kill -9 <PID>

# 验证父进程（npm 包装层）也退了
ps -p <PARENT_PID>
```

**真实案例数值**：
- PID 99462 → CPU 110% → 4h41m → TERM 无效 → KILL 成功
- 父进程 99461 → TERM 后自动退出

### Step 3: 清 turbopack 缓存

```bash
cd /Users/appleoppa/.pi/workspace/LawLink
du -sh .next-dev      # 真实案例：849MB
rm -rf .next-dev
```

不删 `.next-build`！那是生产构建产物，不影响 dev 死循环。

### Step 4: 验证端口已释放

```bash
sleep 2
lsof -i :3100   # 应空
```

### Step 5: 修复代码（如果有真实语法错）

LSP / lint 静态验证，**不要**只靠 turbopack 编译报错来定位：

```bash
npx eslint <可疑文件>
npm run typecheck
npm run prisma:validate
```

**已知陷阱**：turbopack 在 dev 模式可能报旧版本的错（缓存里的），实际代码已修复。
判别方法：用 `stat` 看文件修改时间 vs turbopack 报错时间戳。如果代码修改时间 > 错误时间，就是缓存陷阱。

### Step 6: 生产构建

```bash
npm run build
# 期望：├ ƒ /matters/[id] 等 30+ 路由 build 成功
```

如果生产 build 也失败，那才是真代码错误。

### Step 7: launchd 托管启动（推荐）或手工启动

**推荐**：托管模式（见 lawlink-launchd-plist-template-20260624.md）
```bash
launchctl kickstart -k "gui/$(id -u)/ai.pi.lawlink"
```

**临时**：手工生产模式
```bash
NEXT_DIST_DIR=.next-build npm run start -- -p 3100 -H 0.0.0.0
# 不要用 npm run dev，那会重新触发 turbopack 死循环风险
```

### Step 8: 完整 HTTP 自检

```bash
for path in / /login /api/auth/csrf; do
  curl -s -m 5 -o /dev/null -w "$path → %{http_code} (%{time_total}s)\n" "http://localhost:3100$path"
done
```

期望：
- `/` → **307**（中间件重定向到 /login，正常）
- `/login` → **200**（约 7-20ms）
- `/api/auth/csrf` → **200**（约 20-50ms）

### Step 9: DB 业务数据一致性

```bash
docker exec lawlink-db psql -U lawlink -d lawlink -c \
  "SELECT 'Matter' AS t, COUNT(*) FROM \"Matter\"
   UNION ALL SELECT 'Client', COUNT(*) FROM \"Client\"
   UNION ALL SELECT 'User', COUNT(*) FROM \"User\"
   UNION ALL SELECT 'Document', COUNT(*) FROM \"Document\"
   UNION ALL SELECT 'AuditLog', COUNT(*) FROM \"AuditLog\";"
```

数字应与备份前一致（kill -9 不应影响 DB，DB 在 Docker 容器内独立）。

## Next 16 instrumentation hook 陷阱（生产模式专属）

启动后如果 err.log 出现：
```
Error: An error occurred while loading instrumentation hook:
Cannot find module '/Users/.../.next-build/server/chunks/server/cron/scheduler'
```

**根因**：`src/instrumentation.ts` 中的 webpack magic comment：
```typescript
const mod = await import(/* webpackIgnore: true */ "./server/cron/scheduler");
```

这是为老版 webpack 写的，**Next 16 turbopack 会真的跳过子模块打包**，导致运行时找不到 chunk。

**修复**：
```typescript
// 前
const mod = await import(/* webpackIgnore: true */ "./server/cron/scheduler");
// 后
const mod = await import("./server/cron/scheduler");
```

然后 `npm run build` 重新构建，`launchctl kickstart -k` 重启。

验证成功标志：`logs/lawlink.out.log` 出现：
```
[cron] 已注册 5 个定时作业（周报推送 / 归档逾期扫描 / AuditLog 清理 / 到期提醒扫描 / 用章回填提醒扫描），时区 Asia/Shanghai
```

## 真实案例时间线（参考）

| 时刻 | 动作 | 状态 |
|---|---|---|
| 14:25 (4h41m 前) | next-server PID 99462 启动（npm run dev） | 正常 |
| 15:46 | 用户修复 `procedure-documents-section.tsx:392` JSX 错 | 代码 OK，但 turbopack 缓存仍跑旧版 |
| 凌晨 01-02 时 | turbopack 进入死循环反复编译 | CPU 100%+ 持续 |
| 19:07 | 用户授权修复 LawLink | 诊断开始 |
| 19:09 | DB dump 备份（983KB） | 备份完成 |
| 19:09 | kill -9 99462 + rm -rf .next-dev (849MB) | 卡死清除 |
| 19:11 | 修复 instrumentation.ts | webpackIgnore 移除 |
| 19:13 | npm run build | 30+ 路由 OK |
| 19:14 | launchctl kickstart | 84ms ready |
| 19:15 | /login HTTP 200 | 恢复完成 |
| 总耗时 | 约 8 分钟 | |

## 预防措施

1. **生产模式 + launchd 托管**：禁止长期 `npm run dev`
2. **代码改动后必先 lint**：`npm run lint && npm run typecheck` 通过再启动
3. **每日定时清缓存**（可选）：定期检测 `.next-dev` 大小，超 500MB 提醒清理
4. **监控告警**：`launchctl list | grep lawlink` 状态 + `curl /login` HTTP 200 加入健康监测脚本

## 不要做的事

- ❌ 在卡死时直接 `npm run dev` 重启（不清缓存等于换汤不换药）
- ❌ 跳过 DB 备份（pg_dump 只需 1 秒，省不下这步）
- ❌ 只 kill 子进程不查父进程
- ❌ 用 `npm run dev` 跑生产
- ❌ 把 webpack 注释当成跨打包器的通用语法
