# ARC-Audit (IEEE TDSC) 投稿前完整评审报告

- **评审对象**：`D:\study\notes\PaperNotes\06_MyPaper\Iot_paper_revise\main.tex`（commit `1b3ea06`，726 行，14 页 `main.pdf`）
- **交叉核验资产**：
  - WinDesk 稿件、编译日志与 6 幅矢量图（`figures/architecture.pdf`、`c1–c3` 五幅实验图）
  - WinDesk 本地 Zotero 仓库（`C:\Users\Administrator\Zotero\zotero.sqlite`，24 篇已发表 IEEE TDSC 论文及 21 篇实测结构基准）
  - WslDesk 正式实验记录（`/home/zsw/codes/Paper/Exp/Iot_Audit_MY/results/route_a_lifecycle_perf/formal_v4_native_blst/`：`COMPLETE.json`、`table_rq4_compact.tex`、`NATIVE_BLST_REPORT.md`，588 条原生 `blst` 观测）
- **评审模式**：`full`（科学严谨性 + 内部叙述逻辑 + 排版视觉 + 代码/数据一致性；按要求**忽略作者信息、致谢与作者简介**，不改动稿件）

---

## 1. 总体结论与投稿就绪度判定

**综合评级：Accept with Minor Revisions（接近 IEEE TDSC 直接投稿标准）**

论文的核心系统问题（加密引用下的“无密钥公开审计 vs. 授权精确恢复”信息不对称）、统一布局方案（CCG + BST + PACA + AER）、形式化安全证明（2 条 Proposition + 3 条 Theorem，含 `co-CDH` 归约与等泄漏机密性）以及实证证据链（尤其是最新补齐的 `formal_v4_native_blst` 588 条原生 Rust `blst` 全闭环实测）已经形成高质量闭环，足以支撑在 IEEE TDSC 发表。

当前**无致命科学硬伤**，但本次深度复核发现了 **2 处数值口径轻微冲突**、**1 处核心成果在结论段被低估**，以及 **4 处排版与段落可读性瑕疵**。用约 30 分钟完成这些局部微调后，稿件可达到极高水准的 TDSC 初投状态。

---

## 2. 七维评审评分卡（满分 10 分，基准：IEEE TDSC 2025–2026 已发表论文）

| 评估维度 | 评分 | 核心评语 |
| :--- | :---: | :--- |
| **1. 问题重要性与场景契合度** | **8.5 / 10** | 精准切中 IIoT 共享压缩归档中“审计与恢复耦合”的真实工程痛点，高度契合 TDSC 系统安全与可靠性定位 |
| **2. 技术原创性与机制深度** | **8.5 / 10** | 以单一签名公开布局统一 $U(T)$ 闭包审计与 $D(T)$ 两阶段精确恢复，设计干净且无外部依赖目录 |
| **3. 理论与安全性证明严谨性** | **8.5 / 10** | 14 条独立公式，EUF-CMA/CR、KDF+AEAD 混合论证、Type-3 `co-CDH` 归约与 $1/(q-1)$ 篡改检出界严密闭环 |
| **4. 实验完备性与证据可信度** | **8.5 / 10** | 11 个外部基线 + 内部消融 + 588 条原生 Rust `blst` 闭环实测（5 项硬门禁全 PASS）；存在 2 处细节数字口径需对齐 |
| **5. 内部叙述逻辑与结构连贯性** | **8.0 / 10** | 宏观论证链完整、全文 0 处第一人称；主要扣分在 RQ1–RQ4 出现 4 个 200–327 词长段，以及结论未充分释放原生 `blst` 实测优势 |
| **6. 排版、图表与算法呈现质量** | **7.5 / 10** | 编译零警告（0 Overfull、0 Undef、3 条轻微 Underfull）；主要扣分在 `Table I` 源码塞入 `\itemize` 导致先见表后见引用、`Alg. 4` 漂移至 §V 安全证明页、末页硬编码 `\IEEEtriggeratref{36}` |
| **7. 可复现性与边界诚实度** | **9.0 / 10** | 硬件/软件环境、适配器边界、故障选页条件、访问模式泄露与开源承诺披露透明 |

---

## 3. 逐项问题清单（按严重程度分级，附精确位置与反向核查）

### P0 / Major（投稿前强烈建议修正，共 3 项）

