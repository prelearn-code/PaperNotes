# IEEE TDSC 论文核心骨架、叙述逻辑与图表制作规范总纲

> **实证基础**：基于本地 WSLDesk（12 篇去重精测：双栏坐标还原 + 逐页图表核对）与本地 Zotero 仓库（增量补充 9 篇）合计 **21 篇已发表 IEEE Transactions on Dependable and Secure Computing (TDSC) 论文（2021–2026）** 抽离，覆盖云/边缘数据完整性审计、安全去重、密文可搜索加密、多副本协同、区块链仲裁与匿名访问控制等方向，并融合 IEEE Computer Society 官方投稿与图形交付硬性规范。
>
> **同目录 5 篇标杆范文 PDF**：本文直接关联同目录下的 5 篇标准 TDSC 原文 PDF，覆盖 12 页零超页、14 页紧凑版、15 页系统/消融版、16 页仲裁/Game-hop 版与 17 页全功能区块链审计版，可直接对照仿写与制图。

---

## 一、IEEE TDSC 官方硬边界与 21 篇实测总览

### 1.1 官方投稿硬性边界

| 规范维度 | IEEE TDSC 官方要求 |
| :--- | :--- |
| **篇幅与超页费（MOPC）** | Regular Paper 标准免费上限 **12 页双栏**（含摘要、参考文献与作者简介；7.875″×10.75″、9.5 pt 正文、11.5 pt 行距）；超页按 220 美元/页缴纳 MOPC，通常上限 18 页。**超长证明与附录必须作为独立 Supplemental Material PDF 上传**，不计入主文页数。 |
| **摘要与审稿机制** | 摘要严格 **100–200 词**（实发样本中位数 200.5 词），**严禁数学公式与参考文献引用**；TDSC 采用**单盲评审**（不提供双盲选项），明确拒收缺乏具体系统可靠性/安全应用场景的纯理论密码学稿件。 |
| **图表栏宽与格式** | 单栏宽 **3.5″（88.9 mm）**，跨双栏宽 **7.16″（182 mm）**；优先矢量 **PDF / EPS / PS**，位图仅接受 **PNG / TIFF**（JPEG 仅限作者照片）。线条图 ≥ **600 dpi**、彩色图 ≥ **400 dpi**、灰度图 ≥ **220 dpi**；图内推荐 **9–10 pt**（不低于 7 pt）。 |

### 1.2 21 篇本地 TDSC 实测体量与结构分布

- **整体体量**：PDF 页数 **12–18 页**（核心 12 篇中位数 **15 页**）；正文词数（不含摘要、参考文献、作者简介）**6,293–12,162 词**（核心 12 篇中位数 **9,051.5 词**）；摘要 **158–239 词**；参考文献 **34–66 篇**（中位数 **43.5 篇**）；正式编号声明中位数为 `Definition 3`、`Theorem 3`、`Algorithm 0–5`。
- **Related Work 位置分布（21 篇实测）**：
  1. **独立前置 §II**：13 篇（61.9%）——最经典 TDSC 布局，便于前置功能对比表确立研究空缺。
  2. **嵌入 Introduction 子节（§I-A / §I-B）**：4 篇（19.0%，Tian 2022 / Shen 2023 / Fan 2025 / Li 2026）——12–14 页控页稿的高效紧凑写法。
  3. **后置到实验后 / Conclusion 前**：4 篇（19.0%，Ha 2026 / Qin 2026 / Jiang 2023 / Ma 2025）——仅当 §II 需前置实证观察或 Technical Overview 时采用。
- **全样本视觉资产（核心 12 篇精计）**：**108 幅编号图**（27 幅架构/流程图 + 70 幅评估图含 136 面板 + 11 幅威胁/机制/部署图）+ **34 张表**（单栏 17、跨栏 17）。

### 1.3 各模块实测词数与双档起草配额

