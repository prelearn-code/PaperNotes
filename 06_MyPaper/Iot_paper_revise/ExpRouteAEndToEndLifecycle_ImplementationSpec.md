# ARC-Audit 端到端全流程（去重 + 审计 + 恢复 + 再审计）实验实现与执行规范

> **同步说明**：本文件与 WSL 实验仓库中的 `/home/zsw/codes/Paper/Exp/Iot_Audit_MY/docs/ExpRouteAEndToEndLifecycle_ImplementationSpec.md` 保持一致，供本机 AI 编码代理（Codex / Claude Code 等）直接读取并执行实现。
> **硬性红线**：严禁修改或覆盖任何已冻结的正式实验目录（如 `results/route_a_secure/dual_hai_20261008_v3/`、`results/route_a_crossfile_v1/`、`deliverables/`）；所有新代码与新结果必须写入独立新目录。

---

## 1. 实验目标与核心科学问题（RQ4 / End-to-End Lifecycle）

当前论文已分别验证了 RQ1（SDA-GGD 共享压缩）、RQ2（无密钥依赖闭包公开聚合审计）与 RQ3（受预算约束的两阶段精确恢复）。本实验补齐**全流程闭环实证**，统一评估以下 6 个阶段在**同一份真实 HAI 21.03 数据归档**上的联动表现：

1. **Stage 1（去重与安全封装）**：数据去重/压缩、加密、生成公开审计标签与冗余保护结构（RS 侧车或多副本）。
2. **Stage 2（故障前公开审计）**：在无解密密钥条件下发起新鲜挑战，验证返回 `ACCEPT`。
3. **Stage 3（擦除与主动篡改检出）**：注入两类故障——(a) 擦除受保护关键页（1–2 页）；(b) 1-byte 密文比特翻转篡改——验证公开审计 100% 返回 `REJECT`。
4. **Stage 4（授权恢复与密文修复）**：在擦除或篡改视图下执行恢复，验证解码记录与原始 HAI CSV 真值逐字段一致（精确匹配），同时记录无容错方案的失败率。
5. **Stage 5（修复回写后的新鲜再审计）**：将修复后的密文页写回隔离云视图，用**新 nonce** 发起公开再审计，验证是否**复用原审计标签（零重签、零重打标签）**即可 100% 返回 `ACCEPT`。
6. **Stage 6（超容错负面断言）**：注入超出容错阈值的擦除（如 RS$(10,8)$ 单条带缺失 $\ge 3$ 槽位、或所有副本均丢失），验证恢复接口 100% 返回 $\bot$（拒绝部分或未认证数据）。

---

## 2. 并行对比方案总览（内部对照 + 双赛道外部基线）

所有方案统一在 **HAI 21.03 完整七日批次**（`train1`: 3 天 216,001 条；`train2`: 4 天 226,801 条）上运行，采用相同的物理页大小（明文切片 $P_0 = 4{,}068\text{ B}$，密文页上限 $4{,}096\text{ B}$）与相同的故障注入种子。

