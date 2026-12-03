# 智能纪要：Project Progress Discussion 2026年12月2日

> **Bank Guarantee（银行保函）系统开发 · 每日站会**
> 2026-12-02 13:53–14:48（GMT+08，约 55 分钟）· 天津滨海新区泰达街道信环北街35号 渣打科营中心

| 项目 | 内容 |
| --- | --- |
| 会议时间 | 2026年12月2日（周三）13:53 – 14:48 GMT+08 |
| 会议地点 | 天津市滨海新区泰达街道信环北街35号 渣打科营中心 |
| 会议主题 | Project Progress Discussion（Bank Guarantee 保函系统开发进展） |
| 记录来源 | `智能纪要：Project_Progress_Discussion_2026年12月2日.pdf`（「纪要」标签页） |
| 配套文件 | `..._对话全文.md`（原始记录 Markdown）、`..._原始记录.txt`（纯文本） |

> [!NOTE]
> **本文件是 Copilot / 纯文本阅读器友好版**（由 `..._总结.md` 转换而来）
> - 已移除**全部图片引用**与**全部 Mermaid 代码块**：本文件不依赖任何外部图片，也不含围栏代码块。
> - 原文件中的 1 张信息图、1 张示意图、6 张流程图，已**逐项等价转换成 Markdown 原生的表格、
>   编号步骤与缩进树**，文字内容与逻辑拓扑完整保留，未做删减。
> - 章节顺序、原文转写、金句原文均与 `..._总结.md` 一致，可单独投喂给 Copilot。
> - 供人阅读、带图的版本仍为 `..._总结.md`，两者内容等价。
> - 名称更正（用户提供，2026-12-03）：转写中的 `Josie` 统一更正为 `JonC`，`Yisen` 统一更正为 `Ethan`。以下为**已废弃的旧名**，正文不再使用；本套全部文本文件已同步。**全组仅一位 Ethan，文中所有 `Ethan` 均指同一人。** 术语代码 `CSG` 更正为 `CHG`（charge 的缩写），旧代码已废弃，已同步。 系统名统一为 `S2BNG`（旧写法 `S2B&G` 及转写中的多种 ASR 拆写已废弃）；人工通道缩写 `OTC` = Over The Counter，柜台提交。 系统名 **iDove**（单证/影像系统）：转写中的 `idow` / `Ida` / `IDA`，以及本导读曾推测的 `iDOC`，均为误写或推测写法，正文已统一，旧写法已废弃。


> [!IMPORTANT]
> **阅读提示**
> 第一至四章为 PDF「纪要」页的**忠实转换**，可逐句对照原文，未增删观点。
> 第五章「补充解析」是我依据原文对话另行整理的**导读性内容**（术语表、结构化流程说明、矛盾点标注），
> 原文没有的部分均已标明「整理补充」，请勿当作会议原话引用。

---

## 一、总结

### 1.0 会议总览（原图已完整文字化）

原 PDF 第 2 页嵌有一张 AI 生成的图形化总览看板。为满足纯文本阅读器的限制，此处不嵌入图片，
改为把原图的全部文字内容等价转写为下列表格与列表（正文 1.1–1.4 亦有对应表述）。

**原图（AI 生成的「R12 Development Progress」看板）完整文字化如下。**
原图中的每条结论、每个表格单元格、每张卡片文字都保留在下面，可逐项对照。

**A. Core Conclusions（图上顶部三条核心结论，原文）**

1. Dev12 environment development must strictly distinguish real UI registration data from gateway stub data; Mock business data is prohibited, only gateway requests can use local stub responses.
2. Friday's demo will cover the normal charge calculation flow and the currency mismatch exception flow; the testing team needs to coordinate preparation of Dev12 demo scenarios in advance.
3. All UI and backend development must strictly align with ILC environment schema and validation rules; only functions explicitly marked in the BRD can be modified.

（中文对应已列在下方「图上『Core Conclusions / 三项核心结论』」一节。）

**B. R12 Development Progress（图右侧表格，逐单元格转写）**

