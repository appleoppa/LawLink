# MEMORY 下沉：LawLink 运维索引完整细节（2026-06-27）

## 来源

本文件承接原 `MEMORY.md` 中过长的 LawLink/律所OA 索引条目。MEMORY 只保留主办案平台定位和同步义务；部署细节、端口、launchd、重启与验证流程保留在本 skill reference。

## 稳定事实

- LawLink = 律所OA系统，是苹果哥后续主办案平台。
- 本机入口：`http://localhost:3100`。
- 局域网入口：`http://192.168.1.4:3100`（IP 可能变化，需 live readback）。
- 独立于 Hermes Web UI `8648`。
- fork：`appleoppa/LawLink`；upstream：`lawflow-boop/LawLink`。
- 项目路径：`/Users/appleoppa/.pi/workspace/LawLink`。
- 数据库：PG16 Docker 容器 `lawlink-db`。
- 凭证只在本机安全配置，不写 MEMORY / skill / 日志。

## launchd 托管

- plist：`ai.pi.lawlink`
- 生产模式：`npm run start` + `NEXT_DIST_DIR=.next-build`
- KeepAlive 自动重启。
- 日志：`logs/lawlink.out.log` / `logs/lawlink.err.log`。

## 禁止事项

- 禁用长期 `npm run dev`。
- 已知：turbopack 在某些错误状态下可陷入 CPU 100% 死循环数小时。

## 代码改动后标准流程

```bash
cd /Users/appleoppa/.pi/workspace/LawLink
npm run build
launchctl kickstart -k gui/$UID/ai.pi.lawlink
```

然后必须 HTTP / DB / UI 读回验证。

## 正式办案后的同步义务

正式办案完成后必须同步入 LawLink：

1. 案件台账；
2. 材料/文书索引；
3. 任务/时间线；
4. 摘要与自定义字段；
5. PGG ↔ OA 双向链接。

验证标准：DB 读回 + UI 点击/渲染读回，不能只看接口或文件存在。