| 组别 | 方案标识 | 来源 / 论文 | 去重机制 | 公开审计机制 | 容错恢复机制 | 代码现状 |
|---|---|---|---|---|---|---|
| **内部对照** | `ARC-Audit-b10` / `ARC-Audit-b30` | 本文完整方案 | SDA-GGD | Public-Aggregate (BLS12-381) | Exact 两阶段 + RS$(10,8)$ ($\beta=0.10 / 0.30$) | **WSL 已有**（冻结归档可直接复用） |
| **内部对照** | `ARC-Conservative` | 本文保守对照 | SDA-GGD | Public-Aggregate (BLS12-381) | Conservative ($U(T)$) + RS$(10,8)$ ($\beta=0.10$) | **WSL 已有** |
| **内部对照** | `ARC-NoEC` | 本文无纠删码对照 | SDA-GGD | Public-Aggregate (BLS12-381) | Exact，无 RS 侧车 | **WSL 已有** |
| **赛道 A（新补 3 篇顶刊外部基线）** | `Liu2025` (`BA-FGDIA`) | IEEE IoTJ 2025 (`[28]`) | 细粒度块级内外去重 + 重构矩阵 $\tilde{M}$ + CBF | BLS 配对聚合 + 代理重签名标签 | 基于 $\tilde{M}$ 与 CBF 检索重构（**无原生纠删码**） | **WSL 缺失，需按第 4.1 节新实现** |
| **赛道 A（新补 3 篇顶刊外部基线）** | `Pan2026` (`Mixed-Audit`) | IEEE TDSC 2026 (`[33]`) | MLE 块级去重 + 增强 MHT | HVT 配对混合审计（全加密模式） | 直接取回解密（**无原生纠删码**） | **WSL 缺失，需按第 4.2 节新实现** |
| **赛道 A（新补 3 篇顶刊外部基线）** | `Li2026` (`CRMRDA`) | IEEE TDSC 2026 (`[19]`) | 无跨字段去重（多副本 $m=3$） | RSA 模幂多副本常规+特殊挑战审计 | 完好副本直接恢复并重建失效副本 | **WSL 缺失，需按第 4.3 节新实现** |
| **赛道 B（已有最强组件拼接基线）** | `FiDD+RepEC` | `FiDD` (`[29]`) + `RepEC-Core` (`[41]`) | SDA-GGD 归档 + 1,035.6 MiB 外部目录 | FiDD Type-III 配对聚合 | RepEC-Core (RCF 复制 + RS(4,3), $1.59\times$) | **WSL 已有核心适配器，需按第 5 节桥接** |
| **赛道 B（已有最强组件拼接基线）** | `MPA+TREAT` | `MPA` (`[35]`) + `TREAT` (`[5]`) | SDA-GGD 归档 + 1,035.6 MiB 外部目录 | MPA (KZG + Merkle) | TREAT (4-of-5 RLNC, $1.29\times$) | **WSL 已有核心适配器，需按第 5 节桥接** |

> **公平性声明（必须写入回执与实验记录）**：与主稿 Table I 脚注保持一致，所有外部方案均以**组件级密码学与编码适配器**实现，剥离区块链共识、链上 Gas 与多用户密钥协商层；所有配对类基线统一运行在同一 `py-ecc` BLS12-381 后端（并可附带记录 `Li2026` 的标准 2048-bit RSA 模幂开销）。对无原生纠删码的 `Liu2025` 与 `Pan2026`，**原生口径**必须如实记录擦除恢复失败（0%），严禁伪造容错能力；可额外选跑一个明确标注为 `+ExtRS(10,8)` 的对照行以对比外挂冗余后的存储与索引代价。

---

## 3. WSL 现有资产与目录规划

### 3.1 可直接复用的冻结输入与源码（只读！）
- **Python 环境**：`/home/zsw/codes/Paper/Exp/Iot_Audit_MY/.venv-plan16/bin/python`
- **主稿冻结归档（7 个日批次）**：
  `/home/zsw/codes/Paper/Exp/Iot_Audit_MY/results/route_a_secure/dual_hai_20261008_v3/full/builds/{train1_2020-07-11..13, train2_2020-07-31..08-03}/`
- **主稿冻结 ARC-Audit 源码**：
  `/home/zsw/codes/Paper/Exp/Iot_Audit_MY/results/route_a_secure/dual_hai_20261008_v3/full/source_snapshot/sandbox/route_a_secure/`
  - `secure_archive.py`（`PLAIN=4068`, `CIPHER=4096`, `decrypt`, `load_snapshot`）
  - `secure_audit.py`（`request(snapshot, tags, targets, fetch, policy='public', backend='aggregate', ...)`）
  - `secure_recovery.py`（`recover(snapshot, master, targets, fetch, policy='exact'|'conservative')`, `dictionary_pages`, `conservative`, `exact_pages`）
  - `secure_rs.py`（`create_sidecars`, `ProtectedFetch`）
- **参考闭环模板**：`/home/zsw/codes/Paper/Exp/Iot_Audit_MY/sandbox/route_a_crossfile_v1/c3_pilot.py`（已实现 6 项断言结构）
- **赛道 B 已有组件**：
  - `sandbox/baseline_minimum/fidd_core.py`、`owner_layout.py`、`cipher_recovery.py`
  - `sandbox/route_a_final/repec.py`、`sandbox/route_a_final/treat.py`
  - `sandbox/route_a_secure/` 或 `results/route_a_secure/reduced_literature_plan57_v3/` 中的 MPA/FiDD/RepEC/TREAT 适配代码（实现前先 `ls` 核对最新版本）

