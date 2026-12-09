# LawLink 备份的 launchd 作业（2026-09-24 建立）

## 为什么不是应用内的定时器

应用自带备份作业挂在自己的 node-cron 上（原来每天 02:30）。本机是 MacBook，凌晨睡眠时
node-cron 会**直接跳过槽位且不补跑**——实测 `lawlink.err.log` 累计 149 条 `missed execution`，
`AuditLog` 里 `%BACKUP%` 记录为 **0**，release 目录下 `backups/` 从未生成：
**数据库长期处于「没有任何备份」状态，而配置和进程看起来一切正常。**

判据沉淀：判断一个定时任务有没有真干活，看**产物 + 审计记录**，不看配置里有没有这项。
必须可靠的周期作业应交 launchd `StartCalendarInterval`——它在机器唤醒后会补跑错过的时点。

## 三层结构

```
com.appleoppa.lawlink-backup（LaunchAgent，每天 13:00）
  → ~/PGG-WIKI/lawlink/runtime/backup-lawlink.sh（包装：定位 release、同日去重、导出绝对存储目录）
    → <release>/scripts/run-database-backup.ts（CLI 入口，成功 0 / 失败 1）
      → runDatabaseBackupNow()（前置检查 + backup.sh + 保留数清理 + 审计 + 管理员失败通知）
```

## 落地文件

宿主侧（不在任何 git 仓库里，故在本参考中留可恢复副本）：

- LaunchAgent：`~/Library/LaunchAgents/com.appleoppa.lawlink-backup.plist`
- 包装脚本：`~/PGG-WIKI/lawlink/runtime/backup-lawlink.sh`
- 日志：`~/PGG-WIKI/lawlink/logs/lawlink-backup.{out,err}.log`
- 备份产物：`~/PGG-WIKI/lawlink/backups/<时间戳>/`（保留 14 份）

代码侧（在 LawLink 仓库内，随版本发布）：

- `scripts/run-database-backup.ts`（新增）
- `src/server/cron/jobs/backup-database.ts` 拆出 `runDatabaseBackupNow()`；
  `runDatabaseBackup()` 仍然按 `BACKUP_CRON_ENABLED` 判断，语义不变

### LaunchAgent 内容

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>com.appleoppa.lawlink-backup</string>
  <key>ProgramArguments</key>
  <array><string>/Users/appleoppa/PGG-WIKI/lawlink/runtime/backup-lawlink.sh</string></array>
  <key>EnvironmentVariables</key>
  <dict><key>PATH</key>
    <string>/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string></dict>
  <key>StartCalendarInterval</key>
  <dict><key>Hour</key><integer>13</integer><key>Minute</key><integer>0</integer></dict>
  <key>ProcessType</key><string>Background</string>
  <key>RunAtLoad</key><false/>
  <key>StandardOutPath</key>
    <string>/Users/appleoppa/PGG-WIKI/lawlink/logs/lawlink-backup.out.log</string>
  <key>StandardErrorPath</key>
    <string>/Users/appleoppa/PGG-WIKI/lawlink/logs/lawlink-backup.err.log</string>
</dict>
</plist>
```

### 包装脚本要点（完整实现在宿主路径上）

1. `PATH` 显式补齐（launchd 环境的 PATH 很干净，`pg_dump` 在 Homebrew 前缀下）；
2. 从宿主入口 `run-lawlink.sh` 解析 `RELEASE_ROOT`（**单一来源**，切 release 自动跟随），解析不到就 exit 78；
3. `source lawlink.env` 拿连接串，然后**显式导出绝对的 `APP_STORAGE_DIR`**（见下面的坑）；
4. 导出 `BACKUP_DIR=$HOME/PGG-WIKI/lawlink/backups`；
5. **同一天只备份一次**的守卫（`--force` 强制）：launchd 唤醒补跑、手动补跑、应用内触发可能撞在同一天；
6. 最后 `exec <release>/node_modules/.bin/tsx <release>/scripts/run-database-backup.ts`。

## 两个必须记住的坑

**坑 1：`APP_STORAGE_DIR` 是相对路径。** 生产 `lawlink.env` 里写的是 `./storage`，
只有监督脚本 `run-lawlink-with-cron.sh` 会用绝对路径覆盖它。备份包装脚本如果直接照抄 env，
cwd 在 release 目录下找不到 `./storage`，`backup.sh` 会**静默跳过文件存储**——只得到数据库 dump，
而 `manifest.json` 里的 `storage_path: "./storage"` 就是这个破绽。修法：包装脚本显式
`export APP_STORAGE_DIR="$HOME/PGG-WIKI/lawlink/storage"`。

**坑 2：`BACKUP_CRON_ENABLED=false` 不等于「不要备份」。** 它只表示「不要在长驻进程里注册
备份定时器」（应用内注册数因此从 8 降到 7）。CLI 入口调用的是不看该开关的 `runDatabaseBackupNow()`，
否则 launchd 一跑就被自己的开关跳过。

## 验收读回（四项齐了才算生效）

```bash
# 1) 产物三件套
ls -lh ~/PGG-WIKI/lawlink/backups/$(ls ~/PGG-WIKI/lawlink/backups | tail -1)/
# 2) dump 可读（应列出 TABLE DATA 段）
pg_restore --list <备份目录>/database.dump | grep -c "TABLE DATA"
# 3) 审计落库
psql -h 127.0.0.1 -U lawlink -d lawlink -tAc \
  "select action, detail, \"createdAt\" from \"AuditLog\" where action='DATABASE_BACKUP_CRON' order by \"createdAt\" desc limit 1"
# 4) launchd 真实执行且退出 0
launchctl kickstart -p gui/$(id -u)/com.appleoppa.lawlink-backup
launchctl print gui/$(id -u)/com.appleoppa.lawlink-backup | grep "last exit code"
cat ~/PGG-WIKI/lawlink/logs/lawlink-backup.out.log
```

注意：kickstart 时如果当天已有备份，脚本会走「跳过」分支并退出 0——这证明 launchd 能跑通，
但**不等于跑过一次真备份**。要验证真实备份，需先清掉当天备份目录（或改天再验）。

## 仍未做

- 备份是**明文**（未设 `BACKUP_PASSPHRASE`）。备份含密码哈希与 AES-GCM 密文，与主密钥同机的
  明文备份等于全量可解密；设 `BACKUP_PASSPHRASE` 后 `backup.sh` 会自动加密（恢复用
  `openssl enc -d -aes-256-cbc -pbkdf2`）。要不要加密、口令怎么保管需单独决定。
- 未做异地备份（S3/OSS/其他机器），目前只在本机磁盘上。
