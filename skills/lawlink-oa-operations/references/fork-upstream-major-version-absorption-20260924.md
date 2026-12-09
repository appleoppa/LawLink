# LawLink fork 吸收上游大版本（2026-09-24 实战：fork 链 → 上游 v2.0.1）

适用：本地 fork（有自研二开）要吸收上游一次大版本（改名重做、迁移链重建、schema 大改）。
本次对象：`lawflow-boop/LawLink` v2.0.1（2026-09-21，墨案 v4 重建 + 管理后台 + 迁移链归档重建），
fork `appleoppa/LawLink`，本地生产 release `lawlink-nine-closure-20260723-100000`。

## 一、先盘四层现状，别信任何一层的历史结论

四层必须分开读，混一层就会得出错的落后/领先数：

```bash
# 上游（只读跟踪，永不提交）
env -u ALL_PROXY -u HTTP_PROXY -u HTTPS_PROXY git fetch upstream && git log --oneline -3 upstream/main
# fork 远程主干
git log --oneline -3 origin/main
# 本地开发克隆（最容易悄悄落后，动工前必须先 --ff-only 追上）
git status -sb
# 本地生产运行版（真正在跑的东西，不是仓库）
launchctl print gui/$(id -u)/ai.pi.lawlink | grep -E "state|pid"
lsof -nP -iTCP:3100 -sTCP:LISTEN
```

本次实测：上游 `4736aa1`、fork 远程 `20f5aa5`、本地生产 release 与 `b27670f` 内容 97.4% 一致。
**结论口径**：仓库层和生产层是两份东西，验收必须两边都读。

## 二、合并前的代价试算（只读，不动仓库）

```bash
git merge-tree --write-tree origin/main upstream/main   # 列出全部冲突文件
git diff --stat <上一个已并上游的里程碑>..origin/main    # 盘点二开资产规模
```

本次 19 处冲突。收口原则：

1. **上游结构性重写（新版 API 路由、认证、权限、时间线口径）一律取上游**；
2. **二开尽量只做加法**，被上游覆盖的旧组件直接删除，不做「保壳」修补；
3. 保下来的二开必须逐个确认**还有入口**：`grep` 全仓库找调用方，只有自己测试文件引用的模块＝孤儿，必须在 README/文档里如实标「未接线」，不许写成能力。

## 三、吸收后必跑的门禁（顺序固定）

```bash
npm ci && npx prisma generate
npm run lint && npm run typecheck
npm run test:run      # 需要跟 CI 同款环境变量，否则会假失败
npm run build         # NEXT_DIST_DIR=.next-build
```

**坑 1：测试用 CI 环境变量跑，否则假失败。** 上游 CI 提供
`DATABASE_URL / SHADOW_DATABASE_URL / NEXTAUTH_URL / NEXTAUTH_SECRET / STORAGE_ENCRYPTION_KEY`，
其中 `STORAGE_ENCRYPTION_KEY` 缺失会让证件号加密相关用例直接抛错，看起来像代码坏了。

**坑 2：上游 meta 测试会抓本地新增的审计动作。** `src/tests/lib/audit-labels.test.ts`
要求全仓每个 audit action 都能在 `src/lib/audit-labels.ts` 拼出中文，缺一个整条降级成「其他操作」。
本地新增动作（本次：本地裁判文书检索 / 元典法规检索 / 独立 cron 启动）必须补词条。

**坑 3：上游测试文件断言的是上游自己的结构**，本地同名测试如果断言旧文件名/旧交互，
合并后必然失败。处理方式只有两种：改测试对齐新结构并守住真正的不变量（如「关键操作仍走统一 Button」），
或删除已被上游覆盖的断言。**不许把断言改弱到恒真。**

## 四、迁移链重建：生成差分 + 手补数据迁移

上游重建基线（新增 `0_init` 2931 行 / 84 表，旧链归档到 `prisma/migrations-archive-*/`）时，
本地旧链的 40+ 迁移记录会全部「在本地目录里找不到」。正确破解：

```bash
# 1) 先备份，再从备份还原一个演练库（只读比对，绝不在正库上试）
pg_dump -h 127.0.0.1 -U lawlink -d lawlink -Fc -f <备份>.dump
createdb -U appleoppa -O lawlink lawlink_rehearsal_v2 && pg_restore -d lawlink_rehearsal_v2 <备份>.dump

# 2) 差分：从「旧库现状」到「新 schema」的全量 SQL
npx prisma migrate diff --from-url "postgresql://lawlink@127.0.0.1:5432/lawlink_rehearsal_v2" \
  --to-schema-datamodel prisma/schema.prisma --script > prisma/upgrade/<名字>.sql
```

本次差分 1418 行：37 新表 / 40 新枚举 / 97 外键 / 85 索引 / 15 个新增列。

**生成器不产出的三类补偿，必须手工补：**

1. **枚举收窄 + 存量值不在新枚举里** → 纯 DDL 会在
   `ALTER COLUMN ... USING (col::text::"NewEnum")` 处直接失败。
   本次 `User.role='ADMIN'` 不在 v2 的 `UserRole` 里。口径去上游归档迁移里找（本次：
   `20260906200000_system_role_separation` + `20260906220000_remove_admin_business_role`）：
   `systemRole='SUPER_ADMIN'` + 业务角色落 `'LAWYER'`，并清掉数组列（`SealTypeConfig.approverRoles`）里的旧值。
   **必须先于枚举重建执行**，所以要把这段插到生成 SQL 的枚举块之前，并从后面的大 `ALTER TABLE` 块里摘掉重复的 `ADD COLUMN`。