### 3.2 新代码与结果目录（严格隔离）
```text
sandbox/route_a_lifecycle/
├── __init__.py
├── common.py                  # 统一接口协议、隔离云视图、故障/篡改注入器、CSV真值校验
├── arc_lifecycle.py           # ARC-Audit (b10/b30), ARC-Conservative, ARC-NoEC 闭环适配器
├── ext_liu2025.py             # Track A: Liu2025 (BA-FGDIA, IEEE IoTJ 2025) 适配器
├── ext_pan2026.py             # Track A: Pan2026 (Mixed-Audit, IEEE TDSC 2026) 适配器
├── ext_li2026.py              # Track A: Li2026 (CRMRDA, IEEE TDSC 2026) 适配器
├── ext_composites.py          # Track B: FiDD+RepEC-Core 与 MPA+TREAT 组合闭环适配器
├── run_lifecycle.py           # 主入口：支持 --profile pilot|formal --tracks all|internal|track_a|track_b --resume
└── test_lifecycle.py          # 单元测试（正/负断言、篡改必拒、修复后原标签复审必过）

results/route_a_lifecycle/
├── pilot_check/               # 小规模资格验证输出（每批次 2 案例）
└── formal_v1/                 # 正式实验输出（observations.csv, summary.json, COMPLETE.json, SHA256.json）
```

---

## 4. WSL 缺失外部方案（赛道 A）的详细算法与适配规范

以下 3 篇论文在 WSL 仓库中尚无实现，算法细节均从本地 Zotero 原文 PDF 核对提取。编码代理须严格按以下数学公式与工程适配边界实现。

---

### 4.1 方案 A1：Liu2025 — `BA-FGDIA`（IEEE IoTJ 2025, `[28]`）
> **原文**：B. Liu et al., *"Blockchain-Assisted Fine-Grained Deduplication and Integrity Auditing for Outsourced Large-Scale Data in Cloud Storage,"* IEEE Internet of Things Journal, vol. 12, no. 12, pp. 21662–21678, 2025.

#### 4.1.1 核心算法原理（原文 Section IV）
1. **数据分块与细粒度内外去重（Duplication Detection）**：
   - 将文件 $F$ 划分为 $n$ 个等长块 $\vec{F} = \langle m_1, \dots, m_n \rangle$（本实验统一采用 $4{,}068\text{ B}$ 明文切片，与 ARC-Audit 对齐）。
   - **收敛加密（MLE）与去重标签**：每块计算确定性密钥 $k_i = h_5(m_i)$、密文 $c_i = \mathrm{Enc}_{k_i}(m_i)$（AES-256-CTR/GCM 固定零 nonce 以保证同明文同密文），以及局部去重标签 $tag'_i$；CSP 通过双线性配对或规范哈希计算最终块去重标签 $tag_i$。
   - **内部与外部去重**：
     - 内部去重：同一批次内相同 $tag_i = tag_j$（$i < j$）仅保留首个非重复块 $c_i$，并在上三角**重构矩阵** $M_{n\times n}$ 中标记 $e_{i,j} = 1$；
     - 外部去重：跨日批次查询已有非重复集 $DB_{\text{Nodup}}$，若命中历史批次 $F^*$ 的块，则标记 $e_{i,i} = \mathrm{Tag}(F^*)$ 并在 **Counting Bloom Filter (`CBF`)** 中插入可搜索重复位置陷门 $T_{l_i} = h_3(\text{index}_s \| \mathrm{Tag}(F) \| \text{id} \| \text{index}_t \| tag_{\text{index}_t}^*)$。
   - **重构数组压缩**：将上三角矩阵 $M$ 压缩为一维数组 $\tilde{M}$ 存储（下标 $k = [(i-1)(2n-i+2) + 2(j-i)]/2$）；对于稀疏非零项，实际工程采用稀疏压缩存储并如实统计序列化字节数，同时统计 `CBF` 与稀疏求和密文树 `SD` 的存储开销。
