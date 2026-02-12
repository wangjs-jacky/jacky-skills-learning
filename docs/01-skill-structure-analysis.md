# Claude Code Skills 结构深度分析

> 本文档深入分析 Skills 的核心结构、组件和最佳实践

## 目录

1. [Skill 目录结构](#skill-目录结构)
2. [核心组件解析](#核心组件解析)
3. [三级加载机制](#三级加载机制)
4. [典型案例分析](#典型案例分析)
5. [设计原则](#设计原则)

---

## Skill 目录结构

### 标准结构

```
skill-name/
├── SKILL.md                    # 必需：主文件
├── agents/
│   └── openai.yaml            # 推荐：UI 元数据
├── scripts/                    # 可选：可执行代码
├── references/                 # 可选：参考资料
└── assets/                     # 可选：输出资源
```

### 各组件说明

| 组件 | 必需性 | 用途 | Token 影响 |
|------|---------|------|-----------|
| `SKILL.md` | ✅ 必需 | 主指令文件 | 元数据始终加载，正文触发时加载 |
| `agents/openai.yaml` | 🟡 推荐 | UI 显示配置 | 不加载到 AI 上下文 |
| `scripts/` | ⚪ 可选 | 可执行代码 | 执行时不加载到上下文 |
| `references/` | ⚪ 可选 | 参考文档 | 按需加载 |
| `assets/` | ⚪ 可选 | 输出资源 | 不加载到上下文 |

---

## 核心组件解析

### 1. SKILL.md（必需）

#### Frontmatter（元数据）

```yaml
---
name: skill-name              # 必需：技能标识符（小写、连字符、<64字符）
description: Use when...      # 必需：触发说明（包含 WHAT + WHEN）
metadata:
  short-description: ...       # 可选：简短描述（25-64字符）
---
```

**设计要点：**
- `description` 是 AI 决定何时使用 Skill 的**唯一依据**
- 必须包含：
  - **WHAT**：Skill 能做什么
  - **WHEN**：什么场景下触发

#### Body（正文内容）

```markdown
# Skill Title

## Quick Start / Overview
[核心内容，简洁明了]

## Workflow / Tasks
[具体步骤或任务分类]

## Examples
[具体示例]

## Resources
[指向 scripts/references/assets 的说明]
```

---

### 2. agents/openai.yaml（推荐）

**用途**：UI 配置，不影响 AI 行为

```yaml
interface:
  display_name: "用户友好名称"
  short_description: "简短描述（25-64字符）"
  icon_small: "./assets/icon-small.png"
  icon_large: "./assets/logo.svg"
  brand_color: "#3B82F6"
  default_prompt: "使用 $skill-name 来..."

dependencies:
  tools:
    - type: "mcp"
      value: "github"
      description: "GitHub MCP 服务器"
      transport: "streamable_http"
      url: "https://api.githubcopilot.com/mcp/"

policy:
  allow_implicit_invocation: true
```

---

### 3. scripts/（可选）

**用途**：可执行代码，无需加载到上下文即可运行

**适用场景：**
- 需要确定性可靠性的操作
- 重复性高的任务
- 不需要 AI 理解内部逻辑的工具

**示例：**
```
scripts/
├── take_screenshot.py          # 586行截图脚本
├── ensure_macos_permissions.sh # 权限检查脚本
└── validate.py               # 验证脚本
```

**优势：**
- ✅ Token 高效（不占用上下文）
- ✅ 结果确定性
- ✅ 可独立执行

---

### 4. references/（可选）

**用途**：按需加载的参考文档

**适用场景：**
- API 文档
- 数据库 Schema
- 公司政策
- 详细工作流指南

**示例结构：**
```
references/
├── api_docs.md           # API 参考
├── schema.md            # 数据库结构
├── examples/
│   └── openpyxl/
│       └── create_basic_spreadsheet.py
└── policies.md          # 政策文档
```

**关键原则：**
- 信息应在 SKILL.md 或 references 中**唯一存在**，避免重复
- 大文件（>10k 词）应在 SKILL.md 中包含 grep 搜索模式

---

### 5. assets/（可选）

**用途**：输出中使用的文件，不加载到上下文

**适用场景：**
- 模板文件（PPT、Word、HTML）
- 图片（Logo、图标）
- 字体文件
- 样板代码

**示例：**
```
assets/
├── logo.png
├── template.pptx
├── brand-font.ttf
└── frontend-template/
```

---

## 三级加载机制

```
┌─────────────────────────────────────────────────────────┐
│                  AI Context Window                   │
├─────────────────────────────────────────────────────────┤
│  Level 1: Metadata (~100词)                      │
│  ├─ name                                          │
│  └─ description  [始终加载]                        │
├─────────────────────────────────────────────────────────┤
│  Level 2: SKILL.md Body (<5k词)                 │
│  [Skill 触发时加载]                              │
├─────────────────────────────────────────────────────────┤
│  Level 3: Bundled Resources (无限制)               │
│  ├─ scripts/     [执行但不加载到上下文]              │
│  ├─ references/  [按需加载]                       │
│  └─ assets/     [不加载到上下文]                  │
└─────────────────────────────────────────────────────────┘
```

**渐进式披露原则：**
- SKILL.md 应保持在 **500 行以内**
- 详细内容拆分到独立文件
- 从 SKILL.md 引用并清晰说明何时读取

---

## 典型案例分析

### 案例 1：gh-address-comments（极简型）

**路径**：`~/.codex/vendor_imports/skills/skills/.curated/gh-address-comments/`

**特点**：
- 仅 **27 行**
- 3 步清晰工作流
- 无额外资源

**结构：**
```markdown
---
name: gh-address-comments
description: Help address review/issue comments on GitHub PR...
---

# PR Comment Handler

Prereq: ensure `gh` is authenticated...

## 1) Inspect comments
- Run scripts/fetch_comments.py

## 2) Ask the user
- Number all review threads
- Ask user which to address

## 3) Apply fixes
- Apply fixes for selected comments
```

**亮点**：
- ✅ 前置条件检查（Prereq）
- ✅ 明确的用户交互引导（"Ask the user"）
- ✅ 简洁直接

---

### 案例 2：spreadsheet（完整型）

**路径**：`~/.codex/vendor_imports/skills/skills/.curated/spreadsheet/`

**特点**：
- **123 行**完整指南
- 包含 `references/examples/`
- 多场景覆盖（创建、编辑、分析、可视化）

**结构分析：**

| 部分 | 内容 | 行数 |
|------|------|------|
| When to use | 使用场景 | 4 行 |
| Workflow | 工作流程 | 6 行 |
| Temp and output | 文件路径规范 | 3 行 |
| Primary tooling | 工具选择 | 4 行 |
| Rendering | 渲染方法 | 5 行 |
| Dependencies | 依赖安装 | 29 行 |
| Formula req. | 公式要求 | 7 行 |
| Formatting req. | 格式规范 | 25 行 |
| Finance req. | 金融特定规则 | 4 行 |
| IB layouts | 投行布局 | 6 行 |

**references/examples/ 内容：**
```
references/examples/openpyxl/
├── create_basic_spreadsheet.py        # 基础创建
├── create_spreadsheet_with_styling.py  # 样式创建
├── read_existing_spreadsheet.py       # 读取操作
└── styling_spreadsheet.py            # 样式处理
```

---

### 案例 3：screenshot（工具集成型）

**路径**：`~/.codex/vendor_imports/skills/skills/.curated/screenshot/`

**特点**：
- **268 行** SKILL.md
- **586 行** Python 脚本
- 跨平台支持（macOS/Linux/Windows）

**scripts/ 结构：**
```
scripts/
├── take_screenshot.py         # 主脚本（586行）
└── ensure_macos_permissions.sh # 权限预检查
```

**核心设计模式：**

1. **保存位置规则**（优先级明确）
   ```
   1) 用户指定路径 → 保存到指定位置
   2) 用户要求截图但无路径 → 保存到系统默认位置
   3) AI 自检需求 → 保存到临时目录
   ```

2. **权限预检查**（减少重复提示）
   ```bash
   bash scripts/ensure_macos_permissions.sh && \
   python3 scripts/take_screenshot.py --app "Codex"
   ```

3. **错误处理**（详细的故障排除指南）

---

## 设计原则

### 1. 简洁至上

**核心假设**：AI 已经很聪明

**挑战每个信息点：**
- "AI 真的需要这个解释吗？"
- "我能假设 AI 已经知道这个吗？"
- "这段内容值得花这些 token 吗？"

### 2. 自由度匹配

根据任务脆弱性匹配具体程度：

| 自由度 | 适用场景 | 示例 |
|--------|---------|------|
| **高**（文本指令） | 多种有效方法、上下文相关 | 代码审查指南 |
| **中**（伪代码/模板） | 有首选模式但可变通 | 报告生成 |
| **低**（特定脚本） | 易错操作、一致性关键 | 数据库迁移 |

### 3. 渐进式披露

**拆分决策：**
```
┌─────────────────────────────────────┐
│  SKILL.md 超过 500 行？         │
└─────────────────────────────────────┘
           │
           ▼
    ┌─────────────────┐
    │ 拆分到独立文件  │
    └─────────────────┘
           │
           ▼
┌─────────────────────────────────────┐
│ 在 SKILL.md 中引用并说明何时读取  │
└─────────────────────────────────────┘
```

### 4. 避免的内容

**不要在 Skill 中包含：**
- ❌ README.md
- ❌ INSTALLATION_GUIDE.md
- ❌ QUICK_REFERENCE.md
- ❌ CHANGELOG.md

**原则**：Skill 只应包含 AI 完成工作所需的信息

---

## 总结：Skill 结构检查清单

### 核心质量
- [ ] `description` 具体且包含关键术语
- [ ] `description` 包含 WHAT 和 WHEN
- [ ] 第三人称撰写
- [ ] SKILL.md 正文 < 500 行
- [ ] 术语一致
- [ ] 示例具体而非抽象

### 结构
- [ ] 文件引用仅一级深度
- [ ] 适当使用渐进式披露
- [ ] 工作流步骤清晰
- [ ] 无时效性信息

### 资源文件
- [ ] scripts 解决问题而非推诿
- [ ] 所需包已文档化
- [ ] 错误处理明确且有帮助
- [ ] 无 Windows 风格路径