| Module | Current Progress | Next Plan | Key Constraint |
| --- | --- | --- | --- |
| Charges Story | Document save bug fixed, UI charge tape completed | Fix JonC's PR review issues and ping her | Save function works normally |
| AML Compliance | Full workflow tested locally with different parameters | Organize and commit changes, fix product module data setup if time allows | Gateway must be stubbed locally; data registration must use real UI flow |
| Party Screen | Label adjustment in progress, military and country replacement being built | Complete schema value sync with ILC by EOD | No BVE property missing fix confirmed yet |
| Multiplier | Demo code deployed to Dev12 | Fix Sunio and Cindy's feedback, Contact Cindy for prioritization | Cindy is on leave until early next year, Sunny can provide support |
| Journal Display | Switched from mock data to real backend API | Run E2 test for Friday demo from registration to journal | Process journal logic needs offline clarification |

**C. 左侧三张卡片（逐行转写；原图部分句子本身不完整，按原样保留，未补写）**

1. **Charges & Compliance Work**
   - Charges requires PR review fixes, compliance verified locally
     - Charges related development has completed issues and provide feedback today
     - AML compliance module has completed
2. **Parties & Exception UI**
   - Complete Party screen labels and ILC sync today
     - Exception UI blocking issue: no labels
     - Must ensure all Party screen schema values match available yet
3. **Journal & Demo Preparation**
   - Journal connected to real backend, E2 tests today
     - Journal display switched from Mock data to
     - Will prepare E2 tests for and currency mismatch exception flow

> 原图标注 `AI generated`，即图形化摘要；正文 1.1–1.4 已覆盖相同信息，上表为原图的逐字备份。

**图上「Core Conclusions / 三项核心结论」：**

- Dev 12 环境的开发必须严格区分「真实 UI 登记数据」与「网关 stub 数据」；禁止使用 mock 业务数据，只有网关请求可以走本地 stub 响应。
- 周五演示将覆盖正常费用计算流程与币种不匹配的异常流程；测试团队需提前协调 Dev 12 的演示场景。
- 所有前后端开发都必须与 ILC 环境在 schema 与校验规则上严格对齐；只有 BRD 中明确写明的功能才允许修改。

### 1.1 工作进展同步（Work Progress Updates）

#### Charges Module Development（费用模块）

- **PR 评审与缺陷修复**：已完成 2 个 PR 的评审，修复了 DOC 保存相关缺陷；将处理 JonC 提出的评审意见，完成后通知 JonC。
- **演示准备**：Ethan 已完成 charge tape 的 UI 部分，支持正常的费用保存功能。

#### Compliance Module Development（合规模块）

- **本地实现**：已完成合规模块中 AML 相关功能的本地实现；使用不同参数对完整合规流程 UI 做了测试，所有功能在本地运行正常。
- **后续任务**：今天会整理并提交代码变更；如时间允许，将修复 Sunil 提供的 product 模块数据初始化问题。

#### Exceptions Module Development（异常模块）

- **当前进展**：仍在处理 blocker 1 的集成测试；正在调整 party screen 的 label，包括国家下拉查询与 big code 搜索。
- **UI 状态**：异常模块 UI 已部署到 Dev 12；当前没有异常数据，但对演示展示已足够。

#### Multiplier Module Development（乘数模块）

- **演示准备**：昨日的演示内容已部署到 Dev 12；将修复 Sunio 与 Cindy 的反馈，并联系 Cindy 优先排定反馈优先级以配合周五演示。
- **场景搭建**：将与团队一起在 Dev 12 搭建周五演示所需的 ISSU 业务场景。

#### Journal Module Development（分录模块）

- **UI 更新**：已将 journal 展示从 mock 数据替换为真实后端 API 调用，支持列表与明细视图。
- **E2 测试准备**：将开展端到端测试，覆盖从登记（registration）到 charge 再到 journal 的完整链路，为周四/周五演示做准备。

### 1.2 开发规范澄清（Development Specification Clarification）

#### Dev 12 环境规则

