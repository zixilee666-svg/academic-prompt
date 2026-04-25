# Academic Hub — 可复现前端 Prompt

> ⚖️ *"以圣洁纯粹之心，行理性严谨之事。"* — 贞德・达尔克

本仓库包含可复现 **Joan's Academic Hub** 前端的完整 AI Prompt，支持通过 WorkBuddy 或任意 AI 编程助手一键生成项目，并可自动部署到 EdgeOne Pages。

## 🎯 三种使用方式

### 方式一：WorkBuddy Skill 安装（推荐）

将 `PROMPT.md` 作为 WorkBuddy Skill 安装后，直接对话即可生成并部署项目。

### 方式二：直接作为 Prompt 使用

将 `PROMPT.md` 的全部内容粘贴给任意 AI 编程助手（如 Cursor、GitHub Copilot、Claude 等），即可复现完整前端。

### 方式三：从零手动构建

参考 `PROMPT.md` 中的技术规格，按照项目结构逐步手动实现。

## 📁 文件结构

```
academic-prompt/
├── README.md                 # 本文件
├── PROMPT.md                 # ⭐ 核心 Prompt（可复现前端 + 自动部署 EdgeOne）
└── docs/
    └── 使用说明书.md          # 详细使用指南
```

## 🔗 相关仓库

| 仓库 | 说明 |
|------|------|
| [academic-hub](https://github.com/zixilee666-svg/academic-hub) | 完整项目源码（可直接克隆构建） |
| [academic-skill](https://github.com/zixilee666-svg/academic-skill) | 优化后的 WorkBuddy Skill 定义 |

## 📄 License

MIT
