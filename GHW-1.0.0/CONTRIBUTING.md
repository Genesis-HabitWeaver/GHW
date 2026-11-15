# 贡献指南

本合集的六个插件各自可独立成仓，合起来是一个 DSH profile 的完整装载单元。改动请尽量落在单个插件目录里，跨插件的契约变更要同时改两边和根 `README.md` 的表格。

## 环境

- Node.js ≥ 24（插件都用内置 `node:test`、`node:sqlite`，没有第三方依赖）。
- Windows / macOS / Linux 均可；TSD 的 sd.cpp 运行时目前只带 Windows x64 Vulkan 构建。

## 改完先自检

```powershell
node scripts/verify.mjs              # 整包
node scripts/verify.mjs --only HCC   # 单个插件
```

单个插件的命令见根 `README.md` 第 4 节。提交前请保证改动涉及的插件自检通过；CAA 的 `test/plugin.test.mjs` 依赖本机时钟，如果在睡眠窗内跑请先看 `CHANGELOG.md` 的已知问题。

## 提交

- 一个 PR 只做一件事；附带“改了什么 / 为什么 / 怎么验证”。
- 不提交：`node_modules`、`*.sqlite*`、`*.log`、`.env`、模型权重、语音克隆资产、本机绝对路径、真实 token。
- 新增配置项要同步 `config.schema.json`、`README.md` 与 `locale/*.json`（DSH 插件库从 locale 读显示名）。
- 版本号按 `docs/10-版本与发布` 的口径走：开发迭代不动版本，对外发布才 +1；`package.json` 三段式，`manifest.json` 的 `version` 是服务 API 契约版本，两者不同源。

## 许可

贡献即同意以 **AGPL-3.0-only** 授权。不要引入与 AGPL 不兼容的代码或资产；引入第三方代码时在 `NOTICE` 里补来源与许可。