- **数据登记规则**：所有登记数据必须走正常 UI 流程，不允许 mock 数据；发现任何 broken 问题必须修复。
- **网关处理规则**：Dev 12 网关目前不支持 AML screening 请求，必须在本地运行 stub 响应用于测试，而不是 mock 网关数据。

#### 代码拷贝要求

- **一致性规则**：所有从 ILC 拷贝的代码，在 UI、后端、表结构（table schema）与校验上必须与 ILC 完全一致；只允许 BRD 中明确规定的改动。
- **Issuance 模块调整**：issuance 只有 general screen 与 guarantee details screen 两处有变更，其余功能与 ILC 保持一致。

#### 规范结构示意（原文配图 → 缩进树重绘）

原 PDF 第 4 页的示意图是一棵「开发规范」两层结构树，内容与上文一致。为便于纯文本阅读器解析，
下面用等价的**缩进树 / 编号列表**重绘同一结构（不依赖图片，也不使用图表代码块）。

**图示等价文字版（总纲 → 两大分支 → 各自规则，缩进层级即原图树形结构）：**

- **总纲：Official Development Specifications** —— Dev 12 环境与 ILC 代码迁移规则
  - **分支 A：Dev 12 Environment Rules（环境规则）**
    1. **Registration Data Rule（登记数据规则）**
       - 所有登记数据必须走正常 UI 流程
       - 禁止 mock 登记数据
       - 任何 broken 问题必须立即修复
    2. **Gateway Handling Rule（网关处理规则）**
       - Dev 12 网关暂不支持 AML screening 请求
       - 本地运行 stub 响应用于测试
       - 不得 mock 网关数据
  - **分支 B：ILC Code Copy Requirements（代码拷贝要求）**
    1. **Consistency Rule（一致性规则）**
       - 拷贝代码须与 ILC 完全一致：UI / 后端 / 表结构 / 校验
       - 仅 BRD 明确规定的改动允许存在
    2. **Issuance Module Adjustment（Issuance 模块调整）**
       - 仅 general screen 有小改动
       - LC detail screen 由 guarantee details 完全替换
       - 其余功能与 ILC 保持一致

### 1.3 业务流程说明（Business Process Explanation）

#### Process Journal 定义

- **系统生成分录**：process journal 包含系统产生的全部会计分录，例如费用分录（charge entries）、或有分录（contingent entries），既包括自动生成也包括手工录入的费用分录。
- **Request Journal 用途**：request journal 用于人工干预类分录（override），绝大多数场景下不会用到。

#### Charge 计算流程

- **API 触发规则**：charge inquiry 与 compute API 只有在数据录入完成并经 maker-checker 校验之后才触发，**不在 registration 阶段触发**。
- **CPM 集成**：系统先调用 CPM 做定价询价，再触发 compute API 取得精确费用金额，金额记录在 charge 屏并生成会计分录。

#### FX 换汇流程

- **汇率触发时点**：与 S2BX 的汇率询价及确认都在 **Block 4** 完成，不在 Block 1 的费用计算中完成。
- **自动换汇**：若费用币种与客户账户币种不同，系统自动触发换汇，无需用户干预。

### 1.4 后续行动安排（Follow-up Action Arrangements）

- **Party Screen 标签任务**：确保 party screen 所有 label 的 schema 取值与 ILC 环境完全一致，今天下班前完成对齐。
- **周五演示支持**
  - **测试协同**：与测试团队对接，确保周五前他们能顺畅使用 UI 走完演示流程。
  - **演示内容**：最小演示内容包含 registration、data input、基础校验，以及基于金额计算生成的或有分录（contingent entry）。
  - **BVE 属性问题**：主分支缺失 BVE 属性的 hot fix 将单独评审，确认是否为有效方案。

---

## 二、智能章节

### 00:06 Partial Work Sync Meeting on Charges Story and Related Tasks

会议开场，录音开始，并说明 Cindy 已休假至明年。Ethan 汇报仍在处理 charges story：已评审 2 个 PR，
修复 DOC 保存缺陷使保存恢复正常；今天会处理 JonC 提出的评审问题后通知 JonC，之后转做非队列内 story。
他也确认 charge tape 的 UI 部分已完成，charge 保存功能运行正常。

