---
name: magnetic-field-research
description: "学术调研：颈部磁场设备对人体的影响。Use when: 用户需要搜索、汇总磁场对人体健康影响的学术论文和新闻报道，包括颈部可穿戴设备、磁疗、静磁场暴露等主题。涵盖多渠道搜索策略、文献结构化整理和调研报告生成。"
argument-hint: "可选：补充搜索关键词或限定搜索范围（如仅中文文献、仅近5年）"
---

# 颈部磁场设备对人体影响 — 学术调研技能

## 调研目标

系统搜索并整理：**在颈部佩戴的含磁场设备（磁疗项圈、磁性项链等）产生的磁场对人体的影响**，涵盖：
- 安全性与健康风险
- 治疗效果的循证证据
- 磁场强度与生物效应的剂量-反应关系
- 监管机构的立场和标准

## 执行流程

### 阶段一：关键词矩阵生成

在开始搜索前，先构建多维度关键词矩阵。参考 [关键词矩阵](./references/keyword-matrix.md) 生成搜索词组合。

核心维度：
1. **设备类型**：magnetic necklace / magnetic collar / cervical magnetic device / 磁疗项圈 / 磁性项链
2. **效应类型**：health effects / biological effects / safety / therapeutic / adverse effects
3. **磁场参数**：static magnetic field / permanent magnet / magnetic flux density
4. **身体部位**：neck / cervical / carotid artery / thyroid

组合策略：从每个维度取 1 个词，拼成搜索查询。至少生成 **8-10 组不同查询**。

### 阶段二：多渠道广度搜索

依次使用以下搜索渠道，每个渠道至少执行 3 组不同的查询。详细 URL 构造方法见 [搜索渠道参考](./references/search-channels.md)。

**第一优先级 — 学术数据库：**

| 渠道 | URL 模板 | 特点 |
|------|----------|------|
| Google Scholar | `https://scholar.google.com/scholar?q={query}` | 综合学术搜索，覆盖面最广 |
| PubMed | `https://pubmed.ncbi.nlm.nih.gov/?term={query}` | 生物医学权威数据库 |
| Semantic Scholar | `https://www.semanticscholar.org/search?q={query}` | AI 辅助学术搜索，有引用分析 |

**第二优先级 — 专业来源：**

| 渠道 | URL 模板 | 特点 |
|------|----------|------|
| WHO/ICNIRP | 直接访问官网指南页面 | 国际磁场暴露标准 |
| FDA | `https://www.fda.gov/search?query={query}` | 美国医疗器械监管立场 |
| 万方/知网摘要 | 通过 Google 搜索 `site:wanfangdata.com.cn {query}` | 中文学术文献 |

**第三优先级 — 新闻与科普：**

| 渠道 | URL 模板 | 特点 |
|------|----------|------|
| Google News | `https://www.google.com/search?q={query}&tbm=nws` | 新闻报道 |
| Google 通用搜索 | `https://www.google.com/search?q={query}` | 科普文章、博客 |

### 阶段三：页面内容抓取

对每个搜索结果页使用 `fetch_webpage` 工具：

```
fetch_webpage(
  urls: [构造好的搜索URL],
  query: "magnetic field health effects neck cervical"
)
```

**关键操作规范：**
1. 每次调用时 `query` 参数要与当前搜索主题一致，帮助提取相关内容
2. 从搜索结果页中提取：论文标题、作者、年份、期刊/来源、摘要要点
3. 如果搜索结果中有 DOI 链接或论文详情页，二次抓取获取更详细的摘要
4. 对于重要论文（高引用、直接相关），尝试抓取其详情页获取完整摘要
5. **并行抓取**：可同时抓取多个不相关的 URL 以提高效率

### 阶段四：结果整理与去重

1. 将所有搜索结果汇总到统一格式
2. 按论文标题去重
3. 按相关性排序：
   - **直接相关**：明确研究颈部磁场设备的论文
   - **高度相关**：研究静磁场对人体影响的论文
   - **间接相关**：磁疗一般性研究、磁场安全标准
4. 为每篇文献标注来源渠道

### 阶段五：生成调研报告

按 [输出模板](./templates/report-template.md) 格式输出最终报告，包含：
- 调研概述与方法说明
- 文献汇总表（结构化表格）
- 关键发现摘要
- 安全性与风险评估
- 现有证据的局限性
- 建议的后续研究方向

## 搜索增强策略

当初始搜索结果不足时，执行以下补充策略：

1. **引用链追踪**：对已找到的高质量论文，搜索其被引用和参考文献
   - Google Scholar: `https://scholar.google.com/scholar?cites={article_id}`
2. **同义词扩展**：使用替代术语重新搜索
   - magnetic → magnetotherapy, magnet therapy, biomagnetic
   - neck → cervical spine, throat, carotid
3. **时间范围调整**：如果结果太少，扩大时间范围；太多则缩小到近 5 年
4. **反向搜索**：搜索"磁疗无效"、"magnetic therapy debunked"等反面关键词获取批评性文献
5. **系统综述优先**：添加 "systematic review" 或 "meta-analysis" 关键词查找综述文献

