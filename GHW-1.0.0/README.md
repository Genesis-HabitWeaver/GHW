# GHW · Genesis-HabitWeaver 插件合集

> **版本 1.0.0 · 2026-11-15 · AGPL-3.0-only**
>
> 把 DSH 内置 AI 从「工作型 AI」推进为「具有人类行为特征的智能体 AI」的六个插件：
> 记忆与人格（HCC）、生命周期与节律（CAA）、语音与图片输出（TSD）、双端渲染面（GUI），
> 以及两个桥接插件——工具桥接（Octopus）与 QQ 双向桥接（Bridge）。
>
> 1.0.0 起提供三种发布形态：整包 `GHW-1.0.0.zip` 一次装齐六个插件；六个独立仓库包
> `genesis-habitweaver-*.zip` 可按 GitHub 仓库结构单独推送；TSD 的 Windows x64
> Vulkan 运行时单独发 `genesis-habitweaver-tsd-runtime-win-x64-1.0.0.zip`，不占仓库体积。

每个子目录本身就是可直接安装的插件包：`manifest.json` + `package.json` + `cordis.patch.yml` + `README.md` + `LICENSE` 齐全，另带 `.gitignore`、`docs/`、`test/`、`scripts/`。独立仓库包与整包内对应目录逐文件同源，区别只是不带其它插件。

## 1. 包含的插件

| 目录 | npm 包名 | GitHub 仓库包 | 版本 | 角色 | Host-only |
| --- | --- | --- | --- | --- | --- |
| [`HCC/`](HCC/README.md) | `@genesis-habitweaver/hcc` | `genesis-habitweaver-hcc` | `1.0.0` | 外置记忆与人格运行层：A–F / V 分区、四级检索、H1–H4 反应链、H-Q、S-S 话语判别、H-I / S-T 训练 | 是 |
| [`CAA/`](CAA/README.md) | `@genesis-habitweaver/caa` | `genesis-habitweaver-caa` | `1.0.0` | 四层生命周期状态机 + 节律 + L0 路由总线 + L1 三接缝 + P 游戏层 | 是 |
| [`TSD/`](TSD/README.md) | `@genesis-habitweaver/tsd` | `genesis-habitweaver-tsd` | `1.0.0` | Talk / Sing / Draw 三类媒体产物，sd.cpp 图像后端，CAA-L0 双向桥；运行时单独发 | 是 |
| [`GUI/`](GUI/README.md) | `@genesis-habitweaver/gui` | `genesis-habitweaver-gui` | `1.0.0` | 应用内七页渲染 + 控制白名单 + 桌面 `127.0.0.1:17871/v1` 接口 + 云端中转客户端 | 否 |
| [`Octopus/`](Octopus/README.md) | `@genesis-habitweaver/octopus` | `genesis-habitweaver-octopus` | `1.0.0` | 八爪鱼工具桥接：路由卡、确定性意图路由、8 条臂、stdio 子进程、untrusted 结果、追加式审计 | 是 |
| [`Bridge/`](Bridge/README.md) | `@genesis-habitweaver/qqbridge` | `genesis-habitweaver-bridge` | `1.0.0` | QQ 双向桥接（S0.5）：OneBot v11 收发、媒体交接、幂等投递、账号写操作经 G-UI 人工审批 | 是 |

工具面（`manifest.tools`）：

| 插件 | 工具 |
| --- | --- |
| HCC | `hcc_memory` `hcc_character` `hcc_chain` `hcc_emotion` `hcc_judge` `hcc_training` `hcc_context` `hcc_ops` `hcc_vault` `hcc_diary` |
| CAA | `caa_ops` `caa_qq` `caa_sticker` `caa_account` `caa_life` `caa_dream` `caa_archive` `caa_media` `caa_tool` |
| TSD | `tsd_ops`（不面向模型直接生成，生成入口在 CAA 的 `caa_media`） |
| GUI | 无（客户端插件，控制走 `/ghw/api/actions` 白名单） |
| Octopus | `octopus_status` `octopus_catalog` `octopus_route_test` `octopus_circuit` `octopus_audit` |
| Bridge | `qqbridge_status` `qqbridge_config` `qqbridge_test` `qqbridge_recent` `qqbridge_approval` |