| 标准模块 | 核心 12 篇实测词数（Min / Med / Max） | 正文页占比中位数 | **14–15 页标准稿配额（~9,000–10,000 词）** | **12 页零超页紧凑稿配额（~6,500–8,000 词）** |
| :--- | :--- | ---: | :--- | :--- |
| **Abstract & Index Terms** | 188 / 210.5 / 237 | 1.88% | 摘要 185–220 + 索引 4–5 项（6–14 词） | 摘要 160–200 + 索引 4–5 项 |
| **I. Introduction** | 574 / 939.5 / 1,511 | 10.70% | 800–1,250 词（8–14%） | 700–1,000 词（含嵌入式 RW 时 1,300–1,800 词） |
| **II. Related Work** | 233 / 850 / 1,659 | 8.32% | 550–1,000 词（5–11%） | 350–650 词（或并入 §I-B） |
| **III. Preliminaries** | 0 / 429.5 / 1,779 | 5.52% | 200–850 词（2–9%，可并入模型） | 150–600 词 |
| **IV. Problem Formulation** | 349 / 1,258.5 / 1,538 | 14.41% | 850–1,450 词（9–17%） | 700–1,050 词 |
| **V. Proposed Scheme / Construction** | 1,172 / 2,183 / 4,440 | 24.62% | 1,700–3,100 词（19–32%） | 1,400–2,000 词 |
| **VI. Security Analysis** | 105 / 988 / 1,969 | 10.96% | 700–1,350 词（7–15%） | 600–1,100 词（超长证明放 Supplemental） |
| **VII. Performance Evaluation** | 947 / 1,906 / 3,074 | 18.92% | 1,500–2,600 词（14–25%） | 1,000–1,600 词 |
| **VIII. Discussion & Conclusion** | 108 / 195 / 1,182 | 2.17% | 150–500 词（1.5–6%） | 100–250 词 |

---

## 二、九大模块核心骨架与逐段叙述逻辑

### 模块 1：Abstract & Index Terms（185–220 词）

- **黄金比例**：前 **1/3** 建立场景与失效边界，后 **2/3** 交代核心机制、安全保证与实测结果。
- **四句推进链**：
  1. **场景定位**：用角色与动作建场（如云/边外包数据审计、多副本存证、密文检索）。
  2. **现有缺口**：精准限定已有方案在哪个条件失效（如配对重算开销、可信代理单点风险、伪删除残留）。
  3. **核心机制（2–3 句）**：命名本文方案，按 **“机制 → 消除或转移的具体瓶颈”** 逐句绑定系统目标，切忌空堆原语名。
  4. **保证与实测**：一句交代形式化安全性质，一句交代原型环境 + 指标 + 相对基线的具体倍率/数值。
- **句式模板**：`Existing [family] incur [cost/risk] when [condition]. We present [Scheme], which achieves [goal] by [mechanism]. Formal analysis proves [security properties], and experiments on [platform/workload] show [metric] is reduced by [amount] against [baseline].`
- **红线**：严禁出现数学公式与文献引用；Index Terms 选 4–5 项（覆盖任务 + 部署形态 + 方法）。

### 模块 2：Introduction（6 步论证链，5–7 段，800–1,250 词）

| 段位 | 论证动作 | 建议字数 | 必须回答的问题 |
| :---: | :--- | :---: | :--- |
| **P1** | **背景与动机** | 120–260 | 谁把什么数据外包给谁、何时触发验证、出错/作恶时谁承担后果？ |
| **P2** | **现有工作局限** | 90–200 | 主流路线已解决什么（带引文）？在本文场景下哪项假设或开销失配？ |
| **P3** | **核心挑战（C1–C3）** | 110–250 | 缺口导出哪 2–3 个技术矛盾？为什么不能靠简单拼接现有原语解决？ |
| **P4** | **本文方案总览** | 100–250 | 逐项配对“挑战 → 机制 → 成本/信任变化”（12–14 页稿可在第 1–2 页配单栏动机对比图）。 |
| **P5** | **可验收贡献（3–4 条）** | 130–240 | 按“机制创新 → 安全保证 → 原型与实测”组织，每条可精准落到章节/定理/图表。 |
| **P6** | **全文组织（可选）** | 0–75 | 简短导航段（7/12 篇保留）；定稿前务必逐一核对真实节号与标题。 |

- **句式模板**：`Existing [family] supports [capability], yet under [setting] its [assumption] leads to [observable limitation]. Achieving [goal] simultaneously raises [challenge]. To address this, we design [Scheme] via [mechanism], validated in Section [X].`
- **避坑**：场景未立不堆缩写；绝不把“使用了原语 A、B、C”写成三条贡献。

### 模块 3：Related Work（550–1,000 词，或压缩入 §I-B）

