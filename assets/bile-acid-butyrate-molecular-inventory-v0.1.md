# 胆汁酸转化与丁酸发酵：分子功能清单 v0.1

日期：2026-09-14。用途：肠道疾病与肝病共享功能底盘的候选定义；当前仅完成文献梳理，不代表本项目数据中已检出、可计算或已证实共享。

## 1. 范围与证据规则

- 分开记录“基因/酶—反应”的依据与“功能—疾病”的依据。酶学验证不等于临床因果；疾病代谢物关联不等于其生成基因已改变。
- 本文定义的是文献支持的候选功能单元，不是新的标准数据库，不替代既有注释体系。优先保留原论文反应和基因定义。
- 来源分为：纯化酶/异源表达与遗传操作、培养/共培养、动物实验、人体观察、计算推断。它们回答不同问题，不合并成一个“证据分数”。
- 阅读深度：P01、P03、P07、P12 核对全文相关段落和图表；其余核对 PubMed 题录与摘要。未核对补充材料的序列不称为已冻结参考序列。
- 只考虑微生物宏基因组输入；宿主受体、胆汁酸合成及吸收只用于解释，不纳入微生物基因计分。宏基因组表示潜力，不是表达、通量、实际产物浓度或已经发生的跨菌交换。
- 本轮不填写未经数据库核验的京都基因与基因组百科全书同源组（KEGG Orthology, KO）、酶学委员会编号（Enzyme Commission number, EC）及序列映射。候选酶名/基因名不是可直接投产的注释规则。
- 本文“未建立疾病关联”仅指本轮未取得直接依据，不表示整个文献领域不存在。

### 缩写与化合物

胆酸（Cholic Acid, CA）；鹅去氧胆酸（Chenodeoxycholic Acid, CDCA）；脱氧胆酸（Deoxycholic Acid, DCA）；石胆酸（Lithocholic Acid, LCA）；熊去氧胆酸（Ursodeoxycholic Acid, UDCA）。
辅酶 A（Coenzyme A, CoA）；胆盐水解酶（Bile Salt Hydrolase, BSH）；羟基类固醇脱氢酶（Hydroxysteroid Dehydrogenase, HSDH）；丁酰-CoA 脱氢酶—电子转移黄素蛋白（Butyryl-CoA Dehydrogenase–Electron-Transferring Flavoprotein, Bcd–Etf）。
炎症性肠病（Inflammatory Bowel Disease, IBD）；克罗恩病（Crohn's Disease, CD）；溃疡性结肠炎（Ulcerative Colitis, UC）；结直肠癌（Colorectal Cancer, CRC）；慢性乙型肝炎（Chronic Hepatitis B, CHB）；乙型肝炎病毒（Hepatitis B Virus, HBV）。

## 2. 胆汁酸：六个候选单元

这些单元包含上游反应、完整转化路线及下游分支，层级不同且可能重叠，不宜直接相加成一个总分。

| ID | 单元与底物→产物 | 候选分子锚点及实验来源 | 疾病连接与边界 |
|---|---|---|---|
| BA01 | 去结合：甘氨酸/牛磺酸结合胆汁酸→游离胆汁酸＋相应氨基酸 | bsh；P02 对特定乳杆菌酶做遗传及生化实验，证明底物偏好影响作用 | P16 在 CHB 分期研究及实验模型中提出 R. gnavus 的 BSH 相关机制；不能把该物种所有菌株或全部 bsh 一概赋予同一方向。甘氨酸与牛磺酸底物偏好只有在参考序列支持时再细分 |
| BA02 | 7α-脱羟化：CA→DCA；CDCA→LCA | bai 路线；P01 以 BaiB、BaiA2、BaiCD、BaiE、BaiF、BaiH 重构 CA→DCA；工程菌也获得两类产物生成能力 | P14 的 UC 储袋研究与 P15 的 CHB 纤维化研究提供相关胆汁酸变化；P18 的 CRC 研究提示 DCA 可有相反的疾病后果。不能仅凭 baiE 判定全路线或固定“有益”方向 |
| BA03 | C3 氧化/差向异构化：LCA→3-oxoLCA→isoLCA | 3α-HSDH 与 3β-HSDH；P03 异源表达、菌株比较及基因删除验证；详见下方锚点 | P03 将相关基因和产物与 IBD 失调联系起来，且有免疫功能实验；本轮未建立 CHB 的同一步骤直接证据 |
| BA04 | C7 氧化/差向异构化：CDCA→7-oxoLCA→UDCA | 7α-HSDH、7β-HSDH；P04 直接验证 R. gnavus N53 的后半步；P05 验证双酶级联 | P04 为人源分离株和酶学，P05 为工业酶系统；二者不能证明 CHB 患者原位完整路线、净方向或疗效 |
| BA05 | allo/isoallo 分支：相关氧化中间体→isoalloLCA | 5α-还原酶及 3β-HSDH 是 P06 确定的重要组成；并非仅凭这两酶即可宣称任意底物到产物的完整路线 | P06 来自百岁人群、分离株及实验验证，不是本项目适应症的直接疾病证据；保留为有分子依据的扩展分支 |
| BA06 | 微生物再结合：胆汁酸＋氨基酸→微生物结合胆汁酸 | P19 证明 BSH/转移酶的酰基转移活性，存在菌株和氨基酸选择性 | 生化功能已成立，本轮未建立各适应症直接证据。与 BA01 可能共用酶；不能将 bsh 丰度解释为两种功能独立实测或确定比例 |

