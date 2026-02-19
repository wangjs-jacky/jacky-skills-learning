# Jacky Skills Learning

> 🎓 Claude Code Skills 渐进式学习教程仓库

这是一个系统学习 **Agent Skills**（AI 编程助手技能）的教程仓库。通过理论讲解、实战示例和第三方 Skills 使用指南，帮助你掌握如何创建、使用和分享自己的 Skills。

## 学习路线

```
初识 Skills → 理解结构 → 动手创建 → 内置工具 → 进阶话题 → 第三方 Skills
    ↓              ↓           ↓           ↓           ↓             ↓
  概念理解      目录结构     实战练习    交互能力     资源管理      生态扩展
```

### 第一阶段：基础概念（1-2 天）

| 文档 | 内容 | 时长 |
|------|------|------|
| [01-skill-structure-analysis.md](docs/01-skill-structure-analysis.md) | Skills 目录结构、组件解析、三级加载机制 | 30 分钟 |
| [02-creating-your-skill.md](docs/02-creating-your-skill.md) | 创建流程、Frontmatter 规范、验证清单 | 45 分钟 |

### 第二阶段：核心能力（2-3 天）

| 文档 | 内容 | 时长 |
|------|------|------|
| [03-built-in-tools-research.md](docs/03-built-in-tools-research.md) | AskUserQuestion、Skill 调用、EnterPlanMode | 40 分钟 |
| [04-assets-explained.md](docs/04-assets-explained.md) | scripts/references/assets 三者区别与用法 | 30 分钟 |

### 第三阶段：实战练习（1-2 天）

| 示例 | 难度 | 学习重点 |
|------|------|---------|
| [examples/ask-user-demo/](examples/ask-user-demo/) | 入门 | 内置工具使用 |
| [examples/weekly-report-generator/](examples/weekly-report-generator/) | 中级 | 工作流 + 模板使用 |

### 第四阶段：进阶与分享（1 天）

| 文档 | 内容 |
|------|------|
| [05-sharing-skill-online.md](docs/05-sharing-skill-online.md) | 发布到 GitHub、提交到 Skills 目录 |

---

## 快速开始

### 前置条件

- 已安装 Claude Code CLI 或使用 Cursor
- 基础的 Markdown 和 YAML 知识
- 了解 Git 基本操作

### 5 分钟快速体验

1. **克隆仓库**
   ```bash
   git clone https://github.com/wangjs-jacky/jacky-skills-learning.git
   cd jacky-skills-learning
   ```

2. **阅读第一个教程**
   ```bash
   # 理解 Skills 的基本结构
   cat docs/01-skill-structure-analysis.md
   ```

3. **查看示例 Skill**
   ```bash
   # 最简 Skill 示例
   cat examples/ask-user-demo/SKILL.md
   ```

---

## 目录结构

```
jacky-skills-learning/
├── docs/                          # 教程文档（按顺序阅读）
│   ├── 01-skill-structure-analysis.md   # 结构分析
│   ├── 02-creating-your-skill.md        # 创建指南
│   ├── 03-built-in-tools-research.md    # 内置工具
│   ├── 04-assets-explained.md           # 资源目录
│   └── 05-sharing-skill-online.md       # 发布分享
│
├── examples/                      # 实战示例
│   ├── ask-user-demo/             # AskUserQuestion 演示
│   │   └── SKILL.md
│   └── weekly-report-generator/   # 周报生成器
│       ├── SKILL.md
│       ├── assets/                # 模板资源
│       ├── examples/              # 已填示例
│       └── notes/                 # 上下文笔记
│
├── agent-browser-skill.md         # 第三方 Skills 使用指南
├── agent-browser-system-prompt.md
├── agent-browser-templates.md
│
└── .cursor/                       # Cursor 配置
    └── rules/
        └── claude-code-skills.mdc
```

---

## 第三方 Skills 使用指南

本仓库包含了对优秀第三方 Skills 的使用教程，帮助你扩展 AI 编程助手的能力。

### 已收录的第三方 Skills