- **内部骨架**：
  1. **分类轴开场**：确立 2–4 个互斥或递进维度（如“公/私有审计、单/多副本、去重+审计、链上仲裁”）。
  2. **逐类递进**：每类严格按 **“共同前提 → 代表作机制与保证 → 在本文负载/威胁模型下的未解局限”** 写 1–2 段；多维细粒度差异交给功能对照表（Table I），正文只聚焦决定本文设计的 2–3 个关键差异。
  3. **组合缺口收尾（80–150 词）**：归结为何现有方案无法同时满足本文目标，自然过渡到 Problem Formulation。
- **避坑**：严禁按年份逐篇复述摘要；不同威胁模型或安全等级的方案必须标明可比边界。

### 模块 4：Preliminaries（200–850 词，可独立或并入 Problem Formulation）

- **内部骨架**：
  1. 集中声明反复使用的集合、规模参数与群记号（符号多时配两列 Notation 表）。
  2. 每个基础工具写 **70–180 词短段**，严格三步：**对象与接口 → 必要数学性质 → 本文具体调用阶段及证明引用处**。
  3. 仅当理解后文复杂度或构造必需时才配小图（如 Bloom Filter、多项式承诺、改进 MHT）。
- **回指模板**：`We employ [primitive] in Stage [k] to [operation], and invoke its [property] in the proof of Theorem [m].`
- **避坑**：禁止教材式泛泛回顾；禁止出现后文从未调用的原语或符号；全稿统一 $n, m, c, s, \lambda$ 含义与单位。

### 模块 5：Problem Formulation（850–1,450 词）

推荐严格按 **五件套顺序** 咬合推进：

1. **System Model（250–500 词）**：首段回答“谁持原文/密钥、谁产证/验证、链上公开什么”；逐角色交代初态、持久状态与消息流，并用系统架构图（Fig. 1）锚定主路径。
2. **Threat Model（120–240 词）**：按 **“角色 × 能力（读/写/替换/串谋/延迟/拒服）”** 逐项核对，显式列出可信组件（TEE / 区块链 / KGC）与非串谋假设，保证每条威胁都能映射到后续安全游戏获胜条件。
3. **Design Goals（80–180 词）**：按“谁对哪个对象获得何种保证、在何种条件下成立”分安全性与效率两组，并明确验证载体（定理 vs 实验）。
4. **Formal Interface（200–350 词）**：列出完整算法族（`Setup / KeyGen / AuthGen / Update / Chal / Prove / Verify` 等）的输入、输出、调用方与失败返回，阶段名与系统图、后续构造 100% 一致。
5. **Security Model / Definitions（250–450 词）**：逐性质写清实验初始化、挑战者与敌手交互、Oracle 查询约束、挑战与获胜条件及优势定义（复杂交互可配安全游戏框图）。

### 模块 6：Proposed Scheme / Concrete Construction（1,700–3,100 词，占比 ~25%）

- **总分骨架**：
  1. **Technical Overview / Design Roadmap（150–450 词）**：围绕 2–4 个核心技术难题展开 **“难点 → 关键机制 → 影响的角色/对象 → 落地小节”**，先建立直觉再进公式。
  2. **基础版 → 扩展版渐进（可选）**：先将单用户/单副本主干写透，再单列动态更新、批审计、用户撤销或链上仲裁小节（如 Pan 2026、Tang 2026）。
  3. **单阶段固定叙事模板**：4–8 个自然阶段，每阶段统一顺序：**触发条件与初始状态 → 调用方与输入 → 关键计算与消息载荷 → 接收方校验谓词与状态更新**。
- **编号 Algorithm 使用准则**：多分支、多轮交互、智能合约逻辑或后文需按行号引用的核心流程放进编号 `Algorithm` 框（保留 `Input/Require` 与 `Output/Ensure`）；正文讲角色边界、失败分支与不变量，**不要逐行翻译伪代码**。
- **句式模板**：`On input [state and request], [actor] computes [object] and sends [payload] to [recipient]. Upon receiving [payload], [recipient] checks [predicate] before updating [state].`

### 模块 7：Security Analysis（700–1,350 词）

- **标准结构**：
  1. **性质对齐**：用小标题或定理名逐一对应 §IV/§V 的安全定义（Correctness、Unforgeability、Soundness、Privacy、Fairness、Detectability）。
  2. **Correctness（100–240 词）**：从诚实执行逐步展开验证等式并标注每步所用的代数/密码性质；含动态更新时补充更新后不变量。
  3. **形式化安全证明**：按性质逐条写 `Theorem`（多敌手共性步骤抽成 `Lemma`），遵循：**假设与概率结论 → 归约者 $\mathcal{B}$ 构造与难题嵌入点 → Setup / Query / Challenge / Forge 或 Game-hop 跳转（写明相邻游戏差异、不可区分原因与坏事件概率）→ 抽取目标与优势上界收束**。