`Octopus/plugins` 里的 `echo` / `search` 样例插件不随包发布；`Octopus/catalog/builtin` 的三张内置路由卡保留，Octopus 开箱即可路由这三类工具。插件库契约仍然完整，装自己的插件后即可扩展。

TSD 的 Windows x64 Vulkan 运行时（sd.cpp：`sd-server.exe` 与 DLL，解压约 84 MB）不进 TSD 仓库包，也不进整包，单独发 `genesis-habitweaver-tsd-runtime-win-x64-1.0.0.zip`。这样 TSD 仓库只有源码，能直接推 GitHub；要用图片生成时再把运行时的 `bin/` 合并进 `<TSD>/bin/`。缺运行时 TSD 会诚实降级（`sd_server_missing:<backend>`），不会假装能出图。

## 2. 发布形态

整包（GitHub 仓库 `genesis-habitweaver` 形态）：

```text
GHW/
├ README.md                 # 本文件
├ 八爪鱼接口协议.md          # Octopus 外部插件协议（ghw.octopus/v1）完整契约
├ LICENSE                   # AGPL-3.0 全文
├ NOTICE                    # 版权、第三方组件与许可声明
├ VERSION                   # 1.0.0
├ CHANGELOG.md              # 整包变更记录与本次打包说明
├ SECURITY.md               # 漏洞报告口径
├ CONTRIBUTING.md           # 贡献方式
├ .gitignore
├ scripts/
│  └ verify.mjs             # 一键自检：依次跑六个插件的验收命令
├ HCC/                      # 10 个工具 + ctx.get('hcc')
├ CAA/                      # 9 个工具 + ctx.get('caa') + L1 三接缝
├ TSD/                      # tsd_ops + ctx.get('tsd')；sd.cpp 运行时单独下载
├ GUI/                      # 客户端 bundle + 桌面接口 + 中转客户端
├ Octopus/                  # 5 个工具 + ctx.get('octopus')
└ Bridge/                   # 5 个工具 + ctx.get('qqbridge')
```

独立仓库包（每个 zip 解压后是一个完整仓库根目录）：

```text
genesis-habitweaver-hcc/
genesis-habitweaver-caa/
genesis-habitweaver-tsd/
genesis-habitweaver-gui/
genesis-habitweaver-octopus/
genesis-habitweaver-bridge/

genesis-habitweaver-tsd-runtime-win-x64/   # 可选运行时包，不是 GitHub 仓库
```

`genesis-habitweaver-tsd-runtime-win-x64-1.0.0.zip` 解压后含 `bin/win-x64/vulkan/` 的 `sd-server.exe`、DLL 与 MIT 许可全文；把 `bin/` 合并进 `<TSD>/bin/` 即可。

每个仓库包内含 `README.md`、`LICENSE`、`package.json`、`manifest.json`、`cordis.patch.yml`、`src/`、`test/`、`scripts/`、`docs/` 与 `.gitignore`；HCC / CAA 另带 `.github/` 与贡献模板。推送方式见各仓库的 `PUBLISHING.md`（HCC / CAA）或本文 §3。

## 3. 安装

### 3.1 前置

- Node.js **≥ 24**（各包 `engines` 一致要求）。
- 一个可用的 DSH profile（默认 `~/.dsh/profiles/desktop`）。

### 3.2 解压

整包解压到任意目录（例如 `%USERPROFILE%\plugins\GHW`），下文用 `<GHW>` 指代这个目录。用独立仓库包时，把六个仓库放在同一父目录下即可，效果与整包一致。

如果要用 TSD 的图片生成，再下一份 `genesis-habitweaver-tsd-runtime-win-x64-1.0.0.zip`，把包里的 `bin/` 合并进 `<GHW>/TSD/bin/`；不装也能启动，图像能力会报 `sd_server_missing` 并诚实降级。

