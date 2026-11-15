# GHW 整包变更记录

> 按**打包节点**记，不按提交记。每个版本对应 `dist/` 下一份产物 + 一个 zip。
> 包内各插件还有自己的 `CHANGELOG.md`；1.0.0 起六插件与 GHW 同源，都是 `1.0.0`。

版本口径见 `docs/10-版本与发布.md`：`1.0.0` 是内测开发结束后的正式基线，后续按语义化版本递增。

## 版本索引

| GHW 版本 | 打包时间（Asia/Shanghai） | 产物 | zip 字节 | zip 条目 | 解包体积 | SHA-256 |
| --- | --- | --- | --- | --- | --- | --- |
| 0.1.0 | 2026-11-02 00:33 | `GHW-0.1.zip` | 32,166,641 | 254 | 86.3 MB | 未生成 |
| 0.1.2 | 2026-11-04 00:17 | `GHW-0.1.2.zip` | 34,592,928 | 378 | 89.1 MB | `6b5cb8e35c87d107…c3019e8e` |
| 0.1.3 | 2026-11-05 00:35 | `GHW-0.1.3.zip` | 34,600,956 | 379 | 89.2 MB | `ee186ec7c801b99b…e55a739f1b` |
| 0.1.4 | 2026-11-07 23:53 | `GHW-0.1.4.zip` | 34,683,546 | 384 | 89.5 MB | `fefe66963cb57322…c633db27` |
| 0.1.5 | 2026-11-12 | `GHW-0.1.5.zip` | 见 `.sha256` | 392 | 89.4 MB | 见 `.sha256` |
| 1.0.0 | 2026-11-15 | `GHW-1.0.0.zip` + 6 个仓库包 + TSD 运行时包 | 见 `RELEASE-1.0.0.json` | 见 `RELEASE-1.0.0.json` | 见 `RELEASE-1.0.0.json` | 见 `.sha256` |

两点先说明：

1. **没有 0.1.1 的包**。`dist/` 里只有 `GHW-0.1`、`GHW-0.1.2`、`GHW-0.1.3`、`GHW-0.1.4` 四份，`GHW-0.1` 的 `VERSION` 写的是 `0.1`。0.1.1 只在文档和插件版本注记里出现过，没有独立打包。
2. **整包 `CHANGELOG.md` 一直停在 `0.0.0`**（`release/CHANGELOG.md` 的 2026-10-31 首版条目），0.1 到 0.1.4 没有整包级记录。这份就是补这个洞的。

---

## [1.0.0] — 2026-11-15

**主题：内测收尾，六插件版本同源；整包与六个独立仓库包并列发布。**

### 版本

- 根 `VERSION`、六插件 `package.json` / `manifest.json` / 服务 `apiVersion`、`relay/package.json` 全部为 `1.0.0`；`node tools/check_versions.mjs` 返回 `ok: true`。
- 各插件 `README.md` / `docs/` / `CHANGELOG.md` 的当前版本口径同步到 `1.0.0`；历史版本条目保留。
- L0 `caa.l0/v1`、L1 扩展 API `2.0.0`、`ghw.protocol/v1` 等接口版本不随产品版本变动。

### 打包

- 新增 `dist/repos/` 与六个 `genesis-habitweaver-*.zip`，按 GitHub 仓库根目录结构打包：根 `README.md` / `LICENSE` / `.gitignore` / `package.json` / `manifest.json`，外加 `src/`、`test/`、`scripts/`、`docs/`。
- 整包 `GHW-1.0.0.zip` 仍为六插件合集，根级保留 `LICENSE` / `NOTICE` / `VERSION` / `CHANGELOG` / `scripts/verify.mjs` 与 `八爪鱼接口协议.md`。
- 按项目方要求，`Octopus/plugins` 下的 `echo` / `search` 样例插件不随包发布，依赖它们的 `test/search-plugin.test.mjs` 也不进包；`catalog/builtin` 的三张内置路由卡保留，Octopus 开箱可路由。
- TSD 的 Windows x64 Vulkan 运行时（`bin/win-x64`：`sd-server.exe` 与 DLL，解压约 84 MB）从 TSD 仓库包和整包拆出，单独打 `genesis-habitweaver-tsd-runtime-win-x64-1.0.0.zip`。TSD 仓库包从 31.5 MB 降到约 0.1 MB，整包降到约 3.4 MB。
- 为 TSD / GUI / Octopus / Bridge 补 `.gitignore`；TSD 新增 `CHANGELOG.md`。

