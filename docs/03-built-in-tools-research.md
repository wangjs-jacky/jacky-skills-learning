# Claude Code 内置工具使用研究

> 研究 AskUserQuestion、Skill、EnterPlanMode 等内置工具在 Skills 中的应用

## 目录

1. [内置工具概览](#内置工具概览)
2. [交互式工具](#交互式工具)
3. [Skill 工具](#skill-工具)
4. [规划工具](#规划工具)
5. [在 Skill 中的应用模式](#在-skill-中的应用模式)

---

## 内置工具概览

### 核心内置工具列表

| 工具 | 用途 | 常见场景 |
|------|------|---------|
| **AskUserQuestion** | 向用户提问并获取结构化回答 | 需要用户决策、偏好选择 |
| **Skill** | 调用其他 Skill | 技能链式调用 |
| **EnterPlanMode** | 进入规划模式 | 复杂实现任务 |
| **TaskCreate** | 创建任务 | 跟踪进度 |
| **TaskUpdate** | 更新任务状态 | 进度管理 |
| **TaskList** | 列出所有任务 | 查看进度 |

---

## 交互式工具

### AskUserQuestion

#### 工具签名

```
AskUserQuestion(questions: array, metadata?: object)
```

#### 参数结构

```javascript
{
  questions: [
    {
      question: "具体问题文本？",
      header: "短标签（最多12字符）",
      options: [
        { label: "选项1", description: "详细说明" },
        { label: "选项2", description: "详细说明" }
      ],
      multiSelect: false  // true允许多选
    }
  ]
}
```

#### 使用场景

| 场景 | 示例问题 |
|------|----------|
| **选择存储位置** | "这个 Skill 应该存储在哪里？" |
| **确认操作** | "确认执行此操作？" |
| **选择实现方式** | "使用哪个库处理 PDF？" |
| **多选项配置** | "需要哪些功能？" |

#### 在 Skill 中的引导方式

**方式 1：直接描述（AI 自动决策）**

```markdown
## Workflow

1. Analyze the user's request
2. **Ask the user** which format they prefer:
   - JSON output
   - Markdown table
   - Excel file
3. Process and deliver in chosen format
```

→ AI 会自动使用 `AskUserQuestion` 实现

**方式 2：明确步骤**

```markdown
## Configuration

Before generating output, ask the user:

1. **Output format**: JSON, CSV, or Excel?
2. **Include timestamps**: Yes or No?
3. **Sort order**: Newest first or Oldest first?
```

**方式 3：条件分支**

```markdown
## Decision Tree

1. Determine if authentication is needed
2. If credentials not provided:
   - Ask user for:
     - API key
     - Environment (prod/staging)
   - Wait for user input
3. Proceed with authentication
```

#### 实际 Skill 示例

**来自 create-skill Skill：**

```markdown
### Gathering Additional Information

If you need clarification, use AskQuestion tool when available:

Example AskQuestion usage:
- "Where should this skill be stored?" with options:
  - ["Personal (~/.cursor/skills/)", "Project (.cursor/skills/)"]
- "Should this skill include executable scripts?" with options:
  - ["Yes", "No"]

If AskQuestion tool is not available, ask these questions conversationally.
```

**来自 gh-address-comments Skill：**

```markdown
## 2) Ask the user for clarification
- Number all the review threads and comments
- Provide a short summary of what would be required to apply a fix
- Ask the user which numbered comments should be addressed
```

#### 最佳实践

1. **提供默认选项**
   ```markdown
   Ask user for preference (default: JSON)
   ```

2. **限制选项数量**
   - 2-4 个选项最佳
   - 避免选项过多

3. **提供清晰描述**
   - Label 简短（1-5词）
   - Description 解释含义

4. **处理不可用情况**
   ```markdown
   If AskUserQuestion is not available, ask conversationally.
   ```

---

## Skill 工具

### Skill 调用

#### 工具签名

```
Skill(skill: string, args?: string)
```

#### 使用场景

| 场景 | 示例 |
|------|------|
| **技能链** | Skill A 完成后调用 Skill B |
| **委托给专家** | 让专门 Skill 处理子任务 |
| **组合能力** | 多个 Skill 协同工作 |

#### 在 Skill 中的使用模式

**模式 1：显式委托**

```markdown
## Code Review Workflow

1. First, use **code-review-expert** skill to analyze changes
2. Then, use **security-best-practices** to check for vulnerabilities
3. Generate combined report
```

**模式 2：条件调用**

```markdown
## File Processing

Determine file type:
- `.pdf` → Use **pdf** skill
- `.xlsx` → Use **spreadsheet** skill
- `.docx` → Use **doc** skill
```

**模式 3：辅助技能**

```markdown
## Report Generation

1. Analyze data
2. Use **excel-formatter** to create spreadsheet
3. Use **email-drafter** to compose notification email
```

#### 注意事项

⚠️ **避免循环调用**：Skill A 不应调用可能调用回 A 的 Skill

---

## 规划工具

### EnterPlanMode

#### 工具签名

```
EnterPlanMode()
```

#### 使用场景

何时使用 EnterPlanMode：

| ✅ 应该使用 | ❌ 不应使用 |
|-------------|-------------|
| 新功能实现 | 简单 Bug 修复 |
| 多种有效方法 | 单行代码修改 |
| 需要架构决策 | 纯研究任务 |
| 多文件修改（>2-3） | 读取文件 |
| 不清楚需求 | 探索代码库 |

#### 在 Skill 中的引导方式

```markdown
## Implementation Guide

For feature development tasks:
1. First, understand requirements
2. Enter plan mode to design approach
3. Get user approval
4. Implement the plan

For simple fixes:
- Apply the fix directly without planning
```

### Task 工具族

#### TaskCreate

创建新任务：

```markdown
## Complex Task Tracking

When working on multi-step tasks:

1. Create tasks using TaskCreate
2. Mark as in_progress when starting
3. Mark as completed when done
4. Call TaskList to see pending work
```

#### 任务状态管理

```markdown
## Task Status

| 状态 | 说明 |
|------|------|
| pending | 待处理 |
| in_progress | 进行中 |
| completed | 已完成 |
| deleted | 已删除 |

When starting work:
- Set status to in_progress

When finishing work:
- Only set to completed if fully done
- Keep as in_progress if errors occur
```

---

## 在 Skill 中的应用模式

### 模式 1：决策点引导

```markdown
## Workflow

### Step 1: Determine Scope

Ask user about task scope:
- [ ] Single file change
- [ ] Multi-file refactor
- [ ] New feature implementation

### Step 2: Route Based on Scope

**Single file?** → Apply fix directly

**Multi-file?** → Use TaskCreate to break into steps

**New feature?** → EnterPlanMode first

### Step 3: Execute
Follow the chosen path and complete the work
```

### 模式 2：条件工具使用

```markdown
## Tool Selection

### When AskUserQuestion is Available

Use structured questions for:
- Format selection (JSON/CSV/Excel)
- Confirmation (Yes/No)
- Multi-option features

### When AskUserQuestion is Unavailable

Fall back to conversational:
- "Which format would you prefer: JSON, CSV, or Excel?"
- "Confirm before proceeding?"
```

### 模式 3：技能组合

```markdown
## Multi-Skill Workflow

This skill orchestrates multiple specialized skills:

### Phase 1: Analysis
- Use **code-analyzer** to understand codebase

### Phase 2: Planning
- Use **plan** skill to create implementation plan

### Phase 3: Implementation
- Use **feature-dev** skill for development

### Phase 4: Review
- Use **code-review** skill for quality check
```

### 模式 4：任务跟踪

```markdown
## Task Management

For complex operations, track progress:

### Create Tasks

Before starting:
1. Identify all required steps
2. Create tasks with TaskCreate
3. Set up dependencies (blocks/blockedBy)

### Execute Sequentially

For each task:
1. Set status to in_progress
2. Complete the work
3. Set status to completed
4. Move to next available task

### Track with TaskList

Run TaskList after each completion to:
- See remaining tasks
- Check for newly unblocked work
- Verify progress
```

---

## 实战示例

### 示例 1：需要用户选择的 Skill

```markdown
---
name: data-exporter
description: Export data in various formats. Use when user asks to export, save, or convert data to files.
---

# Data Exporter

Export data to user's preferred format.

## Workflow

1. **Ask user for format preference**:
   - JSON (structured, machine-readable)
   - CSV (spreadsheet-compatible)
   - Excel (with formatting and charts)
   - Markdown (human-readable table)

2. **Ask about additional options**:
   - Include timestamps?
   - Sort order?
   - Filter conditions?

3. Process and export to chosen format

4. Report output file location
```

### 示例 2：调用其他 Skill 的 Skill

```markdown
---
name: report-generator
description: Generate comprehensive reports by coordinating analysis and formatting skills.
---

# Report Generator

Create professional reports using specialized skills.

## Report Types

### Code Quality Report

1. Use **code-review-expert** to analyze code
2. Use **security-best-practices** for security check
3. Combine findings into unified report

### Performance Report

1. Use **performance-analyzer** to collect metrics
2. Use **spreadsheet** skill to create charts
3. Generate PDF with **pdf** skill
```

### 示例 3：复杂任务 Skill

```markdown
---
name: feature-builder
description: Guide complex feature development from planning to implementation.
---

# Feature Builder

Complete feature development workflow.

## Phase 1: Requirements

1. Understand feature requirements
2. **Ask user clarifying questions**:
   - Target platforms (web/mobile/both)
   - Performance requirements
   - Integration points

## Phase 2: Planning

For features involving:
- Multiple files (>2-3)
- Architecture decisions
- New patterns

→ **EnterPlanMode** to design approach

For simple fixes:
- Proceed directly to implementation

## Phase 3: Implementation

1. Create task list with TaskCreate
2. Work through tasks sequentially
3. Use TaskList to track progress
4. Mark tasks as completed

## Phase 4: Validation

1. Run tests
2. Use **code-review** skill
3. Address any issues found
```

---

## 内置工具总结

### 工具选择决策树

```
需要与用户交互？
│
├─ 是 → 结构化选择？
│   ├─ 是 → AskUserQuestion
│   └─ 否 → 对话式询问
│
└─ 否 → 需要其他 Skill？
    ├─ 是 → Skill 工具
    └─ 否 → 复杂实现？
        ├─ 是 → EnterPlanMode
        └─ 否 → 直接执行
```

### 最佳实践清单

- [ ] 在 Skill 中描述**何时**使用工具，而非**如何**
- [ ] 为工具不可用提供后备方案
- [ ] 使用自然语言引导，让 AI 决策
- [ ] 避免 Skill 之间的循环调用
- [ ] 复杂任务使用任务跟踪
- [ ] 明确区分规划型 vs 直接执行型任务
