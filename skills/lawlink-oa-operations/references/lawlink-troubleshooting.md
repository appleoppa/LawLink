# LawLink 卡死/重启场景速查

## 症状 → 根因 → 修复 速查表

| 症状 | 命令验证 | 根因 | 修复 |
|---|---|---|---|
| HTTP 3100 超时 5s+ | `curl -m 5 http://localhost:3100/login` | next-server 卡死 | kill -9 + 清缓存 + 重启 |
| node 进程 CPU 100%+ | `ps aux \| grep next-server` | turbopack dev 死循环 | 改用生产模式 |
| `.next-dev` >500MB | `du -sh .next-dev` | turbopack 缓存累积 | `rm -rf .next-dev` |
| `ERR_MODULE_NOT_FOUND` cron/scheduler | `tail logs/lawlink.err.log` | instrumentation.ts webpackIgnore | 移除注释 + rebuild |
| HTTP 500 | err.log 看堆栈 | build 产物缺失或损坏 | `rm -rf .next-build && npm run build` |
| 启动后立即 exit 1 | `launchctl print gui/$UID/ai.pi.lawlink` | 端口被占用 | `lsof -nP -iTCP:3100` |
| `relation "Case" does not exist` | psql 查询 | 表名是 Matter | 用正确表名 |

## 一键诊断脚本

```bash
echo "===== 1. 服务状态 ====="
launchctl list | grep lawlink

echo "===== 2. HTTP 自检 ====="
curl -s -m 5 -o /dev/null -w "/login: %{http_code} %{time_total}s\n" http://localhost:3100/login

echo "===== 3. 端口 ====="
lsof -nP -iTCP:3100 -sTCP:LISTEN | head -3

echo "===== 4. CPU/Mem ====="
ps aux | grep next-server | grep -v grep | awk '{print $2, $3"%", $4"%"}'

echo "===== 5. DB ====="
docker ps --filter "name=lawlink-db" --format "{{.Status}}"
docker exec lawlink-db psql -U lawlink -d lawlink -c 'SELECT COUNT(*) FROM "Matter";'

echo "===== 6. 日志最近错误 ====="
tail -20 /Users/appleoppa/.pi/workspace/LawLink/logs/lawlink.err.log
```

## 完整故障修复脚本（最强重启）

```bash
#!/bin/bash
set -e
cd /Users/appleoppa/.pi/workspace/LawLink

# 1. 备份
BKP=/Users/appleoppa/.pi/workspace/治理/backups/lawlink-repair-$(date +%Y%m%d-%H%M%S)
mkdir -p "$BKP"
docker exec lawlink-db pg_dump -U lawlink lawlink > "$BKP/db-before.sql"

# 2. 停服
launchctl bootout gui/$UID/ai.pi.lawlink 2>/dev/null || true
pkill -9 -f "next-server.*lawlink" 2>/dev/null || true

# 3. 清缓存
rm -rf .next-dev

# 4. 验证代码
npx eslint src/ 2>&1 | grep -i error | head -5
npm run prisma:validate

# 5. 生产构建
npm run build

# 6. 启动
launchctl bootstrap gui/$UID ~/Library/LaunchAgents/ai.pi.lawlink.plist
launchctl kickstart -k gui/$UID/ai.pi.lawlink
sleep 5

# 7. 读回
curl -s -m 5 -o /dev/null -w "HTTP %{http_code}\n" http://localhost:3100/login
launchctl list | grep lawlink
```

## 本次会话修复记录（2026-06-24）

- next-server PID 99462 CPU 110% 卡死 4h41m，HTTP 完全无响应
- 根因：procedure-documents-section.tsx:392 旧 JSX 错被 turbopack 缓存死循环
- 修复链：kill -9 → rm -rf .next-dev (849MB) → 修 instrumentation.ts webpackIgnore → npm run build → 创建 ai.pi.lawlink plist → kickstart
- 结果：84ms ready，HTTP 200 7-16ms，5 cron 注册成功
- 备份：`/Users/appleoppa/.pi/workspace/治理/backups/lawlink-repair-20260624-190859/`