2. **认证标签与公开聚合审计（Integrity Auditing）**：
   - 对非重复密文块 $c_i$（拆分为 $s = 133$ 个 31-byte 标量扇区 $c_{i,j} \in \mathbb{F}_q$，与主稿 `py-ecc` BLS12-381 统一），计算 BLS 同态认证标签 $\sigma_i = \left(H(W_i) + \sum_{j=1}^s c_{i,j} u_j\right)^{sk_0} \in \mathbb{G}_1$（采用加法群记号与 `py-ecc` 一致）。
   - **含重复块的审计挑战与代理重签名（Proxy Re-signature）**：
     - 给定目标记录集 $T$，通过所有者维护的块映射得到目标逻辑块集合 $Q = \{\delta_i\}_{i=1}^\lambda$ 及挑战权重 $\vartheta_i \in \mathbb{F}_q^*$。
     - 对 $Q$ 中的非重复块，直接聚合 $\psi_0 = \sum_{\delta_i \notin \text{Dup}} \vartheta_i \sigma_{\delta_i}$；
     - 对 $Q$ 中的内部/外部重复块 $\delta'_j$，CSP 通过 $\tilde{M}$ 与 `CBF` 定位备份块 $c_\epsilon$ 及其标签 $\sigma_\epsilon$，向 $K$ 个代理（组件级适配取门限 $K=3$ 的 Shamir/Lagrange 重签名）请求重签名差值项 $A_{\delta'_j} = H(\text{Tag}(F) \| \delta'_j \| h_3(c_\epsilon) - \text{Tag}(F) \| \epsilon \| h_3(c_\epsilon))^{r \cdot sk_0}$，再聚合得 $\psi_1$ 与扇区线性组合 $\phi_j = \sum_{i=1}^\lambda \vartheta_i c_{\delta_i, j} \pmod q$。
     - 验证者通过双线性配对核验 $(\psi_0, \psi_1, \phi)$ 与挑战承诺的一致性。
3. **数据取回与容错边界（Data Retrieval）**：
   - 正常视图下，CSP 依据 $\tilde{M}$ 与 `CBF` 定位去重后的实际密文块并返还给客户端，客户端用保存的收敛密钥解出明文并还原记录。
   - **原生容错能力**：原文**不含纠删码或副本冗余**。一旦某非重复块（或其被引用的外部备份块）发生擦除或篡改：
     - Stage 3 公开审计 100% 检出并返回 `REJECT`；
     - Stage 4 原生恢复**失败（返回 $\bot$，恢复率 0%）**，无法进入 Stage 5 再审计。

#### 4.1.2 组件级实现要点（`ext_liu2025.py`）
- **输入**：直接使用与 ARC-Audit 相同的原始 7 日 CSV 规范化明文流（按 $4{,}068\text{ B}$ 切块，模拟无跨字段 SDA-GGD 时的块级细粒度去重，从而真实反映 IIoT 数值流上“块级去重 vs. 跨字段共享基压缩”的存储差距）。
- **必须记录的存储账本**：`unique_cipher_bytes` + `tag_bytes` + `recon_array_M_bytes` + `cbf_bytes` + `owner_key_index_bytes`（收敛密钥表 + 记录-块索引）。
- **必须实现的负面测试**：(1) 1-byte 密文篡改 $\to$ 配对审计 `REJECT`；(2) 擦除 1 个被引用的非重复块 $\to$ 审计 `REJECT` 且原生恢复返回 `recovered=False`。

---

### 4.2 方案 A2：Pan2026 — `Mixed-Audit`（IEEE TDSC 2026, `[33]`）
> **原文**：C. Pan et al., *"Blockchain-Enabled Efficient Deduplication and Mixed Auditing for Dynamic Cloud Data,"* IEEE Trans. Dependable and Secure Computing, vol. 23, no. 2, pp. 3554–3570, Mar./Apr. 2026.

#### 4.2.1 核心算法原理（原文 Section IV-B）
1. **MLE 扇区加密与块级去重（Data Upload & Deduplication）**：
   - 将文件切分为 $n$ 块（每块 $4{,}068\text{ B}$，含 $s = 133$ 个 31-byte 扇区 $m_{i,j} \in \mathbb{F}_q$）。在本 IIoT 加密归档场景下，所有块均属机密块（$I_1 = \varnothing, I_2 = \{1,\dots,n\}$）。
   - **扇区级收敛加密**：$k_{i,j} = H_1(m_{i,j})$，$c_{i,j} = H_3(k_{i,j}) \oplus m_{i,j}$；块级去重标签 $tg_i = H_1(c_i)$，文件标签 $t = g^{H_1(F)}$。
   - **去重流程**：CSP 检查 $tg_i$ 仅保留唯一块集合 $C_u$ 及唯一标签集合 $T_u$；用户用 ECC（Secp256k1 / 等价 32B 封装）加密各扇区密钥生成 `{Key_i}` 外包存储，并由 CSP 构建增强型 **Merkle Hash Tree (`eMHT`)**（节点三元组 `(h, lN, p)`，叶节点 $h_i = tg_i$，根为 $w_r$）。
2. **HVT 认证标签与聚合审计（Mixed Auditing）**：
   - 对每个唯一块 $c_i \in C_u$，原文定义：
     $$\sigma_i = \left(H_2(s \| tg_i) \cdot \prod_{j=1}^s r_j^{c_{i,j}}\right)^{y_i}, \qquad Y_i = g^{y_i}$$
   - **⚠ 关键代数修正（务必注意）**：原文 Algorithm 2 第 6 行写作 $e(\sigma_c, g) = e\bigl(\prod_{i=1}^z (H_2(s\|tg_{x_i})^{v_i} \prod_j r_j^{P_j}), \prod_{i=1}^z Y_{x_i}\bigr)$，但若每个块使用不同的 $y_i$，右侧合并成单个配对在代数上不成立（会多出交叉项 $y_a \neq y_b$）。在适配实现中采用**标准可验证实例化**：同一批次（或同一去重密文组）共享批次审计密钥 $y_b \in \mathbb{F}_q^*$（$Y_b = y_b g_2 \in \mathbb{G}_2$），在 Type-3 BLS12-381 下：
     - 标签：$\sigma_i = y_b \left(H_2(s \| tg_i) + \sum_{j=1}^s c_{i,j} r_j\right) \in \mathbb{G}_1$
     - 挑战：`Chal = (Q, {v_i})`（针对目标记录对应的唯一块集合 $Q$，采用确定性 PRF 展开权重 $v_i \in \mathbb{F}_q^*$）
     - 证明：$P_j = \sum_{i \in Q} v_i c_{i,j} \pmod q$，$\sigma_c = \sum_{i \in Q} v_i \sigma_i \in \mathbb{G}_1$
     - 验证：$e(\sigma_c, g_2) \stackrel{?}{=} e\left(\sum_{i \in Q} v_i H_2(s \| tg_i) + \sum_{j=1}^s P_j r_j,\; Y_b\right)$
     - 并在回执 `adaptation_notes` 中明确记录此代数实例化说明。
3. **数据取回与容错边界**：
   - 客户端取回目标记录对应的块 $c_i$ 及密钥密文 `Key_i`，解出 $k_{i,j}$ 后反异或得 $m_{i,j}$。
   - **原生容错能力**：无纠删码/多副本保护。擦除或篡改关键块时，Stage 3 公开审计 100% 检出（`REJECT`），Stage 4 原生恢复失败（0%），无法进入 Stage 5 再审计。

#### 4.2.2 组件级实现要点（`ext_pan2026.py`）
- **必须记录的存储账本**：`unique_cipher_bytes` + `hvt_tag_bytes` + `emht_bytes` + `encrypted_sector_key_bytes`（注意：Pan2026 每扇区一个密钥，即使块级打包加密，密钥密文元数据也是显著开销，须按实测字节记录）。
- **必须实现的负面测试**：1-byte 篡改 $\to$ 配对审计 `REJECT`；擦除 1 块 $\to$ 审计 `REJECT` 且原生恢复返回 `recovered=False`。

---

### 4.3 方案 A3：Li2026 — `CRMRDA`（IEEE TDSC 2026, `[19]`）
> **原文**：Y. Li et al., *"Collusion-Resistant Multi-Replica Data Auditing With Optimized Metadata Generation,"* IEEE Trans. Dependable and Secure Computing, vol. 23, no. 1, pp. 417–431, Jan./Feb. 2026.

#### 4.3.1 核心算法原理（原文 Section V）
1. **Setup（RSA 群初始化）**：
   - 生成两个安全素数 $\zeta = 2\zeta'+1, \eta = 2\eta'+1$，模数 $N = \zeta\eta$（采用标准 2048-bit RSA 模数，或提供可配置的快速单元测试模式 `rsa_bits=1024` 仅用于 unit test、正式实验强制 `rsa_bits=2048`）。
   - 选取二次剩余子群 $\mu_N$ 生成元 $g = a^2 \bmod N$，以及满足 $e \cdot d \equiv 1 \pmod{\zeta'\eta'}$ 的公私钥指数 $(e, d)$；另生成 Ed25519 签名密钥用于挑战/响应认证（替代抽象 $\pi_k/\rho_k$）。
2. **多副本生成（`RepGen`，默认 $m = 3$ 副本）**：
   - 将加密前原始文件（无跨字段去重，按 $4{,}068\text{ B}$ 切分为 $n$ 块 $\{b_1,\dots,b_n\}$）生成 $m=3$ 个独立副本 $\nu^{(1)},\nu^{(2)},\nu^{(3)}$。
   - 对第 $k$ 个副本，随机采样对称密钥 $k_k$ 与随机掩码 $ms_k$，每块计算：
     $$b_i^{(k)} = E_{k_k}(b_i) + ms_k \quad (\text{整数域加法，将 } E_{k_k}(b_i) \text{ 解释为大整数})$$
   - 将 $m$ 份副本分别存放在 $m$ 个逻辑存储节点（SS$_1\dots$SS$_m$）；DO 本地保留 $\{k_k, ms_k\}_{k=1}^m$。
3. **优化元数据生成（`MetaGen`）**：
   - **常规聚合元数据**（只需为全部 $m$ 个副本存 **1 份**标签，这是 Li2026 的核心优化）：
     $$t_i = \left(H(FN \| i) \cdot g^{\sum_{k=1}^m E_{k_k}(b_i)}\right)^e \bmod N$$
   - **特殊单副本元数据**（按随机抽样比例抽查单个副本防止合谋只存和值）：对抽样块计算 $t_i^{(k)} = \left(H(FN \| i) \cdot g^{E_{k_k}(b_i)}\right)^e \bmod N$。
4. **挑战、证明与验证（`Chal` / `Prove` / `Verify`）**：
   - TPA 对目标记录对应的块集合 $A = \{i_1,\dots,i_c\}$ 生成随机系数 $\{e_1,\dots,e_c\}$ 与随机基 $g_s = g^s \bmod N$，发送 `chal = (A, b, c, g_s)` 及签名。
   - 第 $k$ 个存储节点计算：
     $$\rho^{(k)} = g_s^{\sum_{j=1}^c e_j b_{i_j}^{(k)}} \bmod N, \qquad \gamma^{(0)} = \prod_{j=1}^c t_{i_j}^{e_j} \bmod N$$
   - **⚠ 关键代数修正（务必注意）**：展开 $\prod_{k=1}^m \rho^{(k)}$ 可得 $g_s^{\sum_{k=1}^m \sum_{j=1}^c e_j (E_{k_k}(b_{i_j}) + ms_k)} = g_s^{\sum_{j=1}^c e_j \sum_{k=1}^m E_{k_k}(b_{i_j})} \cdot \left(g_s^{\sum_{k=1}^m ms_k}\right)^{\sum_{j=1}^c e_j}$。原文第 6 页误把掩码指数写成了 $c$，实际精确验证方程必须使用权重和 $E_{\text{sum}} = \sum_{j=1}^c e_j$：
     $$\left(\gamma^{(0)}\right)^{s \cdot d} \cdot \left(g_s^{\sum_{k=1}^m ms_k}\right)^{E_{\text{sum}}} \stackrel{?}{\equiv} \left(\prod_{j=1}^c H(FN \| i_j)^{e_j}\right)^s \cdot \prod_{k=1}^m \rho^{(k)} \pmod N$$
   - 特殊挑战对单个副本 $k$ 执行同样校验（仅 $\rho^{(k)}, \gamma^{(k)}, ms_k$）。
5. **原生多副本恢复与再审计（闭环关键！）**：
   - **Stage 3（检出）**：当副本 1 的块 $i$ 被擦除或 1-byte 篡改时，常规多副本审计（及针对副本 1 的特殊审计）100% 返回 `REJECT`。
   - **Stage 4（原生恢复）**：DO 从完好副本 $k' \in \{2,3\}$ 取回 $b_i^{(k')}$，减去 $ms_{k'}$ 并用 $k_{k'}$ 解密得到原始块 $b_i$（并通过 SHA-256/AEAD 与 CSV 真值核验），再重新计算 $b_i^{(1)} = E_{k_1}(b_i) + ms_1$ 写回受损节点 1。
   - **Stage 5（原标签再审计）**：因为 $b_i^{(1)}$ 精确复原，**复用原始 $t_i$（无需重算元数据）**即可 100% 通过新一轮新鲜 `Verify`！
   - **Stage 6（超容错负面断言）**：当全部 $m=3$ 个副本的同一块均丢失时，恢复返回 $\bot$。
   - **核心对比看点**：Li2026 能 100% 跑通全部 6 步闭环，但因无跨字段去重且维护 $m=3$ 个全量副本，其总云端存储约为 **3× 原始 RAW（约 430–455 MiB）**，是 ARC-Audit（~21–25 MiB）的 **~18–20 倍**，且 RSA-2048 模幂验证与大整数块运算开销显著高于 ARC-Audit。

