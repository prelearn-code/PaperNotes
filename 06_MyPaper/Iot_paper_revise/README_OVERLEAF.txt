IoT Audit / ARC-Audit - Overleaf Source Package & Evidence Guide
(Synced: 2026-12-02, EN 14 pages / CN 13 pages, Tables I--VII, Figs. 1--6)

一、Overleaf 上传与编译说明
1. 英文独立主稿（main.tex -> main.pdf，14 页，pdfLaTeX）：
   导入 Overleaf 时，按原目录结构打包以下文件后选择 New Project -> Upload Project：
   - 主文件与模板：main.tex、IEEEtran.cls、IEEEtran.bst、IEEEabrv.bib、bstcontrol.bib、references.bib
   - 正文插图（figures/）：
     * figures/architecture.pdf
     * figures/c1_arc_audit.pdf
     * figures/c2_arc_audit.pdf
     * figures/c2_ext_audit.pdf
     * figures/c3_arc_audit.pdf
     * figures/c3_ext_recovery.pdf
2. 中文独立主稿（main_cn.tex -> main_cn.pdf，13 页，XeLaTeX）：
   按原目录结构打包 main_cn.tex、上述模板/参考文献文件，以及正文插图（figures/cn/）：
   - figures/cn/architecture.pdf
   - figures/cn/c1.pdf
   - figures/cn/c2.pdf
   - figures/cn/c2_ext_audit.pdf
   - figures/cn/c3.pdf
   - figures/cn/c3_ext_recovery.pdf
   注：中文稿指定 Windows 中文字体（SimSun / SimHei / KaiTi / FangSong），在线编译时需在上传副本中配置可用字体。

二、正文与图表统一命名口径
- 核心算法：CCG（Alg. 1，成本确认分组）、BST（Alg. 2，批次封装与打标）、PACA（Alg. 3，公开聚合闭包审计）、AER（Alg. 4，含 VerifiedOpen 精确认证恢复）。
- 实验口径：RQ1 对比 ARC-Audit (CCG) 与 5 个基线；RQ2 统一使用 ARC-Public (PACA) 与 ARC-Indexed；RQ3/RQ4 统一使用 ARC-Audit（β=0.10 / β=0.30）、ARC (Conserv.)、ARC (NoEC)；Zuo et al. (CCPE 2022) 全文统一记为 RepEC+（组合基线 FiDD+RepEC+），采用其复制与 RS 核心适配器（不含 HDS 与集群网络拓扑调度）。

三、实验证据归档与校验信息（WSL 仓库：/home/zsw/codes/Paper/Exp/Iot_Audit_MY）
1. 内部核心与 6h 窗口冻结归档（dual_hai_20261008_v3；RQ1 6h 核验、RQ2 内部接口与机制对照、RQ3 β=0.10 内部消融）：
   - 本地相对位置：../Iot_Audit/ARC-Audit_Overleaf_Latest_Miao_20260930_222314/evidence/current-secure/
   - WSL 归档目录：results/route_a_secure/dual_hai_20261008_v3/
   - 已核验 SHA-256：
     * CONTRIBUTION_SOURCES.json:
       b453e50aa1dd8a6cbccb9f89160cc2e5ae691a5705a44ce565ab69381c900c67
     * config/full/run_manifest.json:
       d1a5c4886491ff067c4210e3a9e23326fcdfe06bf4443428a29121342987f6c2
     * config/reduced/run_manifest.json:
       6d8c77aa9aedb47289ab87eb58988ad10e0503ccefde96e4df5f07236d3f3fbe
   - 汇总核验命令（归档根目录）：python verify_current_evidence.py
   - 逐案记录：results/C1_observations.csv、C2_observations.csv、C3_observations.csv 与 mechanism_controls.csv（kind=representation-audit）。

2. 全量 7 日外部基线对比归档（RQ1–RQ3 外部对比与 Rust blst 微基准）：
   - WSL 归档目录：results/route_a_secure/literature_step2_plan75/（含 builds/、literature/、export/、run_manifest.json）
   - 覆盖基线：EntroGD、GreedyGD、FiDD、MPA、SearchAudit、TREAT、RepEC+、RampDedup。

3. RQ3 全覆盖配置（β=0.30，1.26x 存储）同口径对齐结果：
   - WSL 归档目录：results/route_a_secure/arc_beta030_aligned/
   - 关键文件：beta030_observations.csv、beta030_summary.csv、beta030_summary.json。

4. RQ4 端到端六阶段全生命周期验证（7 日批次，70 例/方案，Table VII）：
   - WSL 归档目录：results/route_a_lifecycle/formal_v1/
   - 覆盖方案：ARC (β=0.10 / β=0.30)、ARC (Conserv.)、ARC (NoEC)、BA-FGDIA、MixAudit、CRMRDA、FiDD+RepEC+、MPA+TREAT。
   - 已核验 SHA-256（见 formal_v1/SHA256.json）：
     * observations.csv:
       af30a350fdbe06977a29f76c34c75d2e303b02c46faf0de3384ea7477dd0e2e2
     * summary.json:
       a1c6d30c9c9e3fcb5ab16315482d67b0f0d81e087796ea9068bc63373cab0366
     * COMPLETE.json:
       f0f1843eba7ad77703ec8fa8dfd1ee5fb98953631660a766802877f8d23f6757
     * table_lifecycle.tex:
       53d5fff23039fe6c74829e85aa20471ecbeb8088dc1f0acb0bd378e488587245

四、本地复跑入口（避免覆盖冻结归档，需指定独立输出目录）
- 核心归档预检与复跑（将 train1.csv、train2.csv 置于 database/hai21_raw/）：
  python sandbox/route_a_secure/experiment.py --profile full --preflight --out /tmp/arc-audit-full-check
  （正式复跑时移除 --preflight；6h 窗口使用 --profile reduced）
- RQ4 全生命周期复跑与单元测试：
  pytest sandbox/route_a_lifecycle/test_lifecycle.py
  python sandbox/route_a_lifecycle/run_lifecycle.py --help