### 02:08 AML Compliance Module Development Progress and Dev12 Environment Related Discussion

本节说明 Speaker 4 已完成合规模块 AML 功能的本地实现与完整 UI 流程测试，计划提交变更并修复 Sunil 的
product 模块数据初始化问题。团队澄清 Dev 12 环境规则：登记数据走真实 UI 流程，只有网关使用 stub 响应
而非 mock，因为 Dev 12 网关尚未就绪。Speaker 4 还提出主分支缺失 BVE 属性的问题，稍后将展示其本地
hot fix 征求建议。

### 08:29 Discussion on Task Progress and Exception UI Deployment Arrangement

本节涵盖多项工作进展与安排：Speaker 5 表示尚未找到合适方式完成 Blocker 1 异常的集成测试，目前在处理
parties labels、军相关功能与国家替换任务，并提到现有页面顶部 big code 搜索功能待后续讨论。Speaker 6 要求
他确保 party screen 所有 label 名称的 schema 取值与 ILC 环境完全对齐，今天下班前完成比对并向其确认结果。
Speaker 2 讨论异常 UI 部署：确认 UI 是否已进入 Dev 12，即便没有真实异常数据，现有 UI 也能帮助测试团队
做出更好的演示，他稍后会跟进相关人员。

### 11:11 Multiplier Module Related Work Progress and Demo Preparation Discussion

本节聚焦 multiplier 相关工作：Speaker 5 正在把演示部署到 Dev 12，并修复 Sunio 与 Cindy 的反馈以配合
周五演示。由于 Cindy 休假至明年初，相关询问将转给 Sunny。团队将为测试团队搭建所需的 ISS 场景以保障周五
演示顺利进行，并确认 UI、后端 schema 等与 ILC 保持一致，除非 BRD 另有说明。

### 14:56 Discussion on Journal UI Development Progress and Related System Workflows

本节涉及 Sprint 25 的调整：将 UI 任务从 Sprint 24、25 移入 Sprint 24。journal 展示 UI 现已使用真实后端
数据展示列表与明细，process journal 逻辑仍待后续讨论。团队同时澄清了 Process Journal 的定义、通过 CPM
的系统费用计算流程，以及完整的端到端交易处理流程，包括自动登记、block 执行、异常处理，以及人工提交场景下的
OCR 数据抽取。

### 26:46 Manual Processing Workflow and LC System Migration Requirements for Guarantee & SBLC Business

本章说明由于所需集成仍在推进中（已告知 Johnson），过渡方案采用人工登记与数据录入：maker 录入 general、
guarantee party、guarantee 以及 SBLC 明细，提交给 checker 校验。校验通过后系统自动执行 Block 1 生成相关
费用与分录；任何校验失败都会转入 maker 的异常队列。同时要求完整拷贝所有 LC 相关代码，UI、后端、表结构等
不得有缺口，只有两个屏（general screen 与用于 guarantee details 的 LC detail 替换屏）按要求修改，其余保持不变。

### 30:08 Discussion on E2E Charge Testing Process and Demo Preparation

本节聚焦端到端 charge 与 journal 流程的 E2 测试准备，澄清了完整的费用处理逻辑，涵盖 CPM 定价/计算 API、
Block 4 中通过 S2BX 的换汇、正确的触发时点（charge API 仅在 Block 1 数据录入完成后激活），并对齐了
周四/周五演示的假设与 journal 展示规则。

---

## 三、关键决策

### 关键决策：party screen 标签对齐，当日完成并回传确认

**问题**：party screen 的 label 名称需要与 ILC 环境中的取值完全同步。

**讨论方案**：

- Speaker 6 要求 party screen 负责人确保所有 party screen label 名称的 schema 取值与 ILC 环境完全一致。
- Speaker 6 提议当日完成对齐工作并发送确认。

**决策依据**：party screen 标签与 ILC 环境对齐是后续开发与测试工作的必要前提。

