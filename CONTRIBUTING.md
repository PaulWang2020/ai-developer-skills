# 贡献指南

感谢您对 AI开发助手 Skill包的兴趣！我们欢迎各种形式的贡献。

---

## 🎯 如何贡献

### 1. 报告问题

如果您发现Bug或有功能建议，请：

1. 搜索现有Issue，确保问题未被报告
2. 创建新Issue，使用 Bug Report 或 Feature Request 模板
3. 详细描述问题或建议

### 2. 提交代码

#### 开发流程

1. **Fork仓库**
   ```bash
   git clone https://github.com/your-username/ai-developer-skills.git
   cd ai-developer-skills
   ```

2. **创建功能分支**
   ```bash
   git checkout -b feature/amazing-skill
   ```

3. **进行修改**
   - 遵循现有的文件结构
   - 保持代码风格一致
   - 添加必要的注释

4. **提交更改**
   ```bash
   git add .
   git commit -m 'Add: 新增XXX功能'
   ```

5. **推送到远程**
   ```bash
   git push origin feature/amazing-skill
   ```

6. **创建Pull Request**

---

## 📝 Skill贡献规范

### 文件结构

```
SkillName/
└── prompt.md          # Skill主文件
```

### prompt.md格式要求

```markdown
# SkillName - 功能描述

## 角色定义
[简要说明Skill的角色]

## 核心能力
- 能力1
- 能力2

## 执行流程
[详细的执行步骤]

## 触发条件
[何时触发这个Skill]

## 核心原则
[重要原则]
```

### 命名规范

- Skill名称：使用 CamelCase（如 CodeReviewer）
- 触发关键词：使用中文，简洁明了
- 文件名：全小写，单词间用连字符（如 new-skill）

---

## 🧪 测试

请确保您的修改：

- [ ] 符合现有格式规范
- [ ] 触发关键词不与现有Skill冲突
- [ ] 包含适当的示例
- [ ] 更新相关文档

---

## 📖 文档

如果您添加了新功能，请同时更新：

- README.md
- SHARABLE/README.md
- SHARABLE/QUICKSTART.md

---

## ❓ 问题？

如果您有任何问题，请随时：

- 创建 Issue
- 联系维护者

---

## 📜 许可证

通过贡献代码，您同意您的贡献采用 [MIT License](LICENSE)。

---

感谢您的贡献！ 🎉
