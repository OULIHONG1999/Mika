# NSync ⇄ Mika 对接文档

> 本目录存放 NSync 体系的对接设计：**Mika 是 Engram 的行动层，也是表达的主要载体**。
> Mika 原生文档（`README.md`、`README.en.md`、`docs/`）在项目根目录，本目录不覆盖它们。
> 来源：2026-11-08 对话，会话目录 `C:\Users\17569\Doubao\chats\2026-11-08\new-chat`。

---

## 一、清单

| 文档 | 作用 | 与 Mika 的关系 |
|---|---|---|
| `NSync表达自省与载体能力框架_v3.md` | 话语账本（Utterance Ledger）、三层自省、回执契约（reply / read_no_reply / ignored / dismissed / counter_ask）、载体能力注册表、自由度分级 L0–L4 | **Mika 作为 live 载体，需要按此实现"知道自己说过什么 + 收到什么回执"** |
| `NSync情感陪伴需求与验证计划.md` | 说话权三维、六载体矩阵（手机/Mika、通知、手环、桌面端、耳机、嵌入式） | Mika 是矩阵里带宽最高、可追问、可执行的那一档；耳机/手环/嵌入式为设想阶段 |

## 二、Mika 侧需要补的能力（按 v3 推导）

| 能力 | 现状（据 README 与实测） | 需要补的 |
|---|---|---|
| 执行动作（发微信、读群、下单、查航班） | ✅ 已具备，后台虚拟屏执行，付钱前会问 | — |
| 主动开口 | 未设计（只有用户发起） | 需要"开口前经 Judgment 授权、开口后写账本"的流程 |
| 知道自己说过什么 | 无 | Utterance Ledger（v3 §3） |
| 收到回执 | 无 | 回执采集：已读/回复/忽略/关闭/追问 |
| 多形态表达 | 只有对话 + 卡片 | 按载体注册表增加：一行通知、图标态、无文字提示 |
| 人设与语力 | 未定义 | 由 `self_declared.intent/force/expectation` 自行声明，不使用固定口吻模板 |

## 三、需要注意的两条事实（避免重复踩坑）

1. **Mika 的价值在"能动手"，不在"会聊天"。** 陪伴场景里它的独特能力是"说完还能替你做"（把明晚的会推到上午、把外卖下单但先问）。不要把它退化成一个只会回复的聊天框。
2. **Mika 的后台虚拟屏执行会占用前台之外的资源**，主动开口与执行是两种不同成本的动作，账本里应分别记 `speak` 与 `act`。

## 四、接口约定（草案，尚未实现）

| 接口 | 方向 | 用途 |
|---|---|---|
| `GET /api/companion/context` | NSync → Mika | 上下文包（此刻状态 + 连续量 + 关系状态 + 载体可用性） |
| `POST /api/companion/utterance` | Mika → NSync/Engram | 写账本（含 self_declared、载体、原语、表面文本） |
| `POST /api/companion/receipt` | Mika → NSync/Engram | 回执（类型、延迟、用户原文） |
| `POST /engram/observe` | NSync → Engram | 生活事件写入 Observation（对齐 UMP 记忆原子） |

> 上述接口目前均为草案，服务器侧改动受 SSH 未打通阻塞。
