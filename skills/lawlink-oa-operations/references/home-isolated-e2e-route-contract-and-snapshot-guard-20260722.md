# Home-path 隔离 E2E：snapshot 与 Next 16 route contract

## 适用范围

用于 LawLink canonical/Home candidate 的低风险隔离 typecheck/build/staging 验收。只在 disposable snapshot 内产生构建输出或候选修复；不写 canonical candidate、生产 source、生产 plist、5432、storage、logs 或 launchd。

## 可复用发现

1. **source parity 必须分层**：先比较 HEAD、tracked-file 集合与选定 tracked source 内容；排除 `.git`、`.next*`、`node_modules`、logs、storage runtime data、`.env`。同一 HEAD 不能证明 working tree 完整，必须报告 missing/extra tracked files。
2. **dirty instrumentation 是受保护 preimage**：分别记录 production/candidate `src/instrumentation.ts` hash、mode、size，并在验收前后确认 byte/hash 不变。不要为了修复构建覆盖它。
3. **依赖复用必须物理隔离**：Next/Turbopack 可能拒绝 canonical 项目下指向外部的 `node_modules` symlink。禁止 `npm install`/`npm ci`；将已验证 production `node_modules` 物理复制到 disposable snapshot，记录 package-lock 与 Next/TypeScript 版本。snapshot 内的 `.bin` symlink 属正常 node_modules 结构，不等于 snapshot 根 `node_modules` 外链。
4. **排除规则要精确**：rsync 的 `--exclude='storage'` 会匹配 `src/lib/storage`，导致看似候选完整但隔离 snapshot 缺失源码。若只排除根目录 runtime storage，使用 `--exclude='/storage'`，并在构建前检查 `src/lib/storage`、`prisma`、`src` 关键目录存在。
5. **Next 16 route contract**：App Router page/route handler 的动态参数通常必须使用 `params: Promise<{...}>`，进入函数后 `const { id } = await params`。修复时不仅改签名，还要把所有 `params.id`/`params.matterId` 等引用改为解包变量；先备份候选 snapshot 文件，再做最小候选侧 patch。不得通过禁用 typecheck、跳过 validator 或伪造 PASS 隐藏错误。
6. **生成物门禁**：每次 `next typegen`、typecheck、build 前后都 hash `next-env.d.ts`、`tsconfig.json`、`tsconfig.tsbuildinfo`。Next typegen 可能改变 `next-env.d.ts`，tsc incremental 可能留下 build info；只允许出现在 disposable snapshot，不能污染 canonical candidate。
7. **Snapshot PASS 只能通过字节等价转移到 candidate**：snapshot 中 lint/typecheck/build 通过后，先保存最小 patch 和每个改动文件的 preimage/postimage SHA；只有 canonical candidate 对应文件与已通过验证的 snapshot 逐文件 byte-identical，才能把该 build 证据用于 candidate。仍不得据此声称 production 已切换。
8. **测试门禁与 build 门禁分开**：Next build/typecheck PASS 不覆盖 Vitest collection failure。记录 `test files / tests passed / collection-failed suites / root-cause class`；例如 `No such built-in module: node:` 属测试运行环境/transform 分类，未根治前保持 `PARTIAL`，不能用已通过 tests 数量掩盖未收集 suites。
9. **临时目录必须结算清理**：disposable snapshot、typegen residue、物理复制的 `node_modules` 在保存 patch/report/hash 后删除；再运行 workspace structure gate。不要把临时目录留在 canonical tree 或 workspace 顶层。
10. **同名 preimage 备份防碰撞**：多个 route 或 runtime 文件若 basename 相同，备份目标必须包含稳定 relative path/role，而不是只用 basename；写入前 assert 所有 backup destinations 唯一，全部 copy+hash readback 后才允许修改源文件。发生碰撞必须如实标 `backup_complete=false`。

## 推荐执行顺序

```text
read-only baseline
→ tracked source/hash parity
→ disposable snapshot
→ physical node_modules copy (no install)
→ generated-file preimage
→ typecheck/typegen
→ classify missing-source vs route-contract error
→ candidate-only route patch with preimage
→ rerun typecheck + prisma validate + build
→ optional authorized 55432 staging E2E
→ stop staging
→ production PID/3100/5432/instrumentation readback
→ hash-only rollback/cutover report
```

## 失败分类

- `TS2307` 指向 snapshot 中本应存在的项目源码：优先检查 snapshot copy/exclude 规则，不要把它误判为 dependency blocker。
- Next generated validator 报 `params: Promise<...>` 与同步 params 不兼容：归类为 candidate source contract blocker，允许最小候选侧修复；不要修改生产或 canonical candidate，除非用户另行授权。
- 依赖无法在 snapshot 内解析，或只能通过安装/外部 symlink 才能继续：如实报告 BLOCKED，不模拟 build/E2E。

## 证据要求

报告命令、绝对路径、exit code、非敏感 hash、真实 HTTP/UI/DB readback；不输出 `.env`、密码、连接 URL、案件/客户内容。生产边界必须单独列为 `BLOCKED: no cutover`。
