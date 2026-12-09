# lawlink-oa-operations（运维技能存档）

这是 **LawLink 律所 OA 的运维手册技能**，原本放在 PGG Archon 技能库里（`PGG-WIKI/agents/pi/skills/lawlink-oa-operations`），
在 LawLink 本地退役后移到这里存档，避免和代码失散。

## 这个技能有什么用

装回来以后，遇到下列问题不用重新摸索：

- LawLink 起不来 / 3100 打不开 / Next.js 编译失败 / turbopack 卡死
- launchd 常驻（`com.appleoppa.lawlink*`）的注册、读回判据、崩溃自愈
- PostgreSQL 16 连接、prisma migrate 校验、schema drift 与迁移 checksum 门禁
- 案卷从 PGG 办案库同步进 OA（只读同步 + 证据回执）
- Docker 容器库 → 本机 PG 的迁移做法、fork 上游大版本吸收流程
- 生产边界：什么能改、什么必须先备份、HTTP + DB 双读回才算验证

正文见 `SKILL.md`，细节见 `references/`（每篇是一类真实故障或一次迁移的完整记录）。

## 装回 PGG 技能库

```bash
# 1) 克隆本仓库
git clone https://github.com/appleoppa/LawLink.git ~/LawLink

# 2) 把技能拷回技能源树（源树路径按当时活跃世代调整，先看 skills/CURRENT.json）
cp -R ~/LawLink/skills/lawlink-oa-operations \
      ~/PGG-WIKI/skills/generations/<当前活跃世代>/legal/

# 3) 走治理通道登记/投影（不要手工改 SKILL-CATALOG.json）
~/.pi/agent/bin/pgg-skill-registry scan --wiki-root ~/PGG-WIKI --dry-run
# 确认候选后 promote → project → finalize-host-readback，步骤见 PGG-WIKI/skills/SKILL-INTAKE-GOVERNANCE.md
```

## 部署 LawLink 本身

代码 + 部署步骤见本仓库根目录 `README.md`；数据库需要单独恢复（退役时的最终备份不在本仓库，属私人数据）。
本目录只放**运维知识**，不含任何凭据、案件数据或数据库导出。

## 状态

- 2026-12-08：本地部署退役（pg_dump 终备份 → bootout → 停 PG → plist 归档）。
- 2026-12-09：本地代码/构建产物删除，代码全量推送本仓库；技能正文迁入本目录。
- 技能在 PGG 技能库中保留为存档，不主动调用。
