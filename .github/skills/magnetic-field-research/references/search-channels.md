# 搜索渠道详细参考

## 学术数据库

### Google Scholar
- **基础搜索**: `https://scholar.google.com/scholar?q={query}`
- **限定年份**: `https://scholar.google.com/scholar?q={query}&as_ylo={year_from}&as_yhi={year_to}`
- **精确短语**: 用双引号包裹，如 `"static magnetic field" "neck"`
- **排除词**: 用减号，如 `magnetic neck -MRI -imaging`
- **查看引用**: 点击"被引用次数"链接可追踪引用链
- **技巧**: 搜索结果页底部的"相关文章"常能发现遗漏文献

### PubMed
- **基础搜索**: `https://pubmed.ncbi.nlm.nih.gov/?term={query}`
- **MeSH 词搜索**: 使用受控词汇更精确
  - `"Magnetic Fields"[MeSH]` — 磁场主题词
  - `"Neck"[MeSH]` — 颈部主题词
  - `"Magnetics/adverse effects"[MeSH]` — 磁场副作用
- **过滤器**: `&filter=pubt.review` 只看综述，`&filter=pubt.meta-analysis` 只看 meta 分析
- **组合**: `("static magnetic field" OR "permanent magnet") AND (neck OR cervical) AND (health OR safety)`
- **技巧**: PubMed 的 "Similar articles" 侧栏非常有价值

### Semantic Scholar
- **基础搜索**: `https://www.semanticscholar.org/search?q={query}`
- **限定年份**: `&year[0]={from}&year[1]={to}`
- **限定领域**: `&fieldsOfStudy=Medicine` 或 `Biology`
- **优势**: 提供 "Highly Influential Citations" 功能，可快速找到领域核心论文
- **API**: 如果需要批量查询，可使用其开放 API

### Cochrane Library
- **基础搜索**: `https://www.cochranelibrary.com/search?searchBy=6&searchText={query}`
- **优势**: 系统综述的金标准来源
- **搜索词**: `magnetic therapy`, `static magnetic field`

## 监管与标准机构

### WHO / ICNIRP
- **ICNIRP 指南**: `https://www.icnirp.org/en/frequencies/static-magnetic-fields/index.html`
- **WHO 磁场页面**: `https://www.who.int/health-topics/electromagnetic-fields`
- **关键文档**: ICNIRP Guidelines on Static Magnetic Fields (2009)

### FDA (美国食品药品监督管理局)
- **搜索**: `https://www.fda.gov/search?query={query}`
- **医疗器械数据库**: `https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm`
- **关注**: 磁疗设备的 510(k) 申请和警告信

### NMPA (中国国家药监局)
- **搜索**: 通过 Google `site:nmpa.gov.cn 磁疗`
- **关注**: 中国对磁疗器械的分类和监管要求

## 中文学术资源

### 通过 Google 间接搜索
- **万方**: `site:wanfangdata.com.cn 磁疗 颈部`
- **知网摘要**: `site:cnki.net 磁场 颈椎 影响`
- **百度学术**: `https://xueshu.baidu.com/s?wd={query}`

### 直接访问
- **百度学术**: `https://xueshu.baidu.com/s?wd=磁场+颈部+健康影响`
- **注意**: 中文数据库全文通常需要订阅，但摘要可免费获取

## 新闻与科普

### Google News
- **英文**: `https://www.google.com/search?q={query}&tbm=nws`
- **中文**: `https://www.google.com/search?q={query}&tbm=nws&lr=lang_zh-CN`

### 科普来源
- **WebMD**: `https://www.webmd.com/search/search_results/default.aspx?query={query}`
- **Mayo Clinic**: `https://www.mayoclinic.org/search/search-results?q={query}`
- **丁香医生**: 通过 Google `site:dxy.com 磁疗`

## 预印本服务器

### medRxiv / bioRxiv
- **搜索**: `https://www.medrxiv.org/search/{query}`
- **优势**: 可找到最新尚未正式发表的研究
- **注意**: 预印本未经同行评审，需标注

## URL 编码提示

搜索词中的特殊字符需要 URL 编码：
- 空格 → `+` 或 `%20`
- 双引号 → `%22`
- 括号 → `%28` `%29`
- 中文 → 通常浏览器会自动编码，直接使用即可

## 搜索频次建议

| 渠道 | 推荐查询数 | 每次间隔 |
|------|-----------|---------|
| Google Scholar | 5-8 组 | 无需间隔 |
| PubMed | 3-5 组 | 无需间隔 |
| Semantic Scholar | 3-4 组 | 无需间隔 |
| 监管机构 | 1-2 组 | 无需间隔 |
| 中文资源 | 3-5 组 | 无需间隔 |
| 新闻 | 2-3 组 | 无需间隔 |