### 其他决定

| 序号 | 决定 | 责任人 / 时间 |
| --- | --- | --- |
| a | 检查并修复 JonC 提出的评审问题，当日通知 JonC | Speaker 3 |
| b | 整理并将已实现的 AML 合规模块变更提交到 Dev 12 | Speaker 4，当日 |
| c | 异常模块 UI 部分部署到 Dev 12，用于周五演示 | — |
| d | multiplier 相关业务场景部署到 Dev 12，支持测试团队周五演示 | — |

---

## 四、金句时刻

> 「So we have to mock their response according to our difference test case and test scenarios.」
>
> —— 清晰点明 Dev 12 网关当前的测试环境约束与对应解法，指导后续测试安排。

> 「And please ensure that, it is on exactly on as is basis. Wherever we have stated in BRD or in the
> feature document that, what is the change in any UI or any functionality that we have incorporated?
> Only that change you can need to be there.」
>
> —— 为从 ILC 迁移代码设定了明确的开发标准，避免不必要的改动，确保与既有成熟系统的一致性。

> 「If there is any exception. It will move the deal into the exception queue.」
>
> —— 点明系统异常处理机制的核心逻辑，是后续流程开发的关键规则。

---

## 五、补充解析：charge 与 journal 业务逻辑导读

> **整理补充（非会议原文）**。以下根据原始对话（`..._对话全文.md`）中 Speaker 6 的讲解整理，
> 目的是让不熟悉保函业务的读者能读懂上面的纪要。凡涉及原文表述不清或前后矛盾处，均单独标注。

### 5.1 先建立一张术语表

| 术语 | 全称 / 含义 | 在本文中的角色 |
| --- | --- | --- |
| **BG** | Bank Guarantee，银行保函 | 本次系统建设的业务对象 |
| **SBLC** | Standby Letter of Credit，备用信用证 | 与保函同类、共用流程的另一产品 |
| **ILC** | Import Letter of Credit，进口信用证 | 已有成熟系统，本次「照抄」的基准 |
| **CPM** | 定价系统（Charge/Pricing Management） | 提供定价询价与费用计算 |
| **S2BX** | 资金部/外汇交易系统 | 提供换汇汇率（RFQ + 确认） |
| **S2BNG** | 上游业务系统（标准名；转写中曾有多种拆写，已统一） | 保函数据的来源（自动登记通道） |
| **OTC** | Over The Counter，柜台提交 | 人工登记通道：客户临柜递交纸质申请，Trade Ops 人工登记后扫描单据 |
| **iDove** | 单证/影像系统（OCR 承接系统） | OTC 通道里承接扫描单据、执行 OCR 抽取与置信度评分，再写入 Trade Express |
| **Block 1–4** | 交易处理的四个执行块 | 校验、计提、审批、过账分段执行 |
| **Maker / Checker** | 经办 / 复核 | 双人复核机制，任何入账动作都在其后 |
| **Process Journal** | 流程分录 | 系统自动生成的全部会计分录 |
| **Request Journal** | 请求分录 | 人工 override 才用，多数场景为空 |
| **CHG** | charge 的缩写（费用类型代码） | charge 屏中该笔费用的类型标识 |
| **MT760** | SWIFT 保函开立报文 | 走 SWIFT 交付时触发 SWIFT 费用 |
| **BVE** | 交易属性字段（主分支缺失） | 阻塞 parties 模块数据初始化的缺陷 |
| **Dev 12** | 第 12 版开发环境 | 本周五演示所用环境 |

### 5.2 Charge 是怎么算出来、怎么记进账的

核心要点只有一个：**费用不是登记时算的，是「数据录完 + 复核通过」后才算的。**
登记（registration）只是建了个壳，此时 charge 屏是空的——这正是演示时出现「register 之后 CPM 没被调用」
那段对话的原因。

**图示等价文字版：编号步骤 1–18（含 10a/10b、17a/17b 分支条目），共 3 个判断分支。**