### 2.1 可直接溯源的基因/反应锚点

- **BA02：**P01 Fig. 2 及正文说明六酶的体外 CA→DCA 重构；Fig. 3–4 为工程菌及小鼠验证。baiG 是转运组分；BaiI 在该体外 CA 实验中非必需。不要把八基因操纵子一律等同于八个必需催化步骤。该最小集合有实验条件边界，不能推定所有天然菌株都使用唯一实现。
- **BA03：**P03 Fig. 3、Extended Data Fig. 4：E. lenta 的 Elen_0690、R. gnavus 的 Rumgna_02133 对应 LCA→3-oxoLCA；Elen_1325、Rumgna_00694 对应 3-oxoLCA→isoLCA。B. fragilis NCTC9343 的 BF3538 有基因删除支持。Methods 中可追溯 ACV54671.1、ACV55294.1、A7B3K3.1、A7AZH2.1、CAH09226.1；这些是论文记录的参考标识，当前数据库版本与序列尚未复核。
- **BA04：**P04 证明单菌株的 7β-HSDH 偏好 UDCA 生成方向，但不能据此把整个 R. gnavus 物种称为“保护菌”。P16 对其他菌株/疾病阶段的结果也不能倒推这个酶有害。
- **覆盖缺口：**C12 氧化/差向异构化、其他胆汁酸骨架与结合物、转运/耐受尚未系统梳理。v0.1 不声称穷尽胆汁酸功能；这些缺口不得被填作“无功能”。

## 3. 丁酸：八个候选单元

这里刻意区分上游供给、主体路线、末端反应与替代路线。不是八条相互独立的完整合成途径。