2. **必填新增列（NOT NULL 无默认）** → 空表能过、有存量必失败。按上游 `prisma/upgrade/v1_3_x_to_v1_4_0.sql`
   的口径改成三步骤：加可空列 → `UPDATE` 回填 → `SET NOT NULL`。
3. **被新模型取代的旧表**（本次 `Preservation`/`PreservationRenewal` → `PreservationCase/Target/Property/Renewal`）
   → 删表前先用 `count(*)` 证明是 0 行，并把结论写进迁移注释。

**账本对齐（顺序不能颠倒）：**

```bash
psql -f prisma/upgrade/<名字>.sql                     # 结构升级（ON_ERROR_STOP=1）
psql -c "DELETE FROM \"_prisma_migrations\" WHERE migration_name NOT IN (<保留清单>);"
npx prisma migrate resolve --applied 0_init           # 基线及后续上游迁移逐条标记
npx prisma migrate deploy                             # 应为 No pending migrations
npx prisma migrate status                             # 必须 "Database schema is up to date!"
npx prisma migrate diff --from-url <升级后的库> --to-schema-datamodel prisma/schema.prisma --script
                                                      # 必须输出 "This is an empty migration."
```

**禁止**直接 `resolve --applied 0_init` 了事：那是造假基线，跳过真实 DDL 差异。

**坑 4：本地遗留的修复迁移可能与新基线撞表。** 本次
`20260726060000_repair_v044_preservation_three_layer` 在全新库上 `CREATE TABLE "PreservationCase"`
撞上 `0_init`（`relation already exists`），导致**干净库 `migrate deploy` 直接失败**——
老库因为「已记录为应用」不会暴露这个问题。

所以升级收口必须**另外单测全新安装**：

```bash
createdb -O lawlink lawlink_freshcheck
DATABASE_URL=...lawlink_freshcheck npx prisma migrate deploy   # 必须 All migrations have been successfully applied
```

被判为被基线覆盖的本地迁移删除后，要同时从生产账本里清掉对应记录。
本次最终本地 schema 与上游只差 1 行（`EXECUTION` 枚举值），并按需要保留 1 个本地迁移来补它。

## 五、release 切换标准流程（可回滚）

```bash
# 1) 停机前先构建，缩短窗口
git archive HEAD | tar -x -C <新 release 目录>     # 只导出受控文件，避免把本地产物带进生产
cd <新 release> && npm ci && npx prisma generate && npm run build

# 2) 备份 → 副本演练通过后才能碰正库
pg_dump -Fc → 演练库 pg_restore → 打补偿 SQL → migrate status / migrate diff 双读回

# 3) 切换
launchctl bootout gui/$(id -u)/ai.pi.lawlink
zsh 升级脚本（补偿 SQL + 账本 + 读回）
sed -i '' 's#<旧 release 名>#<新 release 名>#g' 宿主入口 run-lawlink.sh + plist 的 WorkingDirectory
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/ai.pi.lawlink.plist

# 4) 读回：/login 200、/matters 307→/login、进程树、cron 注册只出现一次
```

**目录自定位**：`scripts/run-lawlink-with-cron.sh` 用 `RELEASE_ROOT="$(cd "$(dirname "$0")/.." && pwd)"`，
脚本在哪个 release 里就运行哪个 release，切换版本只改宿主入口指向，回滚＝把入口指回旧目录（旧目录不删）。

## 六、本次踩到的生产级坑（v2.0.1 特有）

**Web 进程与独立调度进程双份注册 cron。** v2.0.1 起 `src/instrumentation.ts` 在生产启动时
也会 `registerCronJobs()`；而生产监督脚本本来就用独立 `tsx standalone.ts` 跑同一套作业 →
每个作业每次触发两遍（周报重复推送、备份双份、提醒重复扫描）。
修复：只给 Web 进程加 `DISABLE_CRON=1`（`standalone.ts` 不读该开关），不修改上游 `instrumentation.ts`，
保持与上游零分叉。修完必须在日志里读回「cron 注册只出现一次」。

**自动备份其实从未落地。** 备份作业是应用内 node-cron 每天 02:30 跑，写到 `<cwd>/backups`；
本机是 MacBook，凌晨睡眠 → 作业被跳过（err.log 累计 149 条 `NODE-CRON missed execution`），
`AuditLog` 里 `%BACKUP%` 记录为 0 → 数据库从未真正备份过。
**教训**：判断「定时任务到底有没有干活」，要看**产物 + 审计记录**，不能看配置里有没有这项。
周期备份这类必须可靠的作业，应按 launchd `StartCalendarInterval` 驱动（唤醒后会补跑错过的时点），
不要依赖一个会随机器睡眠而停摆的长驻进程内定时器。

## 七、验收证据清单（缺一不可）

- 代码门禁：lint 0 问题、typecheck 通过、全量测试通过、production build 成功；
- 数据门禁：备份文件 + SHA-256、演练库与正库的表数/业务行数/角色值读回、`migrate status` 与 `migrate diff` 双清；
- 全新安装门禁：干净库 `migrate deploy` 全通；
- 运行门禁：HTTP `/login` 200 + 鉴权跳转、进程树、cron 单份注册、err.log 无新错误；
- 交付门禁：fork 主干推送后 `git ls-remote` 读回 commit == 本地 HEAD。
