# 将 Skill 分享到网络：教程

> 本教程教你**一步步**把已写好的 Skill 发布出去，让其他人能发现并安装。只讲 Skill 的发布方式（GitHub、Skills 目录、文档引用），不涉及 npm。

## 本教程目标

学完后你将能够：

1. 把 Skill 放到 GitHub，让别人能克隆或通过 `npx skills add owner/repo` 安装。其中 **owner** 是 GitHub 用户名或组织名，**repo** 是仓库名。示例（以本仓库维护者为例）：`npx skills add wangjs-jacky/jacky-skills-package`。
2. 把 Skill 提交到 skills.sh、Agent Skills Hub 等目录，方便用户和 AI 发现。
3. 在文档或社区中引用你的 Skill，提高曝光。

**前置条件**：你已经有一个可用的 Skill（包含 `skill.md` / `SKILL.md` 和 frontmatter），且在本地验证过能被 Agent 加载。若尚未创建，请先看 [02-creating-your-skill.md](./02-creating-your-skill.md)。

---

## 目录

1. [第一步：发布前检查](#第一步发布前检查)
2. [第二步：把 Skill 放到 GitHub](#第二步把-skill-放到-github)
3. [第三步：提交到 Skills 目录](#第三步提交到-skills-目录)（含 [Skills 生态与去中心化](#30-skills-生态去中心化与目录)）
4. [第四步（可选）：在文档或社区中引用](#第四步可选在文档或社区中引用)
5. [发布后维护](#发布后维护)
6. [相关文档](#相关文档)

---

## 第一步：发布前检查

在推送到 GitHub 或提交到目录之前，先确认以下几项，避免后续被拒或难以被发现。

### 1.1 确认仓库是公开的

- **要做的**：在 GitHub 上打开你的仓库 → **Settings** → 最下方 **Danger Zone** → 若显示 "Change repository visibility"，确保当前为 **Public**。
- **原因**：Skills 目录和安装命令（如 `npx skills add owner/repo`）依赖公开仓库才能拉取代码。

### 1.2 确认 Skill 文件存在且规范

- **要做的**：在仓库根目录或约定目录（例如 `skills/你的技能名/`）下，存在 **skill.md** 或 **SKILL.md**。
- **打开文件**，确认顶部有 YAML frontmatter，且至少包含：
  - `name`：技能标识（小写、连字符）。
  - `description`：一句话说明「何时使用、做什么」，便于目录和 AI 匹配。
- **示例**（来自 [j-skills](https://github.com/jiashengwang/jacky-skills-package) 的 `skills/j-skills/skill.md`）：

```yaml
---
name: j-skills
description: CLI tool for managing Agent Skills - link, install, and manage skills across 35+ coding agent environments
---
```

- **原因**：目录站点和安装工具通常通过扫描 `skill.md` / `SKILL.md` 和 frontmatter 来识别这是一个 Skill。

### 1.3 确认 README 和 LICENSE

- **README.md**：有项目简介、**如何安装/使用该 Skill**（例如 `npx skills add owner/repo` 或克隆后复制到 Agent 的 skills 目录）、基本用法。若写法不确定，可参考 [02-creating-your-skill.md](./02-creating-your-skill.md) 中的结构。
- **LICENSE**：仓库根目录有 LICENSE 文件（如 MIT），方便他人合规使用和分发。
- **原因**：部分目录提交时会要求「有 README」或「开源声明」；README 也是用户第一眼看到的内容，写清楚安装方式能减少困惑。

### 1.4 快速自检

- 在本地确认：Skill 能被对应 Agent（如 Cursor、Claude Code）加载且行为符合预期。
- 检查仓库中未提交密钥、内部链接等敏感信息。

做完以上检查后，即可进入下一步：把 Skill 放到 GitHub 并让人容易找到。

---

## 第二步：把 Skill 放到 GitHub

GitHub 是「分享到网络」的基础：别人可以克隆、fork、提 Issue/PR，搜索引擎和 Skills 目录也会索引你的仓库。本节按顺序做完，你的 Skill 就具备了被安装和被收录的前提。

### 2.1 创建或使用现有仓库

- 若 Skill 尚未在 GitHub 上：
  - 在 GitHub 点击 **New repository**，填写仓库名（建议与 Skill 名或品牌一致，如 `my-skill`、`j-skills`）。
  - 选择 **Public**，勾选「Add a README file」若你还没有 README。
  - 将本地 Skill 项目关联到该仓库并推送（`git remote add origin ...`、`git push -u origin main`）。
- 若已有仓库：确认代码已推送、仓库为 Public，然后继续下面两步。

### 2.2 填写仓库的 About（描述和 Topics）

- **要做的**：在 GitHub 仓库**首页右侧**，点击 **About** 旁的齿轮图标（或 "Add description"）。
- **Description**：用一句话说明这是什么 Skill、解决什么问题，例如："CLI for managing Agent Skills across 35+ coding agents"。
- **Topics**：添加标签，如 `skills`、`cursor`、`claude-code`、`opencode`、`ai`。多写几个相关标签，便于搜索和目录分类。
- **原因**：Description 和 Topics 会被 GitHub 和搜索引擎索引，用户按关键词搜索时更容易找到你的仓库。

### 2.3 写好 README 首段和安装方式

- **要做的**：打开仓库根目录的 **README.md**，在**最前面**用 1～3 句话说明：
  - 这个 Skill 是什么；
  - 解决什么问题；
  - **一行安装或使用方式**（例如：`npx skills add owner/repo` 或 "Clone 后复制到 `~/.cursor/skills/`"）。
- **示例**（首段可写成）：

```markdown
# my-skill

让 AI 助手具备 XXX 能力的 Skill。适用于 Cursor、Claude Code 等。

**安装**：`npx skills add 你的用户名/你的仓库名`  
（或：克隆本仓库，将 `skill.md` 复制到 `~/.cursor/skills/my-skill/`）
```

- **原因**：用户和目录审核会先看 README；首段写清「是什么 + 怎么装」，能立刻减少沟通成本。

完成第二步后，你的 Skill 已经「在网络上」并可被克隆或通过支持 GitHub 的安装命令使用。接下来可以让它进入 Skills 目录，便于更多人发现。

---

## 第三步：提交到 Skills 目录

把 Skill 提交到「技能目录」后，用户可以在目录站内搜索、浏览并一键安装。下面先说明 Skills 生态与目录的关系，再以两个常见目录为例按步骤操作。

### 3.0 Skills 生态：去中心化与目录

**Skills 本身是去中心化的：**

- **托管**：每个 Skill 都在**自己的 GitHub 仓库**里，没有统一的「官方服务器」。
- **安装**：用户用 `npx skills add owner/repo` 或 `j-skills install` 等，是**直接从 GitHub（或 npm）拉取**，不经过某个中心站点的审批或转发。
- **规范**：约定的是「仓库里有 SKILL.md、frontmatter」等开放格式，不是某一家公司的私有协议。

**skills.sh 和 Agent Skills Hub 是什么角色？**

两者都是**目录/发现层**，不是 Skill 的「发行方」或「唯一入口」：

| 站点 | 角色 | 与去中心化的关系 |
|------|------|------------------|
| **skills.sh** | 文档 + 排行榜。用户用 `npx skills add` 安装后，通过匿名遥测统计，自动上榜；不审核、不托管。 | 多一个可选的「发现入口」，安装仍直接从 GitHub。 |
| **Agent Skills Hub** | 带安全扫描的目录。你提交**仓库链接**，站点做扫描、打分、展示；用户安装时仍是去 GitHub/npm。 | 多一个可选的「带安全评分的发现入口」，不替代 GitHub 作为源。 |

**小结**：Skill 的**源和安装路径**是去中心化的；目录只是「发现/导航」，可有多个、可并存，不改变「从 GitHub 安装」这一条链路。

### 3.1 出现在 skills.sh（Open Agent Skills Ecosystem）

- **网站**：<https://skills.sh>
- **无需手动提交**：根据 [skills.sh FAQ](https://skills.sh/docs/faq)，**榜单由匿名遥测自动生成**——当用户执行 `npx skills add <owner>/<repo>` 安装你的 Skill 时，安装量会被统计，Skill 会自动出现在排行榜中。
- **你需要做的**：
  1. 确保 Skill 在 **Public GitHub 仓库**中，且根目录或约定位置有 **SKILL.md / skill.md**（第一步已检查）。
  2. 在 README 中写明安装方式，例如：`npx skills add 你的用户名/仓库名`，方便用户安装。
  3. 通过博客、社区或分享安装命令让用户来装；一旦有人安装，你的 Skill 就会进入 [skills.sh](https://skills.sh) 的排名（按安装量）。
- **参考**：[skills.sh 文档](https://skills.sh/docs)、[FAQ](https://skills.sh/docs/faq)。

### 3.2 提交到 Agent Skills Hub 等目录

- **示例站点**：<https://agentskillshub.dev/submit/>（其它目录可搜索 "Agent Skills directory" 或 "submit skill"）。
- **步骤**：
  1. 打开该站的「提交 Skill」或 "Submit" 页面。
  2. 按表单填写，常见项包括：
     - **GitHub 仓库链接**（必填）：你的公开仓库 URL。
     - **README 或 tool-definition**：一般已有 README 即可。
     - **分类**：从站点提供的分类中选一个（如 Development、Productivity 等）。
     - **维护者联系方式**：邮箱或 GitHub 用户名。
     - **开源与安全声明**：勾选确认代码开源、无恶意行为等（按站点文案操作）。
  3. 提交后等待审核；若站点有「我的提交」或邮件通知，可据此查看状态。
- **原因**：不同目录有不同用户群，多提交几个合规目录，能提高 Skill 的曝光率。

### 3.3 小结

- **skills.sh**：无需提交表单；保证仓库公开且有 `skill.md`/`SKILL.md`，用户通过 `npx skills add owner/repo` 安装后，会通过匿名遥测自动上榜。
- **Agent Skills Hub 等**：需在站点提交表单（仓库链接、分类、联系方式与声明等）。
- 两者都依赖你在**第一步**和**第二步**中准备好的公开仓库、规范 Skill 文件和 README。

---

## 第四步（可选）：在文档或社区中引用

不依赖目录站点，你也可以主动在文档或社区里介绍你的 Skill，带来额外曝光。

- **项目内文档**：若你维护教程或文档站（如本项目 **jacky-skills-learning**），在 `docs/` 或 README 中增加一节「推荐 Skills」或「示例」，写上你的 Skill 名称、用途、仓库链接和一行安装命令。
- **博客 / 社交媒体 / 社区**：写一篇短文或帖子，说明该 Skill 解决什么问题、适用哪些 Agent、如何安装（再次给出 `npx skills add owner/repo` 或克隆说明），并附上仓库链接。

这样，即使用户没上 skills.sh，也能通过你的文档或帖子发现并安装你的 Skill。

---

## 发布后维护

- **反馈**：在 README 中注明「欢迎提 Issue / PR」，通过 GitHub Issues 或 Discussions 收集问题和建议，并适时回复。
- **文档**：当 Skill 内容或安装方式有变更时，同步更新 README 和你在其它地方写过的说明（例如本项目的 [claude-code-skills.mdc](../.cursor/rules/claude-code-skills.mdc) 或 `docs/` 中的引用），避免用户按旧步骤操作失败。

---

## 相关文档

| 文档 | 说明 |
|------|------|
| [02-creating-your-skill.md](./02-creating-your-skill.md) | 创建 Skill 的流程与 SKILL.md 规范 |
| [01-skill-structure-analysis.md](./01-skill-structure-analysis.md) | Skill 目录结构与组件说明 |
| [.cursor/rules/claude-code-skills.mdc](../.cursor/rules/claude-code-skills.mdc) | 本项目规则与 j-skills 快速参考 |

**参考链接**

- [skills.sh](https://skills.sh) / [skills.sh 文档](https://skills.sh/docs)
- [Vercel Skills 规范](https://github.com/vercel-labs/skills)