### 脱敏

- 测试夹具与 Bridge 验收文档中的真实 QQ 号、群号、手机号、消息文件 id 换成占位号，测试断言同步。
- `CAA/scripts/rebind-qq-sessions.mjs` 去掉硬编码的 `<user>` 路径，改用 `USERPROFILE` / `os.homedir()`。
- 打包后按文本条目扫描本机绝对路径、账号、密钥与 `relay/sessions.json`；命中即失败。

### 验收（源码树实跑）

| 插件 | 命令 | 结果 |
| --- | --- | --- |
| HCC | `run-tests` / `selfcheck` | 80/80 · 24/24 |
| CAA | `run-tests` / `selfcheck` | 268/268 · 42/42 |
| TSD | `selfcheck` | 11/11 |
| GUI | `test/run.mjs` | exit 0 |
| Octopus | `run-tests` / `selfcheck` | 38/38 · 33/33（源码树；发行包 34/34 · 33/33） |
| Bridge | `run-tests` / `selfcheck` | 74/74 · 38/38 |

Octopus 发行包保留 `catalog/builtin`，33/33 仍成立；只去掉 `plugins` 样例插件与 4 条依赖它的测试，所以包内 `run-tests` 为 34/34。TSD 在无运行时包的源码树里走 `sd_server_missing` 诚实降级分支，`selfcheck` 仍为 11/11。

---

## [0.1.0] — 2026-11-02

**主题：首个整包对外发布。** 六个插件第一次以子目录形式装进一个包，配根级协议与许可证，可以被别人解压后直接挂进 profile。

### 打包内容

- 整包结构：`GHW/` 主目录下六个插件包 `HCC` `CAA` `TSD` `GUI` `Octopus` `Bridge`。
- 根级 `八爪鱼接口协议.md`：Octopus 外部插件协议（`ghw.octopus/v1`，Port B），由 `Octopus/docs/PLUGIN-PROTOCOL.md` 导出，文内相对链接改到包内路径。
- 根级 `LICENSE`（AGPL-3.0 全文）、`NOTICE`、`VERSION`、`README.md`、`SECURITY.md`、`CONTRIBUTING.md`、`.gitignore`。
- `scripts/verify.mjs`：一条命令依次跑六个插件的验收命令，支持 `--only <插件>`。

### 为公开发布做的处理

- 补 `GUI/LICENSE`（源码目录原本没有许可文件）。
- 修正 `Bridge/NOTICE`、`Octopus/NOTICE` 的组件名，不再沿用 HCC 抬头。
- 移除备份文件 `TSD/src/t0.js.orig`。
- 移除 `TSD/audio-stack/`（虚拟环境、第三方仓库、模型权重、个人音色资产，约 13.8 GB）。
- 排除运行时数据：`*.sqlite`、`*.db`、`*.log`、`node_modules`、`.env`。
- 本机绝对路径改通用写法（`GUI/README.md`、三份 `docs/ACCEPTANCE.md`、`TSD/README.md`）。
- 重建 `GUI/lib/client.js`，确保与 `src/client.css` + `src/client.template.js` 一致。

### 验收（打包时实跑）

| 插件 | 命令 | 结果 |
| --- | --- | --- |
| HCC | `run-tests` / `selfcheck` | 57/57 · 24/24 |
| CAA | `run-tests` / `selfcheck` | 105/106 · 42/42 |
| TSD | `selfcheck` | 11/11 |
| GUI | `test/run.mjs` | 全部通过 |
| Octopus | `run-tests` / `selfcheck` | 33/33 · 30/30 |
| Bridge | `run-tests` / `selfcheck` | 39/39 · 38/38 |

CAA 的 105/106 是已知问题：`test/plugin.test.mjs` 断言入站被接受，但默认节律在睡眠窗（23:00–）会返回 `deferred / sleep_window`，夜里跑必红，白天是绿的。

### 已知问题（随包发布）