#### [C1] 两处相邻章节/表注之间的数值口径轻微冲突（Confirmed Inconsistency）
1. **SearchAudit 持久化状态：`1,846.8 MiB`（L635）vs. `1,810.7 MiB`（L711）**
   - **位置**：RQ2 正文 L635 写 `SearchAudit's 1,846.8 MiB persisted state (including a 1,765.8 MiB inverted index)`；Table VII 表注 L711 写 `SearchAudit also persists 1,810.7 MiB index/tag state`。
   - **反向核查**：差值 `36.1 MiB` 来自是否把已计入云端存储的审计标签重复计入外部索引状态（Table VII 中 `2,923.6 MiB = 77.3 MiB 云端 + 1,035.6 MiB 目录 + 1,810.7 MiB 索引/状态`）。数据本身真实，但读者对照 L635 与 L711 会误以为数字写错了。
   - **修复建议**：在 L711 明确写为 `extra 1,810.7 MiB index/state beyond cloud storage`（或在 L635 括号注明其中 `36.1 MiB` 属于云端审计标签，额外常驻状态为 `1,810.7 MiB`）。
2. **Table III `Owner (KiB)` 口径：`3,206.7/2,723.4 KiB`（L606）vs. `3,053.5/2,546.7 KiB`（L602）**
   - **位置**：RQ1 正文 L606 将整列 `3,206.7/2,723.4 KiB` 直接称为 `an optional plaintext base catalog at the owner`，而紧邻上方的 Table III 表注 L602 写明 `Owner includes ARC-Audit's optional plaintext base catalog (3,053.5/2,546.7 KiB)`（其余 `153.2/176.7 KiB` 为属主私有状态与密钥）。
   - **修复建议**：将 L606 改为 `owner-side private state (3,206.7/2,723.4 KiB, dominated by an optional plaintext base catalog)`，与表注 L602 完全一致。

#### [C2] 结论段（Conclusion）未充分释放最新原生 Rust `blst` 闭环实测成果（Narrative Under-Claim）
- **位置**：§VII Conclusion（L718）。
- **问题**：WSL `formal_v4_native_blst` 已用真实原生 `blst` Worker 完成 588 条全闭环实测，$r=256$ 下 ARC-Audit 端到端审计+修复仅 **`213.1–218.4 ms`**，实测全面快于 `FiDD+RepEC+`（`1.27×–1.31×`）、`MPA+TREAT`（`2.15×–2.21×`）、`CRMRDA`（`19.8×–20.3×`）与 `SearchAudit+RampDedup`（`21.7×–22.2×`），彻底消除了“Python 原型慢 / 依赖拟合投影”的最大审稿隐患。但 Conclusion 末句仍只强调 `1.03×–3.47× faster batch repair`，漏掉了最亮眼的端到端原生闭环实测提速！
- **修复建议**：在 L718 末句补充 `213.1--218.4 ms native blst audit+repair at r=256 (1.27x--22.2x faster than all baselines)`。

#### [C3] `Table I` 源码硬插在 Introduction `\itemize` 中且先于正文引用出现（Layout & Float Defect）
- **位置**：`main.tex` L66–85（插在 `\begin{itemize}` 的第 1 条与第 2 条 `\item` 之间），Rendered P02；正文首次引用 `Table~\ref{tab:lit-compare}` 在 P03（§II-C 末尾 L109）。
- **问题**：① 读者在第 2 页看到总对比表时，正文中还没有任何句子引出它（`delta = -1`）；② 把 `table*` 写在 `\itemize` 列表内部在 LaTeX 排版中属于非规范写法。
- **修复建议**：将 `Table I` 移到 `Section II` 开头（`\section{Related Work}` 后），并在 §II 开头补一句 10 词总领（`Table~\ref{tab:lit-compare} summarizes the capabilities of ARC-Audit and eleven representative schemes.`），同时删去 L109 重复句。

---

### P1 / Moderate（显著提升排版观感与阅读流畅度，共 4 项）

#### [C4] `Algorithm 4` 跨页漂移至 §V 安全性证明内部（Float Placement）
- **位置**：§IV-D（AER 正文）位于 **P06**，但 `Algorithm 4` 漂移到了 **P07（§V-B 内部）**。
- **原因**：升级为 `algpseudocode` 后，4 个算法总行数增加，P05 放了 Alg. 1+2、P06 放了 Alg. 3，导致 Alg. 4 被挤到 P07。
- **修复建议**：把 `Algorithm 4` 源码位置在 §IV-D 中稍微提前（放到 `\subsection{Authenticated Exact Recovery...}` 开头或 `\emph{Budgeted RS(10,8)...}` 之前），尝试让 Alg. 3 与 Alg. 4 同落 P06 或紧贴 §IV-D。