| 步骤 | 环节 | 说明 |
| --- | --- | --- |
| 1 | Maker 录入数据 | general / guarantee party / guarantee 与 SBLC 明细 |
| 2 | Maker 提交 | — |
| 3 | Checker 校验 | 此刻不产生任何 charge entry 或普通分录 |
| 4 | 判断：Block 1 校验是否通过 | 见下方「分支 1」 |
| 5 | 交易转入 Maker Exception 队列 | 仅校验失败时发生 |
| 6 | Maker 修正 → Checker 复核确认 | 之后回到步骤 4 重新校验 |
| 7 | 按 param table 确定本产品 / 本步骤应收取的 charge code | 校验通过后 |
| 8 | API ① Pricing Inquiry → CPM | 发起定价询价 |
| 9 | 判断：该客户是否存在专属定价 | 见下方「分支 2」 |
| 10a | 返回 special pricing 专属价 | 分支 2「是」 |
| 10b | 返回 standard pricing 标准价 | 分支 2「否」 |
| 11 | 定价写入后端表 | 部分字段不在 UI 展示，供 MIS 与通知书使用；10a / 10b 均汇入此步 |
| 12 | API ② Charge Compute → CPM | — |
| 13 | 返回精确金额 | 例：BG commission USD 750 |
| 14 | 金额记入 Charge 屏 | charge code + 金额 + 币种 |
| 15 | General 屏生成会计分录 | — |
| 16 | 判断：费用币种 = 客户账户币种 | 见下方「分支 3」 |
| 17a | 借：客户账户（如 USD 账户）；贷：Fee Income 手续费收入 | 分支 3「是」 |
| 17b | 触发换汇（转 5.3 FX 流程） | 分支 3「否」 |
| 18 | Core Banking 页签同步汇总对外借记金额 | 承接 17a |

**分支规则（保证流程拓扑不丢）：**

1. **分支 1（步骤 4）**：Block 1 校验通过 → 直接进步骤 7；校验失败 → 步骤 5 → 步骤 6 → **回到步骤 4** 重新校验。
2. **分支 2（步骤 9）**：存在客户专属定价 → 步骤 10a；不存在 → 步骤 10b；两条都汇入步骤 11。
3. **分支 3（步骤 16）**：币种相同 → 步骤 17a → 步骤 18；币种不同 → 步骤 17b，转入 5.3 的 FX 流程。

**两个 API 的分工**（原文 19:05–20:00 段，容易混淆）：

| | Pricing Inquiry（询价） | Charge Compute（计算） |
| --- | --- | --- |
| 返回什么 | 定价**规则**，如「BG 佣金 1%/年，最低 100 美元，最高 1000 美元」 | **精确金额**，如「USD 750」 |
| 数据落点 | 后端定价表（部分不上 UI，供 MIS/通知书） | Charge 屏 |
| 用途 | 让前端/后端知道怎么算 | 直接生成会计分录 |

**扣款账户怎么定**（原文 35:00 段，三级回退）：
1. 交易级指令——上游推来的 account instruction（在 account instruction 屏）；
2. 否则取客户默认设置（customer default setup）；
3. 再否则取客户偏好中的默认币种（client preference / default preference）。

**费用还有三类属性**（原文 31:30 段），决定它什么时候、按什么方式入账：
- **回收时点**：upfront（前置收取）／later stage（后续收取）／periodic（按期收取）；
- **计提摊销**：risk based charge（风险型，需摊销）／non risk based charge（非风险型）；
- **交付条件**：SWIFT 交付触发 SWIFT 费用（MT760）、courier 交付触发快递费——**这部分逻辑尚未开发**，
  charge BRD 仍在编写中，所以本周演示只覆盖默认（bank guarantee commission）费用。

### 5.3 FX 换汇：为什么纪要特意强调「在 Block 4」

这是原文中一处**明显的自相矛盾**，值得警惕（以下括号内为原文要点转述，非逐字引用）：

- 36:07–37:13 段，Speaker 6 先说：S2BX 的触发也发生在 Block 1，作为整个流程完成的一部分；
- 38:39 段，他随即自我修正：这一切（汇率触发等）都发生在 Block 4，**不是** Block 1；Block 1 只是拿到费用、
  记录费用，真正对 S2BX 的触发只在 Block 4。

