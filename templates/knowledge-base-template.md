# 知识库模板

本文档说明如何为 AI Tumor Board 准备知识库。

---

## 📋 概述

AI Tumor Board 采用**Agent + 知识库**的架构：
- **Agent定义**（本项目提供）：定义角色、职责、工作流程
- **知识库**（用户自行准备）：提供专业知识内容

---

## 🗂️ 知识库结构

```
knowledge-base/
├── oncologist/                    # 肿瘤内科知识库
│   ├── guidelines/               # 指南文档
│   │   ├── CSCO/
│   │   ├── NCCN/
│   │   └── ESMO/
│   ├── references/               # 参考文献和案例
│   └── SKILL.md                  # 知识库索引
│
├── tcm-oncologist/               # 中医肿瘤知识库
│   ├── books/                    # 中医肿瘤著作
│   ├── articles/                 # 学术文章
│   └── SKILL.md
│
├── geriatrician/                 # 老年全科知识库
│   ├── scales/                   # 评估量表（CFS、Fried等）
│   ├── guidelines/               # 老年医学指南
│   └── SKILL.md
│
├── pharmacologist/               # 药理学知识库
│   ├── drug-interactions/        # 药物相互作用数据库
│   ├── cyp450/                   # CYP450代谢数据
│   ├── dosing/                   # 剂量调整指南
│   └── SKILL.md
│
├── functional-medicine/          # 功能医学知识库
│   ├── testing/                  # 功能医学检测
│   ├── protocols/                # 干预方案
│   └── SKILL.md
│
└── nutrition-rehabilitation/     # 营养康复知识库
    ├── assessment/               # 营养评估工具
    ├── protocols/                # 营养干预方案
    └── SKILL.md
```

---

## 📝 知识库文件格式

### 推荐格式：Markdown

```markdown
# [知识标题]

## 来源
- 类型：[指南/书籍/论文/专家经验]
- 出处：[具体来源]
- 时间：[发布/更新时间]
- 证据等级：[I/II/III/IV级]

## 内容

[知识内容正文]

## 关键词
[tag1, tag2, tag3]

## 相关知识
- [[相关知识点1]]
- [[相关知识点2]]
```

### 元数据格式：YAML Frontmatter

```yaml
---
title: "知识标题"
source:
  type: guideline
  name: "CSCO原发性肺癌诊疗指南"
  version: "2025"
  url: "https://..."
evidence_level: "I"
tags: [肺癌, 化疗, 一线治疗]
created: 2026-04-15
updated: 2026-04-15
---

# 知识标题

[正文内容...]
```

---

## 🔍 知识库内容来源建议

### 肿瘤内科

| 来源 | 类型 | 获取方式 |
|------|------|----------|
| CSCO指南 | 指南 | [CSCO官网](https://www.csco.org.cn/) |
| NCCN指南 | 指南 | [NCCN官网](https://www.nccn.org/)（需注册） |
| ESMO指南 | 指南 | [ESMO官网](https://www.esmo.org/) |
| 临床试验数据 | 数据 | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

### 中医肿瘤

| 来源 | 类型 | 获取方式 |
|------|------|----------|
| 《中医肿瘤学》教材 | 书籍 | 出版社购买 |
| 《肿瘤中医诊疗指南》 | 指南 | 学会发布 |
| 名老中医经验集 | 书籍 | 出版社购买 |
| 周仲瑛癌毒理论 | 学术 | 相关著作和论文 |

### 老年全科

| 来源 | 类型 | 获取方式 |
|------|------|----------|
| Fried衰弱表型 | 量表 | 学术论文 |
| CFS（临床衰弱量表） | 量表 | Dalhousie University |
| Beers标准 | 标准 | AGS发布 |
| STOPP-START标准 | 标准 | 相关论文 |

### 药理学

| 来源 | 类型 | 获取方式 |
|------|------|----------|
| 药物说明书 | 官方 | 药监局网站 |
| DrugBank | 数据库 | [DrugBank官网](https://go.drugbank.com/) |
| DDI数据库 | 数据库 | 专业数据库订阅 |
| CYP450数据 | 学术 | 相关文献和数据库 |

### 功能医学

| 来源 | 类型 | 获取方式 |
|------|------|----------|
| 《功能医学概论》 | 书籍 | 出版社购买 |
| IFM功能医学教材 | 教材 | IFM官网（需付费） |
| 有机酸检测解读 | 学术 | 检测机构提供 |

### 营养康复

| 来源 | 类型 | 获取方式 |
|------|------|----------|
| 《肿瘤营养学》 | 书籍 | 出版社购买 |
| NRS 2002量表 | 量表 | 公开可用 |
| PG-SGA量表 | 量表 | 公开可用 |
| CSPEN指南 | 指南 | 学会发布 |

---

## ⚠️ 版权注意事项

### ✅ 可以使用的内容

- 公开发表的学术论文（合理引用）
- 公开可用的临床指南
- 公开可用的评估量表
- 自己撰写的原创内容

### ⚠️ 需要授权的内容

- 书籍全文（需出版社授权）
- 公众号文章（需作者授权）
- 收费数据库内容（需订阅）
- 商业产品资料

### ❌ 不能使用的内容

- 盗版书籍PDF
- 未授权的付费内容
- 涉及患者隐私的数据

---

## 📚 知识库索引文件

每个知识库目录应包含 `SKILL.md` 或 `index.md` 索引文件：

```markdown
# [Agent名称] 知识库索引

## 知识库概述
- 文件数量：XX个
- 总字数：XX万字
- 时间跨度：XXXX-XXXX
- 更新频率：每季度/每年

## 目录结构
[目录树]

## 主题模块
| 模块 | 文件数 | 核心内容 |
|------|--------|----------|
| ... | ... | ... |

## 使用方法
[检索和使用说明]

## 更新日志
- YYYY-MM-DD：[更新内容]
```

---

## 🔧 知识库工具推荐

### 文献管理
- [Zotero](https://www.zotero.org/) - 免费开源文献管理
- [Mendeley](https://www.mendeley.com/) - 文献管理和协作

### Markdown编辑
- [Obsidian](https://obsidian.md/) - 双向链接笔记
- [Typora](https://typora.io/) - 所见即所得Markdown编辑器
- [VS Code](https://code.visualstudio.com/) + Markdown插件

### PDF处理
- [OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF) - PDF OCR工具
- [pdf2md](https://github.com/jzillmann/pdf2md) - PDF转Markdown

---

## 📞 获取帮助

如果你在准备知识库过程中遇到问题，可以：
- 提交 [Issue](https://github.com/your-username/ai-tumor-board/issues)
- 参考 [Wiki](https://github.com/your-username/ai-tumor-board/wiki)

---

**最后更新**：2026-04-15