---

## 5. 赛道 B（已有最强组件拼接基线）桥接规范（`ext_composites.py`）

直接复用仓库中已经过验证的外部审计与恢复组件，在同一份 `dual_hai_20261008_v3/full` SDA-GGD 归档上构建两条“外部最优组合流水线”：

1. **`FiDD + RepEC-Core`**：
   - **审计层**：复用 `sandbox/baseline_minimum/fidd_core.py`（或 `reduced_literature_plan57_v3` 中的冻结 `FiDD` 适配器），通过 1,035.6 MiB 所有者外部目录获取精确页集 $D(T)$，执行 Type-III BLS12-381 聚合审计。
   - **恢复层**：复用 `sandbox/route_a_final/repec.py` / `cipher_recovery.py` 中的 `RepEC-Core`（按真实 DU 比例执行 RCF 复制或 RS(4,3) 纠删编码，原生存储膨胀 $1.59$--$1.60\times$）。
   - **闭环逻辑**：`FiDD` 故障前审计 `ACCEPT` $\to$ 擦除/篡改后 `FiDD` 审计 `REJECT` $\to$ `RepEC-Core` 修复受损页并校验 SHA-256 + AEAD + CSV 真值 $\to$ 回写修复页后 `FiDD` **复用原标签**新鲜再审计 `ACCEPT` $\to$ 超过复制/RS(4,3) 阈值时返回 $\bot$。