纪要正文采用的是**后者**（Block 4）。从业务逻辑看也更自洽：Block 4 才是对外询价与过账的环节。
我的理解（属推断，需向业务确认）是：Block 1 记账时用的是**暂定汇率**，Block 4 才向 S2BX 正式询价并确认，
若汇率变动则重算分录。

**图示等价文字版：按时间顺序的消息序列。**

| 序号 | 时机 | 发起方 | 接收方 | 动作 / 内容 | 结果 |
| --- | --- | --- | --- | --- | --- |
| 前置 | Block 1 | Trade Express | 自身 | 仅记录 charge 与暂定汇率 | **不对外询价** |
| 前置 | Block 4 开始 | Trade Express | 自身 | 开始对外询价与过账 | — |
| 1 | Block 4 | Trade Express | S2BX（资金部） | ① RFQ（Request for Quote）询价 | — |
| 2 | Block 4 | S2BX | Trade Express | 返回临时汇率 provisional | 例：USD/SGD = 1.30 |
| 3 | Block 4 | Trade Express | 自身 | 落库 | 记录汇率 1.30、合约号，并标记「S2BX 汇率」而非合约汇率 |
| 4 | Block 4 | Trade Express | S2BX | ② 汇率确认 API | — |
| 5 | Block 4 | S2BX | Trade Express | 返回确认结果 | 汇率可能变动，如 1.29 / 1.31 |
| 6 | Block 4（条件） | Trade Express | 自身 | 若步骤 5 的汇率与步骤 2 不同，则**重新计算会计分录** | — |
| 7 | 全程 | — | — | 自动执行 | 用户无感知，无需告知客户 |

> 条件分支：仅当「确认汇率 ≠ 临时汇率」时执行步骤 6；否则跳过。

> [!WARNING]
> **原文矛盾点，建议复核**：Block 1 是否持有暂定汇率、RFQ 究竟落在 Block 1 还是 Block 4，
> 原文两种说法并存。若这部分要写进开发或测试用例，请先与 Speaker 6（业务流程讲解人）确认。

### 5.4 Block 1→4 与异常队列

原文 21:53–24:08 段描述了目标态的自动流程，同时也交代了当前过渡态（人工）的差异。两者主干相同，
差别只在「谁来做数据录入与校验」。

**图示等价文字版：主干 6 步 + 2 条异常回环。**

| 步骤 | 环节 | 说明 |
| --- | --- | --- |
| 1 | 自动登记 | 上游 S2BNG / Domain API 推入数据 |
| 2 | Block 1 | 系统自动填充并校验（无 maker/checker 之分） |
| 3 | Block 2 | 含 AM 审批 / sanction 审批 |
| 4 | Block 3 | — |
| 5 | Block 4 | EBBs / LTP / S2BX 询价 → 记账 → 逐笔过账 |
| 6 | 交易完成 | — |

**主干推进规则：** 步骤 1 → 步骤 2；步骤 2 通过（生成 charge entry / contingent entry / process journal）→ 步骤 3；步骤 3 收到审批回执后自动推进 → 步骤 4 → 步骤 5 → 步骤 6。

**两条异常回环：**

1. **Block 1 校验失败**：步骤 2 → Maker 异常队列（人工修正数据）→ Checker 异常复核 → 确认后系统重跑，**回到步骤 2**。
2. **Block 2 审批未回或失败**：步骤 3 → 异常队列 → **回到步骤 3**。

**Block 4 的三件事**（原文 39:35 段）：EBBs、LTP、S2BX，顺序都是「先 inquiry 询价，再据询价完成会计分录，
最后逐笔 posting 过账」。

**当前过渡态**（原文 27:12 段，因上游集成未完成，Johnson 已知悉）：maker 人工录入 general、guarantee party、
guarantee 与 SBLC 明细 → checker 校验 → 系统自动跑 Block 1 并生成 charge、分录、journal →
若校验失败则退回 maker 异常队列。