#### [C5] Section VI 存在 4 个超长“文字墙”段落（Paragraph Readability）
- **位置**：RQ1 L606（~200 词）、RQ2 L635（197 词）、RQ3 L690（218 词）、RQ4 L714（**258 词**）与 L716（**327 词**）。
- **对标 Zotero TDSC 标杆**：本地 21 篇 TDSC 论文（如 Zhang 2026、Miao 2025、Pan 2026）的实验分析段通常控制在 **100–160 词/段**，每段聚焦 1 个核心指标（时延 / 流量 / 存储）。当前 RQ4 的 L714 和 L716 两段合计近 600 词，双栏排出来几乎占满整栏，阅读负担较重。
- **修复建议**：在不删减任何数据的前提下，将 L714 拆为「原生 `blst` 闭环时延与扩展性」+「全栈墙钟耗时」两段，将 L716 拆为「S4 批量修复与流量」+「总常驻存储对比」两段。

#### [C6] L606 手工硬编码子节字母引用 `Section~\ref{sec:eval}-C/E`（LaTeX Hygiene）
- **位置**：`main.tex` L606。
- **修复建议**：改为显式标签引用（如 `Sections~\ref{sec:audit} and~\ref{sec:rq4}` 或给 §VI-C 补 `\label{sec:rq2}` 后写 `Sections~\ref{sec:rq2} and~\ref{sec:rq4}`）。

#### [C7] 第 14 页参考文献平衡检查（`\IEEEtriggeratref{36}`）
- **位置**：`main.tex` L722（`\IEEEtriggeratref{36}`），Rendered P13（8,190 chars）+ P14（3,925 chars）。
- **观察**：当前 P13 放了 Conclusion + `[1]–[35]`，P14 放了 `[36]–[47]`（占约半页）。若后续单盲正式投稿时不加作者简介，可微调 `\IEEEtriggeratref` 让末页两栏平衡；若计划加上作者简介与致谢，当前 P14 预留的半页空间恰好合适，无需改动。

---

### P2 / Minor（细节打磨与审稿预判，共 2 项）

1. **摘要字数提示（L49）**：当前摘要已完全移除 `$` 数学模式（合规），实测 **208–209 词**，仅比 IEEE CS 官方指南的 200 词上限多 ~8 词；通常初审不卡，若想绝对零风险可随时顺手削去 10 词。
2. **审稿人高频质疑预判（已在正文诚实披露，无需改实验）**：
   - *不可变日批次 vs. 动态更新*：§III-A（L115）与 §VII（L720）已明确界定归档边界；
   - *单数据集（HAI 21.03）泛化*：通过双独立分段、7 个日批次与成本确认 RAW 回退机制（§IV-A、§VI-B）建立了最坏不劣化保障；
   - *BaseID 访问模式泄露*：§III-C（L135）、§V-B（L492、L511）与 §VII（L720）已形成完整诚实披露，无安全声明漏洞。

---

## 4. 本地 Zotero TDSC 标杆横向对标

对照 `C:\Users\Administrator\Zotero` 中 24 篇已发表 IEEE TDSC 论文（2021–2026）及 `ieee-tdsc-skeleton` 统计基准：

| 维度 | 21 篇 TDSC 标杆中位数 | 本文（ARC-Audit）实测 | 对标结论 |
| :--- | :---: | :---: | :--- |
| **总页数** | 15 页（12–18 页） | **14 页** | 完全契合标准 TDSC 篇幅 |
| **正文纯词数** | ~9,050 词（14p 标杆 Zhang 2026 约 7,069 词） | **6,549 词**（不含图表/算法/公式） | 紧凑精炼，接近 14 页标杆 |
| **实验节占比** | 18.9% | **36.8%**（2,412 词） | 实验充分，但 RQ1–RQ4 单段偏密，拆短段后可读性更佳 |
| **正式定理/命题/算法** | 3 Theorem + 0–5 Alg | **2 Prop + 3 Theorem + 4 Alg** | 形式化完整度高于中位数 |
| **参考文献数量与规范** | 43.5 篇（34–66 篇） | **47 篇**（全作者、无 `--`、正式顶会/顶刊页码齐备） | 达标且格式优良 |

---

## 5. 最小改动修复路线图（预估耗时 ~20 分钟，保持 14 页）

1. **修正 C1（必做）**：统一 SearchAudit `1,846.8 vs 1,810.7 MiB` 与 Table III Owner `3,206.7 vs 3,053.5 MiB` 两处口径说明。
2. **修正 C2（必做）**：在 Conclusion（L718）补入原生 `blst` 闭环实测优势（`213.1–218.4 ms` @ $r=256$，`1.27×–22.2×` 提速）。
3. **修正 C3 + C4（强烈推荐）**：将 `Table I` 移出 `\itemize` 放到 §II 开头并首段引用；微调 `Alg. 4` 源码位置使其紧贴 §IV-D。
4. **修正 C5 + C6（推荐）**：将 RQ4 两个 258/327 词长段自然拆分为 4 个聚焦短段；修复 L606 `Section~\ref{sec:eval}-C/E` 硬编码。
