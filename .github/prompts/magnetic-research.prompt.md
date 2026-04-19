---
description: "磁场颈部安全调研工作流。Use when: 需要系统调研磁场对颈部附近区域人体的影响，包括学术文献、新闻报道和安全标准。关键词：磁场调研、颈部安全、文献检索、magnetic field research。"
agent: "agent"
tools: [read/readFile, agent, search, web]
---

# 磁场颈部安全调研 — 两步工作流

严格按以下两步顺序执行，不要跳过或合并步骤。

两个子智能体通过 **标准化交接文档** 传递信息。交接文档的格式规范定义在：`.github/interfaces/research-handoff-schema.md`

---

## Step 1: 广度文献检索（research-explorer 智能体）

调用 **research-explorer** 子智能体，Prompt 中包含以下指令：

> **任务**：系统检索所有和"磁场作用于颈部附近区域人体"相关的学术论文、调研报告和新闻报道。
>
> **必须加载的领域技能文件**：`.github/skills/magnetic-field-research/SKILL.md`
>
> **搜索深度**：thorough（彻底搜索）
>
> **输出**：将交接文档写入 `output/research-handoff.md`。

等待 research-explorer 智能体返回后，继续 Step 2。

**衔接检查**：在传递给 Step 2 之前，快速验证交接文档的完整性：
- [ ] 文档包含 META、学术论文、安全标准、新闻报道、调研备注五个章节
- [ ] 学术论文均包含链接、摘要、证据等级、磁场参数字段
- [ ] 如有字段缺失，在传递时标注 `[待补充]`

---

## Step 2: 安全性分析（magnetic-safety-analyst 智能体）

将 Step 1 的 **完整调研交接文档** 传递给 **magnetic-safety-analyst** 子智能体，Prompt 中包含：

> **任务**：基于以下调研交接文档，分析我们的颈部磁力牵拉设备（通过磁力牵拉颈部肌肉防止气道塌陷）的安全性。
>
> **执行要求**：
> 1. 先读取接口规范文件 `.github/interfaces/research-handoff-schema.md`，确认输入文档结构
> 2. 从交接文档中提取所有磁场强度参数，统一换算为特斯拉（T）
> 3. 根据证据等级对文献结论进行加权评估
>
> **分析要求**：
> 1. **力学需求估算**：防止气道塌陷需要多大的颈部肌肉牵拉力？对应多强的磁场？
> 2. **国际标准对比**：将所需磁场参数与 ICNIRP 2009 公众限值（400 mT）和职业限值（2 T）对比
> 3. **颈部组织评估**：结合文献证据评估佩戴位置对颈动脉、甲状腺、颈椎神经的影响
> 4. **剂量-反应分析**：整理磁场强度与生物效应之间的关系
> 5. **矛盾与空白**：重点分析交接文档「调研备注」中标记的矛盾发现和证据空白
>
> **输出要求**：生成两个文件到 `output/` 目录：
> - `output/safety-report.md` — 结果汇报（简洁易读，给人看的总结）
> - `output/safety-analysis-process.md` — 分析过程（保留所有计算和推理细节）
>
> **以下为调研交接文档（完整内容）：**
>
> [在此粘贴 Step 1 返回的完整交接文档]
