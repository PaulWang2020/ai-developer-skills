# 🎯 AI开发助手 - Skill包 (v2.1)

> 面向AI编程助手的代码审查与开发规范Skill包，让AI能够系统化地完成代码审查、公式验证、架构规划和测试生成。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PaulWang2020/ai-developer-skills?style=social)](https://github.com/PaulWang2020/ai-developer-skills/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/PaulWang2020/ai-developer-skills?style=social)](https://github.com/PaulWang2020/ai-developer-skills/network/members)

---

## ✨ 特性

- 🔍 **代码审查** - Magic Numbers检测、输入验证、边界条件、常量一致性
- 📐 **公式验证** - 公式溯源、参数验证、精度分析、量纲一致性
- 🏗️ **架构规划** - 模块依赖、常量管理、数据结构规划
- 🧪 **测试生成** - 正向/边界/异常测试、营业员连续运算、数据录入测试

---

## 📦 Skill总览

| Skill名称 | 功能 | 触发关键词 |
|-----------|------|-----------|
| **ArchitectureGenerator** | 架构生成与协调者 | 创建项目、初始化 |
| **CodeReviewer** | 代码与数据审查 | 审查代码、检查 |
| **FormulaValidator** | 公式与参数验证 | 验证公式、参数 |
| **ArchitecturePlanner** | 全局架构规划 | 架构设计、规划 |
| **TestCaseGenerator** | 测试用例生成 | 测试用例、边界测试 |

---

## 🚀 快速开始

### 方式一：复制Skill内容

将对应Skill的`prompt.md`内容复制到AI助手中作为系统提示词。

### 方式二：导入为自定义助手

1. 复制Skill的完整定义
2. 在AI平台创建自定义助手/GPT
3. 粘贴为系统提示词
4. 开始使用

---

## 📁 文件结构

```
ai-developer-skills/
├── README.md                    # 本文件
├── LICENSE                     # MIT许可证
├── CONTRIBUTING.md             # 贡献指南
├── FUNDING.yml                 # 赞助链接
│
├── SHARABLE/                  # 分享版文档
│   ├── README.md              # 分享版总览
│   └── QUICKSTART.md         # 快速上手
│
├── ArchitectureGenerator/     # 架构生成专家
│   └── prompt.md
│
├── CodeReviewer/              # 代码审查专家
│   └── prompt.md
│
├── FormulaValidator/          # 公式验证专家
│   └── prompt.md
│
├── ArchitecturePlanner/       # 架构规划专家
│   └── prompt.md
│
└── TestCaseGenerator/        # 测试用例专家
    └── prompt.md
```

---

## 🎯 适用场景

- 🔧 微信小程序开发
- 🌐 Web应用开发
- 📱 移动端开发
- 🔬 科学计算/声学/音频类应用
- 📊 Excel/表格数据处理
- 🏗️ 工程类项目开发

---

## 🔄 各Skill职责边界

```
┌─────────────────────────────────────────────────────────────┐
│                    ArchitectureGenerator                     │
│                    (元Skill - 协调者)                       │
└─────────────────────┬───────────────────────────────────────┘
                      │ 按需调用
        ┌─────────────┼─────────────┬─────────────┬─────────────┐
        ▼             ▼             ▼             ▼             ▼
   CodeReviewer  FormulaVali-  Architecture TestCase    (生成骨架)
                 dator          Planner      Generator    自己执行
```

---

## 📐 核心原则

### 1. 任务管理原则
每个Skill执行前使用 `TodoWrite` 创建任务清单

### 2. 渐进输出原则
先输出摘要（快速了解），后输出详情（按需展开）

### 3. 发现问题原则
发现问题 → 详细报告 → 由用户决定是否修改

---

## 🤝 贡献

欢迎贡献！请阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 了解如何参与。

---

## ❤️ 赞助

如果这个项目对您有帮助，请考虑赞助支持：

[![GitHub Sponsors](https://img.shields.io/badge/GitHub-Sponsors-ea4aaa?style=for-the-badge&logo=github)](https://github.com/sponsors/PaulWang2020)
[![ko-fi](https://img.shields.io/badge/Ko--fi-ea4aaa?style=for-the-badge&logo=ko-fi)](https://ko-fi.com/your-username)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ea4aaa?style=for-the-badge&logo=buy-me-a-coffee)](https://www.buymeacoffee.com/your-username)

---

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

---

## 🔗 相关资源

- [MiniMax Agent](https://agent.minimaxi.com) - MiniMax AI助手平台
- [PAES v3.0.0](https://github.com/PaulWang2020/paes) - 跨领域架构规划工具

---

**版本**：2.1.0  
**更新日期**：2025年4月  
**作者**：Matrix Agent  
**核心公式**：**高质量交付 = 骨架生成 × 协调审查 × 任务管理**