- **三种高阶合规变体**：
  - **外部补充材料分流**（Miao 2025 / Feng 2026 / Qin 2026）：超长归约移至独立 Supplemental PDF，但正文必须保留定理陈述、前提假设、核心证明思路与精确附录指向。
  - **实验前置、证明后置**（Li 2026）：性能收益极直观而证明偏长时，可先 §V Evaluation 再 §VI Security Analysis。
  - **Privacy / Accuracy / Complexity 三分法**（Ma 2025）：涉及模糊/近似检索或概率数据结构时并列三维度分析。

### 模块 8：Performance Evaluation（1,500–2,600 词，占比 ~20%）

1. **目标驱动提问**：每组实验显式对应前文某项设计目标、指定角色、阶段与核心指标。
2. **理论与功能对比（350–750 词）**：功能对照表 → 计算/通信/存储理论复杂度表（区分离线/在线、链上/链下、单次/摊销，交代不同群/曲线的安全等级对齐）。
3. **实验设置与测量口径（160–360 词）**：硬件（CPU/RAM/移动端或边缘设备）、OS、密码库（PBC / GMP / MCL / secp256k1 / OpenSSL / Solidity）、数据集与分块规模、抽样数 $c$ 的概率依据、基线实现来源、重复次数与统计量；**严格区分真实实测、合成负载、仿真与模型推算**。
4. **单组结果五步叙事法**：
   - ① 报图号与具体面板（`Fig. 5(b)`）、横轴自变量与固定条件；
   - ② 报整体趋势、斜率差异、曲线交叉点或拐点；
   - ③ 给代表点具体读数、单位与同分母倍率（区分“减少 40%”与“1.67× 加速”）；
   - ④ **机理归因**：回扣理论操作数、通信轮次、并行度或链上存储写；
   - ⑤ 说明外推边界以及开销是否转移到初始化/边缘端/链上（如实呈现额外初始化代价）。
5. **链上 Gas 单列（200–500 词）**：按合约函数拆分（如审计 vs 仲裁 vs 所有权转移），严格区分 `Gas units`、ETH 与美元换算，注明单次调用与每轮摊销口径。

### 模块 9：Discussion & Conclusion（150–500 词）

- **Discussion（可选，100–300 词）**：按“已覆盖边界 → 有实测或模型支撑的局限 → 可行扩展与待验证前提”展开。
- **Conclusion（100–240 词，2–5 句）**：回扣任务、核心机制、主要安全保证与 Evaluation 中可回查的代表量化结果，必要时附 1 句具体后续方向；**严禁在此处首次给出安全假设、基线或主实验数据**。

---

## 三、架构图 / 系统模型图 / 流程图独立要求

基于核心 12 篇 27 幅架构/流程图（19 单栏、8 跨栏）与 Zotero 9 篇补充形态提炼：

### 3.1 四类非实验图定位与栏宽

| 图型类别 | 典型落点 | 栏宽策略 | 核心职责 |
| :--- | :--- | :--- | :--- |
| **总体系统/架构图** | §III/§IV System Model 开头（必备） | 2–4 角色用**单栏（3.5″）**；多阶段/横向密集用**跨双栏（7.16″）** | 建立全篇角色、信任边界与主数据流锚点 |
| **协议交互/时序图** | §V Construction 对应阶段 | 双方交互优先单栏；三至四方并发用跨双栏 | 展开单阶段精确消息序列、校验点与状态更新 |
| **前两页动机对比图** | §I Introduction 第 1–2 页 | 紧凑单栏 | 对比“旧方案缺陷/代理瓶颈 → 本文架构跃迁” |
| **数据结构 / 安全游戏图** | §III Preliminaries 或安全模型节 | 单栏为主，复杂索引树可跨双栏 | 具象化改进 MHT/Bitmap 或 Challenger–Adversary 交互 |

### 3.2 六类必备元素与强制核查