### 3.3 挂进 profile

编辑 `<profile>/package.json`，依赖用 `link:` 指向解压后的子目录，并把六个包加入 `dsh.profile.bundles`：

```jsonc
{
  "name": "dsh-profile-desktop",
  "private": true,
  "dependencies": {
    "@genesis-habitweaver/hcc": "link:<GHW>/HCC",
    "@genesis-habitweaver/caa": "link:<GHW>/CAA",
    "@genesis-habitweaver/tsd": "link:<GHW>/TSD",
    "@genesis-habitweaver/gui": "link:<GHW>/GUI",
    "@genesis-habitweaver/octopus": "link:<GHW>/Octopus",
    "@genesis-habitweaver/qqbridge": "link:<GHW>/Bridge"
  },
  "dsh": {
    "profile": {
      "bundles": [
        "@deepseek-ai/dsh-base",
        "@deepseek-ai/dsh-web-app",
        "@genesis-habitweaver/hcc",
        "@genesis-habitweaver/caa",
        "@genesis-habitweaver/tsd",
        "@genesis-habitweaver/octopus",
        "@genesis-habitweaver/qqbridge",
        "@genesis-habitweaver/gui"
      ]
    }
  }
}
```

在 profile 目录重新安装依赖（`pnpm install`），确认 `node_modules/@genesis-habitweaver/*` 指向解压目录，然后**重启 DSH**。客户端 bundle（GUI）在启动时读取，运行中新增插件不会自动出现。

每个插件自带的 `cordis.patch.yml` 会把自己的 Loader 条目插进 profile；需要覆盖默认配置时，在 profile 的 `cordis.patch.yml` 里写同名 `id`（`habitweaver-hcc` / `habitweaver-caa` / `habitweaver-tsd` / `habitweaver-gui` / `habitweaver-octopus` / `habitweaver-qqbridge`）。

### 3.4 必需配置

| 插件 | 需要配置的 | 说明 |
| --- | --- | --- |
| HCC | 一般不需要 | 数据默认在 `%USERPROFILE%\.habitweaver\hcc\hcc.sqlite`；字段见 `HCC/config.schema.json` |
| CAA | 一般不需要 | 节律、睡眠时间、账号准入按默认值；字段见 `CAA/config.schema.json` |
| TSD | `talk.tts.endpoint`；`sing.*.command`；图像包 | 未配置时诚实降级（`tts_engine_unset` 等），不会假装能生成 |
| GUI | 可选 `provider.json` 的 `relayUrl` | 中转站是运营方部署的独立服务，本包不含服务端 |
| Octopus | 外部插件条目（`plugins[]`） | 发行包不带样例插件；未配置时只有空路由目录，状态仍诚实 |
| Bridge | `onebot.wsUrl` / `onebot.httpUrl` / `onebot.token` | 没有 OneBot 实现时状态为 `degraded`，这是诚实状态 |

凭据不要写进仓库：QQ token、云中转地址都通过 profile 配置（或对应环境变量）注入，`package.json` / `manifest.json` 里没有任何密钥。

## 4. 自检

```powershell
node scripts/verify.mjs            # 依次跑六个插件的验收命令
node scripts/verify.mjs --only CAA # 只跑一个
```

本次打包时在源码树实跑（Windows / Node 24.21.0 / 2026-11-15）：

| 插件 | 验收命令 | 结果 |
| --- | --- | --- |
| HCC | `node scripts/run-tests.mjs` · `node scripts/selfcheck.mjs` | 80/80 · 24/24 |
| CAA | `node scripts/run-tests.mjs` · `node scripts/selfcheck.mjs` | 268/268 · 42/42 |
| TSD | `node scripts/selfcheck.mjs` | 11/11 |
| GUI | `node test/run.mjs` | 全部通过（exit 0） |
| Octopus | `node scripts/run-tests.mjs` · `node scripts/selfcheck.mjs` | 38/38 · 33/33（源码树；发行包 34/34 · 33/33，4 条样例插件测试不随包） |
| Bridge | `node scripts/run-tests.mjs` · `node scripts/selfcheck.mjs` | 74/74 · 38/38 |

