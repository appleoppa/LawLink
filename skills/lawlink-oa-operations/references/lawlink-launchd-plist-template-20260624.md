# LawLink launchd Plist 模板（生产模式 KeepAlive）

> 来源：2026-06-24 LawLink 从手工 `npm run dev` 卡死恢复后建立的生产托管标准。

## 路径

`~/Library/LaunchAgents/ai.pi.lawlink.plist`

## 完整模板

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
 <string>ai.pi.lawlink</string>

    <key>ProgramArguments</key>
    <array>
        <string>/Users/appleoppa/.local/bin/npm</string>
        <string>run</string>
        <string>start</string>
        <string>--</string>
        <string>-p</string>
        <string>3100</string>
        <string>-H</string>
        <string>0.0.0.0</string>
    </array>

    <key>WorkingDirectory</key>
    <string>/Users/appleoppa/.pi/workspace/LawLink</string>

    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/Users/appleoppa/.local/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin</string>
        <key>NODE_ENV</key>
        <string>production</string>
        <key>NEXT_DIST_DIR</key>
        <string>.next-build</string>
    </dict>

    <key>RunAtLoad</key>
    <true/>

    <key>KeepAlive</key>
    <dict>
        <key>SuccessfulExit</key>
        <false/>
        <key>NetworkState</key>
        <true/>
    </dict>

    <key>ThrottleInterval</key>
    <integer>10</integer>

    <key>StandardOutPath</key>
    <string>/Users/appleoppa/.pi/workspace/LawLink/logs/lawlink.out.log</string>

    <key>StandardErrorPath</key>
    <string>/Users/appleoppa/.pi/workspace/LawLink/logs/lawlink.err.log</string>

    <key>ProcessType</key>
    <string>Interactive</string>

    <key>Nice</key>
    <integer>0</integer>
</dict>
</plist>
```

## 字段说明（为什么这样设）

| 字段 | 选择 | 原因 |
|---|---|---|
| `Label` | `ai.pi.lawlink` | 与本机 11 个其他 `ai.pi.*` plist 命名一致 |
| `ProgramArguments` 用 `npm` 绝对路径 | `/Users/appleoppa/.local/bin/npm` | launchd 不读 PATH，必须给绝对路径；`which npm` 实查 |
| `-- -p 3100 -H 0.0.0.0` | 显式端口 + 监听所有 IP | 默认 3000 会和其他服务冲突；`0.0.0.0` 允许局域网访问 |
| `NODE_ENV=production` | | 让 next.js 走 `.next-build` 不走 `.next-dev` |
| `NEXT_DIST_DIR=.next-build` | 与 package.json scripts 对齐 | 项目 `start` 脚本显式读这个变量 |
| `KeepAlive.SuccessfulExit=false` | 异常退出才重启 | 正常 stop（如 launchctl bootout）不重启 |
| `KeepAlive.NetworkState=true` | 网络断开不重启循环 | 防止崩溃风暴 |
| `ThrottleInterval=10` | 10s 最小重启间隔 | 防止快速 crash loop 烧 CPU |
| `ProcessType=Interactive` | | 比 Background 优先级稍高，避免 macOS 频繁挂起 |
| `RunAtLoad=true` | 加载即启动 | 不需要等 launchctl start |

## 安装步骤

```bash
# 1. 确保日志目录存在
mkdir -p /Users/appleoppa/.pi/workspace/LawLink/logs

# 2. 写入 plist（用 write_file 工具或 cat heredoc）

# 3. 加载 + 启用 + 启动
launchctl bootstrap "gui/$(id -u)" /Users/appleoppa/Library/LaunchAgents/ai.pi.lawlink.plist
launchctl enable "gui/$(id -u)/ai.pi.lawlink"
launchctl kickstart -k "gui/$(id -u)/ai.pi.lawlink"

# 4. 等 5s 验证
sleep 5
launchctl list | grep lawlink
# 期望：<PID> 143 ai.pi.lawlink

# 5. HTTP 自检
curl -s -m 5 -o /dev/null -w "%{http_code}\n" http://localhost:3100/login
# 期望：200
```

## 重启/停止/卸载命令

| 操作 | 命令 |
|---|---|
| 重启 | `launchctl kickstart -k "gui/$(id -u)/ai.pi.lawlink"` |
| 停止（保留 plist） | `launchctl kill SIGTERM "gui/$(id -u)/ai.pi.lawlink"` |
| 禁用（重启后不自启） | `launchctl disable "gui/$(id -u)/ai.pi.lawlink"` |
| 彻底卸载 | `launchctl bootout "gui/$(id -u)/ai.pi.lawlink"` |
| 查看状态 | `launchctl list \| grep lawlink` |
| 查看实时日志 | `tail -f logs/lawlink.out.log` |
| 查看错误 | `tail -50 logs/lawlink.err.log` |

## 已知正常启动输出（验证基线）

`logs/lawlink.out.log` 启动后应有：
```
> lawlink@0.1.0 start
> NEXT_DIST_DIR=.next-build next start -p 3100 -H 0.0.0.0

▲ Next.js 16.2.7
- Local:         http://localhost:3100
- Network:       http://0.0.0.0:3100
✓ Ready in 84ms
[cron] 已注册 5 个定时作业（周报推送 / 归档逾期扫描 / AuditLog 清理 / 到期提醒扫描 / 用章回填提醒扫描），时区 Asia/Shanghai
```

5 个 cron 注册成功 = instrumentation hook 正确加载（详见 turbopack-deadlock-recovery-20260624.md 中的陷阱 1）。

## 排除项

**不要**把 LawLink 加入 `pgg-batch-evolution-scheduler`。理由：
- LawLink 是长驻 HTTP 服务（24/7 listen on :3100），不是周期 cron 任务
- pgg-batch-evolution-scheduler 设计为窗口式调度（morning/evening/1h/6h），不适合长服务
- 独立 plist 让 LawLink 故障与 PGG 进化系统解耦
