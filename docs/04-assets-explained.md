# Assets 目录详解：它是做什么的？

> Assets 是 Skill 使用的"输出资源文件"，不会加载到 AI 上下文中

## 核心概念

```
┌─────────────────────────────────────────────────────────────┐
│                    AI Context Window                   │
├─────────────────────────────────────────────────────────────┤
│  SKILL.md     [加载到上下文]                        │
│  scripts/      [执行但不加载]                          │
│  references/   [按需加载]                               │
│                                                  │
│  ❌ assets/     [不加载到上下文]                     │
└─────────────────────────────────────────────────────────────┘

Assets 的作用：
↓
AI 会复制这些文件到输出目录
而不是读取它们的内容
```

---

## assets/ vs scripts/ vs references/

| 目录 | 作用 | Token 消耗 | 用途 |
|------|------|-------------|------|
| **scripts/** | AI 可以执行的代码 | 执行时不消耗 | 自动化任务 |
| **references/** | AI 需要阅读的文档 | 按需消耗 | 知识参考 |
| **assets/** | AI 直接复制的文件 | **不消耗** | 输出资源 |

### 关键区别

**scripts/** 和 **references/** 的内容会被 AI **读取**理解：

```
AI 读取脚本内容 → 理解逻辑 → 执行或修改
```

**assets/** 的内容会被 AI **直接复制**：

```
AI 不读取内容 → 直接复制文件到输出位置
```

---

## 实际案例分析

### 案例 1：Jupyter Notebook Skill

**目录结构：**
```
jupyter-notebook/
├── SKILL.md
├── scripts/
│   └── new_notebook.py      # 生成 notebook 的脚本
└── assets/
    ├── experiment-template.ipynb  # 实验模板
    └── tutorial-template.ipynb    # 教程模板
```

**工作流程：**

```
用户："创建一个实验笔记本"
        │
        ▼
┌─────────────────────────────────────────┐
│ AI 执行 scripts/new_notebook.py  │
│ --kind experiment --title "..."   │
└─────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────┐
│ 脚本读取 assets/xxx.ipynb       │
│ 更新标题后输出到 output/         │
└─────────────────────────────────────────┘
        │
        ▼
    用户得到新的 .ipynb 文件
```

**关键点：**
- AI **不读取** `assets/experiment-template.ipynb` 的内容
- AI 调用脚本，脚本**读取** assets
- 节省 token（模板可能很大）

**模板内容示例（experiment-template.ipynb）：**

```json
{
  "cells": [
    {"cell_type": "markdown", "source": "# Experiment: TITLE\n\nObjective:\n- State question"},
    {"cell_type": "code", "source": "from __future__ import annotations\n..."},
    {"cell_type": "markdown", "source": "## Plan\n- Hypothesis:"}
  ]
}
```

**脚本如何使用：**
```python
# scripts/new_notebook.py（简化）
import shutil
from pathlib import Path

def create_notebook(kind, title, output):
    # 从 assets 复制模板
    template = Path(f"assets/{kind}-template.ipynb")
    # 修改标题
    content = template.read_text().replace("TITLE", title)
    # 写入输出
    Path(output).write_text(content)
```

---

### 案例 2：品牌报告 Skill（假设场景）

**场景：** 生成带品牌样式的报告

**目录结构：**
```
brand-report/
├── SKILL.md
└── assets/
    ├── logo.png           # 公司 Logo
    ├── brand-font.ttf     # 品牌字体
    └── template.pptx     # PPT 模板
```

**AI 工作流程：**

```
用户："生成月度报告 PPT"
        │
        ▼
┌────────────────────────────────────┐
│ AI 创建报告（Python 代码）    │
│                             │
│ 1. 复制 template.pptx      │ ← 从 assets 复制
│ 2. 插入 logo.png           │ ← 从 assets 复制
│ 3. 应用 brand-font.ttf       │ ← 从 assets 使用
│ 4. 填充数据               │
└────────────────────────────────────┘
        │
        ▼
    output/monthly-report.pptx
```

**为什么用 assets：**
- Logo 图片（二进制，AI 不需要理解）
- 字体文件（二进制，AI 无法理解）
- PPT 模板（复杂结构，不需要加载到上下文）

---

### 案例 3：UI 图标（官方 Skills 最常见）

**目录结构：**
```
screenshot/
├── SKILL.md
├── agents/
│   └── openai.yaml         ← 需要 icons
└── assets/
    ├── screenshot.png        # 大图标
    └── screenshot-small.svg # 小图标
```

**agents/openai.yaml 配置：**
```yaml
interface:
  icon_small: "./assets/screenshot-small.svg"   ← 指向 assets
  icon_large: "./assets/screenshot.png"      ← 指向 assets
  brand_color: "#3B82F6"
```

**这里的 assets 用途：**
- 不是给 AI 处理的
- 是给 **UI 界面**显示的
- Claude Code 的 Skill 列表会读取这些图标

---

## 什么时候使用 assets/

### ✅ 适合放 assets/

| 文件类型 | 示例 | 原因 |
|----------|------|------|
| **模板文件** | `.pptx`, `.xlsx`, `.docx` | 二进制或复杂结构，AI 不需要读取 |
| **图片资源** | `.png`, `.jpg`, `.svg` | 二进制，AI 理解不了 |
| **字体文件** | `.ttf`, `.otf`, `.woff` | 二进制，直接使用 |
| **样板代码** | HTML/React 模板 | 作为完整文件复制，不需要理解 |
| **配置文件** | JSON/XML 模板 | 作为模板复制，不需要加载 |
| **UI 资源** | 图标、Logo | 给 UI 界面使用 |

### ❌ 不适合放 assets/

| 文件类型 | 应放哪里 | 原因 |
|----------|----------|------|
| **API 文档** | `references/` | AI 需要阅读 |
| **代码示例** | `references/` 或 SKILL.md | AI 需要理解 |
| **工作流指南** | SKILL.md 或 `references/` | AI 需要学习 |
| **验证脚本** | `scripts/` | AI 需要执行 |

---

## 实战示例：创建带 assets 的 Skill

### 场景：Excel 周报生成器

**需求：**
- 使用公司模板
- 应用品牌颜色
- 插入公司 Logo

**目录结构：**
```
weekly-report/
├── SKILL.md
├── scripts/
│   └── generate_report.py    # 生成脚本
└── assets/
    ├── template.xlsx          # 公司模板
    ├── logo.png             # 公司 Logo
    └── brand-colors.json     # 品牌色值
```

**SKILL.md：**
```markdown
---
name: weekly-report
description: Generate weekly Excel reports using company template and branding.
---

# Weekly Report Generator

Generate formatted weekly reports.

## Workflow

1. Collect weekly data from user
2. Generate report using bundled script:
   ```bash
   python3 scripts/generate_report.py \
     --template assets/template.xlsx \
     --logo assets/logo.png \
     --colors assets/brand-colors.json \
     --output report.xlsx
   ```
3. Output: report.xlsx

## Resources
- assets/template.xlsx: Company report template
- assets/logo.png: Company logo for header
- assets/brand-colors.json: Brand color definitions
```

**scripts/generate_report.py（简化）：**
```python
import shutil
import json
from openpyxl import load_workbook

def generate_report(data, template, logo, colors, output):
    # 从 assets 复制模板
    shutil.copy(template, output)
    wb = load_workbook(output)

    # 读取品牌颜色
    brand_colors = json.loads(Path(colors).read_text())

    # 应用样式
    ws = wb.active
    ws["A1"].value = f"Weekly Report - {data['week']"

    # 插入 logo（如果有对应库）
    # add_logo(ws, logo)

    wb.save(output)
```

---

## 总结

### assets/ 核心要点

1. **不被 AI 读取**：文件不加载到上下文窗口
2. **直接使用**：作为完整文件被复制或引用
3. **节省 Token**：大文件不需要消耗上下文
4. **常见用途**：
   - 模板文件
   - 二进制资源（图片、字体）
   - UI 图标
   - 样板代码

### 记忆口诀

```
scripts/  → AI 会执行它
references/ → AI 会阅读它
assets/    → AI 会复制它
```

### 决策流程

```
这个文件需要...
        │
        ├─ AI 执行？ → scripts/
        ├─ AI 阅读？ → references/
        └─ 直接使用？ → assets/
```
