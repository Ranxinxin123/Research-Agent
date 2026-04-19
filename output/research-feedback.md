# 文献检索质量反馈

## 总体评价
检索结果覆盖了主要主题但存在明显缺口，**基本可以支撑安全性分析的主体框架，但部分结论的置信度将受限于关键领域数据不足**（尤其是颈部敏感组织的专项数据）。

## 逐项评审

| 维度 | 判定 | 说明 |
|------|------|------|
| 永磁体皮肤安全 | ⚠️ 不足 | 缺乏 NdFeB 永磁体直接皮肤接触的生物相容性/过敏性研究。Schenck 2000 提供了静磁场一般安全性，但无皮肤接触专项数据。识别到 Iacovacci 2021（NdFeB 涂层体内植入）但未能获取。 |
| 电磁铁/交变磁场 | ✅ 充分 | Foley 2008 (RCT, 323人, 颈部PEMF)、Wu 2018 (Meta分析, 12项RCT)、Hug 2012 (系统综述) 共同提供了多层次 PEMF 安全性证据。无严重不良事件报告。 |
| 力学可行性数据 | ✅ 充分 | Kazemeini 2022 提供了 Pcrit 的量化数据和体位/MAD 干预效果；Kairaitis 2006 提供了力-位移关系（~0.1 cmH₂O/mm）。两者足以支撑力学需求估算。 |
| 颈部敏感组织 | ❌ 缺失 | **最大短板**。颈动脉血流效应、甲状腺功能影响、颈椎神经传导影响均无专项数据。仅有综述性提及（Schenck 2000、Formica 2004）。 |
| 类比医学实践 | ✅ 充分 | LINX MSA 提供了极佳的类比：永磁体植入食管括约肌，FDA 2012 批准，8075 人 Meta 分析。体外设备的安全性推断有坚实的上限参考。 |
| 高质量证据占比 | ⚠️ 不足 | 15 篇文献中：Meta 分析 2 篇、系统综述 3 篇、RCT 1 篇（高质量共 6 篇，40%）。其余为综述/观点、先导研究和动物实验。缺乏直接针对颈部静磁场长期暴露的 RCT 或前瞻性队列研究。 |

## 缺失信息清单
需要补充检索的具体内容，按优先级排列：

1. **[最急需] 颈动脉血流与静磁场**：MRI 研究中有磁流体力学效应（MHD）的理论分析，但缺乏颈动脉区域的专项测量数据。这直接关系到设备最大安全磁场强度的确定。
2. **[最急需] 甲状腺与磁场暴露**：甲状腺紧邻设备佩戴区域，需要内分泌功能影响的数据。交接文档提到 Selmaoui 1997、Soffritti 2016、Legros 2022 可能相关但未获取。
3. **[重要] NdFeB 皮肤接触生物相容性**：镍涂层过敏风险（~10% 人群）和替代涂层方案。Iacovacci 2021 可能包含相关数据。
4. **[重要] 长期低剂量静磁场暴露（6-8h/天）**：现有数据多为短期暴露或 MRI 级别的强场短暴露，缺乏中等强度（100-400 mT）长期反复暴露的安全性数据。
5. **[可选] FDA 磁性医疗设备审批指南**：LINX 的 PMA 审批路径和上市后安全性监测要求，对产品监管策略有参考价值。

## 关键词建议
针对每个缺失项，给出具体的补充搜索关键词：

- 缺失项 1 → `"magnetohydrodynamic" AND "carotid artery"`, `"static magnetic field" AND "carotid blood flow"`, `MRI AND "carotid" AND "flow velocity" AND safety`
- 缺失项 2 → `"static magnetic field" AND "thyroid function"`, `"magnetic field exposure" AND "thyroid hormone"`, `"EMF" AND "endocrine" AND "thyroid" site:pubmed.ncbi.nlm.nih.gov`
- 缺失项 3 → `"NdFeB" AND "biocompatibility" AND "skin"`, `"neodymium magnet" AND "dermal" AND "allergy"`, `"nickel" AND "magnetic" AND "contact dermatitis"`
- 缺失项 4 → `"chronic magnetic field exposure" AND "safety"`, `"repeated static magnetic field" AND "long-term"`, `"overnight magnetic field exposure"`
- 缺失项 5 → `"magnetic sphincter augmentation" AND "FDA" AND "PMA"`, `LINX AND "premarket approval" AND "guidance"`