2. **`MPA + TREAT`**：
   - **审计层**：复用仓库中的 `MPA`（KZG 多项式承诺 + Merkle 路径，需 1,035.6 MiB 外部目录）。
   - **恢复层**：复用 `TREAT`（4-of-5 RLNC over GF(256)，原生存储膨胀 $1.29\times$）。
   - **闭环逻辑**：同上 6 步，对比其高在线审计流量（MPA 逐页开证明）与较高下载放大（TREAT 4-of-5 RLNC）。

---

## 6. 统一实验矩阵与执行协议

### 6.1 样本与批次覆盖
- **数据范围**：覆盖 `train1`（3 日批次）与 `train2`（4 日批次）**全部 7 个日批次**。
- **目标规模**：
  - `pilot` 模式（快速验收）：每批次 2 个案例（$r=1$ 与 $r=16$ 各 1 个），共 14 案例，验证所有代码通路与 6 步断言。
  - `formal` 模式（正式出数）：每批次 10 个案例（$r=1$ 取 5 个、$r=16$ 取 5 个），覆盖 7 个日批次共 **70 个完整端到端案例**（每案例执行 6 个阶段检查，共 420 次阶段断言）。
- **故障注入统一口径（关键！）**：
  - **可修复擦除场景（Stage 3a & 4a）**：在每个目标请求的精确依赖集合 $D(T)$ 内，选取 1 个受保护的共享字典页（对于无共享字典的块级方案 `Liu2025`/`Pan2026`/`Li2026`，选取对应记录依赖的第 1 个数据块，对 `Li2026` 擦除其副本 1）进行内存视图擦除。
  - **未引用字典页擦除场景（专门对比 `ARC-Audit` vs. `ARC-Conservative`）**：额外在 $U(T) \setminus D(T)$ 中选取 1 个未被引用的字典页擦除，验证：公开审计均报 `REJECT`（因为 $U(T)$ 受损），但 `ARC-Audit (Exact)` 恢复 **100% 成功**，而 `ARC-Conservative` **失败**。
  - **主动篡改场景（Stage 3b & 4b）**：将目标依赖中的 1 个密文页的第 16 字节翻转 `^= 0x01`，验证所有方案的公开审计 100% `REJECT`，且有容错能力的方案能识别脏页并从冗余层修复出与原摘要一致的密文页。
  - **超容错场景（Stage 6）**：RS$(10,8)$ 单条带擦除 3 槽位；`RepEC-Core` 擦除超阈值分片/全部副本；`TREAT` 4-of-5 擦除 2 槽位；`Li2026` 擦除全部 3 个副本。断言 100% 返回 $\bot$。