| Skill | 来源 | 用途 | 教程 |
|-------|------|------|------|
| **agent-browser** | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | 浏览器自动化 | [agent-browser-skill.md](agent-browser-skill.md) |
| **Vercel React Skills** | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | React/Next.js 最佳实践 | 见下方说明 |

### 如何使用第三方 Skills

#### 方式 1：直接复制 Prompt（最快）

许多第三方 Skills 提供了可直接复制到 LLM 的 System Prompt：

```bash
# 复制 agent-browser 的提示词
cat agent-browser-skill.md

# 直接粘贴到 ChatGPT/Claude 中使用
```

#### 方式 2：安装到本地 Skills 目录

```bash
# 克隆第三方 Skills 仓库
git clone https://github.com/vercel-labs/agent-skills.git

# 复制需要的 Skill 到本地目录
cp -r agent-skills/skills/agent-browser ~/.cursor/skills/

# 或使用 j-skills 工具
npx skills add vercel-labs/agent-skills
```

#### 方式 3：在项目中引用

```bash
# 在项目根目录创建 .cursor/skills/
mkdir -p .cursor/skills

# 复制 Skill
cp -r /path/to/skill .cursor/skills/
```

### vercel-labs/agent-skills 简介

这是 Vercel 官方维护的高质量 Skills 集合，包含：

| Skill | 功能 |
|-------|------|
| `agent-browser` | 浏览器自动化（导航、表单、截图） |
| `react-best-practices` | React 性能优化指南 |
| `react-native-skills` | React Native/Expo 最佳实践 |
| `composition-patterns` | React 组合模式 |
| `web-design-guidelines` | Web 设计规范检查 |

**快速使用**：
```bash
# 查看所有可用 Skills
git clone https://github.com/vercel-labs/agent-skills.git
ls agent-skills/skills/
```

---

## 核心概念速查

### Skill 是什么？

Skill 是一段结构化的 Markdown 文档，告诉 AI 助手如何完成特定任务。它包含：

- **元数据（frontmatter）**：名称、描述、触发条件
- **指令内容**：工作流、示例、参考资源

### 最小 Skill 结构

```
my-skill/
└── SKILL.md          # 唯一必需文件
```

```markdown
---
name: my-skill
description: Use when [触发场景]. This skill [做什么].
---

# Skill Title

简要说明和工作流...
```

### 三级加载机制

```
Level 1: 元数据（始终加载）
    ↓
Level 2: SKILL.md 正文（触发时加载）
    ↓
Level 3: scripts/references/assets（按需加载）
```

---

## 常见问题

### Q: Skill 应该放在哪里？

| 位置 | 用途 |
|------|------|
| `~/.cursor/skills/` | 个人通用 Skills |
| `项目/.cursor/skills/` | 项目特定 Skills |
| `~/.codex/skills/` | Claude Code 默认目录 |

### Q: 如何调试 Skill？

1. 在对话中触发 Skill 关键词
2. 问 AI "你加载了哪些 Skills？"
3. 检查 description 是否包含正确的触发词

### Q: scripts/、references/、assets/ 有什么区别？

| 目录 | AI 如何处理 |
|------|-------------|
| `scripts/` | 执行但不读取内容 |
| `references/` | 按需读取理解 |
| `assets/` | 直接复制使用 |

---

## 贡献指南

欢迎提交 Issue 和 PR 来完善这个教程仓库！

### 贡献方向

- 补充更多第三方 Skills 使用教程
- 添加新的实战示例
- 改进现有文档的讲解
- 翻译成英文版本

---

## 相关资源

- [Claude Code 官方文档](https://docs.anthropic.com/claude-code)
- [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills)
- [skills.sh](https://skills.sh) - Skills 发现平台
- [Agent Skills Hub](https://agentskillshub.dev) - Skills 目录

---

## 许可证

MIT License - 自由使用和分享

---

**开始学习**：从 [docs/01-skill-structure-analysis.md](docs/01-skill-structure-analysis.md) 开始你的 Skills 学习之旅！