### 5.5 两条登记通道：为什么现在只能人工

两条通道的正式名称：**通道一 = S2BNG 自动登记**（上游系统推送数据），**通道二 = OTC（Over The Counter）/ 邮件人工提交**（当前过渡态）。

**图示等价文字版：两条并列的登记通道，各自为有序步骤。**

**通道一：自动（目标态，集成中）**

1. 上游 S2BNG 推送数据
2. 系统自动登记，Domain API 自动填充数据
3. 自动执行 Block 1–4

**通道二：OTC / 邮件人工提交（当前过渡态）**

1. OTC（Over The Counter，柜台）纸质申请 / 邮件提交
2. Trade Ops 人工登记
3. 单证扫描
4. 送入 iDove（单证/影像系统）
5. OCR 抽取保函申请书等数据
6. **判断：OCR 置信度评分**
   - 置信度高 → 步骤 7
   - 置信度低 → 步骤 6a：Trade Ops Digitizer 人工复核 → 步骤 7
7. 自动写入 Trade Express 交易
8. 执行 Block 1–4，若任一环节失败则进入异常队列

> [!NOTE]
> **系统名已确认**：OCR 之后那个中间系统是 **iDove**（单证/影像系统）。转写中先后出现的
> `idow`、`Ida`、`IDA`，以及本导读曾推测的 `iDOC`，均为该系统的误写或推测写法；正文已统一为
> `iDove`，旧写法已废弃。

### 5.6 Journal 到底分几种

这是会上让演示者当场说「I'm confused」的那个点，其实只有两类：

**图示等价文字版（缩进树，层级即原图分支）：**

- **Journal 分录**
  - **Process Journal（流程分录）**
    - 定义：系统自动产生的全部分录
    - charge entry 费用分录（含自动生成 + 手工录入的 charge）
    - contingent entry 或有分录（基于担保负债由系统自行计提）
    - asset / liability entry 资产类、负债类分录
  - **Request Journal（请求分录）**
    - 定义：人工干预 / override 产生的分录
    - 绝大多数场景为空（原文：约 99%）
    - 手工 charge entry 也从这里走，在异常处理环节由 maker 录入

**一句话记住**：凡系统自己算出来的账 → Process Journal；凡人要插手改账 → Request Journal。
演示中在 charge 屏看到 charge type 为 `CHG` 的那几条，就是 Process Journal；而 Core Banking 页签里
是「发给核心系统的借贷记汇总」，不是独立的一类 journal。

### 5.7 代码迁移的硬约束（这条最容易踩坑）

原文 28:16–29:51 段反复强调，可以浓缩为三句话：

1. **整体照抄，不允许「只抄一半」**——UI、后端、表结构、校验，任一环节有缺口就会出问题；
2. **唯一允许的差异是 BRD/功能文档里写明的改动**，其余必须与 ILC 完全一致（on as-is basis）；
3. **issuance 只改两个屏**：general screen（小改）＋ guarantee details（完全替换原来的 LC detail 屏）。

### 5.8 演示口径与已知缺口

原文 45:20–48:15 段显示，演示存在一个**心照不宣的假设**：真实流程要求先完成数据录入才能触发 Block 1 的
费用计算，但上游集成未就绪、人工录入字段又不齐，于是演示时默认「数据录入已完成 / 交易已处于 maker exception
状态」，只展示默认费用（bank guarantee commission）的计算与入账。

| 演示要展示的 | 演示中暂不覆盖的 |
| --- | --- |
| registration → data input → 基础校验 | 上游 S2BNG 自动登记 |
| 基于金额计算生成 contingent entry | SWIFT / courier 条件费用 |
| 正常费用计算与入账 | OCR 全链路（iDove 置信度分支） |
| 币种不匹配的换汇异常流程 | S2BX 汇率变动后的分录重算（待确认） |

---

*本文档由 PDF 智能纪要转换；为便于纯文本阅读器使用，所有图形信息已等价转为表格、编号步骤与缩进树，本文件不引用任何图片。*
