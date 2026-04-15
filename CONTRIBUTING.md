# 贡献指南

感谢你对 AI Tumor Board 项目的关注！

---

## 🤝 如何贡献

### 报告问题

如果你发现了Bug或有功能建议：
1. 在 [Issues](https://github.com/your-username/ai-tumor-board/issues) 页面搜索是否已有相关问题
2. 如果没有，创建新的Issue，详细描述：
   - 问题描述
   - 复现步骤
   - 期望行为
   - 实际行为
   - 环境信息

### 提交代码

1. **Fork本仓库**
```bash
git clone https://github.com/your-username/ai-tumor-board.git
```

2. **创建分支**
```bash
git checkout -b feature/your-feature-name
```

3. **进行修改**
- 遵循项目的代码风格
- 添加必要的注释
- 更新相关文档

4. **提交更改**
```bash
git add .
git commit -m "feat: 简要描述你的修改"
```

5. **推送分支**
```bash
git push origin feature/your-feature-name
```

6. **创建Pull Request**
- 在GitHub上创建Pull Request
- 描述你的修改内容和原因
- 等待审核

---

## 📝 代码规范

### Markdown文件

- 使用中文编写Agent定义文档
- 使用英文编写代码注释和配置文件
- 标题层级清晰，不超过4级
- 代码块指定语言类型

### YAML文件

- 使用2空格缩进
- 添加必要的注释
- 保持键名一致性

### Commit信息

遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

```
<type>: <description>

[optional body]

[optional footer(s)]
```

类型：
- `feat`: 新功能
- `fix`: Bug修复
- `docs`: 文档更新
- `style`: 代码格式调整
- `refactor`: 代码重构
- `test`: 测试相关
- `chore`: 构建/工具相关

---

## 🏥 医疗内容规范

### 证据等级标注

所有涉及医学知识的贡献必须标注证据等级：

| 等级 | 定义 | 来源 |
|------|------|------|
| I级 | 高质量RCT或Meta分析 | 顶级期刊RCT |
| II级 | 低质量RCT或高质量队列研究 | 单中心RCT、大型回顾性研究 |
| III级 | 病例对照研究或专家共识 | CSCO/NCCN共识推荐 |
| IV级 | 病例报告或专家意见 | 个案、经验性推荐 |

### 免责声明

所有医学相关文档应包含免责声明：
```
⚠️ 本内容仅供学术研究参考，不构成医疗建议。
所有诊疗决策应由有资质的医师做出。
```

---

## 📋 审核流程

1. 所有PR需要至少1位维护者审核
2. 涉及医学内容的PR需要医学背景审核者确认
3. 审核者会检查：
   - 代码质量
   - 文档完整性
   - 医学准确性（如适用）
   - 版权合规性

---

## ❓ 联系方式

如有问题，可以：
- 在Issue中提问
- 发送邮件至：your-email@example.com

---

感谢你的贡献！