| ID | 功能与底物→产物 | 分子锚点/来源 | 可解释范围与限制 |
|---|---|---|---|
| BU01 | 上游抗性淀粉/其他可发酵糖链释放→可利用糖 | P09 证明 R. bromii 的抗性淀粉初级降解作用；P10 描述淀粉降解复合体；具体基因目录待补充材料核对 | 是底物供给能力，不是直接产丁酸能力。当前有明确锚点的是抗性淀粉，不能覆盖全部糖链；饮食摄入不可由这些基因反推 |
| BU02 | 乳酸＋乙酸交叉喂养→进入丁酸生成路线 | P11 蛋白组/培养与 P12 转录组支持 lct 相关系统；乳酸脱氢、转运、消旋和电子传递组成分开记录 | 需同时有下游丁酸路线；一般乳酸利用基因也可能对应其他产物。共存不等于体内已交换；具体命名冲突见下方 |
| BU03 | 乙酰-CoA 主体路线：乙酰-CoA→乙酰乙酰-CoA→3-羟基丁酰-CoA→巴豆酰-CoA→丁酰-CoA | P07 Fig. 1：Thl、Hbd、Cro、Bcd–Etf；分别为硫解酶、β-羟基丁酰-CoA 脱氢酶、巴豆酸酶及 Bcd–Etf | 这是到丁酰-CoA 的主体路线，不含完整末端释放。单个酶具有共享功能背景，不能仅凭一个同源命中赋予产丁酸能力 |
| BU04 | 转移酶末端：丁酰-CoA＋乙酸→丁酸＋乙酰-CoA | but / 丁酰-CoA:乙酸 CoA 转移酶；P08、P13 为培养株酶活证据 | P17 对 CD/UC 的该基因有直接人体观察；CHB 的 P20 不是对 but 的直接测量证据。需参考序列区分同源转移酶 |
| BU05 | 激酶末端：丁酰-CoA→丁酰磷酸→丁酸 | ptb、buk；P07、P13 | 与 BU04 是替代实现，并非均需具备；P13 样本内分布有限不能外推为任何群落的固定比例 |
| BU06 | 赖氨酸来源的丁酸路线 | P07 Fig. 1：KamA、KamD/E、Kdd、Kce、Kal 及对应末端转移酶；必须作为多步路线核对 | 保留底物身份，不与糖发酵产生的丁酸潜力混成“同样有益”。本轮无 CHB 特定路线直接证据 |
| BU07 | 戊二酸/相关中间体来源路线 | P07 Fig. 1 的 L2Hgdh、Gct、HgCoAd、Gcd 等反应及下游分支；精确序列和拼写以原始补充资料核验为准 | 属于路线定义候选，未完成逐酶原始酶学追溯；不能用一个广谱脱氢酶代替整个单元 |
| BU08 | 4-氨基丁酸来源路线 | P07 Fig. 1：AbfH、AbfD、相应异构化/转移步骤及下游丁酸形成 | 必须与一般 4-氨基丁酸代谢区分；完整计分前需核验入口反应、末端酶及替代实现。本轮无 CHB 特定路线直接证据 |

### 3.1 特别需要保留的溯源问题

**乳酸利用基因的命名不能机械照抄。** P11 摘要与 P12 Table 2 对 lctE/lctF 的对应表述不同。本轮以 P12 的 A. soehngenii L2-7 Table 2 作为可追溯示例，而不是通用命名标准：

| 论文位点 | P12 名称 | 功能 |
|---|---|---|
| L2-7_01905 | lctE | 乳酸转运 |
| L2-7_01906 | lctD | 非烟酰胺腺嘌呤二核苷酸依赖的 D-乳酸脱氢酶 |
| L2-7_01907 / 01908 | lctB / lctC | 电子转移黄素蛋白两个组分 |
| L2-7_01909 | lctG | 酰基-CoA 脱氢酶候选；文中对具体丁酰-CoA 活性仍提出待酶学验证 |
| L2-7_01910 | lctF | 乳酸消旋酶 |
| L2-7_01911 | lctA | 邻接调控基因，不应无条件列为催化必需步骤 |

P12 正文另有 LctG 位点编号与 Table 2 不一致的表述，因此正式建库前必须核对原始序列，不凭符号/表格直接合并。文中部分 Anaerostipes hadrus 缺少消旋酶，与仅利用 D-乳酸相符：缺少该步骤不能判定“完全不能利用乳酸”。

**多条路线汇合与重复计算。** P07 明确说明不同路线可存在于同一基因组，简单相加可能高估总产丁酸菌比例。BU03 与 BU04/05 是上下游关系，不能把它们当成三个独立产能加总。

**上游与终产物菌不是同一角色。** P09 支持初级降解者帮助其他菌利用抗性淀粉；P21 的培养研究支持双歧杆菌与 F. prausnitzii 的乙酸相关交叉喂养。不可把初级降解者或供乙酸者直接标成产丁酸菌。

## 4. 疾病证据：与分子清单分栏，不跨层推断