发行包保留 `catalog/builtin` 的三张内置路由卡，Octopus 的 33/33 在包内仍然成立；只去掉了 `plugins` 样例插件与依赖它们的 4 条测试，所以 `run-tests` 是 34/34。TSD 在没有运行时包的源码树上跑 `selfcheck` 会走 `sd_server_missing` 诚实降级分支，仍为 11/11；装了运行时的完整树会额外验证真实出图能力。

## 5. 包里有什么、没有什么

包含：

- 六个插件的全部源码、manifest、配置 schema、locale、文档、测试、脚本、图标。
- GUI 已构建的客户端 bundle `GUI/lib/client.js`（由 `GUI/src/client.css` + `client.template.js` 生成）。

单独交付：

- TSD 的 Windows x64 Vulkan 运行时 `genesis-habitweaver-tsd-runtime-win-x64-1.0.0.zip`（`sd-server.exe` 与 DLL，约 84 MB 解压），不进整包与仓库包；第三方许可见包内 `bin/win-x64/vulkan/*.txt`（MIT：stable-diffusion.cpp、ggml）。

不包含：

- Octopus 的样例插件：`Octopus/plugins` 下的 `echo` / `search`，以及依赖它们的 `test/search-plugin.test.mjs`。
- 模型权重（TTS / DDSP / 声码器 / 扩散模型）、语音克隆资产、`TSD/audio-stack`（虚拟环境、仓库、日志与模型，且含个人音色，不随包分发）。
- 运行时数据库、日志、`node_modules`、`.env`、`relay/sessions.json`、任何本机路径、账号或密钥。
- GHW 工程交付书（DOCX/PDF）、总图与契约校验器——那是另一份交付物；本包是**可运行的插件实现**。

## 6. 安全边界

1. **人格是数据，不是权重**：HCC 不改基座，H1 链内容永久只读，写入有 `audit_log`。
2. **梦境只在 X 区**：独立库、独立索引，不进 G 区、不进导出。
3. **端口 A 不可变**：Octopus 的 CAA 侧绑定没有配置项，违反即启动失败。
4. **账号写操作一律经 G-UI 审批**：模型没有 approve 工具，审批单一次性、10 分钟过期。
5. 桌面接口只绑 loopback；云端中转只转发 canonical state 与指令，不落盘消息正文。

漏洞报告方式见 [SECURITY.md](SECURITY.md)。

## 7. 许可

本包与全部六个插件均为 **AGPL-3.0-only**（项目方于 2026-11-15 确认沿用）：

- 全文：[LICENSE](LICENSE)
- 版权与第三方组件：[NOTICE](NOTICE)

AGPL 要求：修改后通过网络提供给他人使用时，必须向使用者提供对应源代码。分发本包或其修改版时，请保留 `LICENSE`、`NOTICE` 与各插件内的许可文件。

## 8. 文档

- 整包更新日志（0.1.0 → 1.0.0）：根目录 `CHANGELOG.md`。
- Octopus 外部插件协议：根目录 `八爪鱼接口协议.md`；面向机器/AI 的契约同源在 `Octopus/docs/PLUGIN-PROTOCOL.md`。
- 每个插件的细节看各目录的 `README.md` 与 `docs/`（架构、配置、验收、决策、追踪矩阵）。
- 生命周期与层级术语：`CAA/docs/STATE-MACHINE.md`、`CAA/docs/L1-EXTENSION.md`。
- 记忆分区与注入：`HCC/docs/API.md`、`HCC/docs/V-ZONE.md`。
- 桥接协议：`Bridge/docs/INTEGRATION.md`、`Octopus/docs/PLUGIN-LIBRARY.md`。
- 双端渲染与控制白名单：`GUI/docs/ACCEPTANCE.md`、`GUI/docs/screenshots/`。

---

*整包基线 2026-11-15 · 版本 1.0.0 · 六个插件 + 六个独立仓库包 + TSD 运行时包 · AGPL-3.0-only*
