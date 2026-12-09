# LawLink schema-drift migration checksum gate

## 适用场景

Prisma schema 已有 model/field，但 live PostgreSQL 报 P2021/P2022；或 `_prisma_migrations` 显示迁移完成而对象实际缺失。

## 证据顺序

1. 远程 fork/upstream：记录 repository、branch、PR 状态、commit、migration path；未合入 main 的 PR 不是当前运行修复。
2. 当前代码：读取 active release 的 `schema.prisma`，确认实际调用的 model/field；不要沿用过时报告中的列名。
3. live DB：只读查询 `information_schema.columns/tables`、目标索引/外键及 Prisma migration row。
4. checksum：计算已应用 migration 文件 SHA-256，与 `_prisma_migrations.checksum` 精确比较。

## 修复规则

- 已应用 migration 字节不可改；否则会制造 checksum drift。
- 空 migration 造成缺表时，新建按时间排序的补偿 migration。
- 同一轮可能已有人工/其他路径落库的字段，应拆成独立 migration，使用 `ADD COLUMN IF NOT EXISTS`，避免把列修复追加到已应用的缺表 migration。
- schema-only 测试可使用隔离快照和 placeholder `DATABASE_URL` 做 `prisma validate`；这不等于数据库迁移已执行。
- 生产 `prisma migrate deploy` 是单独授权动作，执行前需备份，执行后读回 migration finished/checksum、对象清单、Prisma query 和 HTTP health。

## 典型验证命令

```bash
# 仅示意；不要打印凭证
psql -d lawlink -Atc "SELECT migration_name,checksum,finished_at FROM _prisma_migrations ORDER BY finished_at DESC LIMIT 20"
psql -d lawlink -Atc "SELECT table_name,column_name FROM information_schema.columns WHERE table_schema='public' ..."
DATABASE_URL='postgresql://placeholder:placeholder@127.0.0.1:1/placeholder' npx prisma validate
npm test -- --run src/tests/server/<migration-test>.test.ts
```

## 完成态边界

- migration 文件存在：候选资产；
- 静态测试/Prisma validate PASS：代码/语法证据；
- `_prisma_migrations.finished_at` + live object readback：数据库执行证据；
- Prisma model query + HTTP health：应用能力证据；
- UI authenticated render：必须有真实可复用登录态，否则标 `NOT_RUN_NO_REUSABLE_AUTH_SESSION`。