| 来源 | 对象与证据类型 | 直接观察/实验结果 | 不能支持的结论 |
|---|---|---|---|
| P03 | IBD 人体多组学关联＋菌株/遗传/免疫实验；全文相关部分已核对 | 失调的 CD/UC 样本中 3α-HSDH 同源基因与 3-oxoLCA/isoLCA 减少；相关产物有免疫调节实验 | 未证明 CHB 也缺这一反应；未证明特定供体疗效 |
| P14 | UC 术后回肠储袋，对照为家族性腺瘤性息肉病储袋；另有小鼠肠炎 | 次级胆汁酸及相关功能基因减少，小鼠补充有抗炎作用 | 不直接推广到所有 UC/CD；不能把所有次级胆汁酸统一标有益 |
| P15 | 活检分期 CHB 人体观察 | 中重度纤维化伴血清与粪便胆汁酸分布改变；粪便次级胆汁酸下降 | 不是 bai 路线全基因下降的证明；不是代谢通量或因果证据 |
| P16 | 102 名不同阶段 CHB 患者＋HBV 小鼠模型及菌学/代谢实验 | R. gnavus 与 A. muciniphila 的作用及胆汁酸相关机制具有阶段性 | 不能推断所有菌株或全部胆汁酸转换都同向；不能把免疫活动增强简单解释为整体病情改善 |
| P17 | CD 71、UC 58、对照 75 人；定量基因检测、菌群及饮食等观察 | 丁酸末端转移酶基因降低在 CD 更明显；UC 主要见于活动期，关联饮食/部位等 | 不是所有丁酸路线都降低；不能脱离疾病活动、部位和饮食预设统一方向 |
| P18 | CRC 人体关联＋细菌途径干预及小鼠研究 | DCA 及其相关微生物生成过程可抑制抗肿瘤免疫 | 不能从 P14 推导“提高 DCA 对所有适应症有利” |
| P20 | CHB 人群观察（70 名纳入）＋体外病毒感染系统 | 功能性治愈组富集部分产丁酸菌；体外丁酸影响病毒抗原产生 | 不等于丁酸路线基因已测出差异；不等于供体选择有效，也不是治疗前应答预测验证 |

### 首轮可检验假说（研究者提出，不是文献已证明）

- H1：BA02 或 BA03 的部分步骤可能构成肠道疾病与 CHB 的共享功能异常；目前两端证据深度不对称，需数据验证。
- H2：丁酸相关异常可能分别落在 BU01/02 的供给、BU03 的主体路线或 BU04/05 的末端实现；不能先假定所有疾病均为末端不足。
- H3：同一物种携带的不同功能/菌株差异，可能解释物种层面的不一致。用功能支持检查，而不是事后强行解释任意冲突。

## 5. 当前完成状态与未做事项

已完成：14 个候选单元、分子与疾病证据分层、关键来源定位、反例和命名冲突登记。
未完成：全面系统综述、所有原始酶学全文/补充表核验、全量序列集、KO/EC/现有特征映射、各疾病可测性、建模、供体/疗效验证。
下一步只需将该清单对照现有特征盘点；在数据可用性确认前，不承诺新增特征或性能提升。BA05/06 与替代丁酸路线保留在覆盖目录，不要求同时启动重注释。

## 6. 来源索引

以下每条均链接原始研究。访问日期 2026-09-14；PubMed 检索并取得解析题录/摘要；PubMed Central（PMC）开放全文通过 BioC 接口核对。除明确写全文定位者外均为摘要级核验，不能作为已完成全文审计的声称。