1. CAA 那条用例依赖本机时钟，夜里红。
2. TSD 没有 `npm test` 入口：`package.json` 的 `test` 指向不存在的 `scripts/run-tests.mjs`，实际只能用 `selfcheck`。
3. 版本号不是一套坐标：`package.json` 是产品版本（HCC/TSD/Octopus/Bridge `0.0.0`、CAA `0.2.2`、GUI `0.1.3`），`manifest.json` 的 `version` 是服务契约版本（HCC `1.2.0`、GUI `0.1.0`）。
4. TSD 在无模型环境是 `degraded`：`talk` 报 `tts_engine_unset`、`sing` 报 `sing_engine_unset`，图像依赖本机图像包。是诚实降级，不是故障。
5. G-UI 的云端中转要运营方自建，包内只有客户端与 `provider.json`。

### 未包含

工程交付书、流程图、`spec/` 契约与校验器、`tools/` 出版脚本；模型权重、语音克隆资产、`TSD/audio-stack`；本机 profile 配置、OneBot 凭据、云端中转地址。

---

## [0.1.2] — 2026-11-04

**主题：功能主线一次上齐 + 包体从「能跑」补成「能验」。** 这一版加了三个大件（CAA 主动开口、L4 深睡破窗、Octopus 插件库），同时把 0.1.0 省掉的测试、文档、仓库脚手架补回包里。

规模：源码文件 233 → 358，新增 155、改动 56、删除 30（删除项见末尾「包体清理」）。

### CAA

**新增**

- **L2 主动开口（`proactive`）**：L2 每分钟做一次便宜判定（在场 / 不在睡 / 不在游戏 / 不在 L1 回合 / 入睡前 30 分钟 / 醒来后 30 分钟 / 生成上限 / 外发额度与间隔 / 目标在管理员白名单），过闸才按 `per_hour/60` 累积意愿，阈值带 ±20% 抖动；过线才**尝试唤醒**（`state.transition` 2→1，`cause=wake:proactive`），唤醒失败就此打住、不生成不记账；成功才调模型，生成后走 `l0.pushMessage`，正文以 `speaker=assistant` 写进 `A/admin`，最后落回 L2。生成尝试与发送额度分开计，避免「生成了但发不出去」白烧 token。最近 10 分钟完成一个日程块给意愿加成，同一块只加一次。
- **L4 深度睡眠与管理员私聊破窗**：管理员私聊不再需要 `/wake` —— 到 L4 后管理员发私聊直接 `wake:admin` 升 L1，回完落回 L4；群聊、白名单里的其他人、`/wake` 命令在 L4 一律不放行（群聊静默，命令作废）。破窗只认 `qq:private:<管理员>` 一个窗口，桌面回合不参与。两个闸：`security.deep_sleep` 开着时连管理员也拦；`archive.status === 'running'` 时先搁置，优先保证归档跑完。
- **日程卡生成参数可调**：`rhythm.day_card.max_tokens`（默认 1800，200–8192）与 `blocks_max`（默认 10，1–24）不再是硬编码的 900。修的是「两天卡一样」：11-02、11-03 两次 07:00 生成都写满 900 tokens 被截断，`day-card.invalid` 记 `not-an-object`，重试两次后回落同一份 7 块静态模板，所以两天完全一样。
- 新源文件：`src/proactive-dedupe.js`、`src/proactive-topic.js`、`src/wake.js`。
- 新增测试：`proactive` / `proactive-dedupe` / `proactive-topic` / `wake` / `day-card` / `diary` / `game` / `reply-session` / `reply-session-media` / `push` / `sticker` / `tools-redact` 等，测试套件首次整批进包。

**变更**

- **管理员收敛为唯一 QQ 号**：`security.admin_ids` 从默认配置、校验、运行时判定里整体移除（老配置残留字段在 `normalizeConfig` 丢弃）；管理员只剩 `security.access_v1.adminId` 一个来源，`local` 不再是管理员。
- `caa_ops` 移除 `admin_wake` 动作；G-UI 移除「管理员唤醒」按钮与 `caa.admin_wake` 控制动作。

**修复**

- **G 区丢标签**：管理员私聊、群聊批次、桌面回合全挤进 `C/user:local` —— 因为 `remember()` 写死 `ingest_source_type` / `ingest_block_key`，没用 L0 已经算出来的管理员身份。新增 `L1Controller#routeTags()`：来源优先、身份其次（`qq:group:<id>` → `group`+`groupId`；`qq:private:<管理员>` → `private_admin`；`qq:private:<其它>` → `private_user`+`userId`）。**存量绑定要迁移**：`node scripts/rebind-qq-sessions.mjs --apply`（不加 `--apply` 是只读预演），历史 `C/user:local` 记录按约定留在原处。

