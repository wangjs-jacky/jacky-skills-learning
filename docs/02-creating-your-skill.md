# 创建你自己的 Skill：完整指南

> 从零开始创建 Claude Code Skill 的分步指南

## 目录

1. [准备工作](#准备工作)
2. [创建流程](#创建流程)
3. [实战示例](#实战示例)
4. [验证与优化](#验证与优化)

---

## 准备工作

### Step 1：确定 Skill 需求

在创建之前，收集以下信息：

| 问题 | 说明 | 示例 |
|------|------|------|
| **用途和范围** | 这个 Skill 帮助完成什么任务？ | 处理 Excel 文件并生成报告 |
| **存储位置** | 个人还是项目？ | 个人（~/.codex/skills/） |
| **触发场景** | 何时自动应用？ | 用户提到 .xlsx、电子表格、数据分析 |
| **领域知识** | AI 需要什么专门信息？ | 公司报告模板、公式规范 |
| **输出格式** | 有特定模板要求吗？ | 固定的 Markdown 报告格式 |

### Step 2：选择 Skill 类型

根据用途选择合适的设计模式：

| 模式 | 适用场景 | 结构 |
|------|---------|------|
| **工作流型** | 有明确步骤的过程 | Overview → Workflow Decision Tree → Step 1 → Step 2 |
| **任务型** | 提供不同操作/能力 | Overview → Quick Start → Task Category 1 → Task 2 |
| **参考/规范型** | 品牌指南、编码标准 | Overview → Guidelines → Specifications → Usage |
| **能力型** | 集成系统的多个功能 | Overview → Core Capabilities → 1. Feature → 2. Feature |

---

## 创建流程

### Step 1：创建目录结构

**方式 A：使用初始化脚本（推荐）**

```bash
cd ~/.codex/skills/
python3 .system/skill-creator/scripts/init_skill.py my-new-skill --path ./
```

**方式 B：手动创建**

```bash
mkdir -p ~/.codex/skills/my-new-skill
cd ~/.codex/skills/my-new-skill

# 创建基础文件
touch SKILL.md

# 可选：创建资源目录
mkdir -p scripts references assets
```

### Step 2：编写 SKILL.md

#### 2.1 Frontmatter

```yaml
---
name: my-skill-name
description: Use when [specific scenario]. This skill [what it does]. Apply when user mentions [trigger keywords].
metadata:
  short-description: Brief 25-64 char description
---
```

**Frontmatter 检查清单：**
- [ ] `name` 小写、连字符、< 64 字符
- [ ] `description` 第三人称
- [ ] `description` 包含 WHAT + WHEN
- [ ] `description` 包含触发关键词

#### 2.2 Body 内容

**推荐结构：**

```markdown
# Skill Title

## Quick Start
[2-3 句话说明核心功能]

## When to Use
[明确的使用场景列表]

## Core Workflow / Tasks
[主要工作流程或任务分类]

## Examples
[具体示例]

## Resources
[指向 scripts/references 的说明]
```

### Step 3：添加资源文件（按需）

#### scripts/ 决策树

```
需要脚本？
│
├─ 是 → 什么类型？
│   ├─ 一次性执行 → scripts/ 目录
│   ├─ 需要读取理解 → 放在 SKILL.md 或 references/
│   └─ Python 模块 → scripts/module.py
│
└─ 否 → 跳过
```

**scripts/ 最佳实践：**
```python
#!/usr/bin/env python3
"""One-line summary.

Usage:
    python3 script.py --input file.txt --output result.json
"""

import argparse
from pathlib import Path

def main():
    parser = argparse.ArgumentParser(description="...")
    parser.add_argument("--input", type=Path, required=True)
    parser.add_argument("--output", type=Path, default=Path("output.json"))
    args = parser.parse_args()

    # 实现逻辑
    result = process(args.input)

    # 输出结果
    args.output.parent.mkdir(parents=True, exist_ok=True)
    args.output.write_text(result)
    print(f"Saved to {args.output}")

if __name__ == "__main__":
    main()
```

#### references/ 决策树

```
需要参考文档？
│
├─ 是 → 内容类型？
│   ├─ API 文档 → references/api.md
│   ├─ 数据结构 → references/schema.md
│   ├─ 工作流指南 → references/workflow.md
│   └─ 示例代码 → references/examples/
│
└─ 否 → 跳过
```

**references/ 最佳实践：**
- 信息应在 SKILL.md 或 references 中**唯一存在**
- 大文件在 SKILL.md 中添加 grep 搜索模式
- 从 SKILL.md 一级引用（不要深层嵌套）

#### assets/ 决策树

```
需要输出资源？
│
├─ 是 → 资源类型？
│   ├─ 模板文件 → assets/template.xxx
│   ├─ 图片图标 → assets/logo.png
│   ├─ 字体 → assets/font.ttf
│   └─ 样板代码 → assets/boilerplate/
│
└─ 否 → 跳过
```

### Step 4：创建 agents/openai.yaml（可选但推荐）

```yaml
interface:
  display_name: "用户友好名称"
  short_description: "简短描述（25-64字符）"
  default_prompt: "使用 $my-skill-name 来..."

policy:
  allow_implicit_invocation: true
```

**生成方式：**
```bash
python3 .system/skill-creator/scripts/generate_openai_yaml.py \
  --interface display_name="我的技能" \
  --interface short_description="简短描述"
```

---

## 实战示例

### 示例 1：简洁型 Skill（工作流）

**场景**：GitHub PR 评论处理

```markdown
---
name: gh-pr-comments
description: Use when addressing GitHub PR review comments. Run with elevated network access for gh CLI commands.
---

# PR Comment Handler

Guide to find the open PR for current branch and address its comments.

## Prerequisites
- Ensure `gh` is authenticated: `gh auth login`
- Run `gh auth status` with escalated permissions

## Workflow

### 1. Fetch Comments
Run the fetch script to list all review threads:
```bash
python3 scripts/fetch_comments.py
```

### 2. Clarify with User
- Number all review threads
- Summarize each required fix
- Ask user which comments to address

### 3. Apply Fixes
- Apply fixes for selected comments
- Re-run validation if needed
```

**文件结构：**
```
gh-pr-comments/
├── SKILL.md
└── scripts/
    └── fetch_comments.py
```

---

### 示例 2：完整型 Skill（任务导向）

**场景**：Excel 报告生成

```markdown
---
name: excel-report-generator
description: Generate formatted Excel reports from data. Use when user asks to create .xlsx files, reports in Excel, or formatted spreadsheets with charts and styling.
---

# Excel Report Generator

Create professional Excel reports with charts, styling, and formulas.

## Quick Start
1. Prepare data (CSV, JSON, or Python data)
2. Choose report template
3. Generate with `openpyxl`
4. Format and style output

## Report Templates

### Summary Report
- Single sheet with KPIs
- Chart for trends
- Company branding colors

### Detailed Report
- Multiple sheets by category
- Pivot tables
- Conditional formatting

### Financial Report
- Income statement format
- Borders and totals
- Negative numbers in red

## Workflow
1. Read input data with `pandas`
2. Create workbook with `openpyxl`
3. Add sheets and data
4. Apply styling
5. Save to `output/`

## Styling Guidelines
- Headers: dark fill, white text
- Numbers: right-aligned, proper format
- Colors: see references/colors.md

## Resources
- scripts/: Report generation utilities
- references/: Color schemes and templates
```

**文件结构：**
```
excel-report-generator/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── scripts/
│   ├── create_summary.py
│   ├── create_detailed.py
│   └── create_financial.py
└── references/
    ├── colors.md
    └── templates/
        └── summary_template.xlsx
```

---

### 示例 3：工具集成型 Skill

**场景**：系统截图工具

```markdown
---
name: system-screenshot
description: Capture desktop, app, or region screenshots. Use when user asks to take a screenshot, capture screen, or grab app window.
---

# Screenshot Capture

Cross-platform screenshot tool with smart save-location rules.

## Save Location Priority
1. User specifies path → save there
2. "Take a screenshot" (no path) → OS default location
3. AI needs visual check → temp directory

## Usage Patterns

### Full Screen
```bash
python3 scripts/screenshot.py
```

### Specific App (macOS)
```bash
python3 scripts/screenshot.py --app "Safari"
```

### Region
```bash
python3 scripts/screenshot.py --region 100,200,800,600
```

### Temp Location
```bash
python3 scripts/screenshot.py --mode temp
```

## Error Handling
- macOS: Run `scripts/ensure_permissions.sh` first
- Linux: Install `scrot` or `gnome-screenshot`
- Always report saved file path
```

**文件结构：**
```
system-screenshot/
├── SKILL.md
├── scripts/
│   ├── screenshot.py       # Main script (586 lines)
│   └── ensure_permissions.sh
└── assets/
    └── icons/
```

---

## 验证与优化

### 验证清单

#### 核心质量
- [ ] `description` 具体且包含触发关键词
- [ ] `description` 包含 WHAT 和 WHEN
- [ ] 第三人称撰写
- [ ] SKILL.md < 500 行
- [ ] 术语一致
- [ ] 示例具体

#### 结构
- [ ] 文件引用仅一级深度
- [ ] 使用渐进式披露
- [ ] 工作流步骤清晰
- [ ] 无时效性信息

#### Scripts
- [ ] 脚本解决问题而非推诿
- [ ] 所需包已文档化
- [ ] 错误处理明确
- [ ] Unix 风格路径（正斜杠）

### 优化工具

**使用 skill-optimizer：**

```bash
# 安装 skill-optimizer skill（如果需要）
codex skill install skill-optimizer

# 运行优化
codex "用 skill-optimizer 检查 my-skill"
```

### 测试 Skill

**手动测试：**
```bash
# 1. 触发 Skill
codex "帮我生成一个 Excel 报告"

# 2. 检查是否加载
codex "你当前加载了哪些技能？"

# 3. 验证输出
codex "用 my-skill 处理这个文件"
```

---

## 常见模式与反模式

### 常见模式

#### 1. 模板模式

```markdown
## Report Structure

Use this template:

```markdown
# [Title]

## Executive Summary
[One-paragraph overview]

## Key Findings
- Finding 1
- Finding 2

## Recommendations
1. Action item 1
2. Action item 2
```
```

#### 2. 示例模式

```markdown
## Commit Message Format

**Example 1:**
Input: Added user authentication
Output:
```
feat(auth): implement JWT authentication

Add login endpoint and token validation
```
```

#### 3. 决策树模式

```markdown
## Workflow

1. Determine task type:

   **New file?** → Follow creation workflow
   **Edit existing?** → Follow editing workflow

2. Creation workflow:
   - Use docx library
   - Build from scratch
```

#### 4. 反馈循环模式

```markdown
## Process

1. Make changes
2. **Validate**: `python scripts/validate.py`
3. If fails:
   - Review errors
   - Fix issues
   - Re-validate
4. **Only proceed when validation passes**
```

### 反模式（避免）

| 反模式 | 问题 | 正确做法 |
|--------|------|---------|
| Windows 路径 `scripts\file.py` | 不兼容 | 使用 `scripts/file.py` |
| "你可以用 A 或 B 或 C..." | 混乱 | 推荐 A，提供 B 作为备选 |
| "2025年8月前用旧API" | 时效性 | 分离当前/旧模式 |
| 混用术语 | 混乱 | 统一术语 |
| 含糊名称 `helper` | 难发现 | 具体名称 `excel-formatter` |

---

## 完整创建检查清单

### 准备阶段
- [ ] 确定 Skill 用途和范围
- [ ] 选择存储位置（个人/项目）
- [ ] 识别触发场景
- [ ] 收集领域知识
- [ ] 明确输出格式要求

### 实现阶段
- [ ] 创建目录结构
- [ ] 编写 SKILL.md frontmatter
- [ ] 编写 SKILL.md body
- [ ] 创建 scripts（如需要）
- [ ] 创建 references（如需要）
- [ ] 创建 assets（如需要）
- [ ] 生成 agents/openai.yaml

### 验证阶段
- [ ] SKILL.md < 500 行
- [ ] description 包含 WHAT + WHEN
- [ ] 术语一致
- [ ] 文件引用一级深度
- [ ] 测试 Skill 触发
- [ ] 测试 Skill 功能

### 优化阶段
- [ ] 运行 skill-optimizer
- [ ] 精简冗余内容
- [ ] 添加缺失示例
- [ ] 改进错误处理