- **P01** — [A metabolic pathway for bile acid dehydroxylation by the gut microbiome.](https://pubmed.ncbi.nlm.nih.gov/32555455/)。数字对象标识符（DOI）：[10.1038/s41586-020-2396-4](https://doi.org/10.1038/s41586-020-2396-4)。定位/阅读深度：全文：Fig. 2–4、体外重构与工程菌段落；PMC7319900。

- **P02** — [Lactobacillus bile salt hydrolase substrate specificity governs bacterial fitness and host colonization.](https://pubmed.ncbi.nlm.nih.gov/33526676/)。数字对象标识符（DOI）：[10.1073/pnas.2017709118](https://doi.org/10.1073/pnas.2017709118)。定位/阅读深度：摘要：遗传与生化表征及底物偏好。

- **P03** — [Human gut bacteria produce &#x3a4;&#x397;17-modulating bile&#xa0;acid metabolites.](https://pubmed.ncbi.nlm.nih.gov/35296854/)。数字对象标识符（DOI）：[10.1038/s41586-022-04480-z](https://doi.org/10.1038/s41586-022-04480-z)。定位/阅读深度：全文：Fig. 3、Extended Data Fig. 4、9；Methods 的 HSDH homolog mapping；PMC9132548。

- **P04** — [Contribution of the 7&#x3b2;-hydroxysteroid dehydrogenase from Ruminococcus gnavus N53 to ursodeoxycholic acid formation in the human colon.](https://pubmed.ncbi.nlm.nih.gov/23729502/)。数字对象标识符（DOI）：[10.1194/jlr.M039834](https://doi.org/10.1194/jlr.M039834)。定位/阅读深度：摘要：R. gnavus N53 分离、7β-HSDH 克隆及纯化酶。

- **P05** — [Efficient production of ursodeoxycholic acid via a deep eutectic solvent-enabled 7&#x3b1;- and 7&#x3b2;-hydroxysteroid dehydrogenase cascade system with enhanced solubility of 7-keto-lithocholic acid.](https://pubmed.ncbi.nlm.nih.gov/41380873/)。数字对象标识符（DOI）：[10.1016/j.ijbiomac.2025.149510](https://doi.org/10.1016/j.ijbiomac.2025.149510)。定位/阅读深度：摘要：双酶工业级联，仅支持反应可实现，不支持原位疾病功能。

- **P06** — [Novel bile acid biosynthetic pathways are enriched in the microbiome of centenarians.](https://pubmed.ncbi.nlm.nih.gov/34325466/)。数字对象标识符（DOI）：[10.1038/s41586-021-03832-5](https://doi.org/10.1038/s41586-021-03832-5)。定位/阅读深度：摘要：分离株筛选、5α-还原酶与3β-HSDH。

- **P07** — [Revealing the bacterial butyrate synthesis pathways by analyzing (meta)genomic data.](https://pubmed.ncbi.nlm.nih.gov/24757212/)。数字对象标识符（DOI）：[10.1128/mBio.00889-14](https://doi.org/10.1128/mBio.00889-14)。定位/阅读深度：全文：Fig. 1–2、Results 各路线及 Discussion/结果的过估提醒；PMC3994512。

- **P08** — [Acetate utilization and butyryl coenzyme A (CoA):acetate-CoA transferase in butyrate-producing bacteria from the human large intestine.](https://pubmed.ncbi.nlm.nih.gov/12324374/)。数字对象标识符（DOI）：[10.1128/AEM.68.10.5186-5190.2002](https://doi.org/10.1128/AEM.68.10.5186-5190.2002)。定位/阅读深度：摘要：培养株乙酸利用与末端酶活。

- **P09** — [Ruminococcus bromii is a keystone species for the degradation of resistant starch in the human colon.](https://pubmed.ncbi.nlm.nih.gov/22343308/)。数字对象标识符（DOI）：[10.1038/ismej.2012.4](https://doi.org/10.1038/ismej.2012.4)。定位/阅读深度：摘要：抗性淀粉培养、共培养及粪菌补充实验。

- **P10** — [Sporulation capability and amylosome conservation among diverse human colonic and rumen isolates of the keystone starch-degrader Ruminococcus bromii.](https://pubmed.ncbi.nlm.nih.gov/29159997/)。数字对象标识符（DOI）：[10.1111/1462-2920.14000](https://doi.org/10.1111/1462-2920.14000)。定位/阅读深度：摘要：淀粉降解复合体与比较基因组。

- **P11** — [Unravelling lactate-acetate and sugar conversion into butyrate by intestinal Anaerobutyricum and Anaerostipes species by comparative proteogenomics.](https://pubmed.ncbi.nlm.nih.gov/33001550/)。数字对象标识符（DOI）：[10.1111/1462-2920.15269](https://doi.org/10.1111/1462-2920.15269)。定位/阅读深度：摘要：乳酸利用的培养与蛋白组；基因命名与 P12 存在差异。

- **P12** — [Distribution, organization and expression of genes concerned with anaerobic lactate utilization in human intestinal bacteria.](https://pubmed.ncbi.nlm.nih.gov/35077342/)。数字对象标识符（DOI）：[10.1099/mgen.0.000739](https://doi.org/10.1099/mgen.0.000739)。定位/阅读深度：全文：Table 2、Results 的lct分布与Discussion的未确定机制；PMC8914356。

- **P13** — [Restricted distribution of the butyrate kinase pathway among butyrate-producing bacteria from the human colon.](https://pubmed.ncbi.nlm.nih.gov/15028695/)。数字对象标识符（DOI）：[10.1128/JB.186.7.2099-2106.2004](https://doi.org/10.1128/JB.186.7.2099-2106.2004)。定位/阅读深度：摘要：38株菌末端酶活与基因检测。

- **P14** — [Dysbiosis-Induced Secondary Bile Acid Deficiency Promotes Intestinal Inflammation.](https://pubmed.ncbi.nlm.nih.gov/32101703/)。数字对象标识符（DOI）：[10.1016/j.chom.2020.01.021](https://doi.org/10.1016/j.chom.2020.01.021)。定位/阅读深度：摘要：储袋研究及小鼠实验。

- **P15** — [Modulation of bile acid profile by gut microbiota in chronic hepatitis B.](https://pubmed.ncbi.nlm.nih.gov/31925905/)。数字对象标识符（DOI）：[10.1111/jcmm.14951](https://doi.org/10.1111/jcmm.14951)。定位/阅读深度：摘要：CHB纤维化分层与胆汁酸谱。

- **P16** — [Antagonism Between Gut Ruminococcus gnavus and Akkermansia muciniphila Modulates the Progression of Chronic Hepatitis B.](https://pubmed.ncbi.nlm.nih.gov/38092311/)。数字对象标识符（DOI）：[10.1016/j.jcmgh.2023.12.003](https://doi.org/10.1016/j.jcmgh.2023.12.003)。定位/阅读深度：摘要：CHB分期、人群与实验模型；未全文评估全部因果链。

- **P17** — [Determinants of Reduced Genetic Capacity for Butyrate Synthesis by the Gut Microbiome in Crohn's Disease and Ulcerative Colitis.](https://pubmed.ncbi.nlm.nih.gov/29373727/)。数字对象标识符（DOI）：[10.1093/ecco-jcc/jjx137](https://doi.org/10.1093/ecco-jcc/jjx137)。定位/阅读深度：摘要：CD/UC末端转移酶基因与疾病活动/饮食。

- **P18** — [Bile acids modified by the intestinal microbiota promote colorectal cancer growth by suppressing CD8+ T&#xa0;cell effector functions.](https://pubmed.ncbi.nlm.nih.gov/38479384/)。数字对象标识符（DOI）：[10.1016/j.immuni.2024.02.014](https://doi.org/10.1016/j.immuni.2024.02.014)。定位/阅读深度：摘要：CRC相关DCA免疫作用及途径干预。

- **P19** — [Bile salt hydrolase acyltransferase activity expands bile acid diversity.](https://pubmed.ncbi.nlm.nih.gov/38326608/)。数字对象标识符（DOI）：[10.1038/s41586-024-07017-8](https://doi.org/10.1038/s41586-024-07017-8)。定位/阅读深度：摘要：BSH酰基转移活性、氨基酸选择性。

- **P20** — [Gut microbes associated with functional cure of chronic hepatitis B.](https://pubmed.ncbi.nlm.nih.gov/39869245/)。数字对象标识符（DOI）：[10.1007/s12072-025-10776-9](https://doi.org/10.1007/s12072-025-10776-9)。定位/阅读深度：摘要：CHB功能性治愈关联与体外丁酸。

- **P21** — [Enhanced butyrate formation by cross-feeding between Faecalibacterium prausnitzii and Bifidobacterium adolescentis.](https://pubmed.ncbi.nlm.nih.gov/26420851/)。数字对象标识符（DOI）：[10.1093/femsle/fnv176](https://doi.org/10.1093/femsle/fnv176)。定位/阅读深度：摘要：双歧杆菌与F. prausnitzii共培养。

## 7. 检索方法与审计文件

数据库：PubMed（esearch.fcgi、efetch.fcgi）及 PMC BioC_json。定向查询反应与基因、随后补充关键疾病研究，不是系统综述；搜索结果含无关项，原始返回保留在配套 JSON，不能将全部命中视为纳入证据。无零命中查询。配套 JSON 保存各检索式、原始检索返回、解析题录/摘要、纳入来源及全文定位。未提供 API 密钥，本轮公开接口正常返回。

