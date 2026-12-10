# IEEE TDSC 完整预审报告：ARC-Audit

> `Template: ccfa-review-1` | `Mode: full` | `Detail: detailed` | `Rubric: generic-7 (IEEE TDSC calibrated)` | `Source Version: git HEAD 7e43ad0 (main.tex 719 lines / main.pdf 14 pages)` | `Contribution Type: Systems + Applied Cryptography (IIoT Storage Auditing & Recovery)`

---

## 1. 评审信息与范围 / Review Information

- **论文标题**：*ARC-Audit: Dependency-Aware Auditing and Record Recovery via Authenticated Recovery Closures for Industrial IoT Data*
- **目标期刊**：IEEE Transactions on Dependable and Secure Computing (TDSC)
- **评审版本**：`D:\study\notes\PaperNotes\06_MyPaper\Iot_paper_revise\`（`git HEAD 7e43ad0`，`main.tex` 719 行、`main.pdf` 14 页 Letter 双栏、`references.bib` 47 条目 / 45 实引、`main.log`）
- **核查材料覆盖范围**：
  1. **完整稿件源码与排版成品**：通读 `main.tex` L1–L719、逐页解析 `main.pdf`（P01–P14 栏高、边距、浮动体坐标、嵌入字体字号、栏底标题）、核对 `main.log` 编译告警与 `references.bib` 元数据。
  2. **WSL 实验源码与原始结果**：核查 `/home/zsw/codes/Paper/Exp/Iot_Audit_MY/` 下核心实现（`src/sdaggd/jointgain.py`、`src/sdaggd/configure.py`、`src/arc_secure/secure_archive.py`、`src/arc_secure/secure_audit.py`、`src/arc_secure/secure_recovery.py`、`src/arc_secure/secure_rs.py`、`src/arc_lifecycle/blst_bridge.py`）及冻结实验结果（`docs/EXPERIMENT_INDEX.md`、`results/route_a_lifecycle_perf/formal_v4_native_blst/COMPLETE.json`、`NATIVE_BLST_REPORT.md`、`results/route_a_secure/rebuttal_reserve_20261125/exp_c_rust_blst_bench.json`）。
  3. **本地 Zotero 同刊基准库**：对标 `C:\Users\Administrator\Zotero\zotero.sqlite` 中 **24 篇已发表 IEEE TDSC 论文（2021–2026）** 及 21 篇实测 TDSC 结构配额基准（含 `ATRIA 2026` 14p、`MIDAS 2026` 15p、`MixAudit 2026` 17p、`SearchAudit 2025` 16p、`CRMRDA 2026`）。
- **明确排除范围**：按用户要求，本次评审**忽略作者姓名、单位、致谢与 `IEEEbiography`**，且严格保持只读（未修改任何论文源文件）。

---

## 2. 总体结论与关键理由 / Expected Review Outcome

- **总体录用判断**：**Weak Accept / Minor Revision（边缘接收 / 小修后具备直接送审与录用竞争力）**
- **核心决定理由**：
  1. **问题定义与系统-密码学结合扎实**：论文准确抓住了加密共享压缩（GD）场景下“无密钥公开审计者需要保守依赖闭包 $U(T)$，而授权恢复者可先解密引用解析精确依赖 $D(T)$”的双角色信息不对称问题，用单一签名公开布局 $\mathcal L$ 统一了 `CCG`、`BST`、`PACA` 与 `AER` 四阶段闭环，且在 WSL 源码与 588 条原生 Rust `blst` 实测中得到高保真兑现。
  2. **无致命科学硬伤（0 Critical）**：算法伪代码与 Python/Rust 实现逐项对齐，安全定理 `Proposition 1–2` 与 `Theorem 1–3` 的核心数学推导成立，11 个已发表基线对比与原生 `blst` 闭环数据口径透明。
  3. **当前最影响审稿人第一印象的阻碍集中在排版可读性与部分实验/叙事细节（2 Major + 7 Minor）**：
     - **图形可读性硬伤 `[C001]`**：`Fig. 1–6` 在最终双栏排版中存在大量 `< 6.8 pt` 文本（最低跌至 `3.77–4.30 pt`），明显低于 IEEE TDSC 图形最小 `7 pt`（推荐 `8–10 pt`）规范，审稿人打印或 100% 缩放阅读时标注极易模糊。
     - **实验泛化与口径解释 `[C002]`**：单数据集（HAI 21.03）泛化边界及 RQ2 `Table V` 中多核并发竞争（导致审计页数更多的 `ARC-Public` 反而比 `ARC-Indexed` 更快）需在正文更显式地前置交代并与 RQ4 单核 `CPU 0` 实测衔接。
     - **大段“文字墙”与浮动体节奏 `[C003]`、`[C004]`**：RQ1–RQ3 与 Conclusion 存在 6 个 195–252 词单体长段；`Fig. 1` 滞后首引 2 页（P02→P04），P09/P10 栏底标题仅跟 2 行正文。
- **评审置信度**：**High（4.5/5）**（已完整审读全文源码、逐页 PDF 对象、WSL 核心代码与原生实测产物，仅未逐行复算 RQ1–RQ3 全部 80 万个底层原始结果小文件，而是抽核了核心实现与汇总产物）。

---

## 3. 预审与投稿适配 / Desk Rejection Assessment

| 核查项 | 状态 | 实测依据与说明 |
| :--- | :---: | :--- |
| **期刊范围适配（IEEE TDSC）** | **Pass** | 兼顾 IIoT 外包存储可靠性（RS 纠删恢复）、公开完整性审计（BLS12-381）与形式化安全分析，高度契合 TDSC（引用中 14/45 篇为 TDSC 原刊论文）。 |
| **摘要规范（100–200 词，无公式/引文）** | **Pass** | 正则净词数 193 词（含连字符/数字 ~208 词），0 处 `$` 数学公式，0 处 `\cite`，完全合规。 |
| **编译质量与交叉引用** | **Pass** | `Overfull \hbox = 0`，`LaTeX/Package Warning = 0`，无未定义引用或缺失 BibTeX 键；仅余 2 处轻度 `Underfull \hbox`（`[C007]`）。 |
| **图形字号与出版可读性** | **Concern** | `Fig. 1–6` 存在大量 `3.77–4.30 pt` 标注/刻度文本，低于 IEEE CS `≥ 7 pt` 图形标准（见 `[C001]`）。 |
| **篇幅与超页费（MOPC）** | **Pass (注意预算)** | 当前 14 页双栏（不含作者简介），处于 TDSC 14–15 页常规体量（21 篇中位数 15 页），但超过 12 页免费上限 2 页（见 `[C009]`）。 |
| **单盲规范与作者信息** | **Not Assessed** | 按用户指示忽略作者信息与 Biography（当前为 `Anonymous Author(s)` 占位，正式投稿 TDSC 需按单盲要求补全真实作者信息）。 |

---

## 4. 论文摘要与贡献拆解 / Summary And Contributions

- **核心问题**：外包 IIoT 归档数据依赖跨字段共享压缩（广义去重 GD）降低存储，但共享字典引入跨对象解码依赖；当引用（BaseID）被加密后，无密钥公开审计者与授权恢复者拥有不对等的信息视角，现有方案要么放弃去重、要么维护庞大的外部 Owner 精确依赖目录（HAI 上达 1,035.6 MiB）、要么割裂公开审计与精确恢复。
- **核心机制（四模块闭环）**：
  1. **`CCG`（Alg. 1, §IV-A）**：基于样本排序与全量双增益确认（$\Delta_{\mathrm{full}}>0 \land \Delta_P>0$）的跨字段分组 GD 编码，支持依赖上限 $\rho$ 与无损 RAW 回退。
  2. **`BST`（Alg. 2, §IV-B）**：4,068 B 明文切片 + AES-256-GCM 封装成 $\le 4{,}096$ B 密文页，生成 133-sector BLS12-381 线性同态标签，以 Ed25519 签名 Manifest 绑定公开位跨度几何 $\mathcal L$。
  3. **`PACA`（Alg. 3, §IV-C）**：无密钥审计者基于 $\mathcal L$ 计算合并后的保守依赖闭包 $U(T)$，发起新鲜 256-bit 挑战并在单次聚合证明（4,310 B/批）中完成配对验证。
  4. **`AER`（Alg. 4, §IV-D）**：授权恢复者两阶段先验解引用页 $D_0(T)$ 再精确获取 $D(T)$，配合预算受限的密文级系统 `RS(10,8)` 边车，在统一 `VerifiedOpen` 完整性校验下实现修复与无重标再审计。
- **核心主张**：(1) 较 Block-CZ-256 与 GreedyGD/EntroGD 降低 13.9%–53.2% 云端密文存储；(2) 无外部目录将 256 目标审计流量较 MPA/SearchAudit 降低 39$\times$–69$\times$；(3) 5% 擦除下精确恢复优于保守恢复与 TREAT/RepEC+；(4) 原生 Rust `blst` 6 阶段闭环 100% 通过且总存储较 3 副本 CRMRDA 降低 17.5$\times$–19.8$\times$。

---

## 5. 主要优势 / Strengths

1. **双角色依赖闭包抽象清晰且直击痛点（§I, §III-B, Eq. (2)）**：将加密引用下的公开审计与授权恢复统一形式化为 $\mathcal D_{\mathcal L}(i)\subseteq K_{\mathcal L}(i)$ 及跨目标并集 $D(T)\subseteq U(T)$，用仅随页数线性增长的签名布局（3.3 MiB）替代随记录数膨胀的外部目录（1,035.6 MiB），机制简洁且有说服力。
2. **源码、伪代码与实验数据高度一致（WSL 全链路核验通过）**：核对 `jointgain.py`、`configure.py`、`secure_archive.py`、`secure_audit.py`、`secure_recovery.py`、`secure_rs.py` 与 `formal_v4_native_blst` 产物，关键常量（$P_0=4{,}068$、`C_hdr = 11+2|G|+2k`、$d_{\max}=8$、$s=133$、$B_{\mathrm{side}}\le\lfloor\beta B_{\mathrm{cipher}}\rfloor$、`8192*s_R+|M_R|+128`）及 588 条原生 `blst` 实测数据均与正文/表格严丝合缝。
3. **跨 11 个近两年顶刊/顶会基线的系统化评测（§VI, Table I, Tables III–VII）**：同时覆盖压缩（GreedyGD, EntroGD）、审计（FiDD, MPA, SearchAudit, BA-FGDIA, MixAudit）、恢复（TREAT, RepEC+, RampDedup）与多副本闭环（CRMRDA），且 RQ4 通过原生 Rust `blst` 消除了 Python `py-ecc` 原型偏差，工程可信度强。
4. **安全分析诚实界定泄露边界（§III-C, §V）**：主动将 BaseID 页访问轨迹纳入等泄露轮廓 $\mathsf{Leak}(X)$，明确指出隐藏访问模式需正交 ORAM/oblivious retrieval，避免常见过度宣称；`Proposition 1–2` 与 `Theorem 1–3` 结构规范，词数（1,079 词）与 TDSC 中位数（988 词）高度吻合。

---

## 6. 主要问题与严重程度 / Major Concerns

### C001: 图表（Fig. 1–6）内嵌标注与刻度字号大面积低于 IEEE TDSC 7 pt 可读性底线

- **Type / 类型**: `confirmed_flaw`
- **Severity / 严重程度**: `major`
- **Location / 位置**: `main.pdf` P04 (`Fig. 1`), P09 (`Fig. 2`), P10 (`Fig. 3`, `Fig. 4`), P11 (`Fig. 5`, `Fig. 6`); `main.tex` L102, L538, L572, L599, L647, L652
- **Evidence / 证据**: 通过 PyMuPDF 逐页提取 `main.pdf` 中长度 $\ge 3$ 字符的非下标文本跨度，发现 4 个图表页均存在大量低于 `6.8 pt` 的可读标注：
  - **P04 (`Fig. 1`)**：126 处，含实质说明文本如 `RS(10,8) from 8 valid slots → re-ve`、`& AEAD` 仅为 **`3.99 pt`**；
  - **P09 (`Fig. 2`)**：46 处，坐标轴刻度 `140`、`160`、`17k`、`20k` 仅为 **`4.30 pt`**；
  - **P10 (`Fig. 3–4`)**：90 处，数据标注 `35.4–36.9 s`、`ARC-Idx/FiDD/MPA`、`31.8 / 31.7` 仅为 **`3.77–3.82 pt`**；
  - **P11 (`Fig. 5–6`)**：71 处，数据标注 `3.4–4.1 ms`、`Exact (4 policies)`、`19.8 ms`、`24.2 ms` 仅为 **`3.99–4.04 pt`**。
- **Countercheck / 反证复核**: 已排除单字符数学上下标（如 `sig`、`i,g` 等仅占极少数）；确认为 `Fig. 2–6` 在 `main.tex` 中被缩小至 `0.78\textwidth`–`0.82\textwidth` 叠加原图 matplotlib/SVG 字体偏小所致。该问题在 100% 缩放或纸面审稿时直接导致标注难以辨认，违背 IEEE CS 官方 `≥ 7 pt`（推荐 `8–10 pt`）规范，**问题成立**。
- **Judgment / 判断**: 严重拉低视觉专业度，审稿人与出版编辑（IEEE Production）均极可能要求重绘图表。
- **Criterion / 维度**: Presentation & Clarity / Venue Formatting
- **Resolution / 解决或改判条件**: 将 `Fig. 2–6` 排版宽度提升至 `0.94\textwidth`–`0.98\textwidth`（并在绘图脚本中把刻度与标注字号放大 ~1.4–1.6$\times$，确保成品 PDF 中所有非下标文字 $\ge 7.0\text{ pt}$），同时检查 `Fig. 1` 底部细则文字并精简提大字号。
- **Status / 状态**: `unresolved`

### C002: 单数据集泛化边界与 RQ2 多核并发口径需更充分的正文闭环解释

- **Type / 类型**: `clarification`
- **Severity / 严重程度**: `major`
- **Location / 位置**: `main.tex` §VI-A (L562), §VI-C (`Table V` L627–644 & 正文 L625), §VI-D (L658, L680), §VII (L714)
- **Evidence / 证据**:
  1. **单数据集依赖**：RQ1–RQ4 全部主结果均来自 HAI 21.03（工业控制周期性遥测数据，`train1`/`train2` 两个时间片）。对于高熵、突发噪声或非周期 IIoT 负载，跨字段 GD 分组收益与词典局部性（`Dictionary` / `Freq-Dict` 相对 `Uniform` 的优势）会显著收缩。
  2. **RQ2 延迟对比的并发口径反直觉**：`Table V` (L637–638) 显示 `r=256` 时 `ARC-Public` 审计更多页面（4,143/3,830 vs. 4,006/3,720），延迟却显著低于 `ARC-Indexed`（32.53/30.91 s vs. 37.26/35.43 s）。正文 L625 仅称 `ARC-Indexed` 在目录方案中最快，把 `ARC-Public` 单独运行而目录方案并发运行产生 `~14%` 多核竞争的事实放在了表注（L643）中。
- **Countercheck / 反证复核**: (a) 正文 L596 已说明 cost-confirmed RAW fallback 保证最坏情况不劣于 RAW，且 L714 已将多数据集评估列入 Future Work；(b) 表注 L643 如实披露了 14% 并发竞争，且 RQ4 已在单核 `CPU 0` + 原生 `blst` 下彻底对齐硬件口径。但审稿人若先读 RQ2 正文，仍会对“页数多反而更快”产生怀疑，且单数据集仍是系统审稿人最常追问的外部有效性（external validity）短板，**问题经反证后收窄为“正文透明衔接与泛化边界讨论不足”**。
- **Judgment / 判断**: 可能在首轮审稿中引发 System Reviewer 要求补充高熵/异构负载敏感性说明或质疑 RQ2 延迟公平性。
- **Criterion / 维度**: Evaluation Adequacy / Generalizability
- **Resolution / 解决或改判条件**: (1) 在 RQ2 正文 L625 显式点明 `Table V` 的并发竞争因素并前向指向 RQ4 `CPU 0` 原生 `blst` 公平对比；(2) 在 §VI-B 或 §VII 增加 2–3 句关于高熵/非周期 IIoT 负载下 RAW fallback 与 `Uniform` 策略退化边界的定量/定性说明（如有合成熵漂移或公开第二数据集数据则更佳）。
- **Status / 状态**: `unresolved`

---

## 7. 次要问题与写作表达 / Minor And Presentation Concerns

### C003: 实验章节（RQ1–RQ3）与结论存在 6 处 195–252 词“文字墙”大段

- **Type / 类型**: `confirmed_flaw` | **Severity / 严重程度**: `minor`
- **Location / 位置**: `main.tex` L596 (RQ1, 244w), L605 (RQ2 internal, 216w), L625 (RQ2 external, 195w), L658 (RQ3 internal, 252w), L680 (RQ3 external, 218w), L712 (Conclusion, 252w)
- **Evidence / 证据**: 段落词数统计显示上述 6 段均接近或超过 200–250 词，在同一段内混排“主指标对比 + 消融结果 + 特殊现象解释（如 survivorship bias） + 原生 `blst` 口径切换”。对比本地 Zotero 中 14–15 页 TDSC 标杆（如 `Zhang 2026 ATRIA`、`Tang 2026 MIDAS`），单段通常控制在 90–150 词并按“核心现象 → 机理与边界”分段。
- **Countercheck / 反证复核**: `not needed`（直接段落词数与结构实测，不影响科学正确性但明显影响扫读体验）。
- **Judgment / 判断**: 审稿人在 P09–P13 高密度数据区容易视觉疲劳，错过关键亮点（如 RQ1 的原生 `blst` 建库反转、RQ2 的 344.9$\times$ 加速、RQ3 的 survivorship bias 解释）。
- **Criterion / 维度**: Writing & Organization
- **Resolution / 解决或改判条件**: 将上述 6 个长段各按“主结果 / 消融与机理边界”拆分为 2 个 100–130 词的紧凑段落（几乎不增加页数）。
- **Status / 状态**: `unresolved`

### C004: 浮动体落页距离与栏底标题紧贴（P02→P04, P09, P10–P11）

- **Type / 类型**: `confirmed_flaw` | **Severity / 严重程度**: `minor`
- **Location / 位置**: `main.pdf` P02/P04 (`Fig. 1`), P09 左栏底 (`B. RQ1`, `y=708.5`), P10 右栏底 (`D. RQ3`, `y=706.0`), P10–P11 双 `figure*` 堆叠
- **Evidence / 证据**:
  - `Fig. 1` 在 P02 (`§III-A`, L113) 首次引用，但因 `Table I` 占据 P03 顶部，`Fig. 1` 被推至 P04（跨 2 页）；
  - P09 左栏底 `B. RQ1` 与 P10 右栏底 `D. RQ3` 下方均仅剩 2 行正文便换栏/换页，版面略显局促；
  - P10（`Fig. 3 + Fig. 4 + Table IV`）与 P11（`Fig. 5 + Fig. 6 + Table V`）因 `\setcounter{dbltopnumber}{2}`（L570）在每页顶部堆叠两幅跨栏大图，正文视觉呼吸感偏紧。
- **Countercheck / 反证复核**: `not needed`（PyMuPDF 坐标实测；当前 P01–P14 无溢出且无孤立标题，属于可进一步优化的版面节奏问题）。
- **Judgment / 判断**: 阅读 §III-A 时需向后翻 2 页才能看到系统架构图；P10–P11 略显拥挤。
- **Criterion / 维度**: Layout & Typography
- **Resolution / 解决或改判条件**: 在不打乱 14 页平衡的前提下，微调 `Fig. 1` 源码锚点（或保持现状若调整会破坏 P05–P06 算法配对），并在拆分 `[C003]` 长段时顺带消除 P09/P10 栏底 2 行紧贴现象。
- **Status / 状态**: `unresolved`

### C005: 局部叙述逻辑衔接与批次下标一致性

- **Type / 类型**: `clarification` | **Severity / 严重程度**: `minor`
- **Location / 位置**: `main.tex` L113/L596 (`base-catalog`), L308–335 (Alg. 3) vs. L346–378 (Alg. 4), L56–68 (§I)
- **Evidence / 证据**:
  1. **Owner 明文 Base Catalog 的动机未闭环**：`§III-A` (L113) 与 `§VI-B` (L596) 说明 Owner 保留了 3,053.5/2,546.7 KiB 的“可选明文 base catalog”，同时强调验证者与恢复者均不需要它。读者自然会问“既然都不需要，为何在 Table III 中统计并保留它？”（源码 `secure_archive.py` L127 注释说明其为单日本地目录、暂未实现跨日查找）。
  2. **Algorithm 3 与 Algorithm 4 下标风格不统一**：Alg. 3（多批）使用 $M_b, \mathsf{sig}_{M_b}, pk_{\mathrm{sig},b}, h_{M,b}$，而 Alg. 4（单批）在同一行 L346 中对 $k_b, \mathsf{pin}_b$ 保留下标 $b$，却对 $M, \mathsf{sig}_M, pk_{\mathrm{sig}}, h_M$ 省略了 $b$。
  3. **引言体量偏紧**：`§I` 正文净词数 549 词（明显低于本地 21 篇 TDSC 中位数 939.5 词），L63 一句总览直接进入三条密集贡献项，节奏略急。
- **Countercheck / 反证复核**: `not needed`（局部行文与记号审校）。
- **Judgment / 判断**: 轻微增加审稿人阅读理解摩擦。
- **Criterion / 维度**: Narrative Logic & Notation
- **Resolution / 解决或改判条件**: (1) 在 L596 加半句交代 Owner catalog 仅用于本地运维/未来跨批复用预留、可安全丢弃；(2) 统一 Alg. 4 单批记号（如在 L404 说明省略批次下标 $b$，或统一加上下标 $b$）。
- **Status / 状态**: `unresolved`

### C006: Theorem 3 证明边界（Response Authenticity vs. PoR Knowledge Extraction）的精确界定

- **Type / 类型**: `clarification` | **Severity / 严重程度**: `minor`
- **Location / 位置**: `main.tex` §V-C, L524–555 (`Theorem 3`)
- **Evidence / 证据**: `Theorem 3` 的 Type-3 `co-CDH` 规约数学严密（经核查，由于 $P=\alpha g_1$ 非零，在 $u_j=a_j P+b_j g_1 \neq 0$ 条件下 $a_j$ 仍严格均匀分布于 $\mathbb F_q$，故 $\Pr[\gamma=0]=1/q\le 1/(q-1)$ 成立）。但该定理证明的是**响应不可伪造性（$\boldsymbol\mu = \boldsymbol\mu^\star$）**；L554 末尾由此推论单字节篡改/擦除将被拒绝，依赖“敌手基于损坏扇区计算线性组合 $\sum \nu_p m'_{p,j}$”的隐含模型，尚未构造 Shacham–Waters 意义下的多轮重绕知识提取器（rewinding extractor）。
- **Countercheck / 反证复核**: 核查全文 Abstract、§I、§V，论文并未错误宣称“证明了完整 PoR 提取性”，且定理标题准确命名为 *Selected-set response authenticity*，因此不构成科学错误，仅属密码学审稿人可能追问的措辞边界。
- **Judgment / 判断**: 密码学方向审稿人可能要求澄清 Theorem 3 与完整 PoR 可提取性的区别。
- **Criterion / 维度**: Cryptographic Rigor
- **Resolution / 解决或改判条件**: 在 L554 增补半句说明：完整 PoR 提取性可通过标准的线性独立挑战重绕（如 Shacham–Waters [15]）直接获得，本文聚焦选定闭包响应不可伪造性与单字节篡改检出。
- **Status / 状态**: `unresolved`

### C007: 两处轻度 Underfull `\hbox` 警告与 Fig. 4 图内简称不一致

- **Type / 类型**: `confirmed_flaw` | **Severity / 严重程度**: `minor`
- **Location / 位置**: `main.log` (`L57–58` badness `1383`, `L706–707` badness `1635`); `main.pdf` P10 (`Fig. 4`)
- **Evidence / 证据**: `main.log` 仅存 2 处轻度 `Underfull \hbox`（0 Overfull）；此外 `Fig. 4` 图内标注使用 `ARC-Idx`，而 `Table V` (L633) 与正文 L625 统一使用 `ARC-Indexed`。
- **Countercheck / 反证复核**: `not needed`。
- **Judgment / 判断**: 极轻微排版瑕疵。
- **Criterion / 维度**: Typography & Terminology Consistency
- **Resolution / 解决或改判条件**: 重绘 `Fig. 4` 放大字号时顺带将 `ARC-Idx` 改为 `ARC-Indexed`（或在图注说明缩写），并微调 L57 与 L706 断词消除 Underfull。
- **Status / 状态**: `unresolved`

### C008: `references.bib` 含 2 条未引用冗余条目

- **Type / 类型**: `confirmed_flaw` | **Severity / 严重程度**: `minor`
- **Location / 位置**: `references.bib` L3–10 (`Bowers2009PORTheory`), L467–475 (`Yang2026CPABEAudit`)
- **Evidence / 证据**: 实测 `references.bib` 共 47 个条目，正文实引 45 篇，上述 2 条未被 `\cite`。不影响最终 PDF（仅渲染 45 篇 `[1]–[45]`），且 45 篇实引中 2024–2027 年占 44.4%（20/45）、TDSC 原刊占 31.1%（14/45），质量很高。
- **Countercheck / 反证复核**: `not needed`。
- **Judgment / 判断**: 仅影响源码包整洁度。
- **Criterion / 维度**: Submission Hygiene
- **Resolution / 解决或改判条件**: 终稿打包前清理 `references.bib` 中 2 条未引用条目（或按需决定是否引用）。
- **Status / 状态**: `unresolved`

### C009: 14 页篇幅与加入作者信息后的 MOPC 预算规划

- **Type / 类型**: `clarification` | **Severity / 严重程度**: `minor`
- **Location / 位置**: `main.pdf` P01–P14（P14 左栏底 `398.1 pt`，右栏空）
- **Evidence / 证据**: 当前匿名版为 14 页，P14 仅占左栏上半部分，左栏优先排版自然美观。但 IEEE TDSC 免费页限为 12 页（超页 MOPC 220 美元/页），且正式提交需加回作者信息、致谢与 `IEEEbiography`（通常占 0.5–0.8 页），恰好可填满 P14 右栏而不溢至 P15。
- **Countercheck / 反证复核**: `not needed`。
- **Judgment / 判断**: 属投稿成本与版面收尾提醒，非质量缺陷。
- **Criterion / 维度**: Venue Page Budget
- **Resolution / 解决或改判条件**: 投稿前补齐真实作者与 Biography 后复核是否稳控在 14 页以内。
- **Status / 状态**: `unresolved`

---

## 8. 新颖性与相关工作 / Novelty And Positioning

| Work / source | What it already establishes | Overlap and remaining difference | Consequence / concern ID |
| :--- | :--- | :--- | :--- |
| **GreedyGD (TII 2024) / EntroGD (INFOCOM Wkshps 2026)** | 基于贪心/熵引导的广义去重与原地分析 | 仅明文表示、无密码学审计与纠删恢复；ARC-Audit 通过 `CCG`+`BST` 实现可寻址密文跨度并显著降低存储（35.5%–53.2%） | 定位清晰，无冲突 |
| **FiDD (ToN 2026) / MPA (TIFS 2026) / SearchAudit (TDSC 2025)** | 细粒度/可搜索公开审计与多副本/多项式承诺认证 | 均依赖外部 Owner 精确目录或倒排索引（HAI 上 1,035.6–1,846.8 MiB）；ARC-Audit 用 3.3 MiB 签名布局实现无目录公开闭包审计 | 对比扎实，RQ2 并发口径见 `[C002]` |
| **TREAT (DEBS 2024) / RepEC+ (CCPE 2022) / RampDedup (TNSE 2024)** | 面向去重/压缩数据的选择性恢复与纠删/秘密共享保护 | 缺乏无密钥公开审计，或需更高存储膨胀（$1.59\times$–$2.18\times$）；ARC-Audit 在 $1.26\times$ 下兼顾公开审计与两阶段精确修复 | 差异明确，无冲突 |
| **MixAudit (TDSC 2026) / BA-FGDIA (IoTJ 2025) / CRMRDA (TDSC 2026)** | 动态混合审计、细粒度密文去重审计与抗串谋多副本审计 | MixAudit/BA-FGDIA 缺少原生纠删恢复；CRMRDA 为 3 副本 RSA 方案（存储高 17.5$\times$–19.8$\times$，审计慢 19.8$\times$–56.9$\times$） | RQ4 闭环对比有力 |
| **本地 Zotero 24 篇 TDSC 语料（含 `ATRIA 2026`, `MIDAS 2026`, `Feng 2026`, `Ha 2026`）** | 2025–2026 年 TDSC 审计与加密去重前沿基线 | 本文已引用其中 14 篇 TDSC 原刊论文，紧贴期刊最新脉络，无重大遗漏近邻工作 | 相关工作覆盖度优秀 |

---

## 9. 方法正确性与主张支撑 / Soundness And Claim Support

| Claim / location | Inspected support | Judgment | Consequence / concern ID |
| :--- | :--- | :--- | :--- |
| **`CCG` 严格单调降容与有限终止（§IV-A, Alg. 1）** | 核验 `src/sdaggd/jointgain.py`（`DEFAULT_SAMPLE=50_000`, `MAX_REQUEUE=8`, `require_payload_gain=True`）与 `configure.py`（`11+2|G|+2k`） | **Supported**（代码与公式 100% 一致） | 无 |
| **`BST` 单批隔离密封与 4,310 B 聚合证明（§IV-B/C, Alg. 2–3）** | 核验 `secure_archive.py`（`PLAIN=4068`, `CIPHER=4096`, `HKDF-SHA256`, `ARC/ENC/v1`, Ed25519）与 `secure_audit.py` | **Supported**（6 B 头 + 48 B $\mathbb G_1$ + $133\times 32$ B = 4,310 B 精确无误） | 记号微调见 `[C005]` |
| **`AER` + `RS(10,8)` 统一校验与预算约束（§IV-D, Alg. 4, Eq. (11)）** | 核验 `secure_recovery.py` 与 `secure_rs.py`（`cost = len(canonical(m)) + 128 + stripes * 8192 <= floor(beta * B_cipher)`，虚拟零槽与修复后重验摘要） | **Supported**（代码与算法逐行吻合） | 无 |
| **形式化安全与可恢复性（§V, Prop. 1–2, Thm. 1–3）** | 逐行复核随机预言机编程、$a_j$ 均匀性、Union Bound 与等泄露模拟器 | **Supported (with scope clarification)** | 边界澄清见 `[C006]` |
| **RQ4 原生 Rust `blst` 100% 闭环与加速倍数（§VI-E, Table VII）** | 核验 `formal_v4_native_blst/COMPLETE.json`（588 obs., 5/5 Gates PASS）与 `NATIVE_BLST_REPORT.md` | **Supported**（表中所有中位数与倍率精确一致） | 单数据集泛化见 `[C002]` |
| **RQ2 原生 `blst` 324.5$\times$–344.9$\times$ 加速（§VI-C, L625）** | 核验 `exp_c_rust_blst_bench.json`（`34767.5 ms` → `100.81 ms`, `344.9x`） | **Supported** | 并发口径衔接见 `[C002]` |

---

## 10. 实验、证明与可复核性 / Evaluation And Reproducibility

- **实验设计与统计纪律**：覆盖存储（RQ1）、审计（RQ2）、纠删恢复（RQ3，含 95% Wilson 置信区间与 Bootstrap 置信区间）及 6 阶段生命周期闭环（RQ4，588 条原生 `blst` 实测 + 630 条功能闭环观测），实验深度达到 IEEE TDSC 上游水准。
- **协议与口径核查**：`§VI-A` 经压缩后为 ~391 词，非常接近 `ieee-tdsc-skeleton` 推荐的 160–360 词区间；硬件环境（i5-14600KF / Ubuntu 22.04.5 WSL2 / Rust `blst 0.3.17` / Python 3.10）披露完整，并承诺录用后开源原型与基线适配器。
- **主要改进空间**：(1) 解决 `Fig. 1–6` 字体过小问题（`[C001]`）；(2) 在 RQ2 正文直接解释多核并发口径并与 RQ4 单核 `CPU 0` 结果呼应，同时补充非周期/高熵负载边界说明（`[C002]`）；(3) 拆分 6 个超长实验与结论段落（`[C003]`）。

---

## 11. 多视角评审与综合意见 / Reviewer Perspectives And Synthesis

> 注：以下为单次评审内基于不同学科视角的模拟审稿视角整合，非独立外部审稿人投票。

- **视角 A（System / IIoT 存储审稿人）**：高度认可问题抽象（消除 1,035.6 MiB 外部目录）、工程落地完整度（6 阶段闭环 + 原生 Rust `blst` 实测）及对 11 个最新基线的扎实对比；主要顾虑集中在两点——全部实验仅跑在 HAI 21.03 单一数据集上（`[C002]`），以及 P09–P11 的图表标注字体太小、段落太密，阅读负担较重（`[C001]`, `[C003]`）。
- **视角 B（Applied Cryptography 审稿人）**：认可等泄露定义诚实（不隐瞒 BaseID 访问轨迹）以及 `Theorem 1–3` 的简洁规约，但会追问两处细节——`Theorem 3` 证明的是响应不可伪造而非完整 PoR 重绕提取（`[C006]`），以及 Alg. 3 与 Alg. 4 的批次下标略不一致（`[C005]`）。
- **视角 C（IEEE TDSC 排版与编辑视角）**：称赞编译零 Overfull、零警告、参考文献时效极佳（44.4% 为 2024–2027 年、14 篇 TDSC 原刊）、P14 左栏优先排布整齐；但明确指出 `Fig. 1–6` 存在 `3.77–4.30 pt` 细小字号不满足 IEEE CS `≥ 7 pt` 出版门槛（`[C001]`），`Fig. 1` 跨 2 页滞后与 P09/P10 栏底标题紧贴可进一步润色（`[C004]`）。
- **综合裁定**：三方视角高度一致——**科学内核与实验证据已过 TDSC 录用线，当前短板高度集中在图形可读性（`[C001]`）、段落节奏（`[C003]`）与少量表述边界（`[C002]`, `[C005]`, `[C006]`）**，无需推翻重做实验，完成一轮精准打磨即可达到强送审状态。

---

## 12. 维度评分与置信度 / Critical Reviewer Ratings

采用通用 7 维度标尺（1–10 分制，7 = 达 IEEE TDSC 录用基准，8 = 强录用）：

| Criterion / 维度 | Score (1–10) | Linked Concerns | Basis & Change Condition |
| :--- | :---: | :--- | :--- |
| **1. Novelty & Originality** | **7.5** | — | 以单一签名公开布局统一加密共享压缩下的无密钥闭包审计与两阶段精确恢复，选题切口清晰且与 11 个近邻工作边界明确。 |
| **2. Technical Soundness** | **8.0** | `[C006]` | 编码、封装、聚合审计与 RS 修复闭环严密，源码与证明对齐；补齐 Theorem 3 与 PoR 提取性的一句界定即可趋近完善。 |
| **3. Evaluation Adequacy** | **7.5** | `[C002]` | 11 基线 + 588 条原生 Rust `blst` 闭环极具说服力；单数据集泛化与 RQ2 并发口径正文衔接扣 0.5 分，补齐边界讨论可升至 8.0。 |
| **4. Clarity & Narrative Logic** | **7.0** | `[C003]`, `[C005]` | 全文主线闭环清晰、无过度宣称，但 RQ1–RQ3 与 Conclusion 存在 6 个 200+ 词文字墙及少量衔接小瑕疵；分段润色后可升至 8.0。 |
| **5. Visual & Typography Quality** | **6.0** | `[C001]`, `[C004]`, `[C007]` | 文本编译零警告且表格规范，但 `Fig. 1–6` 实测 `3.77–4.30 pt` 字号显著低于 IEEE `≥ 7 pt` 门槛，拉低本项；重绘放大字号后可升至 8.0+。 |
| **6. Reproducibility & Artifacts** | **8.0** | `[C008]` | WSL 源码结构规范、5 项硬门禁全部 PASS、数据指纹锁定，可复现性远超同类平均水平。 |
| **7. Venue Fit (IEEE TDSC)** | **8.0** | `[C009]` | 兼顾可靠性、安全证明与系统实测，参考文献与结构高度契合 TDSC 2025–2026 发表风格。 |
| **Overall Recommendation** | **Weak Accept (7.4 / 10)** | `[C001]–[C009]` | 解决 `[C001]` 图形字号与 `[C002]`/`[C003]` 后可达 **Accept (8.0+)** 送审水准。 |
| **Reviewer Confidence** | **4.5 / 5** | — | 全文源码 + 逐页 PDF + WSL 核心代码与原始汇总产物交叉验证。 |

---

## 13. 作者关键问题与改判条件 / Questions And Decision Conditions

1. **针对 `[C001]`（图形可读性）**：能否将 `Fig. 2–6` 放大至 `0.94–0.98\textwidth` 并在绘图脚本中提高刻度与数据标注字号，同时简化或放大 `Fig. 1` 底部细小文字，确保最终 PDF 中所有非下标文字 $\ge 7.0\text{ pt}$？*（完成即消除最显眼的 Major 扣分项）*
2. **针对 `[C002]`（泛化与口径）**：在非周期或高熵 IIoT 负载下（当 `CCG` 大量触发 RAW fallback 时），`ARC-Audit` 的存储与 `Uniform` vs. `Dictionary` 保护策略的退化行为是否能在正文用 2–3 句明确界定？同时是否在 RQ2 正文直接解释 `Table V` 的多核并发差异并指向 RQ4 单核 `CPU 0` 实测？*（补充后可显著降低 System Reviewer 的质疑风险）*
3. **针对 `[C006]`（证明边界）**：是否同意在 `Theorem 3` 末尾补充一句说明“标准多轮重绕可进一步给出完整 PoR 提取性”，以防密码学审稿人质疑？

---

## 14. 修改优先级与复审记录 / Action Priorities And Re-Review

| ID | Priority / Severity | Required Change | Why It Matters | Status / Version |
| :--- | :--- | :--- | :--- | :--- |
| **C001** | **P0 / Major** | 重绘/调宽 `Fig. 1–6`（`0.94–0.98\textwidth` 并调大标注与刻度字号），确保 PDF 中所有非下标文字 $\ge 7.0\text{ pt}$，同步将 `Fig. 4` 内 `ARC-Idx` 统一为 `ARC-Indexed` | 直接满足 IEEE TDSC 图形出版硬门槛，消除审稿人第一眼阅读障碍 | `unresolved` (`7e43ad0`) |
| **C002** | **P0 / Major** | 在 RQ2 正文 L625 显式点明 `Table V` 的 14% 多核并发口径并呼应 RQ4 单核 `CPU 0` 实测；在 §VI-B/§VII 补充高熵/异构负载下的 RAW fallback 退化边界说明 | 堵住 System Reviewer 最常提出的数据口径与外部有效性追问 | `unresolved` (`7e43ad0`) |
| **C003** | **P1 / Minor** | 将 `L596` (RQ1)、`L605/L625` (RQ2)、`L658/L680` (RQ3) 与 `L712` (Conclusion) 6 个 195–252 词长段各拆分为 2 个焦点段落 | 显著改善 P09–P13 阅读节奏，对齐 Zotero TDSC 标杆段落颗粒度 | `unresolved` (`7e43ad0`) |
| **C005** | **P1 / Minor** | L596 补半句说明 Owner base catalog 的用途/可丢弃性；统一 Alg. 4 与 Alg. 3 的批次下标风格 | 消除细节逻辑跳变与符号微小不一致 | `unresolved` (`7e43ad0`) |
| **C006** | **P1 / Minor** | 在 `Theorem 3` (L554) 末补充一句界定“响应不可伪造 vs. 标准重绕 PoR 提取性” | 预防 Crypto Reviewer 挑剔证明边界 | `unresolved` (`7e43ad0`) |
| **C004** | **P2 / Minor** | 拆分长段时顺带优化 P09 左栏底 `B. RQ1` 与 P10 右栏底 `D. RQ3` 的 2 行紧贴现象，评估是否可将 `Fig. 1` 前移靠近 P02/P03 | 进一步提升双栏版面呼吸感与图文临近度 | `unresolved` (`7e43ad0`) |
| **C007** | **P2 / Minor** | 微调 L57 与 L706 断词消除仅存的 2 处轻度 `Underfull \hbox` | 实现编译日志 100% 零告警 | `unresolved` (`7e43ad0`) |
| **C008** | **P2 / Minor** | 清理 `references.bib` 中 2 条未引用条目（`Bowers2009PORTheory`, `Yang2026CPABEAudit`） | 保持投稿源码包整洁 | `unresolved` (`7e43ad0`) |
| **C009** | **P2 / Minor** | 终稿补回真实作者与 `IEEEbiography` 后复核总页数（建议稳控在 14 页内） | 控制 MOPC 超页费并保持末页美观 | `unresolved` (`7e43ad0`) |
