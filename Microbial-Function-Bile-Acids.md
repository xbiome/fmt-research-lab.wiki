# 胆汁酸转化：功能框架与证据入口

research_date: 2026-09-14  
revision: v0.3  
状态：已整理候选反应、文献应用及工具资源；参考资产比较与项目运行待开展。

[返回菌群功能材料库](https://github.com/xbiome/fmt-research-lab/wiki/Microbial-Function)

## 研究关注

按具体转化反应整理微生物胆汁酸功能，连接肠道炎症、免疫调节及肝病相关证据。宿主合成、吸收和受体作用保留为解释背景，特征提取以微生物宏基因组为输入。

胆盐水解酶（Bile Salt Hydrolase, BSH）；羟基类固醇脱氢酶（Hydroxysteroid Dehydrogenase, HSDH）。

## 首批候选反应与路线工作清单

BA01–BA06 是项目导航编号；正式特征体系以已发表参考目录为骨架，以具体酶和反应步骤为定量单位，保留原目录定义、版本与覆盖范围。

石胆酸（Lithocholic Acid, LCA）；3-氧代石胆酸（3-oxoLCA）；异石胆酸（isoLCA）；异别石胆酸（isoalloLCA）。

| 编号 | 功能与反应 | 分子锚点 | 来源与核验深度 |
| --- | --- | --- | --- |
| BA01 | 去结合：甘氨酸/牛磺酸结合胆汁酸→游离胆汁酸 | bsh；保留底物偏好和菌株信息 | [乳杆菌 BSH 底物特异性研究](https://doi.org/10.1073/pnas.2017709118)，摘要核验 |
| BA02 | 7α-脱羟化：胆酸→脱氧胆酸；鹅去氧胆酸→石胆酸 | bai 路线；BaiB、BaiA2、BaiCD、BaiE、BaiF、BaiH 支持论文条件下的胆酸体外重构 | [Funabashi 等，2020](https://doi.org/10.1038/s41586-020-2396-4)，全文相关部分、Fig. 2–4 |
| BA03 | C3 氧化/差向异构化：石胆酸→3-oxoLCA→isoLCA | 3α-HSDH、3β-HSDH；以论文位点和序列建立对应 | [Paik 等，2022](https://doi.org/10.1038/s41586-022-04480-z)，全文相关部分、Fig. 3、Extended Data Fig. 4、9 和 Methods |
| BA04 | C7 氧化/差向异构化：鹅去氧胆酸→7-氧代石胆酸→熊去氧胆酸 | 7α-HSDH、7β-HSDH；双步骤分别核验 | [Ruminococcus gnavus N53 的 7β-HSDH](https://doi.org/10.1194/jlr.M039834)，摘要核验，直接支持后半步 |
| BA05 | allo/isoallo 分支：相关中间体→isoalloLCA | 5α-还原酶、3β-HSDH 等；完整路线待逐步核对 | [百岁人群胆汁酸路线研究，2021](https://doi.org/10.1038/s41586-021-03832-5)，摘要核验 |
| BA06 | 微生物再结合：胆汁酸＋氨基酸→微生物结合胆汁酸 | BSH 的酰基转移活性；保留氨基酸及菌株选择性 | [BSH acyltransferase 研究，2024](https://doi.org/10.1038/s41586-024-07017-8)，摘要核验 |

以上是反应与路线的分层清单，存在共享酶和上下游关系。汇总指标需明确层级、底物身份与重复计数处理。BSH 丰度与水解、再结合两类活性的对应关系需结合特异性证据解释。

## 肠道疾病与肝病：证据到反应的对应

慢性乙型肝炎（Chronic Hepatitis B, CHB）；炎症性肠病（Inflammatory Bowel Disease, IBD）；溃疡性结肠炎（Ulcerative Colitis, UC）；结直肠癌（Colorectal Cancer, CRC）；克罗恩病（Crohn's Disease, CD）；2 型糖尿病（Type 2 Diabetes Mellitus, T2DM）；酒精相关肝病（Alcohol-Related Liver Disease, ALD）；代谢功能障碍相关脂肪性肝炎（Metabolic Dysfunction-Associated Steatohepatitis, MASH）。石胆酸（Lithocholic Acid, LCA）；3-氧代石胆酸（3-oxoLCA）；异石胆酸（isoLCA）；3-琥珀酰胆酸（3-succinylated cholic acid, 3-sucCA）。

本表基于本页已有文献核验记录回填。反应编号为项目导航标识；“产物对应路线”与“研究直接验证该路线酶”分栏表达。本轮完成证据组织，原有摘要级条目的阅读深度保持原记录。

| 疾病／研究场景 | 对应反应编号与功能 | 具体底物／产物及观察 | 直接支持层级与阅读深度 | 待补连接 | 来源 |
| --- | --- | --- | --- | --- | --- |
| IBD | BA03：C3 氧化／差向异构化 | LCA→3-oxoLCA→isoLCA；相关 HSDH 基因和产物失调 | 基因、代谢物、菌株、遗传与免疫实验；相关全文已核对 | 提取实验参考序列、患者效应方向和统计量，核对项目特征映射 | [Paik 等，2022](https://doi.org/10.1038/s41586-022-04480-z)，Fig. 3、Extended Data Fig. 4、9、Methods |
| UC 术后储袋 | BA02：7α-脱羟化，按次级产物对应 | 脱氧胆酸、LCA 对应胆酸／鹅去氧胆酸的脱羟化产物；次级胆汁酸与相关功能减少 | 术后储袋观察及小鼠肠炎实验；当前摘要级 | 补核具体 bai 步骤、分子测量与比较组；保留术后储袋人群身份 | [2020 研究](https://doi.org/10.1016/j.chom.2020.01.021) |
| CRC | BA02：脱氧胆酸形成相关路线 | 胆酸→脱氧胆酸；脱氧胆酸相关微生物过程与抗肿瘤免疫抑制相联系 | 产物及免疫效应入口；当前摘要级 | 提取菌株、具体酶及干预证据，区分产物作用与酶的直接验证 | [2024 研究](https://doi.org/10.1016/j.immuni.2024.02.014) |
| CHB 纤维化 | 待逐代谢物映射；候选涉及 BA01–BA04 等 | 血清与粪便胆汁酸谱随纤维化程度改变；具体底物—产物对待提取 | 人体代谢物关联；当前摘要级 | 核对分子身份、结合状态、测量部位、方向和统计量，再赋反应编号；宿主合成／转运背景同时登记 | [CHB 胆汁酸谱研究](https://doi.org/10.1111/jcmm.14951) |
| CHB 疾病阶段 | 待明确具体反应 | Ruminococcus gnavus、Akkermansia muciniphila 及胆汁酸相关作用具有阶段性 | 人体观察及实验模型；当前摘要级 | 提取菌株、具体产物及酶链；其他菌株的已知酶活作为旁证另列 | [2023/2024 研究](https://doi.org/10.1016/j.jcmgh.2023.12.003) |
| ALD | BA02：bai 路线内步骤 | 部分 bai 基因升高，baiN 在基因及转录层面降低，并与纤维化相关 | 宏基因组、宏转录组及协变量校正关联；相关全文已核对 | 提取各步骤效应量、同源判定与菌群贡献，保留路线内部方向差异 | [2026 研究](https://doi.org/10.1016/j.jhepr.2026.101848)，Fig. 4–5、Methods |
| MASH | BA-EXT01：C3 羟基琥珀酰化，肝病定向扩展项 | 胆酸→3-sucCA；Bacteroides uniformis 相关酶及实验表型 | 菌株筛选、蛋白鉴定与实验模型；当前摘要级 | 补全文反应条件、酰基供体、实验序列与遗传验证；与 BA06 氨基酸再结合分别登记 | [2024 研究](https://doi.org/10.1016/j.cell.2024.03.034) |
| CD、UC、T2DM：跨疾病 BSH 研究 | BA01：去结合相关序列簇 | 一个 BSH 蛋白序列簇在三类疾病中减少；具体底物偏好待验证 | 宏基因组同源注释、序列聚类及菌群归属；相关全文已核对 | 分解携带菌变化与功能变化，提取簇参考；序列聚类与底物特异性分别登记 | [2014 研究](https://doi.org/10.1371/journal.pone.0115175)，Fig. 5–6、Methods、Discussion |
| 肠炎模型及 CD 人体资料 | BA01；BA06 关联作为进一步核验项 | BSH 序列、结合胆汁酸水解能力及疾病关联存在差异 | 培养菌功能、小鼠肠炎及人体宏基因组；当前摘要级 | 提取水解和再结合各自的直接测量、底物、方向与序列证据 | [2025 研究](https://doi.org/10.1038/s41467-025-58649-x) |

### 如何用于跨疾病研究

- **优先连接：**BA02 的 7α-脱羟化在肠道与肝病材料中都有入口；BA03 的 C3 转化具有较完整的分子—免疫证据。两者优先完成参考序列和项目字段对应。
- **共性分层：**分别检验共同涉及的反应、共享同向／异向变化、路线内不同步骤及承担菌群差异。当前表属于跨文献对照，统一数据中的共享效应待检验。
- **待映射保留：**CHB 的胆汁酸谱和菌株关联先登记具体证据，逐项补齐后再赋功能编号。BA04、BA05 在本表中的疾病直接连接仍待补充，原有酶学／人群来源继续保留。
- **宿主背景：**血清和粪便测量分别呈现，结合胆汁酸合成、分泌、吸收及采样时点解释。代谢物变化提供候选转化线索，微生物遗传潜力由对应基因证据支持。


## 接下来的材料整理

1. 从上述论文补充材料提取经过实验支持的基因、蛋白和参考序列，记录反应、菌株与来源位置。
2. 盘点已有数据库与现成工具的胆汁酸覆盖，记录具体版本、功能判定规则和可运行状态。
3. 对照现有基因、酶和模块特征，区分直接映射、需序列确认、部分覆盖与待补充。
4. 将 C12 氧化/差向异构化、转运和耐受列入覆盖待补项，按研究需要逐项评估。

首轮交付重点：可溯源反应清单、参考资产清单和项目特征覆盖表。工具选择及重注释工作量在资源盘点后确定。

## 参考骨架与工具：本轮比较

本项目建议以经典反应目录为起点，进一步比较功能亚型，再按肝病研究问题补充新反应。以下资源各自保留来源和版本；主参考版本在资产与数据覆盖核验后确定。

隐马尔可夫模型（Hidden Markov Model, HMM）；宏基因组组装基因组（Metagenome-Assembled Genome, MAG）。

| 资源 | 覆盖与方法 | 项目用途 | 当前核验状态 |
| --- | --- | --- | --- |
| Secondary bile acid（SBA，次级胆汁酸）production gene catalog，2024 年在线发表/2025 年卷期 | 用 13 个基因家族的 HMM 筛查 28,813 个细菌、古菌和真菌完整基因组；涵盖 BSH、bai 及多类 HSDH | 优先评估为经典反应参考；复用核酸、蛋白清单和定量策略 | 相关全文方法已读；公开仓库 Data、Scripts 目录已确认；逐文件、环境及实际运行待核验 |
| BileActome，2026 | 27 个功能家族；按参考位点、结构域及证据类型建模，区分部分底物与辅因子亚型；支持 MAG 和群落基因目录 | 与 SBA 比较功能粒度和特异性；作为精细亚型候选资源 | 相关全文方法已读；仓库含数据库、脚本、示例与许可文件；主要验证场景为瘤胃，人类肠道适配待评估 |
| Bile acid enzyme announcer unit tool（BEAUT），2025 | 人工智能辅助酶发现；human generalized microbial BA metabolic enzyme（HGBME，人类广义微生物胆汁酸代谢酶）数据库含超过 60 万个候选酶 | 为新反应和疑难基因提供候选及实验锚点 | 题录与摘要已核对；数据库下载、证据字段及运行方式待核验 |

来源：[SBA 原始全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC11748489/)、[SBA 作者仓库](https://github.com/ywyang1/SBA-production-gene-catalog/)、[BileActome 原始全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC13477222/)、[BileActome 作者仓库](https://github.com/1362996609zby/BileActome)、[BEAUT 原始论文](https://doi.org/10.1016/j.cell.2025.07.017)。以上规模分别表示功能家族、筛查基因组或候选酶，比较时保留统计口径。BileActome 以实验支持的功能家族构建参考，扩展得到的同源序列另有计算证据层级。

### 文献如何把目录用于宏基因组分析

| 方法实例 | 输入与处理 | 输出与复用要点 |
| --- | --- | --- |
| SBA | 组装并预测基因，构建非冗余基因集；与专用蛋白目录比对；读段回贴后进行长度和测序量校正 | 保留基因丰度与功能类别比例。论文采用 BLASTX identity ≥70%、e-value <1e−50；参数属于其基因序列流程，适配其他输入时另行核验 |
| BileActome | 预测蛋白查询 HMM；提取相应编码序列，读段比对并计算基因丰度，再按家族汇总 | 可形成家族丰度矩阵；其群落分析进一步计算相对丰度与中心化对数比。基因组局部组织分析需要 contig 与基因位置 |
| 2014 跨疾病 BSH 研究 | 靶向蛋白同源检索，结合分类来源与 BSH 蛋白序列聚类 | 借鉴“总功能—序列簇—携带菌”的分解思路；原有短读段阈值和注释特异性作为历史方法条件登记 |

BLASTX 为 Basic Local Alignment Search Tool 的核酸翻译—蛋白比对模式；contig 指组装连续序列。方法定位：SBA 的 Methods“Metagenomic data processing”及其后功能定量段；BileActome 的 Methods“Metagenomic sequencing and construction of nonredundant gene set”；[2014 研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC4269443/)的 Methods。

现有功能丰度表可先做标识和覆盖映射。专用目录比对及 HMM 注释通常需要相应基因或蛋白序列；作者流程中的读段定量另需原始读段。资源复用工作首先确认可用输入。

## 文献应用对跨疾病分析的启发

### 1. 功能亚型可能比总量更能显现共性

2014 年研究在克罗恩病（Crohn's Disease, CD）、UC 和 2 型糖尿病（Type 2 Diabetes Mellitus, T2DM）中比较胆汁酸相关基因。按 BSH 蛋白序列划分后，一个簇在三类疾病中均减少。文中进一步指出，该簇主要由特定菌群承担，观察结果也可能反映携带菌及其其他代谢功能的变化。

对项目的启发：同时保留反应总量、序列簇与菌群贡献；“共享功能亚型”作为可检验假说。序列簇的底物特异性需独立实验或可靠参考支持。来源：[Bacterial bile metabolising gene abundance in Crohn's, ulcerative colitis and type 2 diabetes metagenomes](https://doi.org/10.1371/journal.pone.0115175)，已核对相关全文，Fig. 5–6、Methods、Discussion。

### 2. 同一路线的不同环节可呈现相反变化

2026 年酒精相关肝病（Alcohol-Related Liver Disease, ALD）研究整合宏基因组、宏转录组及其他组学，观察到部分 bai 基因丰度升高，baiN 在基因及转录层面下降；baiN 的基因丰度下降在协变量校正后仍与纤维化相关。

对项目的启发：先呈现各步骤，再检查路线内一致性及菌群来源；宏基因组信号解释为遗传潜力。该研究依赖同源注释，具体菌株催化能力仍需分子依据支持。ALD 与 CHB 分别保留适应症身份。来源：[Alcohol-related liver disease disrupts bile acid homeostasis and gut microbial bile acid metabolism](https://doi.org/10.1016/j.jhepr.2026.101848)，已核对相关全文，Fig. 4–5、Methods 及研究局限。

### 3. 肝病相关新反应需要保留原注释与实验功能的对应

2024 年研究鉴定了 Bacteroides uniformis 产生 3-琥珀酰胆酸（3-succinylated cholic acid, 3-sucCA）的酶，其原注释为 β-内酰胺酶。研究结合菌株筛选、蛋白鉴定和实验模型，提出与代谢功能障碍相关脂肪性肝炎（Metabolic Dysfunction-Associated Steatohepatitis, MASH）的联系。

对项目的启发：将 3-sucCA 相关转化作为肝病定向扩展项；提取具体实验参考序列和反应依据后再映射，注释家族内逐一确认功能。来源：[Gut symbionts alleviate MASH through a secondary bile acid biosynthetic pathway](https://doi.org/10.1016/j.cell.2024.03.034)，当前为题录与摘要核验；具体酶序列、补充材料及项目适用性待核对。

### 4. 水解与再结合要保留各自证据

2025 年研究结合小鼠肠炎、培养菌功能及人体宏基因组，提示不同 BSH 序列与结合胆汁酸水解能力的差异；部分序列在 CD 中富集。对项目的启发是保留酶亚型、底物与实验条件，并将水解、再结合两类功能分别登记。来源：[Balance between bile acid conjugation and hydrolysis activity can alter outcomes of gut inflammation](https://doi.org/10.1038/s41467-025-58649-x)，当前为题录与摘要核验。

## 重要研究设计审计

SBA 论文 Methods 明确说明，其非酒精性脂肪性肝病（Non-Alcoholic Fatty Liver Disease, NAFLD）“NAFLD/Control”比较来自同一研究参与者低碳水饮食干预第 0 天和第 14 天的配对样本，项目编号 PRJNA420817。

本材料将其登记为**患者饮食干预前后比较**，与健康人病例—对照比较分栏。参考目录本身的复用价值和该应用示例的临床设计分别评价。定位：[SBA 全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC11748489/) Methods“Metagenomic data processing”。

## 本项目建议：反应—亚型—菌群三层组织

| 层次 | 核心问题 | 首轮结果形式 |
| --- | --- | --- |
| 反应 | 哪类转化改变？ | 去结合、脱羟化、C3/C7/C12 氧化与差向异构化等反应清单 |
| 步骤与功能亚型 | 改变落在哪个分子实现？ | bai 各步骤、底物或辅因子亚型、序列簇及其证据 |
| 菌群贡献 | 哪些菌承担了变化？ | 可追溯的功能—菌群对应和丰度贡献；标注菌株变异及映射范围 |

跨疾病比较登记共享同向、共享异向、路线内环节差异及菌群实现差异。上述为研究设计建议，各类共性由项目数据检验。

### 下一步：先比较 SBA 与 BileActome 的实际资产

形成一张 **反应→基因家族/亚型→实验证据→参考序列→现有特征** 对照表，逐项完成：

1. 核对目录、文件版本、许可、参考序列与输入输出要求。
2. 比较两套资源对六类首批功能、C12 转化及新反应的实际覆盖。
3. 分开记录生化必要步骤和各作者的操作性判定规则；检查同源命中、阈值及亚型区分依据。
4. 对现有宏基因组特征标记直接映射、需序列确认、部分覆盖或待补充。
5. 根据可用输入选择冻结参考版本；具备条件时以少量样本试运行并检查命中特异性、覆盖与归一化。

首轮验收以可溯源和可计算性为重点。疾病分类、治疗应答和供体选择分别使用对应数据及验证设计评估。

## 更新记录

- 2026-09-14，v0.2：增加三类资源、文献应用策略、反应—亚型—菌群框架、NAFLD 示例设计审计及资产比较任务。
- 本轮为定向文献检索。PubMed 题录/摘要与开放全文相关段落按上文标注核验；仓库完成目录级检查，实际运行待开展。[检索与全文原始记录](https://raw.githubusercontent.com/wiki/xbiome/fmt-research-lab/assets/bile-acid-methods-lookup-2026-09-14.json)。

2026-10-09：依据本地文档及增补材料重建迁移；GitLab 恢复后补源页面核对。


迁移记录：2026-10-09。配套清单和检索记录见[资料清单](https://github.com/xbiome/fmt-research-lab/wiki/Migration-Inventory)。GitLab 备注链接保留原始溯源地址，当前访问取决于源服务状态。