### GUI

**新增**

- **日记页（只读）**：`PAGE_META` / `PAGE_ORDER` 增加 `diary`。桌面双栏（左列表 + 右阅读区），窄屏列表 → 详情 → 返回；列表按日期分组显示「时间 · N 字 · 首行」；正文按空行分段、段内换行保留，纯文本不渲染 Markdown；**没有编辑 / 删除按钮**。
- CAA 页三张配置卡：日程卡生成参数、主动开口频率、深度睡眠开关（分别走 `caa.daycard.config` / `caa.proactive.set` / `caa.deep_sleep.set` 白名单动作，写 CAA `meta`，重启保留）。
- `docs/screenshots/` 11 张界面图进包。

**变更**

- 日记正文排版与滚轮：不再用独立 `overflow: auto` 阅读框（页面和阅读区两层滚轮互抢），改整页一根滚动轨道；左列表 `position: sticky` 并在自身高度内滚动；重渲染后带 `data-scroll-key` 的内层容器会恢复位置，日记列表不再跳回顶部。

### Octopus

**新增**

- **文件夹插件库**：`<dataDir>/plugins/<ID><概述>/plugin.json`，ID 为 `[AB]\d{3}`；扫描按 ID 分组，重复 ID 两个都不加载；启用 / 测试状态按 ID 持久化。
- **接入测试（probe）**：不注册路由卡、不重启在线插件即可试跑；新增 `octopus.ui/v2`。
- **导入 / 更新 / 卸载**：更新先 staging 校验再原子换入，失败回滚；卸载移到 `.trash`。
- `catalog/builtin/` 三张内置路由卡（search / video / vision）与 `plugins/echo`、`plugins/search` 两个示例进包。

**变更**

- `pluginId` 兼容旧 `p_*` 与新的 `[AB]\d{3}`；`config.plugins` 保留为只读旧路径。

### TSD

**新增**

- `src/silk.js` + `bin/silk_encode.py`：QQ 语音的 silk 编解码。
- `scripts/selfcheck.mjs`、`integration-check.mjs`、`negative-check.mjs`、`install-sd15-pack.mjs` 进包。

### Bridge

- 包内补齐 `docs/ACCEPTANCE.md`、`docs/INTEGRATION.md`、`docs/UI-CONTRACT.md`、`scripts/run-tests.mjs`、`scripts/selfcheck.mjs` 与 9 个测试文件（含 `test/fixtures/fake-onebot.mjs`）。0.1.0 的包是没有这些的，等于「包内第一次能自测」。
- `index.js`、`NOTICE` 修正。

### 包体清理

- 删除六个插件的 `guard/`（安装护栏：`manifest.json`、`verify.mjs`、`lock-cli.mjs`、`guard-auth.js`、`guard-grant.js`、`guard-lock.js`）与根级 `.ghw-guard-installed`。
- 删除 `deps/`（draw / sing / talk 的安装脚本与说明）与 `examples/octopus-echo-plugin.mjs`。
- 新增 `CAA/.github/`（CI、issue 模板、PR 模板）、各插件 `docs/ACCEPTANCE.md` 等、根 `scripts/verify.mjs`。

---

## [0.1.3] — 2026-11-05

**主题：默认全量。** 上一版功能都在，但 `rollout.stage` 默认 S0，装上等于没开；这一版把默认改到 S4，再把梦境从「只能做梦」变成「能翻」。

规模：源码文件 358 → 359（新增 1 个测试），改动 20 个，无删除。

### CAA

**变更**

- **用户包默认全量（S4）+ 控制台可调阶段**：`rollout.stage` 默认从 `S0` 改为 `S4`，装完即开 L2 / 归档 / 管理员唤醒 / 梦。G-UI CAA 页新增「阶段」入口，写 `meta.rollout.stage`（S0–S4，重启保留）；运行时启动时 `applyRolloutOverride()` 自动套用，`rolloutStatus()` 返回当前值、配置默认值与是否被控制台覆盖。新增 `caa.rollout.set` 白名单动作与 `caa` 服务的 `rolloutStatus` / `setRolloutStage`。
- 新增 `test/rollout.test.mjs`（默认 S4、下调到 S2 后 dream 关闭、非法阶段拒绝、meta 覆盖生效）。