1. **实体角色与职责**：全称或全稿统一缩写，框旁给 2–4 词职责标签（Setup / TagGen / Verify），与正文/接口 100% 同名。
2. **编号有向交互流**：按单次执行顺序编号（`①②③` 或 `(1)(2)(3)`），区分请求与返回，边上附短对象标签（如 `Challenge(chal)`、`Proof(P)`），每条边在正文必有对应解说。
3. **信任边界**：跨 TEE、云、边缘或链上合约时画**命名虚线框**并配图例，与 Threat Model 严格一致。
4. **敌手与异常支路**：标注可恶意角色或受控信道；失败、撤销、仲裁用独立虚线/彩色支路。
5. **关键数据结构**：只画核心对象（密文块、认证器、树根、承诺、交易哈希），复杂索引另配小图。
6. **链上/链下分层**：用独立区域或线型明确链上元数据锚定/仲裁与链下大数据传输边界。

### 3.3 配色、字号与图注规范

- **灰阶先行**：先保证黑白打印层次分明再上低饱和配色；同角色全稿同色，同类消息同线型；禁止仅靠红绿区分可信与恶意。
- **矢量与字号**：导出矢量 **PDF/EPS** 并嵌入字体；成品栏宽下标签保住 **8–10 pt**（不低于 7 pt），全稿统一字体族；图标只做辅助，语义靠文字承担。
- **Caption 与解说**：图注置图下方（`Fig. 1. ...`），交代层级、步骤范围与虚线边界含义，确保自解释；正文首次引用先说看图目的，再按编号逐条展开，公式前指明归属哪条边。

---

## 四、实验图（评估图）独立要求

基于核心 12 篇 70 幅评估图 / 136 面板（65 幅实测、5 幅模型推算）提炼：

### 4.1 常见多面板版式分布

- **单面板（1×1）**：38 幅（单栏聚焦核心指标或 Gas）
- **1×4（跨双栏）**：14 幅（最常用跨栏对比：4 种块大小或 4 个阶段）
- **1×2（单栏/跨栏）**：11 幅（双指标成对，如计算 + 通信）
- **1×3**：3 幅（三阶段串联，如 TagGen / ProofGen / Verify）
- **2×1 / 2×2 / 2+1**：共 4 幅（样本未见 `2×3`，避免 6 面板字号过小，优先拆两组 `1×3`）

### 4.2 按研究问题精准选图型

| 研究问句 | 推荐图型 | 关键绘制要求 |
| :--- | :--- | :--- |
| 规模扩展、斜率与曲线交叉 | **折线图 + 点形 marker** | 横轴按真实数值比例；标清交叉点/拐点 |
| 同负载下跨方案/角色/操作对比 | **分组柱状图** | 适合链上 Gas、各合约调用对比 |
| 总耗时/总开销组件拆解 | **堆叠柱状图** | 仅限同单位、互斥可加分项 |
| 分布与长尾延迟 | **CDF / ECDF 或百分位图** | 明确随机变量与样本分母 |
| 跨 2 个以上数量级对比 | **对数坐标轴（Log-scale）** | 标明底数与次刻度，说明零值处理 |
| 优化开关/策略消融收益 | **同尺度 `1×2`/`1×3` 对照** | 保持纵轴范围一致以直观呈现纯增量 |

### 4.3 轴、基线、灰阶与口径硬规范

1. **坐标轴与单位**：必须含 **对象 + 指标 + 单位**（如 `Proof generation time (ms)`、`Proof size (KiB)`、`Gas used (units)`）；统一 `KB/KiB` 口径；固定条件（如 `c=300`、`10 MB`）写入子图标题或图注；双纵轴须显式绑定每组数据对应的轴。
2. **基线数量与全稿统一**：单图优先 **2–4 条**核心对照曲线/柱组；方案简称、图例顺序、颜色、线型、marker（○/□/△/◇/×）**全稿 100% 统一**。
3. **黑白可读与误差条**：折线采用“颜色 + 线型 + marker”三重编码，柱图采用“明度 + 边框 + 填充纹理”；多面板共用单行图例并标 `(a)–(d)`；含误差条时注明统计量（均值±标准差 / 中位数+IQR）与重复次数。
4. **实测 vs 推算隔离**：严格标明曲线来源是真实测量、仿真还是理论模型推算（尤其链上 Gas 与美元换算），并在图注与正文五步解说中强绑定。

---

## 五、表格独立要求

基于 21 篇本地 TDSC 论文（核心 12 篇 34 表 + Zotero 9 篇 29 表）提炼：

