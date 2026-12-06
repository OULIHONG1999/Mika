<div align="center">

<img src="docs/media/logo.png" alt="Mika" width="88" />

# Mika（个人 Fork）

**上游 [wangzan101/Mika](https://github.com/wangzan101/Mika)：一个跑在 Android 手机上的 on-device AI agent——说一句话，它自己在后台虚拟屏上操作 App 和网页把事情做完。**

本仓库是它的 Fork。**应用代码、构建脚本、资源文件全部来自上游，本仓库只新增了 `docs/` 下的设计文档与同步记录**；与上游保持 `git pull --ff-only` 的跟随关系。

</div>

## 本仓库相对上游做了什么

以下对比取自 2026-12-07 的 `gh api repos/wangzan101/Mika/compare/main...OULIHONG1999:main`：

| 项 | 值 |
|---|---|
| 关系 | Fork（`parent` = `wangzan101/Mika`，`source` 同），Apache-2.0 |
| 领先 / 落后 | 领先 3 个提交，落后 1217 个提交（`diverged`） |
| 本仓库 HEAD | `9dd7cf6c`，2026-11-12 |
| 改动范围 | 5 个文件，+830 / −0，**全部在 `docs/` 下，无一行代码改动** |
| 应用版本 | 仍是上游 `app/build.gradle.kts` 里的 `versionName = "0.1.39"`（versionCode 40） |
| 发布物 | 本 Fork 不提供 Releases，也未随仓库发布 APK |

新增的 3 个提交依次是：`002a5a66` 新增 NSync 对接文档（表达自省框架 v3.1、情感陪伴计划）、`83030254` 把 fork 上的 `docs/nsync` 并入同步后的主干、`9dd7cf6c` 新增上游同步记录（2026-11-12，164 commit 至 v0.1.39）并补索引。对应文件：

```text
docs/nsync/README.md                              NSync ⇄ Mika 对接索引（41 行）
docs/nsync/NSync表达自省与载体能力框架_v3.md        话语账本、三层自省、回执契约、载体注册表（378 行）
docs/nsync/NSync情感陪伴需求与验证计划.md           说话权模型、六载体矩阵、多智能体分工（318 行）
docs/dev/upstream-sync.md                         每次从上游同步后的可核对记录（92 行）
docs/dev/README.md                                 +1 行，把 upstream-sync.md 加入索引
```

### 这些文档是什么（不是已实现的功能）

`docs/nsync/` 是**设计草案**，明确标注「尚未实现」：

- **表达自省框架 v3.1**：说前 Intent / 说时 Context / 说后 Outcome 三层自省；话语账本（Utterance Ledger）记录「说过什么」；回执契约五种回应（reply / read_no_reply / ignored / dismissed / counter_ask）；载体能力注册表；自由度分级 L0–L4。
- **情感陪伴需求与验证计划**：说话权三维模型、六载体矩阵（手机/Mika、通知、手环、桌面端、耳机、嵌入式），Mika 被定位为带宽最高、可追问、可执行的一档。
- **接口约定（草案）**：`GET /api/companion/context`、`POST /api/companion/utterance`、`POST /api/companion/receipt`、`POST /engram/observe`，文档中写明服务器侧改动受 SSH 未打通阻塞。

`docs/dev/upstream-sync.md` 是方法论性质的记录：每次同步后写清「拉了什么、能力缺口有没有真补上、自己提的 issue 走到哪」，结论以全仓 grep 和代码为准，不以 release notes 标题为准。

## 上游项目是什么

Mika 在**隐藏的后台虚拟屏**上操作手机：读屏、点按、输入、滚动都不占你正在用的屏幕，小悬浮胶囊里可随时旁看。它不依赖任何 App 的 API，按人看图找按钮的方式工作；同时内置一个桌面级浏览器和每对话一个 Linux 沙箱。

| 能力 | 说明 |
|---|---|
| 操作 App | 读长列表与聊天记录、点按输入、把文字分享进 App；登录、验证码、付款交回用户 |
| 浏览网页 | 内置浏览器保持登录态，读页、下载、上传，遇到拦截页交回用户 |
| 此刻的屏幕 | 双击悬浮胶囊，把当前屏幕发过去问「这条怎么回」 |
| 定时与条件 | 「明早 9 点提醒我」「每周五做这件事」，在原对话里按时执行 |
| 插话与停止 | 任务进行中可继续说，长按可撤回尚未被处理的一句；停止后交代做到哪，「继续」接着做 |
| 文件与计算 | 每对话一个 Linux 沙箱，跑 Python / Node / shell（仅 arm64） |
| 从电脑使用 | CLI + Skill 或 MCP，把任务交给手机上的 Mika |

默认是 **Ask 模式**（只在花钱的那一步问），可切 **Autonomous 模式**。模型服务商由用户自带 Key 或账号登录，**没有 Mika 服务器**，数据只发给你配置的服务商。

## 架构与模块

两个 Gradle 模块（`settings.gradle.kts`）：

- **`:core`** — 纯 Kotlin/JVM，不依赖 Android。主循环、工具、能力中平台无关的部分、上下文与压缩、核查、记忆、知识、触发器、运行记录都在这里，可在桌面上用单测 + 假模型跑。提示词与内置知识/技能是它的资源。
- **`:app`** — Android 宿主。Compose 界面、前台服务、虚拟屏、无障碍、WebView、沙箱、文件存储，以及 `:core` 各接口的 Android 实现（AIDL、`cpp/mikarun`、`jniLibs/arm64-v8a`）。

另有独立的 Go 网关 `tools/relay/`（可选，用于单用户单设备的公网远程 CLI/MCP，不进 APK）。

```text
core/src/main/kotlin/com/wangzan101/mika/core/
  agent/      主循环 AgentLoop 及 ModelCaller、TurnPolicy、StopRules、BatchRunner、IntentGate
  action/     唯一执行入口 ActionExecutor、审批策略、对外动作节奏
  cap/        能力（phone / web / sandbox / mcp 客户端），能力之间互不引用
  tool/       工具引擎 ToolDispatcher、AgentTool、分组展开、SubActions
  uistate/    读屏状态与等待条件
  run/        Run / RunInbox / Outbox / Channel 契约
  memory/  knowledge/  skills/  verify/  eval/  model/  search/  usage/  trace/ …
  resources/  prompts/{system,roles,tools,entries,capabilities,feedback}
              knowledge/apps(29) knowledge/sites(24) skills/(6 组)
app/src/main/java/com/wangzan101/mika/
  ui/  chat/  capsule/     Compose 界面、对话、悬浮胶囊
  task/                    TaskService、TaskCenter、排队、恢复、定时
  cap/{phone,web,sandbox,root}/  能力的 Android 实现
  browser/  wechat/  calls/  terminal/  voice/  mcp/  takeover/  selfcheck/  settings/ …
  cpp/mikarun/            沙箱启动器（超时、断网、伪终端）
  assets/runtime/         rootfs.tar.xz（Alpine 最小根文件系统 + Python/Node）
tools/{mika,relay,sandbox,i18n,mika-feishu}/   Python CLI、Go 网关、沙箱构建、翻译、飞书连接器
eval/tasks/                                    真机评测题库（128 个 JSON）
openspec/changes/                              两个变更提案（computer-link-port、fix-361-user-ca-trust）
docs/                                          用户文档 + docs/dev/ + docs/nsync/（本 Fork 新增）
```

包依赖方向有测试守着：`PackageDependencyTest` 检查「能力依赖核心、核心不引用能力、能力之间互不引用」，只有装配层 `core/assembly/` 同时认识多种能力。

## 构建

依赖 Java 17（`jvmToolchain(17)`）、Android SDK `compileSdk 36`；`minSdk 30`（Android 11）、`targetSdk 35`；AGP 8.7.3、Kotlin 2.1.20、Compose BOM 2024.12.01。

```bash
# 单元测试（纯 JVM，不需要设备）
./gradlew :core:test

# 打包调试 APK（验证 rootfs、jniLibs 旧式解压、AIDL、Compose 的完整路径）
./gradlew :app:assembleDebug

# 真机测试用：并排安装、包名加 .dev 后缀，保留原数据
./gradlew :app:assembleDebug -PdevInstall

# 跨语言契约与集成测试（需额外工具链）
./gradlew :core:cliTest                        # Python 3.10+，真实 CLI 子进程
./gradlew :core:relayTest                      # Go，先 go build 出网关再跑全链路

# 重新生成 README 中 generated 标记之间的清单
./gradlew updateReadme

# 重建沙箱运行环境（按 tools/sandbox/runtime/sources.lock 校验后拼 rootfs）
python3 tools/sandbox/build-runtime.py
```

CI（`.github/workflows/ci.yml`）在 ubuntu-latest 上跑四个作业：`core`（`:core:test`）、`cli`（`:core:cliTest` + `tools/i18n` 的 Python 单测与译文检查）、`app`（`:app:testDebugUnitTest :app:assembleDebug :app:compileDebugAndroidTestKotlin`）、`relay`（`:core:relayTest`）。**只有 CI，发布仍是手工流程**。

注意：`splits` 只在构建 perf/release 时对 arm64-v8a 出小包（`app-universal-*`、`app-arm64-v8a-*`）；另有 `:app:assemblePerf`（不可调试、可被性能工具采样）与 `:app:assembleLogs`（可 `adb run-as`、首次启动即记 Trace）。沙箱原生程序只有 arm64 版本，其他架构仍可安装但显示「此设备不支持沙箱」。

## 配置项

| 项 | 位置 / 默认值 |
|---|---|
| Gradle JVM 参数 | `gradle.properties`：`-Xmx2g`，UTF-8 |
| 测试后不卸载 APK | `android.injected.androidTest.leaveApksInstalledAfterRun=true`（卸载会丢无线调试配对与无障碍授权） |
| `-PdevInstall` | debug 包加 `.dev` 后缀、名称变 Mika Dev |
| `-PupdateSnapshots` | 重新生成循环消息序列与提示词表面的金样 |
| `-PmikaPython` | CLI 测试用的解释器，默认 `python3` |
| `-Ptimeout` / `-Pmodel` / `-Pkeep` | `:core:chatgptSignInCheck` 的参数 |
| 每任务步数上限 | 设置 › 任务运行 › 步数上限（1–500，0 为不限制，默认不设） |
| 做事方式 | 全局开关，默认询问（Ask），值存 `ApprovalStore` 的 JSON |
| 电脑连接端口 | `McpSettings.port`，1024–65535，默认 8765 |

## 已知限制 / 待办

- **本 Fork 没有任何本地功能改动**：`docs/nsync/` 的四项接口与话语账本都属于草案，Mika 侧尚无「主动开口」「知道自己说过什么」「收集回执」的实现。
- **落后上游**：本仓库停在 v0.1.39 阶段的代码（`0c9e27d1` 之上加文档提交），上游 2026-12-06 已发到 v0.1.55，差 1217 个提交。要构建的话，建议先按 `docs/dev/upstream-sync.md` 的方式 `git pull --ff-only` 再编译。
- 据 `upstream-sync.md` 的实测记录（2026-11-12 快照）：全仓没有 `NotificationListenerService`，事件驱动缺失；长步骤进度指标（`progress_metric`）未实现；`GuideRecommender` 只在开工时匹配一次。这些是上游的状态，不是本 Fork 的改动。
- 上游 `TaskRun` 里 `reviewFinalAnswer = false`，`Grounding` / `Verifier` 未启用，回答都记为「未核实」（见 `docs/dev/roadmap.md`）。
- 从本 Fork 构建的 APK **不是官方包**：上游的更新检查只认 `wangzan101/Mika` 的 Releases，自行构建的包与官方签名/更新通道不一致。
- `README.en.md` 只有一行占位（英文说明已并入 `README.md`），这是上游遗留状态。

## 许可证

[Apache-2.0](LICENSE) · [NOTICE](NOTICE) · [第三方组件清单](licenses/THIRD_PARTY_NOTICES.md)。沙箱以子进程方式运行 GPL/LGPL 组件（PRoot、talloc），未链接进 APK，来源与源码发布方式见 `tools/sandbox/README.md`。

## 相关仓库

- 上游：[wangzan101/Mika](https://github.com/wangzan101/Mika)（本文档与代码的来源，问题的正确归属地）