**新增**

- **梦境浏览（只读）**：`DreamService#list()` 给 G-UI 提供元数据（`id / cycleId / createdAt / chars / excerpt / status / keywords`，正文不返回）；`dreamList()` / `dreamGet()` 走独立只读路径 —— 不经过 `recall`，不消耗 24 小时一次，不改状态，不写 `dream_recalls`。

### GUI

**新增**

- **「过往梦境」浏览窗**：接在「梦境与 X 沙盒」卡里，宽模态 —— 左边按周期分组列梦境（时间 / 字数 / 摘要），右边读正文，排版复用日记的双栏与分段。列表只含元数据，正文点开才走 `GET /ghw/api/dreams/get?id=`。
- 页面头「阶段 S4」按钮，弹窗选 S0–S4（影子 / 生活流 / 归档·唤醒 / 梦境 / 完整），保存走 `caa.rollout.set`；旧 CAA 没有 `status.rollout` 字段时不显示按钮，不伪造。

### 安全边界（这一版定下的）

- 梦境正文不进 `/api/bootstrap`、`/api/state`、SSE 与 relay，也不经 `caa_dream recall` 的语义路径 —— 想看正文必须显式点开单条。

---

## [0.1.4] — 2026-11-07

**主题：让它在真机上自己活下来。** 三件事：Bridge 学会拉起并管住 SnowLuma 进程；CAA 的上下文压力门控从「从不触发」修到能触发且参数可调；全包版本号第一次统一。

规模：源码文件 359 → 364，新增 5、改动 57，无删除。

### CAA

**修复**

- **归档门控从未触发**（三处根因，都在真机上验过）：
  1. 门控挂在 `event.type === 'assistant/attempt'`，而 DSH 只在**出错路径**写这个事件；正常回合的 usage 挂在 `assistant/message.data.usage`。改为读后者，`attempt` 保留为出错兜底。
  2. 即便收到 `attempt`，代码从 `data.stream` 找 `type === 'usage'` 的 chunk，而持久化后的类型是 `chunk` / `text-chunks` / `tool-call-chunks`，永远找不到。
  3. `rhs` 恒为 0：基准只在 `turn === 1` 记，CAA 重启后首条样本往往是会话第 8 / 139 轮，永远等不到 1，门控退化成「上下文过 10% 就触发」。改成按**本地采样轮数**记基准。
- 实测（11-07 23:05 → 23:43 连续五次触发）：`rhs` 随轮数正常衰减，冷却 5 分钟生效，归档每次都成功。
- **不再永久降级**：`l0:queue-expired` 与 `media:delivery` 会在积压清空、投递成功后收回；过期标记保留 1 分钟观察窗后自动消失，不再一路红到进程重启。待投队列按通道分道，`qq` 通道补投时不会把桌面端（`ui`）的批次顺手发到 QQ。

**新增**

- **压力参数可调**：`pressureConfig()` / `setPressureConfig()` / `applyPressureOverrides()`，参数落 `meta` 表键 `l1.pressure.overrides`，启动读回；`pressureStatus()` 增加 `config` 字段。新增配置 `l1.pressure.cooldown_ms`（默认 300000）、`compact_sessions`（默认 true）。
- `pressureCompact()` 改为优先 `agent.ctx.get('compaction')`，拿不到再退回 host ctx（**仍未通**，见已知问题）。
- `test/pressure.test.mjs` +6 条（接线、顺序、冷却、降级、基准、`agent.ctx`、配置落库、跨重启）。

### Bridge

**新增：SnowLuma 进程管家**