### 6.2 统一输出指标（`observations.csv` & `summary.json`）
每个 `(scheme, segment, batch, r, case_id)` 记录以下字段：
- **存储与状态账本（字节）**：`cloud_data_bytes`、`audit_tag_bytes`、`redundancy_bytes`、`external_dir_bytes`、`total_cloud_bytes`、`storage_ratio_vs_arc`
- **6 步断言布尔值**：`s2_pre_audit_accept`、`s3a_erasure_reject`、`s3b_tamper_reject`、`s4_exact_csv_match`、`s5_reaudit_orig_tags_accept`、`s6_over_threshold_reject`
- **在线通信与耗时**：`pre_audit_wire_bytes`、`pre_audit_sec`、`tamper_detect_sec`、`repair_download_bytes`、`repair_sec`、`reaudit_wire_bytes`、`reaudit_sec`、`retag_required`（布尔：是否需要重打标签）
- **额外诊断**：`unreferenced_dict_erasure_recovered`（用于 `ARC-Audit` vs. `ARC-Conservative` 对照）

---

## 7. 给本机 AI 的分步执行指令与验收标准

请按以下顺序在 `/home/zsw/codes/Paper/Exp/Iot_Audit_MY` 下执行，**每步通过后再进入下一步**：

### Step 1：环境与冻结资产核对（只读）
1. 确认 `.venv-plan16/bin/python` 可导入 `py_ecc`、`cryptography`、`numpy`。
2. 核对 `results/route_a_secure/dual_hai_20261008_v3/full/builds/` 下 7 个日批次存在且完整，核对 `sandbox/baseline_minimum/` 与 `sandbox/route_a_final/` 中 `FiDD`、`MPA`、`RepEC-Core`、`TREAT` 的实际函数入口。