## 质量控制清单

- [ ] 至少使用了 3 个不同搜索渠道
- [ ] 中英文搜索词都覆盖了
- [ ] 找到的文献数量 ≥ 15 篇
- [ ] 包含至少 1 篇系统综述或 meta-analysis
- [ ] 包含正面和负面/中性结论的文献
- [ ] 监管机构观点已纳入
- [ ] 所有文献来源可追溯（有链接或 DOI）

---

## 产品专项检索质量标准

> 本节基于安全分析智能体的实际反馈生成，定义了检索的 **最低覆盖要求**。
> 这些标准是硬性的——未达标的维度必须在交接文档「调研备注」中逐条说明原因和已尝试的搜索策略。

### 必须覆盖的主题维度

| # | 维度 | 最低文献数 | 判定标准 | 优先级 |
|---|------|-----------|---------|--------|
| 1 | 永磁体皮肤安全 | 3 | 含 ≥1 篇 RCT 或系统综述 | 必须 |
| 2 | 颈部敏感组织（颈动脉 / 甲状腺 / 颈椎神经） | 3 | 三类组织分别有 ≥1 篇 | 必须 |
| 3 | 时变 / 可控磁场颈部安全 | 2 | 电磁铁 / 脉冲场对颈部组织的影响 | 必须 |
| 4 | 气道力学参数（Pcrit / MAD 力学数据） | 2 | 咽腔临界闭合压或下颌前移力学 | 必须 |
| 5 | 经皮磁力软组织牵拉先例 | 1 | LINX 磁括约肌 或类似磁力医疗器械 | 必须 |
| 6 | FDA 磁性医疗器械监管 | 1 | 510(k) 先例或 FDA 指南文件 | 必须 |
| 7 | OSA 外部牵拉 / 外力疗法 | 1 | 下颌 / 颈部牵拉防气道塌陷 | 重要 |
| 8 | 高质量证据总量（RCT + 系统综述 + Meta） | ≥4 | 所有分组合计 | 必须 |

### 产品专项补充关键词

除关键词矩阵中的通用关键词外，以下关键词针对本产品特殊需求，**每类至少使用 2 个查询**。

#### 气道力学（→ 维度 4）
- `"critical closing pressure" pharynx "traction force"`
- `"pharyngeal critical closing pressure" Pcrit measurement`
- `mandibular advancement device force newtons`
- `"obstructive sleep apnea" external traction device`

#### 经皮磁力牵拉（→ 维度 5）
- `transcutaneous magnetic traction soft tissue`
- `magnetic tissue retraction surgery`
- `"magnetic sphincter augmentation" LINX safety`
- `magnetic implant traction force`

#### 时变磁场颈部安全（→ 维度 3）
- `"time-varying magnetic field" neck safety`
- `"pulsed electromagnetic field" cervical adverse effects`
- `"switched magnetic field" biological effects`
- `PEMF cervical safety long-term`

#### FDA 监管（→ 维度 6）
- `FDA magnetic therapy device 510k clearance`
- `FDA static magnetic field medical device guidance`
- `site:fda.gov magnetic therapy device guidance`

#### OSA 外力治疗（→ 维度 7）
- `"sleep apnea" "external force" OR "external traction" airway`
- `chin strap OSA airway patency force`
- `submental muscle stimulation OSA`

### 检索输出质量要求

以下是每篇文献的输出质量底线：

- 每篇文献**必须有可访问的链接**（DOI 优先，无 DOI 则给搜索引擎详情页链接）
- 每篇文献**必须有 2-4 句基于实际抓取页面内容的摘要**（禁止凭记忆编造）
- 磁场参数**必须标注单位**（T / mT / μT / G）
- 搜索深度：**每个渠道至少 3 组不同查询**
- 正面和负面/中性结论的文献**都需覆盖**

### 检索完成前自检清单

在输出交接文档前，逐项确认：

- [ ] 上表 8 个维度中，所有"必须"级别维度达到最低文献数量
- [ ] 产品专项补充关键词中，每类至少使用了 2 个查询
- [ ] 高质量证据（RCT / 系统综述 / Meta 分析）合计 ≥ 4 篇
- [ ] 如有维度未达标，在交接文档「调研备注」中逐条记录：缺失维度 + 已尝试的关键词 + 失败原因

### 维度未达标时的补救策略

当某维度搜索结果不足时，按以下顺序逐级升级：

1. **用尽该维度所有补充关键词**，分别在 Google Scholar + PubMed 搜索
2. **引用链追踪**：从已找到的相关论文追踪其参考文献和被引文献
3. **放宽约束**：去除身体部位限定词，仅保留核心概念（如只搜 `magnetic sphincter` 而非 `magnetic sphincter neck`）
4. **跨渠道搜索**：Semantic Scholar、Cochrane Library、medRxiv/bioRxiv
5. **跨语言搜索**：增加中文关键词在百度学术/万方搜索
6. **如仍不足**：在调研备注中明确记录已尝试的全部策略，标记为 `[证据空白]`