- **上游拉起**：配了 `snowluma.homeDir` 后，`runtime.start()` 后台探测 3000/3001；没在听就用 `homeDir/node.exe` 拉起 `index.mjs`，两个端口就绪后标 `running`。端口已在听则 adopt 外部进程，不重复拉起。拉起不阻塞插件加载，`onebot` 先连，端口起来后自己恢复。
- **有限自动重启**：只对 Bridge 拉起的进程生效。按 `restartMax`（默认 3）预算重启，退避 `2s / 8s / 30s`；稳定跑满 10 分钟预算清零。预算用尽停在 `failed`，`lastFailure.code = restart_budget_exhausted`，等人工重试。
- **不重试的错误**：`config_missing`（安装目录 / node.exe / entry 不存在）、`port_conflict` 直接失败，不消耗预算。
- **进程脱钩**：`detached` + 文件 stdio + `unref`，不用 `launcher.bat`（会挂 cmd 窗口和 `pause`）。日志落 `storage.dataDir/logs/snowluma.log`。插件卸载 / DSH 退出只清计时器，不杀 SnowLuma；新 Bridge 起来会 adopt。
- **停止**：只杀自己拉起的进程（`managed=bridge`），先 `taskkill /PID /T`，等 `stopGraceMs`（默认 2s）再 `/F`；外部手动开的拒绝接管。
- **可观测**：`qqbridge_status` 多一行 SnowLuma 状态；`degradedReasons` 带 `snowluma_failed` / `snowluma_restarting`；审计 `bridge.snowluma.start / ready / adopt / exit / restart_scheduled / give_up / failed / stop / budget_reset`。
- 新增 `src/snowluma.js`、`src/health.js`、`test/snowluma.test.mjs`（6 条）、`test/health.test.mjs`、`test/fixtures/fake-snowluma.mjs`；全套 67/67。
- 回滚：删掉 `snowluma` 段或 `enabled: false`。

### GUI

**新增**

- **Bridge 页 SnowLuma 卡片**：进程状态、3000/3001 端口、重启预算、上次失败原因；启动 / 重试 / 重启 / 停止 / WebUI 五个按钮，「自动拉起」「崩溃自动重启」两个开关；自动重启用尽后停在失败态并显示横幅。控制总线动作 `bridge.snowluma.start / retry / restart / stop / policy.set`，全部只允许本机 surface（云端中转与手机端被 `#assertLocalSurface` 挡掉）。
- **桌面投递通道（`ui`）**：G-UI 启动时向 `caa.l0` 注册 `ui` 通道，DSH 桌面端回合的产物（图片 / 语音 / 文件）原路回桌面，不再堆在 CAA 待投队列里等 TTL 过期。批次进内存环形缓冲（最多 30 条），CAA 页「媒体旁路」卡片显示通道状态、最近投递与缩略图；`pages.caa.uiChannel` / `uiDeliveries` 暴露给前端，内容不落盘、不进 QQ。新增 `src/ui-channel.js`。
- **上下文压力门控卡片 + 表单**：参数不用再改文件重启才生效。白名单动作 `caa.pressure.set`。
- `GUI/lib/client.js` 重新构建：190,624 → 196,855 字节。

### HCC

- **版本统一**：`HCC_API_VERSION` 1.2.0 → 0.1.4，`src/manifest.js`、`manifest.json`、`scripts/selfcheck.mjs`、`test/compatibility` / `interfaces` / `tools` 同步。
- 接口坐标**没动**：`CAA_L1_API_VERSION = 2.0.0`、`CAA_L0_API_VERSION = caa.l0/v1`、`protocolVersion = ghw.protocol/v1`。

### Octopus / TSD

- `package.json` / `manifest.json` / `src/contract.js` 版本统一到 `0.1.4`。
- `Octopus/plugins/search/plugin.mjs` 注释里残留的本机绝对路径改成 `<GHW>`。

### 打包

- **26 个版本文件统一 0.1.4**：GHW `VERSION` 0.0 → 0.1.4；六个 `package.json`（0.2.2 / 0.1.3 / 0.0.0 …）与六个 `manifest.json`（0.2.2 / 1.2.0 / 0.1.0 …）全部对齐；五个 `*_API_VERSION` 同步。改前原件备份在 `work/version-0.1.4-backup/`。
- 连带修的坑：`CAA/src/hcc-adapter.js` 硬编码 `service.apiVersion !== '1.2.0'`（版本一改就把 HCC 判成不兼容）；四个插件的 `selfcheck.mjs` 各有硬编码版本断言；`tools/package_community_release.mjs` 的旧清理规则在脱敏后的 README 上命不中，改成「规则过时则跳过」。
- 产物：`dist/GHW-0.1.4/` 384 个文件、89.5 MB；`dist/GHW-0.1.4.zip` 34,683,546 字节；`fefe66963cb573227534a61cd14f0bacbdff4644524955c07030acfcc633db27`。
- 完整性：包内 `scripts/verify.mjs` **10/10 通过**，六个插件的 `run-tests` / `selfcheck` 全绿，无本机绝对路径。