### Step 2：实现核心模块与单元测试
1. 按第 3.2 节创建 `sandbox/route_a_lifecycle/` 下全部模块。
2. 编写 `test_lifecycle.py`，必须覆盖：
   - 所有 8 个方案（3 内部 + 3 赛道 A + 2 赛道 B）在 128 行微型快照上的完整 6 步通路测试；
   - `Liu2025` / `Pan2026` / `Li2026` 的代数正确性断言（含 `Pan2026` 批次密钥配对验证、`Li2026` 掩码权重和 $E_{\text{sum}}$ 模幂验证）；
   - 篡改 1 bit 必被公开审计拒绝、超容错必返回 $\bot$ 的负向测试。
3. 运行：
   ```bash
   .venv-plan16/bin/python -m unittest discover -s sandbox/route_a_lifecycle -p 'test_*.py' -v
   ```
   **验收标准**：所有单元测试 100% PASS。

### Step 3：运行 `pilot` 资格验证
```bash
.venv-plan16/bin/python -B sandbox/route_a_lifecycle/run_lifecycle.py \
  --profile pilot --tracks all --out results/route_a_lifecycle/pilot_check
```
**验收标准**：
- `pilot_check/COMPLETE.json` 中 `status == "PASS"`；
- `ARC-Audit`、`Li2026`、`FiDD+RepEC`、`MPA+TREAT` 的 6 步闭环通过率均为 100%，且 `retag_required == False`；
- `Liu2025`、`Pan2026`、`ARC-NoEC` 的 Stage 2/3 检出率为 100%，Stage 4 原生擦除恢复率为 0%（如实反映无纠删码能力）；
- `ARC-Audit` 在“未引用字典页擦除”案例中恢复率 100%，`ARC-Conservative` 为 0%。

### Step 4：运行 `formal` 正式实验与产物冻结
```bash
.venv-plan16/bin/python -B sandbox/route_a_lifecycle/run_lifecycle.py \
  --profile formal --tracks all --out results/route_a_lifecycle/formal_v1 --resume
```
**验收标准**：
- 输出 `observations.csv`、`summary.json`、`table_lifecycle.tex`（可直接嵌入论文的单栏 LaTeX 表格草稿）、`COMPLETE.json`、`SHA256.json`；
- 确认 `dual_hai_20261008_v3` 的任何文件时间戳与哈希均未被触碰；
- 最终在终端打印一份简洁的 Markdown 汇总表，列出 8 个方案的总存储、外部目录大小、6 步通过率、在线审计流量、修复下载量与耗时，供直接核对后写入论文 Section VI-D。
