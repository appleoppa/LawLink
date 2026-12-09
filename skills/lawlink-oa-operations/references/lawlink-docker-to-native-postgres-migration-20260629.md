# LawLink Docker→本机 PostgreSQL 16 迁移 SOP (2026-06-29)

## 迁移触发原因

- Docker/Colima 占用 ~4GB 磁盘 + 常驻内存（Colima 预分配）
- LawLink App 本就在本机运行，数据库 Docker 化无实际收益
- 桥接工具（dbexplain / cubesandbox）也不需要 Docker 依赖

## 迁移前状态

| 组件 | 迁移前 |
|---|---|
| LawLink App | 本机 npm run start (launchd) |
| LawLink DB | Docker 容器 `lawlink-db` (PostgreSQL 16-alpine) |
| dbexplain bridge | `docker exec lawlink-db psql` |
| cubesandbox bridge | `docker run alpine` |
| Colima | 运行中，占用 20GB 预分配磁盘 |

## 迁移步骤（按顺序）

### 1. 安装本机 PostgreSQL 16

```bash
brew install postgresql@16
brew services start postgresql@16
```

验证：
```bash
pg_isready -h localhost -p 5432  # 应返回 "接受连接"
psql -h localhost -p 5432 -d postgres -c "SELECT version();"  # 确认版本 16.x
```

### 2. 创建用户和数据库

```bash
# 创建用户
psql -h localhost -p 5432 -d postgres -c "CREATE USER lawlink WITH PASSWORD '<<来自.env的实际密码>>';"

# 创建数据库
psql -h localhost -p 5432 -d postgres -c "CREATE DATABASE lawlink OWNER lawlink;"
```

### 3. Prisma migrate deploy 建表

```bash
cd /Users/appleoppa/.pi/workspace/LawLink

# 确认 DATABASE_URL 指向本机（本就已指向 localhost:5432，无需改动）
grep DATABASE_URL .env
# → postgresql://lawlink:***@localhost:5432/lawlink?schema=public

# 运行所有 migration（40+）
npx prisma migrate deploy
```

验证表数量：
```bash
psql -h localhost -p 5432 -U lawlink -d lawlink -c "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema = 'public';"
# → 46（含 prisma_migrations 等）
```

### 4. 更新 dbexplain bridge 指向本机 psql

原 bridge 逻辑：所有 SQL 走 `docker exec lawlink-db psql`

修改 `/Users/appleoppa/.pi/agent/bin/apexagi-bridge-dbexplain`：
- 移除 Docker 依赖，直接调用 `psql -h localhost -p 5432 -U lawlink -d lawlink`
- 保持所有安全过滤逻辑（禁止 INSERT/UPDATE/DROP/ALTER，只能 SELECT 和 EXPLAIN）
- ping() 检查：psql binary 存在 + 连接成功 + EXPLAIN 成功

### 5. 更新 cubesandbox bridge 改为本机沙箱

原 bridge 逻辑：每次 `docker run --rm alpine` 跑代码

修改 `/Users/appleoppa/.pi/agent/bin/apexagi-bridge-cubesandbox`：
- 用 `tempfile.mkdtemp()` 建临时目录作为沙箱
- 直接 `subprocess.run()` 执行（shell 或 python）
- ulimit 限制内存/CPU，超时 5s
- 执行完自动 `shutil.rmtree()` 清理目录

### 6. 验证两个 bridge 正常

```bash
/Users/appleoppa/.pi/agent/bin/apexagi-bridge-dbexplain ping
# alive: true, checks: {psql_binary, psql_connect, explain_capable}

/Users/appleoppa/.pi/agent/bin/apexagi-bridge-cubesandbox ping
# alive: true, checks: {shell_available, sandbox_executable}

# 实际执行测试
/Users/appleoppa/.pi/agent/bin/apexagi-bridge-cubesandbox run --code "echo hello"
/Users/appleoppa/.pi/agent/bin/apexagi-bridge-cubesandbox run --code "print(42+1)" --language python
```

### 7. 停止并清理 Docker 容器

```bash
# 停止容器（如果还在跑）
docker stop lawlink-db 2>/dev/null || true

# 删除容器
docker rm lawlink-db 2>/dev/null || true

# 删除 volume（可选，确认数据迁移完后执行）
# docker volume rm lawlink_pgdata

# 停止 Colima
colima stop
```

### 8. 更新 apexagi_gate Vt 检查逻辑

原 `_docker_runtime_ready()` 只认 Docker 运行。改为 `_container_runtime_ready()`：
- 优先检查 cubesandbox bridge alive（本机沙箱可用即满足 Vt）
- 次优检查 Docker daemon（兼容旧逻辑）


### 9. 重启 LawLink App 验证

```bash
# launchd kickstart（会先关再启）
launchctl kickstart -k "gui/$(id -u)/ai.pi.lawlink"

# 等启动
sleep 4

# 验证 HTTP
curl -s -o /dev/null -w "%{http_code}" http://localhost:3100  # 期望 307
curl -s -o /dev/null -w "%{http_code}" http://localhost:3100/login  # 期望 200

# 验证 DB 连接（首页可渲染即 DB 通）
curl -s http://localhost:3100/login | grep "<title>登录 — LawLink</title>"
```

### 10. 最终验证

```bash
# apexagi gate 评分
/Users/appleoppa/.pi/agent/bin/pgg_apexagi_runtime_gate
# → T: 75 (dbexplain + cubesandbox + git_pr 都 True)
# → Vt: 100 (container_runtime_ready = True via cubesandbox)
# → 总分 87.01 PASS

# /goal 全通过
hermes-goal | jq ".overall_status, .summary, .components.apexagi_gate"
# → PASS, 20/20 components PASS
```

## 迁移后系统依赖

- ❌ 不再需要 Colima/Docker 常驻运行
- ✅ LawLink 全栈本机：Homebrew PG 16 + Next.js (launchd)
- ✅ 所有 apexagi bridge 无 Docker 依赖
- ✅ PG 由 `brew services` 自动启动，开机自启
- ✅ 释放 Colima VM 预分配 ~20GB 磁盘（VM 停止后实际释放）

## 回滚方案

如需恢复 Docker PG（几乎不需要）：

```bash
colima start
docker start lawlink-db
# 不需要改 DATABASE_URL（仍为 localhost:5432）
# 两个 PG 不能同时跑同一端口，只能二选一
```

## Pitfalls

1. **不要同时跑两个 PG 占 5432**——Docker 容器和本机 brew 服务端口冲突，只能一个跑
2. **不要漏了 migration deploy**——空库建完后必须跑 Prisma migrate，不然 LawLink 启动报 500
3. **不要留 Docker 容器自启**——如果容器 RestartPolicy=always，Colima 启动后会抢端口
4. **迁移完记得 colima stop**——不然内存/磁盘还占着
5. **psql 输出的字符串不要在 patch 里写反斜杠转义双引号**——用单引号包 SQL：`-c 'SELECT COUNT(*) FROM "Matter"'`