### 已知问题

1. **preset 的压缩阈值没改**：`compaction-basic.thresholdRatio` 仍是 0.8。按 `chars/4` 估算中文低估 1.32–1.81 倍，QQ 会话触发时实际 prompt 已到 126.9 万，早越过 79.26 万窗口 —— 中文长会话仍会撞 `CONTEXT_WINDOW_EXCEEDED`。这是 0.1.4 之后最大的隐患，改到 0.34 就能压住。
2. **`compactNow` 仍 unavailable**：`agent.ctx.get('compaction')` 也取不到。不影响 DSH 自身的自动压缩。
3. **发版时运行进程没加载 0.1.4**：DSH 23:45:56 启动，早于 23:50+ 的版本号改动，要重启才生效。
4. **整包升级是强绑定的**：CAA 现在要求 HCC `apiVersion === 0.1.4`，只热重载 CAA 会面对内存里报 1.2.0 的旧 HCC，直接降级 `hcc-unavailable`。必须整包重启。
5. 会话换代方案当时未实施（0.1.5 补上）。

---

## [0.1.5] — 2026-11-12

**主题：会话换代。** 长会话不再靠「压缩一次」硬扛：上下文到了窗口阈值，就把这段对话归档、起一个新代次，最近几轮做成交接摘要带过去。顺带把 11-11 在真机上抓到的三个 bug 收掉，六个插件的版本号第一次真正同名同号。

规模：源码文件 368 → 370（新增 2），改动 18（不含版本号收口涉及的 34 个文件）。

### CAA

**变更**

- **上下文压力门控改为「归档 + 换新会话」**：触发从原来的缓存公式换成**纯长度** —— 会话最近一次 prompt 达到模型窗口的 `l1.pressure.context_limit_ratio`（默认 0.8；窗口按模型解析，解析不到就退 `window_tokens`）。回合结束后扫一遍 GHW 工作区，把超限的 `qq:*` 会话（群聊一起）用 `workspaceRegistry.archiveSession(id, { stopActivity: true })` 收起，再把这通对话的代次 +1；下一条入站进 `qq:…:<n>` 新会话，首条消息前带旧会话最近 `handoff_turns`（默认 8）轮的 LLM 交接摘要。
- 交接摘要抓取失败只降级成空摘要并记 `l1.pressure-handoff-failed`，不会阻断换代；同一会话的换代有 in-flight 去重，不会并发起两个；归档不可用时回退旧的 `compactNow`，并记 `l1.pressure-rollover-fallback`。
- 新增 `reply-sessions.json` 保存代次与待消费摘要；新增 `src/pressure.js`（把评估逻辑从 runtime 拆出来，旧公式 `evaluatePressure` 与新长度闸 `evaluateLength` 并存）。
- 新配置：`l1.pressure.context_limit_ratio`（0.8）、`l1.pressure.handoff_turns`（8）、`l1.pressure.handoff_chars`、`l1.pressure.handoff_max_chars`、`l1.pressure.rollover_grace_ms`（2 秒观察窗）。

**修复**

- **回复会话能在宿主主页里打开**：GHW 回复会话以前用 `agents.create({ sessionId })` 拉起，没带 `meta.cwd`，日志落在 `~/.dsh/sessions/_no-cwd/` —— 宿主主页按 workspace 列会话，既看不见；就算知道 id，`session.resume` 也会因为 header 没有 cwd 直接报 `session/not-found`。现在新建时带 `meta.cwd`（`dsh.reply_session_cwd`，默认 `<dataDir>/workspace`）并挂到 `dsh.reply_workspace_title`（默认「GHW模式」）这个 workspace；启动时把 `_no-cwd` 里遗留的 `qq:*` 会话迁到新目录（只重写第一帧 header，其余 zstd 帧原样保留，`dsh.migrate_legacy_sessions` 可关）。新增 `src/reply-session-migrate.js` 与 `test/reply-session-migrate.test.mjs`；`caa_ops status` 的 `replySession` 会带 `workspace` / `cwd`。
- **BUG-001 · 主动开口永不触发**（两条链，真机日志对过）：
  ①`l1Busy()` 只判 `!record.ended`，而群消息被 L0 判成 `groupCached` 后走 `deferredOnly` —— `beginTurn` 建了记录、永远没有 `turn-end`，会话里留下 `ended:false` 的僵尸记录 → 闸门永久 `l1_recent` → 意愿每分钟清零。现在 `l1Busy()` 跳过 `record.deferred`。
  ②`beginTurn()` 无条件刷 `lastTurnAt`，群消息也算「刚聊过」，20 分钟冷却被群聊无限续上。现在只有 `summary?.woke` 时才刷新。
  现场是 7 小时没有真实对话、`lastReason` 仍为 `l1_recent`、`caa_push_log` 本进程新增 0 条。