### 5.1 六大核心表格谱系

| 表格谱系 | 典型位置 | 标准表头骨架 | 核查要点 |
| :--- | :--- | :--- | :--- |
| **1. 理论计算/通信/存储复杂度表** | §VI/§VII Theoretical Analysis | `Scheme \| Setup \| TagGen \| Prove \| Verify` 或 `Actor × Phase` | 公式过密时拆成“计算表”与“通信/存储表”；标明全部变量域 |
| **2. 功能与性质对比表** | §II Related Work 或 §VI 开头 | `Scheme \| Public Audit \| Dedup \| Dynamics \| Privacy \| Pairing-Free` | `✓`/`✗`/`△` 须在表注严格界定，且每项有基线原文依据 |
| **3. 符号表（Notation）** | §III/§IV | `Symbol \| Meaning`（可选 `Domain/Unit`） | 按参数 → 数据对象 → 密码原语 → 阶段输出分组排序 |
| **4. 密码原语单步微基准表** | §V/§VI Experiment Setup | `Primitive \| Symbol \| Curve / Parameter \| Avg. Time (ms)` | 实测 $T_p, T_{e,\mathbb{G}_1}, T_{e,\mathbb{G}_2}, T_m$ 毫秒数，桥接理论与实测 |
| **5. 实验环境/仿真参数/数据集表** | §VI/§VII Experiment Setup | `Role / Parameter \| Configuration / Value \| Range` | 异构节点按角色分行；明确固定值与扫参范围 |
| **6. 精确量化/链上 Gas 汇总表** | §VI/§VII Evaluation | `Operation \| Setting \| Mean/Median \| Dispersion \| Gas units` | 用于精确查值、关键拐点与合约函数 Gas 汇总 |

### 5.2 栏宽、密码记法与“表—图—正文”分工

- **栏宽与列数**：单栏表 **2–5 短列**，跨双栏表 **6–9 列**；采用三线表（尽量去竖线），文字左对齐、数字右对齐/小数点对齐，严禁压缩至 `< 7 pt`。
- **密码开销记法**：明确定义 $T_p$（配对）、$T_e$（指数/标量乘，非对称配对须用下标区分 $T_{e,\mathbb{G}_1}, T_{e,\mathbb{G}_2}, T_{e,\mathbb{G}_T}$）、$|G|$（单个群元素序列化长度，严禁与群阶混用）；严格区分渐近复杂度 $O(\cdot)$、精确操作数与实测毫秒。
- **表题、表注与互补分工**：表题置顶（`TABLE I`），表注置底集中解释全部缩写、符号、固定参数与最优值方向；严格执行 **“表查精确值与多维对照、图看趋势与交叉点、正文讲核心差异与机理”**，且功能表打勾项必须与 Threat Model、定理证明及实验 100% 一致。

---

## 六、同目录 5 篇标准标杆 TDSC 论文 PDF 使用指南

以下 5 篇已发表 IEEE TDSC 原文 PDF 已复制至本目录，按不同篇幅与写作需求直接点击对照：

