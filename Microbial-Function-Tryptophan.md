# 色氨酸代谢：反应骨架、定量方法与肠肝疾病证据

research_date: 2026-09-14  
revision: v1.0  
状态：已完成专题重构、关键原始论文核验与公开工具规则审阅；参考序列的批量提取、项目数据注释及模型评估尚待实施。

[返回菌群功能材料库](https://github.com/xbiome/fmt-research-lab/wiki/Microbial-Function)

## 阅读结论

建议以**具体反应及其已验证实现**作为特征单元，同时保留承担菌群、基因簇完整性和证据等级。首批优先开展吲哚、色胺、吲哚乳酸、芳香族氨基酸还原支路和粪臭素；吲哚乙酸的新酶学证据作为独立扩展。宿主受体、肝脏加工与临床结局放在解释层。

这套骨架的文献依据各有分工：Dodd 2017 支持还原支路的遗传与生化定义；Wlodarska 2017 提供糖利用—反应基因簇—人类炎症性肠病的分析实例；gutSMASH 2023 提供可复用的基因簇规则和人类队列定量框架；2026 年产乙酸菌研究扩展了吲哚乙酸的厌氧形成机制。[R1–R3, R10]

**需要保留的三个边界：**

- 微生物基因丰度描述形成或转化潜力；实测代谢物还受底物、表达、交叉利用、吸收和宿主清除影响。
- 同一产物在屏障炎症、肠道分泌及肿瘤治疗中可能有不同作用方向；疾病条件化解释优先。
- 肠道疾病和部分肝病具有机制连接证据；慢性乙型肝炎（Chronic Hepatitis B, CHB）的特定微生物酶—临床应答链条仍需项目数据补足。

本页属于定向专题梳理，覆盖经典路线及本轮检索到的关键扩展；参考序列、工具运行和疾病证据分别标注成熟度。全文核验指已阅读公开全文中的相关方法、结果与图注；补充附件的逐文件下载审计另列待办。

## 一、与当前多疾病结果的连接

[备注 #4438](https://gitlab.xbiome.com/fmt/pan_diseases_model/-/issues/32#note_4438)中，肠道代谢模块（Gut Metabolic Modules, GMM）MF0025 在肠易激综合征（Irritable Bowel Syndrome, IBS）、溃疡性结肠炎（Ulcerative Colitis, UC）、克罗恩病（Crohn’s Disease, CD）和结直肠癌（Colorectal Cancer, CRC）均入选。原筛选按每病每层平均排名前 20%、至少 75% 开发折入模、平均重要性大于零；前三病使用置换重要性，CRC 使用不纯度重要性。

因此当前证据为“跨疾病共同入选”。效应方向、跨研究稳定性及肝病适用性需另外检验，算法版本更新时保留这一快照。

公开 GMM v1.07 中，MF0025 的定义仅为 **K01667 / tnaA**，对应色氨酸酶反应：
色氨酸 + 水 ⇌ 吲哚 + 丙酮酸 + 氨。
京都基因与基因组百科全书（Kyoto Encyclopedia of Genes and Genomes, KEGG）反应编号 R00673，酶学委员会编号（Enzyme Commission number, EC）4.1.99.1。[D1–D2]

**项目实际使用的模块文件尚待定位核对。** 若沿用上述公开定义，应将当前信号优先解释为“吲哚形成相关信号”；向整个色氨酸代谢扩展时，新增反应分别计量。

## 二、统一化合物命名与反应地图

### 2.1 命名表

| 本页名称 | 英文名与缩写 | 数据整理要点 |
| --- | --- | --- |
| 色氨酸 | Tryptophan, Trp | 游离底物与蛋白结合底物分开 |
| 吲哚 | Indole | 与带侧链的吲哚衍生物分别记录 |
| 吲哚丙酮酸 | Indole-3-pyruvic acid, IPyA | 多条支路共同入口；化学稳定性影响检测 |
| 吲哚乳酸 | Indole-3-lactic acid, ILA | 记录检测是否区分立体异构体 |
| 吲哚丙烯酸 | Indole-3-acrylic acid, IA | 还原支路中间产物，也可具有宿主作用 |
| 吲哚丙酸 | Indole-3-propionic acid, IPA | 还原支路终产物之一 |
| 吲哚乙酸 | Indole-3-acetic acid, IAA | 可由不同反应实现形成 |
| 吲哚乙酰胺 | Indole-3-acetamide, IAM | 与 IAA 区分，保留酰胺路线 |
| 吲哚-3-甲醛 | Indole-3-carboxaldehyde, IAld | 文献也写 indole-3-aldehyde；统一到此名称 |
| 吲哚-3-乙醛 | Indole-3-acetaldehyde | 比 IAld 多一个侧链碳；单独记录 |
| 色醇 | Tryptophol / indole-3-ethanol, IEt | 吲哚乙醛还原相关分支 |
| 色胺 | Tryptamine | 与宿主血清素分别记录 |
| 粪臭素 | Skatole / 3-methylindole | IAA 脱羧形成 |
| 犬尿氨酸 | Kynurenine, Kyn | 血液读数优先置于宿主/共代谢解释层 |
| 血清素 | Serotonin / 5-hydroxytryptamine, 5-HT | 菌群影响宿主合成与菌群直接合成分别举证 |
| 硫酸吲哚酚 | Indoxyl sulfate, IS | 微生物吲哚形成与宿主加工、排泄共同决定 |

**特别注意 I3A 的歧义：** Krishnan 2018 用它表示吲哚乙酸，部分论文用它表示吲哚甲醛。证据表采用英文全名和稳定化合物编号，缩写仅作别名。化合物编号批量映射属于后续资产整理，当前避免凭简称匹配。

### 2.2 功能组织方式

```text
底物供给：膳食/蛋白释放、微生物合成、摄取与竞争
                         │
                         Trp
       ┌─────────────────┼────────────────┐
       ↓                 ↓                ↓
     吲哚              IPyA             色胺
       │          ┌──────┴──────┐          │
       │          ↓             ↓          └→ 宿主分泌/转运解释
       │         ILA      氧化支路中间体
       │          ↓             ↓
       │          IA           IAA ─→ 粪臭素
       │          ↓
       │         IPA
       │
       └→ 宿主加工 → 硫酸吲哚酚等

并列覆盖：IAM 路线、吲哚乙醛/色醇、IAld 形成；
它们的完整基因实现按论文和菌株分别核验。
```

该图用于组织反应清单；每条箭头的证据成熟度见下节。下游解释包括芳烃受体（Aryl Hydrocarbon Receptor, AhR）、孕烷 X 受体（Pregnane X Receptor, PXR）、羟基羧酸受体 3（Hydroxycarboxylic Acid Receptor 3, HCA3）等，具体产物—受体关系逐篇引用。

## 三、反应清单与注释成熟度

定义三个独立维度：
**酶证据**：E1＝直接酶学/遗传验证，E2＝菌株产物及比较基因组支持，E3＝候选映射；
**资产状态**：A＝明确参考位点/编号，B＝论文或附件可定位但提取待办，C＝映射缺口；
**疾病证据**：见第六节。高酶学成熟度与高临床证据分别评价。

| 单元 | 反应与实现 | 参考基因/序列入口 | 当前状态 | 首轮计量建议 |
| --- | --- | --- | --- | --- |
| TRP-SYN | 微生物色氨酸合成 | trp 合成路线，后续对接 KEGG 模块 | 生态辅助；项目映射待办 | 完整度与丰度分开，作为底物竞争背景 |
| TRP-UPT | 蛋白/肽释放及色氨酸摄取 | 转运与蛋白水解常具有广谱性 | C；仅作供给解释 | 按类别保留，特异性有证据者单列 |
| TRP-IND | Trp→吲哚 | tnaA / K01667 | 标准反应明确；项目版本待核对 | 现有 KO 特征可立即审计 |
| TRP-IPYA | Trp→IPyA | 芳香族氨基酸转氨酶候选 | 多底物共享；Dodd 中具体入口酶待定 | 辅助覆盖，避免单酶归入特定终产物 |
| TRP-ILA-BIF | IPyA→ILA，双歧杆菌实现 | Laursen 的 type 4 ldh / 芳香族乳酸脱氢酶 | E1/B | 专一参考家族；普通 ldh 单独对照 |
| TRP-ILA-FLD | IPyA→ILA，还原簇实现 | C. sporogenes FldH，CLOSPO_00316 | E1/A | 基因及完整还原簇各一层 |
| TRP-IA | ILA→IA，含辅酶 A 相关步骤 | fldA/fldIBC；FldL 为候选相关组分 | E1–E2/A，逐步证据有差异 | 操作性核心簇完整度 + 丰度 |
| TRP-IPA | IA→IPA 相关末端还原 | acdA，CLOSPO_00312；EtfAB 相关组分 | E1/A，底物共享 | 末端标志 + 上游簇支持；电子转移基因单列 |
| TRP-IAA-OFOR | IPyA→吲哚乙酰辅酶 A | I. bartlettii CLOBAR_02866–02867；B. hydrogenotrophica 若干位点 | E1/A，2026 新证据 | 验证阳性参考的独立扩展特征 |
| TRP-IAA-END | 吲哚乙酰辅酶 A→IAA | 2026 研究提出下游实现，基因级闭环待补 | E3/C | 保留缺口；暂不命名“完整 IAA 路线” |
| TRP-IAA-IAM | Trp→IAM→IAA | iaaM/iaaH；2024 L. reuteri ΔiaaM 研究入口 | 位点扰动有支持，完整反应资产 B/C | 与 OFOR 实现分列；先核菌株与原生序列 |
| TRP-IAA-IPDC | IPyA→吲哚乙醛→IAA | ipdC、醛脱氢酶类候选 | 肠道菌株逐酶证据本轮待补 | 扩展覆盖表保留，正式模块待冻结 |
| TRP-IET | 吲哚乙醛→色醇 | 醇脱氢酶相关候选 | C，家族广谱 | 有反应特异性参考后纳入 |
| TRP-IALD | IAld 形成 | Zelante/L. reuteri 机制研究入口 | 产物—宿主证据较强；形成酶资产待补 | 产物证据先整理，基因指标单独核验 |
| TRP-TAM | Trp→色胺 | CLOSPO_02083；RUMGNA_01526 | E1/A | 验证的色氨酸脱羧酶参考家族 |
| TRP-SKA | IAA→粪臭素 | O. scatoligenes A0A100YXA1；激活酶 A0A124EH39 | E1/A | 反应酶 + 激活条件/基因簇支持 |
| TRP-HOST | Kyn、5-HT、IS 及受体效应 | 宿主酶/受体与代谢物 | 独立解释层 | 临床/代谢组可用时验证，菌群矩阵保持来源清晰 |

KEGG 同源组（KEGG Orthology, KO）和 EC 的映射保留版本及多对多关系。上表只有 tnaA 的具体 KO 已在本轮公开记录中直接核验；其余项以实验位点优先，后续通过序列映射确定现有 HUMAnN 输出的可恢复范围。

### 3.1 还原支路：哪些基因有多强的证据？

Dodd 2017 在 C. sporogenes 中开展基因扰动、培养物代谢组、中间产物补充和小鼠定植研究：[R1]

- FldH：CLOSPO_00316；FldI：CLOSPO_00309；FldB/C：CLOSPO_00310–00311；FldA：CLOSPO_00308。
- FldL：CLOSPO_00307，作为相关活化步骤候选保留，证据角色与核心遗传验证基因分别记录。
- AcdA：CLOSPO_00312；电子转移黄素蛋白（Electron Transfer Flavoprotein, ETF）相关 EtfAB：CLOSPO_00313–00314。
- fldC 扰动消除 IPA 形成，补加下游中间产物可绕过阻断；fldH、acdA 的扰动支持其必要性。该研究中的 porA 更关联苯丙氨酸/酪氨酸氧化，fldZ 扰动结果也提示“位于附近”与“作为必要步骤”需要分开。
- 单菌定植条件下，野生型与突变体产生明显不同的循环 IPA；菌群组合、定植时间改变时，浓度量级也改变。因此文中浓度作为实验条件下的参照。
- 此骨架兼容其他芳香族氨基酸，正式特征宜保留“芳香族氨基酸还原簇”名称，并通过 Trp 产物或反应参考增加 IPA 指向性。

**推荐的版本处理：** 保存机制完整骨架、文献操作性筛选集合与实际定量集合三个字段。ETF 等共享组分可作为完整性解释证据；若数量化规则排除某组分，记录理由与版本，保留包含/排除的敏感性比较。

### 3.2 双歧杆菌 ILA：同一个 ldh 名称可能掩盖功能差异

Laursen 2021 结合基因扰动及回补、异源表达、酶学、无菌小鼠和婴儿队列，确认部分双歧杆菌的 type 4 ldh 编码芳香族乳酸脱氢酶（Aromatic Lactate Dehydrogenase, ALDH）。它与普通乳酸代谢的 type 1 ldh 需要分开。[R4]

涉及 B. longum、B. breve、B. bifidum、B. scardovii 等，但物种名称只提供参考菌株入口。人群证据来自 59 名婴儿横断面及 25 名婴儿出生至 6 个月纵向研究；年龄与母乳底物生态是外推到成人疾病时的重要条件。该研究支持 ILA 与 AhR/HCA3 相关作用，无法仅凭双歧杆菌增加推断整套 IPA 路线增加。

### 3.3 色胺与粪臭素：特异性参考比广谱酶家族更重要

Williams 2014 验证 C. sporogenes CLOSPO_02083 和 R. gnavus RUMGNA_01526 的色氨酸脱羧活性。前者曾被注释为酪氨酸脱羧酶，两者序列一致性约 26%，说明宽松家族名称与单一高同源阈值都可能影响覆盖。[R5]

2018 粪臭素研究验证 O. scatoligenes 的吲哚乙酸脱羧酶（Indoleacetate Decarboxylase, IAD）及激活酶。IAD 属氧敏感甘氨酰自由基酶；参考蛋白 A0A100YXA1 与激活酶 A0A124EH39 可作为资产入口。论文中的 C. scatologenes A0A0E3M8P3 按候选同源体记录，证据强度与直接验证参考区分。[R6]

### 3.4 IAA：2026 年更新及与既往研究的衔接

2026 年研究筛选 206 株人肠道分离菌，在厌氧、碳水受限培养基添加 1 mM Trp、培养 48 小时的条件下，5 株 IAA 超过 21 μM 定量下限：I. bartlettii DSM16795、B. hydrogenotrophica DSM10507/DSM108220、C. difficile M68/DSM27543。[R10]

这给出**特定培养条件下的产物分布**。同物种其他菌株、碳源和检测条件需分别记录。实验中补糖促进生长，却抑制 IAA 及更广泛的氨基酸氧化产物形成。

该研究确定的关键层是 **2-氧代酸:铁氧还蛋白氧化还原酶（2-Oxoacid:Ferredoxin Oxidoreductase, OFOR）**：

- I. bartlettii 的 CLOBAR_02866–02867 对芳香族底物具有活性；吲哚丙酮酸反应产生与吲哚乙酰辅酶 A 一致的质谱信号，见 Figure 4 与 Figure S4。
- B. hydrogenotrophica 的 RUMHYD_02955–02956、RUMHYD_01110–01111 等具有芳香族底物活性。RUMHYD_02478–02481 虽对部分芳香族底物活跃，对吲哚丙酮酸缺乏活性，可列作底物特异性对照。
- 测试采用异源表达后的厌氧裂解液、甲基紫精还原读数及部分产物质谱核验；论文尚缺原菌遗传闭环及完整动力学参数。
- 末端由酰基辅酶 A 形成有机酸的具体实现仍有推断成分，故当前可建立“IAA 相关氧化入口”，完整路线需进一步证据。
- 参考基因组 GCA_000154445.1、GCA_000157975.1；Table S2 为构建信息，S5 为序列数据库编号，S6 为拼接 OFOR 序列。用于读段比对时应回溯原生基因，合成构建含密码子优化的可能性需要核查。
- 碳同位素示踪支持氨基酸氧化释放的碳进入乙酸；作者提出与 Wood–Ljungdahl pathway（WLP，伍德–林达尔途径）的还原产乙酸耦合。遗传扰动验证仍是后续工作。

2024 年 IAA—黏液硫酸化研究采用 L. reuteri ΔiaaM、动物及细胞实验，支持特定菌株/基因扰动与 IAA 表型的关联；其培养物 IAA 使用化学发光免疫分析，纯化酶底物验证及原生序列仍需补核。[R11]

两项研究在**菌株、厌氧/培养条件、分析平台及验证层次**上分别入表。可并列保留替代实现，按各自证据定义特征，避免把全部 OFOR 或全部 iaaM 标签直接汇总为 IAA 产量。

## 四、文献怎样把骨架用于人群分析？

| 研究 | 输入与核心策略 | 原文操作规则/关键结果 | 我们可采用的部分 |
| --- | --- | --- | --- |
| Dodd 2017 [R1] | 实验菌株、基因扰动、培养物及小鼠代谢组 | 验证还原支路关键步骤及 IPA 相关表型 | 建立阳性参考和必要/辅助基因的证据清单 |
| Wlodarska 2017 [R2] | 糖利用基因筛查、厌氧菌培养、基因簇、人类肠病宏基因组 | 同时研究黏液糖利用与 fld 簇；按局部簇完整性和中位基因丰度计量 | 最贴近“上游底物能力 + 下游产物骨架”的实施模板 |
| Laursen 2021 [R4] | 酶家族区分、突变/回补、婴儿纵向微生物与代谢物 | 分离普通 ldh 与芳香族功能家族 | 为关键混淆家族建立验证参考及阴性同源对照 |
| gutSMASH 2023 [R3] | 参考基因组识别基因簇，再对人类读段映射 | 特异性隐马尔可夫模型与邻域规则；BiG-MAP 定量 | 复用已有规则/参考簇，将方法工作限制在注释和验证 |
| IAA-OFOR 2026 [R10] | 大规模菌株筛选→候选酶谱系→异源表达/代谢物→同位素 | 对同一酶家族逐底物测试，揭示注释与实际活性差别 | 将新验证位点加入扩展参考；保存底物阴性对照 |

### 4.1 Wlodarska 2017 的可复用细节

该研究先根据黏液糖相关功能进行基因组筛查，关注 N-乙酰半乳糖胺、N-乙酰葡萄糖胺、半乳糖、岩藻糖和唾液酸的裂解/转运（Table S1），再开展培养与宿主研究。[R2]

- 36 株梭菌目细菌的培养显示不同黏液利用能力；P. russellii 等进一步用于研究。
- P. russellii 与 P. anaerobius 的 fld 基因簇支持还原支路；P. stomatis 缺少 fldI 且 IA/IPA 较低，构成比较基因组加代谢物证据。
- 人群结果部分：34 名对照、56 名 UC、72 名 CD；fld 簇检出分别为 9/34、7/56、6/72。方法部分写 35 名对照，复用时需核对样本过滤；本页按结果分析人数记录。
- 同源扩展：蛋白比对一致性 >40%、期望值 <1e-5、比对长度 >50%。
- 读段使用 Bowtie2，要求正确方向的成对比对、比对质量 >15；去除基因首尾 100 bp，按每千碱基每百万读段数（Reads Per Kilobase per Million mapped reads, RPKM）计量。
- fldAIBC 四个基因位于六基因半径内作为簇规则；模块采用对应基因 RPKM 中位数。
- 人类外周血单个核细胞实验中，IA 与 IPA 的效应有所差异；因此中间产物与终产物分别保留。
- 原始队列涉及 PRISM；与项目数据是否重叠需检查。若共享样本，文献属于机制参照与方法复核来源，外部验证另找独立样本。

**采用建议：** 借鉴“生物学核心规则 + 邻域约束 + 丰度统计”的结构；历史比对阈值作为比较参数，正式阈值结合现有读长、深度、参考库和阴性对照锁定。

### 4.2 gutSMASH 的实际能力与限制

原论文从 51 条文献支持的初级代谢路线出发，区分 41 类簇编码路线与 10 类单蛋白路线；后者使用独立家族隐马尔可夫模型（profile Hidden Markov Model, pHMM），原文明确其与主软件的簇检测规则集分开。[R3]

本轮审阅源码的固定提交：
`1651919f7e93d09a995ea080a3c029be84ee48c6`，文件
`antismash/detection/gut_hmm_detection/cluster_rules/strict.txt`。[D3]

已确认规则包括：

- `AAA_reductive_branch`：通用相关结构域中至少四类，加 HAAA1，排除 HleuS1；参数 CUTOFF 10、NEIGHBOURHOOD 10。
- `Indoleacetate2scatole`：PFL-like、Gly_radical_scatole 与 MFS_1 / Radical_SAM / TPR_12 中至少一项；CUTOFF 2、NEIGHBOURHOOD 10。
- `Phenylpyruvate_ferredoxin_oxidoreductase` 是苯丙酮酸相关规则；与 2026 年吲哚丙酮酸底物活性之间仍需逐参考验证。
- 上述 CUTOFF 等按工具原始参数名保存；执行时以固定版本解析器解释。规则并非逐个反应酶的完整性定义。

这说明 **gutSMASH 确实覆盖芳香族还原簇和 IAA→粪臭素**，并有现成规则可复用；对 ILA、色胺、IAld 等分支应逐项核对单蛋白资产和特异性参考。

原文人群应用：

- 4,240 个参考基因组中识别 19,890 个已知类型簇。
- 使用 BiG-MAP 将簇聚为代表集合，对 1,135 名 LifeLines-DEEP 参与者的读段映射。
- 以 2 kb 分箱的较低四分位读段数估计簇丰度；检出采用核心区域覆盖至少 5%，并比较 10%–80% 阈值。5% 是该研究为低丰度路线设置的检出规则，不能等同于生物学完整度。
- 炎症性肠病多组学数据库（Inflammatory Bowel Disease Multi’omics Database, IBDMDB）中使用 81 个配对样本：41 CD、17 UC、23 对照；另分析更大的转录组/代谢组配对集合。
- 基因簇丰度与血浆相关代谢物的总体相关性较弱（报告范围 −0.04 至 0.24）；按疾病分层、加入表达后部分关系有所改善，整体仍存在较大差异。

**对项目的意义：** 生物学骨架更准确，有助于解释和形成可检验的特征；从基因丰度预测体内浓度仍需验证。分类表现、注释质量和代谢物解释能力应分别验收。

## 五、资源与工具：可直接拿到什么？

| 资源 | 已核验的资产/能力 | 输入与输出 | 当前项目状态与使用建议 |
| --- | --- | --- | --- |
| GMM v1.07 [D1] | MF0025＝K01667；定义文件可公开获取 | KO→模块 | 可立即核对现有模块；记录项目文件版本 |
| KEGG [D2] | K01667、R00673 的反应定义 | KO/EC/反应映射 | 用于标准命名和已有特征衔接 |
| Omixer-RPM [D4] | 可读自定义模块和 KO 矩阵，计算覆盖度/丰度 | KO 表+模块定义→模块表 | 文档已审阅，尚未试跑；序列特异性由上游保证 |
| gutSMASH [D3] | 已核验两条直接相关簇规则及通用氧化相关规则 | 基因组/组装片段→候选簇 | 优先复用已发表参考簇；有组装数据再做项目簇确认 |
| BiG-MAP [D5] | 原论文用其做簇代表化和读段丰度/表达映射 | 参考簇+读段→定量 | 仓库存在已核验；安装、依赖与小样本测试待办 |
| Dodd/Williams/Laursen/IAD 论文 [R1,R4–R6] | 实验参考位点、家族区分和验证方法 | 参考序列→特异性注释资产 | 逐条回溯原生序列，建立阳性/相似底物对照 |
| IAA-OFOR 2026 [R10] | 两个参考组装编号、酶位点、附件索引 | 实验位点→扩展家族 | 作为第二批；附件下载、序列冻结待办 |
| UniProt/基因组记录 | 承接已验证位点、别名、原生序列 | 位点→蛋白及编码序列 | 仅对文献确认的功能拓展；自动注释与实验注释分字段 |
| 通用代谢网络 | 可承接底物/竞争/红氧条件假设 | 约束+网络→条件性结果 | 当前作为后续支线；首轮注释和分类可以独立完成 |

Omixer-RPM 文档提供中位数（默认）、均值、和、最小值等聚合选项及模块覆盖控制；规则中的 AND/OR 实现、归一化与覆盖参数应随运行配置保存。其学术/非商业许可与 gutSMASH 的 AGPL-3.0 许可不同，团队使用时分别核对。BiG-MAP 仓库许可元数据为 Other，实际部署前读取许可文本。

**资源结论：** 已有可调用组件足以支撑首轮概念验证。当前资料支持的是“若干成熟反应 + 可复用簇规则 + 明确扩展缺口”；整合后的项目专用参考库仍需一次资产整理，且本轮尚未执行工具。

## 六、疾病证据：肠道与肝病分别能说到哪里？

证据层级采用描述性标签：人体关联、动物干预、细胞/受体机制、微生物基因/酶验证。它们分别回答不同问题；动物或细胞结果的方向用于构建假设，临床作用通过相应人群验证。

### 6.1 肠道疾病与肿瘤

| 疾病/场景 | 具体发现 | 方法与证据层级 | 可回到的特征/解释 | 核验深度 |
| --- | --- | --- | --- | --- |
| UC/CD [R2] | fld 簇检出率较对照低；IA 相关抗炎/屏障效应 | 人类宏基因组 + 菌株培养 + 小鼠 + 人细胞 | 还原簇丰度、完整性；IA/IPA 分开 | 全文相关方法/结果 |
| 炎症性肠病与 CARD9 [R7] | 菌群 Trp 代谢、AhR 活性及黏膜恢复有关 | 人体关联；小鼠菌群转移及救援 | 功能读数可连接宿主反应；单个菌/单个基因的归因需另证 | 全文相关方法/结果 |
| 实验性结肠炎 [R11] | IAA 经 AhR—Papss2/Slc35b3 与黏液硫酸化相关 | 小鼠多模型、细胞、菌株 iaaM 扰动及患者组织 | IAA 实现 + 黏液屏障解释 | 全文相关方法/结果 |
| 肠分泌/转运 [R8] | 色胺激活上皮 5-HT4 受体，增加分泌和转运 | 受体拮抗/缺失，类器官，工程菌定植 | 色胺形成潜力、分泌表型 | 摘要 |
| 腹泻型 IBS [R9] | R. gnavus 的色胺/苯乙胺经痕量胺相关受体 1（Trace Amine-Associated Receptor 1, TAAR1）影响宿主 5-HT | 人群/动物及受体机制 | 色胺与宿主合成分别建层 | 摘要 |
| 肿瘤免疫治疗 [R15] | L. johnsonii 与 C. sporogenes 协作，IPA 与抗 PD-1 效果及 T 细胞干性相关 | 多癌种模型，机制研究 | IPA 路线与群落背景；交换底物待全文核实 | 摘要 |
| CRC 发生模型 [R16] | IAA/PXR/白细胞介素 35（Interleukin-35, IL-35）相关保护 | 患者代谢物；化学诱导肿瘤模型 | 疾病阶段和终点单独记录 | 摘要 |
| 肿瘤铁死亡治疗 [R17] | IAld 可抑制铁死亡，影响特定实验治疗效果 | 细胞/小鼠及菌定植 | IAld 与 IPA 分开；治疗机制决定方向 | 摘要 |

Lamas 2016 的人体部分包括缓解期炎症性肠病患者的 AhR 活性比较（102 对 37）；代谢物比较为 54 对 32，报告 IAA/Trp 降低、Kyn 升高。[R7] 样本量对应不同实验，提取时按图表区分。CARD9 是宿主遗传背景，微生物特征用于描述被其影响的菌群功能。

### 6.2 肝病：可支持的具体结论

**A. 代谢功能障碍相关脂肪性肝病（Metabolic Dysfunction-Associated Steatotic Liver Disease, MASLD）**

2024 年研究纳入 19 名健康对照、42 名 MASLD 患者（16 名无肝炎、26 名伴肝炎）。这里的肝炎依据肝酶/病理定义，研究排除了病毒性肝病，故其结果用于 CHB 时属于机制参照。[R12]

- 人体采用菌群分类分析和粪便代谢物；IPA 降低较明确，Trp 增高。
- **IAA 的统计证据应按比较方式写：** 摘要概括 IAA 降低，正文总体组间比较未达显著，同时报告随疾病进展的下降。团队复用需回看 Figure 1、Figure S2 和原始数据，保留这一差别。
- 患者 B. bifidum 增加与 IPA/IAA 的变化并存。物种丰度与代谢物的方向可分离。
- 西方饮食小鼠中，IAA/IPA 补充改善脂肪变和炎症，与内毒素、巨噬细胞及核因子 κB（Nuclear Factor Kappa B, NF-κB）信号相关。
- 文中 IAA 对回肠 AhR 靶基因的支持比“肝内 AhR 直接激活”的说法更明确；图示应保留组织位置。
- B. bifidum 实验支持菌株—代谢物—表型关联；该论文给出的微生物特异合成酶资产仍需另外核对。

可检验假设：肝病中部分 Trp 转化能力与屏障/内毒素负荷相关；用反应层与菌层并行建模，观察谁更稳定。该研究同时报告短链脂肪酸（Short-Chain Fatty Acids, SCFA）和初级胆汁酸变化，为三个专题在同一人群背景下比较提供入口。

**B. 酒精相关肝病**

Hendrikx 2019 比较酒精性肝炎患者 13 名与对照 17 名，发现粪便 IAA/ILA 下降；小鼠实验支持 Trp 代谢物、白细胞介素 22（Interleukin-22, IL-22）、REG3G 抗菌屏障与肝损伤之间的连接。[R13]

需要分清两类干预：代谢物补充，以及工程菌递送 IL-22。后者支持宿主通路的可干预性，供体中 IAA 形成潜力的有效性仍要单独检验。

2021 年 Gut 论文（2020 年在线）在人源菌群小鼠中采用果胶，连接饮食底物、菌群 Trp 代谢、AhR 与酒精肝损伤；AhR 缺失影响益生元效应，重症酒精性肝炎人群有 AhR 配体相关异常。[R14，摘要核验] 这是“上游糖底物改变下游色氨酸功能”的疾病实验入口，具体反应酶及果胶降解者—产物形成者连接尚待全文提取。

**C. 肝细胞和巨噬细胞机制**

Krishnan 2018 结合无菌/常规及高脂饮食小鼠的代谢组和细胞实验，研究色胺与 IAA 对巨噬细胞炎症、迁移和脂质负荷肝细胞的作用。[R18，摘要核验] 这提示色胺存在组织与病理背景依赖性；IBS 分泌研究的方向应与肝细胞实验分别记录。

**D. CHB 与本项目发表任务**

本轮找到的直接相关研究包括：

- CHB 合并 MASLD 的血清氨基酸研究：47 人发现、94 人验证，包含 Trp 在内的氨基酸变化。[R19，摘要]
- 慢加急性肝衰竭（Acute-on-Chronic Liver Failure, ACLF）研究：125 名 ACLF、34 名 CHB、32 名健康对照，涉及 Kyn 升高、5-HT 降低。[R20，摘要]
- CHB 治疗性疫苗 NASVAC 与宿主吲哚胺 2,3-双加氧酶（Indoleamine 2,3-Dioxygenase, IDO）研究：小鼠基因缺失增强疫苗免疫应答，药物抑制部分增强细胞应答；临床试验参与者中，治疗前较低血清 Kyn 与随后获得乙肝表面抗体相关。[R21，摘要] 这是治疗性疫苗场景，普通预防接种、表面抗原清除与 FMT 应答分别登记终点。

它们有助于确定宿主代谢读数和临床分层，但尚未闭合“具体菌群酶→代谢物→CHB 功能性治愈或粪菌移植（Fecal Microbiota Transplantation, FMT）应答”的证据链。首轮文章可以验证反应特征与 CHB 表型/应答的关联，临床方向由真实终点和队列决定。

建议优先保留：抗病毒治疗、肝硬化/失代偿、合并 MASLD、近期抗生素与肾功能信息。数据缺失时报告可用范围，研究设计采用可用变量完成分层或敏感性分析。

### 6.3 跨疾病共性应如何表达？

当前较有依据的共同层次是：

1. **反应能力层**：Trp 分流至不同微生物产物；
2. **生态层**：碳水、蛋白/Trp 和菌群协作改变分流条件；
3. **宿主层**：黏液/上皮屏障、受体信号、局部免疫和门静脉暴露；
4. **疾病层**：同一宿主功能在 UC/CD、脂肪肝或酒精肝中形成可比较的表型链条。

共同层次允许实现菌不同、基因支路不同及效应方向不同。跨疾病共享证据可按“同反应”“同产物”“同宿主过程”分别统计。

2025 年肺炎研究发现较高 IAA 与肺炎风险/结局关联，并用模型研究 AhR—中性粒细胞机制。[R22，摘要] 该例用于提醒跨疾病外推的边界，当前肠肝主线无需扩大成肺病建模任务。

## 七、上游底物、交叉喂养与 SCFA 的衔接

| 连接 | 已有证据 | 我们能提出的检验 |
| --- | --- | --- |
| 黏液糖利用—还原簇 | Wlodarska 的筛查、培养、基因簇与肠病分析 [R2] | 糖功能能否解释还原簇的样本间差异；同菌承担与群落关联分别检验 |
| 母乳底物生态—双歧杆菌 ILA | Laursen 的婴儿队列与机制 [R4] | 成人适应症中检验相应酶而非直接移植婴儿菌群方向 |
| 补糖—IAA 氧化支路 | 2026 产乙酸菌培养：糖抑制相关产物 [R10] | 糖功能与 IAA 潜力关系允许负向及交互，避免预设正相关 |
| 果胶—Trp/AhR—酒精肝 | 饮食干预与受体依赖性 [R14] | 作为肠肝轴机制参照；基因级连接单独补证 |
| 氨基酸氧化—乙酸 | OFOR/WLP 的同位素示踪 [R10] | 同时观察氧化入口、WLP 和 SCFA 特征，区别同菌内部耦合与菌间交换 |
| 色氨酸营养缺陷—群落依赖 | 2020 培养研究及 2023 人群/模型研究 [R23–R24] | 合成与消费能力作为生态背景；营养缺陷预测与已验证交换分开 |
| 菌株协作—IPA—治疗应答 | 2024 肿瘤研究 [R15] | 先核协作对象与产物；具体交换底物待全文验证 |

2020 年研究发现部分重要产丁酸菌具有色氨酸营养缺陷；其共培养直接证明的重点是维生素交叉供给。将“Trp 缺陷”升级为“已证明 Trp 交叉喂养”需相应实验。[R23]

**适合当前宏基因组的分析：** 在每个疾病/研究中，解释下游反应丰度是否随糖利用类别变化；加入承担菌丰度后观察关联保留程度；测试少量预先指定的交互项。若有配对代谢物，再分析底物特征能否改善对产物的解释。只有宏基因组时，把结果称为连接潜力/功能协变。

## 八、对现有 marker 的具体回填

| 当前候选 | 机制入口 | 下一步检查 |
| --- | --- | --- |
| MF0025，四病共同 | tnaA/吲哚 | 查项目模块文件、驱动 KO、菌种分层及方向 |
| B. longum，CD/CRC | ALDH/ILA 候选 | 查实验家族同源、菌株覆盖；与物种丰度并行 |
| R. gnavus，IBS/CRC | 色胺候选，也有其他功能 | 查 RUMGNA_01526 同源及实际读段支持 |
| O. scatoligenes，IBS/UC | IAD/粪臭素候选 | 查酶与激活酶、邻域、来源参考 |
| A. muciniphila，四病共同 | 黏液生态及底物背景 | 建立上游解释；产物归因须有相应反应基因 |
| 果聚糖/半乳糖/阿拉伯木聚糖/蔗糖模块 | 碳源使用及竞争 | 对各 Trp 分支分别测试方向与交互 |
| M. smithii 等生态候选 | 氢利用/红氧环境 | 作为生态变量；Trp 酶归因另行验证 |

该表为基于文献的映射假设；当前尚未读取项目原始序列完成基因命中确认。原重要性筛选也未提供统一的疾病变化方向。

## 九、实施方案：复用工具，先完成一轮可解释建模

### 9.1 三层资产

- **稳定反应表**：反应 ID、底物、产物、方向、替代实现、必需/辅助组分。
- **参考实现表**：物种/菌株、原生基因组、位点、蛋白与编码序列、实验依据、同源对照、版本。
- **运行映射表**：样本、基因丰度、覆盖、菌来源、簇支持、汇总规则与软件版本。

每个特征同时输出丰度与证据/覆盖字段；未被现有流程捕获与测得零丰度分别编码。

### 9.2 两阶段推进

**第一阶段：现有输出可完成的工作。**

1. 核对 MF0025；从现有 KO/EC/基因家族表提取可明确映射的反应。
2. 对现有参考能够特异识别的成熟分支，生成独立特征。
3. 与菌、基因、GMM、肠脑模块（Gut–Brain Modules, GBM）、通路及 KEGG 模块共同入模，保留功能类别来源。
4. 在留一研究验证（Leave-One-Study-Out validation, LOSO）下比较原模型与新增反应特征。
5. 输出每病表现、特征稳定性及解释案例；按适应症登记回归结果。

**第二阶段：有读段或组装数据时的定向补注释。**

- 优先用已发表的还原簇/IAD 规则和实验色氨酸脱羧酶（Tryptophan Decarboxylase, TDC）、ALDH 参考。
- 参考簇可在公开高质量基因组中一次性整理，再映射项目读段；无需为每个样本先重建完整代谢网络。
- 对已组装样本增加邻域和簇完整性确认。
- IAA-OFOR 列第二批扩展，先建立底物阳性/阴性参考检查，再决定能否汇总成稳定特征。
- IAld、IEt、IPDC/IAM 等缺口按疾病信号和资源成熟度排序，保留在覆盖台账。

色氨酸专题继续服务疾病预测、应答判定和供体排序。Case/Control 的特征开发、FMT 效果评估和最终测试集按既有隔离原则执行；探索性反向启发登记版本，正式评估在冻结配置后开展。

### 9.3 推荐定量口径

1. **单步特异酶**：采用通过特异性和覆盖筛选的同源基因丰度，按反应汇总；多底物酶保留多底物标签。
2. **多步簇**：必需步骤的覆盖度单列；只有具备同簇/同基因组支持时报告基因组级完整性。群落 KO 拼接可报告群落步骤覆盖。
3. **丰度聚合**：初始采用核心基因中位数作为候选主口径，依据 Wlodarska 方法；最小值与参考簇分箱法作为敏感性比较。以技术验证和开发集规则锁定，避免逐疾病择优选择。
4. **替代实现**：先各自计量；具备可比较尺度及共同产物指向后再讨论产物层汇总。
5. **低深度与同源混淆**：输出覆盖广度、唯一/多重映射、参考命中分布；比例阈值根据阴性对照与深度下采样验证。
6. **菌种分层**：并列提供反应总量、主要承担菌和按菌丰度调整的结果。后者用于解释承载者变化与功能差异。
7. **含 ETF/辅助组分的版本**：作为规则敏感性分支，保存与原文操作定义的对应，结论以稳定性为依据。

### 9.4 什么结果值得检查？

| 检查问题 | 支持性结果 | 若结果较弱，优先检查 |
| --- | --- | --- |
| 参考酶能否正确识别？ | 实验阳性参考命中，近缘其他底物酶可区分 | 家族特异性、序列阈值、错误别名 |
| 同一簇的基因是否协调？ | 覆盖和丰度总体协调，有邻域支持 | 多重映射、断裂组装、低深度 |
| MF0025 的信号由谁驱动？ | 可定位 tnaA 及承担菌，跨折稳定 | 项目定义版本、归一化、队列混杂 |
| 是否出现不同疾病的共同反应？ | 菌种不同但反应层一致，或分支共同关联某宿主过程 | 样本重叠、特征选择偏差、表型差异 |
| 糖功能是否帮助解释？ | 在独立研究中改善下游反应或代谢物解释 | 饮食缺失、承载菌共变、疾病分层 |
| 新特征是否帮助建模？ | 独立研究上的性能/校准或解释稳定性改善 | 信息冗余、过拟合、样本量和统计不确定性 |
| 能否服务肝病？ | CHB 中有可重复的反应信号或应答关联 | 治疗/疾病阶段、肾功能、合并 MASLD |
| 是否能支持供体选择？ | 治疗前供体反应特征与受体临床应答关联可重复 | 供体样本量、重复使用、结局定义与泄漏 |

分类性能可报告受试者工作特征曲线下面积（Area Under the Receiver Operating Characteristic Curve, AUROC）、精确率—召回率曲线下面积（Area Under the Precision–Recall Curve, AUPRC）及校准；按研究和受试者层级估计不确定性。若多个病例共享供体，也需考虑供体层级的独立性。

## 十、验收与当前缺口

### 已完成

- 将原候选路线扩展为反应、替代实现、上游生态和宿主解释四部分。
- 提取关键实验位点，明确参考菌株与泛物种归因的区别。
- 核验 Wlodarska 与 gutSMASH 的实际人群分析和定量规则。
- 核验 gutSMASH 固定提交中的相关规则；确认 BiG-MAP 资源入口。
- 补入 2026 年 IAA-OFOR 证据、肝病正文细节及相反情境。
- 提供反应清单、疾病/方法证据清单与检索审计文件。

### 实施前待完成

1. 定位项目 MF0025 原始定义和版本。
2. 批量提取原生参考蛋白及编码序列，填写稳定编号、来源、校验值。
3. 对 IAld、IEt、IAA 替代路径等条目补足肠道菌株的酶级资产。
4. 下载并核对关键补充附件；摘要级疾病证据进入正文核心结论前升级全文核验。
5. 执行小样本注释、阴性同源/深度测试，冻结计量参数。
6. 获得 CHB 数据与终点后运行预先指定分析，记录各疾病兼容性。

**验收以可追溯、可运行和可检验为准。** 每个正式特征需要有稳定反应定义、参考资产或标准数据库映射、运行规则和至少一个技术对照；疾病效应的实际方向由相应数据验证。

## 十一、原始研究与数据库索引

### 骨架、方法与肠道机制

- **R1** Dodd et al., 2017. *A gut bacterial pathway metabolizes aromatic amino acids into nine circulating metabolites.* Nature. [DOI](https://doi.org/10.1038/nature24661)；[全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC5850949/)。核验：相关全文、基因扰动与方法。
- **R2** Wlodarska et al., 2017. *Indoleacrylic Acid Produced by Commensal Peptostreptococcus Species Suppresses Inflammation.* Cell Host & Microbe. [DOI](https://doi.org/10.1016/j.chom.2017.06.007)；[全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC5672633/)。核验：黏液筛查、fld 簇、人群结果及方法。
- **R3** Pascal Andreu et al., 2023. *gutSMASH predicts specialized primary metabolic pathways from the human gut microbiota.* Nature Biotechnology. [DOI](https://doi.org/10.1038/s41587-023-01675-1)；[全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC10423304/)。核验：规则构建、队列定量及基因—代谢物比较。
- **R4** Laursen et al., 2021. *Bifidobacterium species associated with breastfeeding produce aromatic lactic acids in the infant gut.* Nature Microbiology. [DOI](https://doi.org/10.1038/s41564-021-00970-4)；[全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC8556157/)。核验：ALDH、遗传/酶学及人群方法。
- **R5** Williams et al., 2014. *Discovery and characterization of gut microbiota decarboxylases that can produce the neurotransmitter tryptamine.* Cell Host & Microbe. [DOI](https://doi.org/10.1016/j.chom.2014.09.001)；[全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC4260654/)。核验：参考酶、底物及结构。
- **R6** 2018. IAD/skatole enzyme study. Nature Communications. [DOI](https://doi.org/10.1038/s41467-018-06627-x)；[全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC6181972/)。核验：IAD、激活酶及候选同源体。
- **R7** Lamas et al., 2016. *CARD9 impacts colitis by altering gut microbiota metabolism of tryptophan into aryl hydrocarbon receptor ligands.* Nature Medicine. [DOI](https://doi.org/10.1038/nm.4102)；[全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC5087285/)。核验：人群与小鼠。
- **R8** Bhattarai et al., 2018. *Gut Microbiota-Produced Tryptamine Activates an Epithelial G-Protein-Coupled Receptor to Increase Colonic Secretion.* [DOI](https://doi.org/10.1016/j.chom.2018.05.004)。摘要核验。
- **R9** 2022. *Ruminococcus gnavus plays a pathogenic role in diarrhea-predominant irritable bowel syndrome by increasing serotonin biosynthesis.* [DOI](https://doi.org/10.1016/j.chom.2022.11.006)。摘要核验。
- **R10** 2026. *Indole-3-acetic acid production is rare among gut bacteria and reflects OFOR-driven amino acid oxidation in acetogens.* Gut Microbes. [DOI](https://doi.org/10.1080/19490976.2026.2689610)；[全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC13290082/)。核验：筛选、Figure 3–5、方法、补充材料索引。
- **R11** 2024. *Gut microbiota metabolite indole-3-acetic acid maintains intestinal epithelial homeostasis through mucin sulfation.* [DOI](https://doi.org/10.1080/19490976.2024.2377576)；[全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC11285290/)。核验：宿主机制、ΔiaaM 与测定方法。

### 肝病、治疗与生态扩展

- **R12** 2024. *Gut microbiota-derived indole compounds attenuate metabolic dysfunction-associated steatotic liver disease by improving fat metabolism and inflammation.* [DOI](https://doi.org/10.1080/19490976.2024.2307568)；[全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC10841017/)。核验：人群人数、结果比较、组织位置与干预。
- **R13** Hendrikx et al., 2019. *Bacteria engineered to produce IL-22 in intestine induce expression of REG3G to reduce ethanol-induced liver disease in mice.* [DOI](https://doi.org/10.1136/gutjnl-2018-317232)；[全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC6387784/)。核验：人体代谢物及动物干预。
- **R14** *Microbiota tryptophan metabolism induces aryl hydrocarbon receptor activation and improves alcohol-induced liver injury.* [DOI](https://doi.org/10.1136/gutjnl-2020-321565)。摘要核验。
- **R15** 2024. *Microbial metabolite enhances immunotherapy efficacy by modulating T cell stemness in pan-cancer.* [DOI](https://doi.org/10.1016/j.cell.2024.02.022)。摘要核验。
- **R16** 2025. IAA/PXR/IL-35 and colorectal tumorigenesis study. [DOI](https://doi.org/10.1136/jitc-2024-011155)。摘要核验。
- **R17** 2025 online. IAld and ferroptosis study. [DOI](https://doi.org/10.1016/j.jbc.2025.111004)。摘要核验。
- **R18** Krishnan et al., 2018. *Gut Microbiota-Derived Tryptophan Metabolites Modulate Inflammatory Response in Hepatocytes and Macrophages.* [DOI](https://doi.org/10.1016/j.celrep.2018.03.109)。摘要核验。
- **R19** 2026. CHB/MASLD amino-acid study. [DOI](https://doi.org/10.3389/fcimb.2026.1783221)。摘要核验。
- **R20** 2026. HBV-related ACLF metabolomics study. [DOI](https://doi.org/10.1007/s11306-026-02462-0)。摘要核验。
- **R21** 2026. HBV vaccination/IDO study. [DOI](https://doi.org/10.1111/hepr.70165)。摘要核验。
- **R22** 2025. IAA and pneumonia study. [DOI](https://doi.org/10.1038/s41467-025-63611-y)。摘要核验。
- **R23** 2020. *Vitamin Biosynthesis by Human Gut Butyrate-Producing Bacteria and Cross-Feeding in Synthetic Microbial Communities.* [DOI](https://doi.org/10.1128/mBio.00886-20)。摘要核验。
- **R24** 2023. *Amino acid auxotrophies in human gut bacteria are linked to higher microbiome diversity and long-term stability.* [DOI](https://doi.org/10.1038/s41396-023-01537-3)。摘要核验。
- **R25** Zelante et al., 2013. *Tryptophan catabolites from microbiota engage aryl hydrocarbon receptor and balance mucosal reactivity via interleukin-22.* [DOI](https://doi.org/10.1016/j.immuni.2013.08.003)。摘要核验；IAld 形成酶的资产缺口另列。
- **R26** Agus et al., 2018. *Gut Microbiota Regulation of Tryptophan Metabolism in Health and Disease.* [DOI](https://doi.org/10.1016/j.chom.2018.05.003)。综述用于范围组织，具体反应结论优先引原始研究。

### 数据库与代码

- **D1** [GMM v1.07](https://github.com/raeslab/GMMs/blob/master/GMMs.v1.07.txt)，文件 blob SHA：ce3fcd1c0981f27565aeac2f199b959a50ab2701。
- **D2** [KEGG K01667](https://rest.kegg.jp/get/ko:K01667)、[R00673](https://rest.kegg.jp/get/rn:R00673)，2026-09-14 核验。
- **D3** [gutSMASH 固定版本规则](https://github.com/victoriapascal/gutsmash/blob/1651919f7e93d09a995ea080a3c029be84ee48c6/antismash/detection/gut_hmm_detection/cluster_rules/strict.txt)。
- **D4** [Omixer-RPM](https://github.com/raeslab/omixer-rpm)，文档审阅，尚未运行。
- **D5** [BiG-MAP](https://github.com/medema-group/BiG-MAP)，仓库与原文使用已核验，尚未运行。

## 十二、检索与版本审计

本轮使用 paper-lookup 学术检索流程，访问 PubMed 检索/摘要、PubMed Central（PMC）全文接口及 OpenAlex 补充检索；公开代码通过 GitHub 接口读取。

接口：
- PubMed：`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi`、`efetch.fcgi`
- PMC：`https://www.ncbi.nlm.nih.gov/research/bionlp/RESTful/pmcoa.cgi/BioC_json/{PMCID}/unicode`
- OpenAlex：`https://api.openalex.org/works`
- 每条检索的参数与已保存响应见配套原始 JSON。

检索包括 Trp pathways、IAA biosynthesis/enzymes、IAld、liver、IBS/tryptamine、indoleacrylate、CRC、gene catalogue、auxotrophy 与 gutSMASH。广义“microbial tryptophan metabolism database tool metagenomic”等查询零命中；“gene catalogue”返回猪/鲸研究，经阅读后未用于人肠道反应定义。PMC11636940 全文接口无结果；错误推测的 raeslab/GBMs 仓库路径返回 404，未据此评价 GBM 本身。

配套文件：反应清单 TSV、疾病/方法证据 TSV、本页 Markdown、原始检索 JSON。参考附件和序列提取的状态在上文逐项保留。

## 更新记录

- 2026-09-14，v1.0：重构专题，补入完整覆盖台账、实验位点、文献定量方法、公开规则、2026 IAA 氧化入口、肝病细节、生态连接及实施验收。
- 2026-09-14，v0.2：核验 MF0025，补充首批分子、疾病与工具证据。
- v0.1：建立色氨酸专题页。旧版已本地备份，本版统一章节与引用。


迁移记录：2026-10-09。配套清单和检索记录见[资料清单](https://github.com/xbiome/fmt-research-lab/wiki/Migration-Inventory)。GitLab 备注链接保留原始溯源地址，当前访问取决于源服务状态。