- **不再永久降级**：`l0:queue-expired` 与 `media:delivery` 会在积压清空、投递成功后收回；过期标记保留 1 分钟观察窗后自动消失，不再一路红到进程重启。待投队列按通道分道，`qq` 通道补投时不会把桌面端（`ui`）的批次顺手发到 QQ。

### GUI

**修复**

- **BUG-002 · 主动外发没有开启入口**：`caa.push.set` 这条链路三层都缺 `enabled` —— 卡片关闭分支只画 `<span>未开启</span>`（没有可点的东西）、弹窗没有这个字段、控制总线白名单静默丢掉它。CAA 服务本身支持（`setPushPolicy()` 写 `meta.l0.push.policy_v1`），只是没有调用方。
- 已补：卡片关闭时给「开启」按钮、弹窗加「启用 / 停用」、控制总线转发 `enabled`；`lib/client.js` 重新构建。包内默认 `false` 的用户现在也能自己打开，不用再改 profile。

### Bridge

**修复**

- **BUG-003 · 「今日」计数按 UTC 归零**：`qqbridge_status` 的「今日入站」取的是 UTC 日，不是本地日。11-11 22:38 现场少算 1567 条（UTC 日 2831 / 本地日 4398），出站恰好两边一样，所以一直没被发现。
- 已改为 `startOfLocalDayIso`（`src/util.js` + `src/health.js`），`config.schema.json`、README、`test/health.test.mjs` 同步。

### 版本与验收

- **六个插件统一 0.1.5**：`package.json`、`manifest.json`、`*_API_VERSION`、各插件 `selfcheck` 与测试断言全部对齐；CAA 的 `hcc-adapter` 校验改成 `0.1.5`（**整包升级仍是强绑定**，只热重载 CAA 会被判 `hcc-unavailable`）。
- **GUI 收口**：`GUI_API_VERSION` 从 `0.1.0` 改成 `0.1.5`，这是 0.1.4 统一版本时漏掉的一处。
- 根 `VERSION`、整包 `README` 的版本行与插件表同步到 0.1.5。

验收（本次打包前实跑）：

| 插件 | 测试 | 自检 |
| --- | --- | --- |
| HCC | 72/72 | 24/24 |
| CAA | 238/238 | 42/42 |
| TSD | —（无 run-tests） | 11/11 |
| GUI | `test/run.mjs` 全部通过 | 通过 |
| Octopus | 38/38 | 33/33 |
| Bridge | 74/74 | 38/38 |

本次包内另外附了两份 Word（`docs/`）：`GHW-更新日志-0.1.0-0.1.5.docx`（本文件）与 `Octopus-外部插件接口协议-V0.1.5.docx`（面向人读的协议全文）。面向 AI 的协议仍是 `Octopus/docs/PLUGIN-PROTOCOL.md`，根目录 `八爪鱼接口协议.md` 是它的发布副本。

### 已知问题

1. **宿主 preset 的压缩阈值仍是 0.8**：`compaction-basic.thresholdRatio` 没改，`chars/4` 对中文的低估（1.32–1.81 倍）还在。GHW 现在按窗口比例先归档换会话，属于绕开这个问题，不是把宿主修好了。
2. **`compactNow` 仍是 unavailable**：只在归档不可用时才会走到这条回退路径，不影响正常换代。
3. **换代是长跑机制**：真机上的连续多代、私聊 + 群聊混合负载还没观察完；交接摘要依赖模型，模型不可用时只带空摘要。
4. **没有 0.1.1**：版本号从 0.1.0 直接到 0.1.2，0.1.1 只在插件注记里出现过，从未单独打包。