| 序号 | 同目录 PDF 文件（可点击） | 页数 | 核心定位与最值得仿写的模块 |
| :---: | :--- | :---: | :--- |
| **1** | [01_Pan2026_TDSC_DynamicDedupMixedAudit_17p.pdf](./01_Pan2026_TDSC_DynamicDedupMixedAudit_17p.pdf) | 17p | **全功能区块链动态混合审计标杆（Pan 等, 2026）**：引言显式分 `Motivation / Contributions / Outline`；跨双栏系统图 Fig.1 + 改进 MHT 结构图 Fig.2 + 时序图 Fig.3；完整 5 张表（功能/符号/计算/通信存储/实测）+ `1×3` 实测图 + 审计/所有权双 Gas 图。 |
| **2** | [02_Miao2025_TDSC_SearchableAuditArbitration_16p.pdf](./02_Miao2025_TDSC_SearchableAuditArbitration_16p.pdf) | 16p | **形式化密码 + 智能合约仲裁标杆（Miao 等, 2025）**：教科书级 Problem Formulation 五件套（9 算法正式定义）；双智能合约编号 Algorithm 2–3；Game-hop 归约 + 外部补充材料分流写法；`c=300/460` 双组 `1×4` 实测图 + Ethereum Gas 柱图。 |
| **3** | [03_Zhang2026_TDSC_ATRIA_EdgeTEEAudit_14p.pdf](./03_Zhang2026_TDSC_ATRIA_EdgeTEEAudit_14p.pdf) | 14p | **14 页紧凑经典 8 节架构标杆（Zhang 等, 2026）**：正文仅 ~7,069 词、零废话；`Setup → Verify` 八阶段与接口定义 100% 一一对应；独立 Correctness + 3 条安全定理；标准四件套表格（Notation + Functional + Computation + Communication）+ 5 幅单栏实测图。 |
| **4** | [04_Tang2026_TDSC_MIDAS_MobileEdgeAudit_15p.pdf](./04_Tang2026_TDSC_MIDAS_MobileEdgeAudit_15p.pdf) | 15p | **系统架构 + 异构实测/消融标杆（Tang 等, 2026）**：跨双栏 6 步编号系统总览图 Fig.1；“单节点基础版 → 多节点扩展版 + 调度 Algorithm 1”分层构造；真实移动设备 + 边缘 + 云端异构实测 + 多组 `1×4`/`1×2` 性能与消融调度对比图。 |
| **5** | [05_Fan2025_TDSC_rABEKS_12p_ZeroMOPC.pdf](./05_Fan2025_TDSC_rABEKS_12p_ZeroMOPC.pdf) | 12p | **12 页零超页紧凑版标杆（Fan 等, 2025）**：正文 ~6,293 词严格卡 12 页；示范 **Related Work 嵌入 §I-B**、**前两页场景图（Fig.1）**、**安全游戏交互框图（Figs.2/3/5）**，以及极具参考价值的 **Table IV 密码原语单步微基准耗时表**。 |

---

## 七、21 篇本地实证语料参考文献清单

1. **T01** · C. Cai, J. Weng, X. Yuan, and C. Wang, "Enabling Reliable Keyword Search in Encrypted Decentralized Storage with Fairness," *IEEE Trans. Dependable Secure Comput.*, vol. 18, no. 1, pp. 131–144, 2021. DOI: `10.1109/TDSC.2018.2877332`.
2. **T02** · Y. Du, H. Duan, A. Zhou, C. Wang, M. H. Au, and Q. Wang, "Enabling Secure and Efficient Decentralized Storage Auditing With Blockchain," *IEEE Trans. Dependable Secure Comput.*, vol. 19, no. 5, pp. 3038–3054, 2022. DOI: `10.1109/TDSC.2021.3081826`.
3. **T03** · Y. Miao, K. Gai, L. Zhu, K.-K. R. Choo, and J. Vaidya, "Blockchain-Based Shared Data Integrity Auditing and Deduplication," *IEEE Trans. Dependable Secure Comput.*, vol. 21, no. 4, pp. 3688–3703, 2024. DOI: `10.1109/TDSC.2023.3335413`.
4. **T04** · Y. Miao, K. Gai, Y.-A. Tan, L. Zhu, and W. Meng, "Blockchain-Assisted Searchable Integrity Auditing for Large-Scale Similarity Data With Arbitration," *IEEE Trans. Dependable Secure Comput.*, vol. 22, no. 6, pp. 6012–6027, 2025. DOI: `10.1109/TDSC.2025.3579124`. **[同目录范文 02]**
5. **T05** · Y. Li, J. Shen, S. Ji, S. Wen, T. Zhu, and Y. Xiang, "Collusion-Resistant Multi-Replica Data Auditing With Optimized Metadata Generation," *IEEE Trans. Dependable Secure Comput.*, vol. 23, no. 1, pp. 417–431, 2026. DOI: `10.1109/TDSC.2025.3606487`.
6. **T06** · G. Ha, C. Jia, X. Ge, Y. Chen, and X. Shan, "Similarity-Aware Defense Scheme for Online Brute-Force Attacks in Encrypted Deduplication," *IEEE Trans. Dependable Secure Comput.*, vol. 23, no. 1, pp. 590–603, 2026. DOI: `10.1109/TDSC.2025.3609514`.
7. **T07** · J. Chen, H. Zhang, S. Wang, and H. Jin, "HACEC: Efficient and Auditable Anonymous Access Control for Edge Computing Services," *IEEE Trans. Dependable Secure Comput.*, vol. 23, no. 2, pp. 1795–1811, 2026. DOI: `10.1109/TDSC.2025.3621286`.
8. **T08** · C. Pan, L. Zhou, A. Fu, Z. Chen, H. Wang, Y. Zheng, and Y. Gao, "Blockchain-Enabled Efficient Deduplication and Mixed Auditing for Dynamic Cloud Data," *IEEE Trans. Dependable Secure Comput.*, vol. 23, no. 2, pp. 3554–3570, 2026. DOI: `10.1109/TDSC.2025.3638157`. **[同目录范文 01]**
9. **T09** · J. Feng, L. Wu, L. Huo, Z. Zhang, X. Fan, and J. Jin, "Efficient Dynamic Auditing Scheme for Cloud Data Sharing of Intelligent Connected Fleet," *IEEE Trans. Dependable Secure Comput.*, vol. 23, no. 3, pp. 5862–5874, 2026. DOI: `10.1109/TDSC.2026.3658861`.
10. **T10** · Q. Zhang, J. Liu, J. Cui, F. Wang, J. Li, and H. Zhong, "Anonymous Integrity Auditing Scheme Based on Trusted Execution Environment for Distributed Edge Computing," *IEEE Trans. Dependable Secure Comput.*, vol. 23, no. 3, pp. 6980–6993, 2026. DOI: `10.1109/TDSC.2026.3670134`. **[同目录范文 03]**
11. **T11** · M. Tang, J. Shen, S. Wen, T. Zhu, and Y. Xiang, "MIDAS: Load-Balanced Metadata-Outsourcing ID-Embedded Data Auditing Scheme for Mobile Devices," *IEEE Trans. Dependable Secure Comput.*, vol. 23, no. 3, pp. 7073–7087, 2026. DOI: `10.1109/TDSC.2026.3670871`. **[同目录范文 04]**
12. **T12** · G. Qin, X. Sun, F. Yi, S. Lv, X. Du, Z. Liu, and X. Chen, "A Searchable Encryption With System-Wide Forward and Backward Security Supporting Boolean Query," *IEEE Trans. Dependable Secure Comput.*, vol. 23, no. 4, pp. 9302–9315, 2026. DOI: `10.1109/TDSC.2026.3692543`.
13. **T13** · Jiang et al., "FVC-Dedup: A Secure Report Deduplication Scheme in a Fog-Assisted Vehicular Crowdsensing System," *IEEE Trans. Dependable Secure Comput.*, 2022. DOI: `10.1109/TDSC.2021.3069944`.
14. **T14** · Tian et al., "Blockchain-Based Secure Deduplication and Shared Auditing in Decentralized Storage," *IEEE Trans. Dependable Secure Comput.*, 2022. DOI: `10.1109/TDSC.2021.3114160`.
15. **T15** · Jiang et al., "FuzzyDedup: Secure Fuzzy Deduplication for Cloud Storage," *IEEE Trans. Dependable Secure Comput.*, 2023. DOI: `10.1109/TDSC.2022.3185313`.
16. **T16** · Shen et al., "Efficient Identity-Based Data Integrity Auditing With Key-Exposure Resistance for Cloud Storage," *IEEE Trans. Dependable Secure Comput.*, 2023. DOI: `10.1109/TDSC.2022.3228699`.
17. **T17** · Gao et al., "Similarity-Based Secure Deduplication for IIoT Cloud Management System," *IEEE Trans. Dependable Secure Comput.*, 2024. DOI: `10.1109/TDSC.2023.3302891`.
18. **T18** · Fan et al., "Attribute-Based Encryption Supporting Multi-Keyword Search With Effective User Revocation in Public Cloud Storage," *IEEE Trans. Dependable Secure Comput.*, 2025. DOI: `10.1109/TDSC.2025.3600425`. **[同目录范文 05]**
19. **T19** · Gao et al., "Deniable Time Signature Forward Secure Searchable Encryption With Flexible Retrieval and Traceable Authorization in Sharable EHR," *IEEE Trans. Dependable Secure Comput.*, 2025. DOI: `10.1109/TDSC.2025.3585100`.
20. **T20** · Ma et al., "Toward High-Performance Privacy-Preserving Fuzzy Search Over Encrypted Data," *IEEE Trans. Dependable Secure Comput.*, 2025. DOI: `10.1109/TDSC.2025.3588901`.
21. **T21** · Li et al., "Proxy-Free Public-Key Authenticated Updatable and Searchable Encryption for Cloud Storage," *IEEE Trans. Dependable Secure Comput.*, 2026. DOI: `10.1109/TDSC.2025.3604813`.
