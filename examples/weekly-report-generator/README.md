# Weekly Report Generator Skill Example2

> 这是一个完整的 Skill 示例，展示如何使用 `assets/` 目录

## 目录结构

```
weekly-report-generator/
├── SKILL.md                              # 主文件
├── assets/
│   └── weekly-report-template.md          # 模板文件（不加载到上下文）
└── examples/
    └── sample-report-week-01.md          # 填充示例
```

## assets/ 的作用

### 模板文件（weekly-report-template.md）

这个文件是**周报的模板结构**，包含：
- 占位符：`{WEEK_NUMBER}`, `{AUTHOR_NAME}` 等
- Markdown 格式结构
- 预定义的章节和表格

**为什么放 assets/？**
- ✅ 文件较大（~80 行），不需要加载到 AI 上下文
- ✅ 作为**完整文件**被复制到输出位置
- ✅ AI 不需要理解每一行，只需要填充占位符

### AI 如何使用这个模板

```
用户："生成第 5 周周报"
        │
        ▼
┌─────────────────────────────────────────┐
│ AI 读取 SKILL.md 了解工作流    │
│                                 │
│ 知道要：                           │
│ 1. 询问用户信息                   │
│ 2. 复制 assets/xxx.md            │ ← 从 assets 复制
│ 3. 替换占位符                   │ ← 不读取内容，只是操作
│ 4. 输出到 output/               │
└─────────────────────────────────────────┘
```

**关键点：**
- AI **不读取**模板的详细内容
- AI 将模板视为**黑盒文件**，执行复制和替换操作
- 节省 token（模板的 80 行不进入上下文）

## 与 references/ 的对比

如果放在 `references/`：
```
references/
└── weekly-report-template.md

结果：AI 会读取整个模板内容到上下文
→ 消耗 ~80 行的 token
→ 每次使用都重新读取
```

如果放在 `assets/`：
```
assets/
└── weekly-report-template.md

结果：AI 不读取内容，直接复制文件
→ 消耗 0 token（仅复制操作）
→ 模板再大也不影响上下文
```

## 实际使用流程

### 1. AI 触发 Skill

```
用户："帮我写个周报，这周完成了用户认证功能"
        ↓
AI 加载 SKILL.md（25 行，约 500 词）
        ↓
AI 按照工作流执行
```

### 2. AI 询问信息

```
AI 会问：
1. Which week?
2. What was completed?
3. Any blockers?
```

### 3. AI 复制并填充模板

**Python 代码（AI 生成）：**

```python
from pathlib import Path
import shutil

# 复制模板（从 assets）
template = Path("assets/weekly-report-template.md")
output = Path("output/weekly-report-week-05.md")

# 读取模板内容
content = template.read_text()

# 替换占位符
content = content.replace("{WEEK_NUMBER}", "05")
content = content.replace("{AUTHOR_NAME}", "Jacky")
content = content.replace("{START_DATE}", "Feb 3")
content = content.replace("{END_DATE}", "Feb 7, 2025")
content = content.replace("{REPORT_DATE}", "February 7, 2025")

# 填充完成的工作项
completed_section = """- **[AUTH-001] 用户认证**: 完成了登录/登出功能...
- **[UI-001] 首页优化**: 提升加载速度 30%...
"""

content = content.replace("<!-- Work items finished this week -->", completed_section)

# 写入输出
output.parent.mkdir(parents=True, exist_ok=True)
output.write_text(content)

print(f"Report generated: {output}")
```

### 4. 用户得到结果

```markdown
# Weekly Report - Week 05

**Period**: Feb 3 - Feb 7, 2025
**Author**: Jacky
...

## Completed ✅

- **[AUTH-001] 用户认证**: 完成了登录/登出功能...
- **[UI-001] 首页优化**: 提升加载速度 30%...
```

## 其他 assets 使用场景

### 场景 1：多个模板

```
assets/
├── weekly-report-template.md      # 周报模板
├── monthly-report-template.md     # 月报模板
└── quarterly-review-template.md   # 季度回顾模板
```

### 场景 2：配置文件

```
assets/
└── report-config.json
{
  "defaultAuthor": "Jacky",
  "companyName": "ACME Corp",
  "timezone": "UTC+8"
}
```

AI 使用：读取配置并应用到报告中

### 场景 3：品牌资源

```
assets/
├── logo.png              # 公司 Logo
├── brand-colors.json     # 品牌颜色
└── signature.txt         # 邮件签名
```

## 总结

### assets/ 最佳实践

| 场景 | 示例文件 | 原因 |
|------|----------|------|
| **模板** | `.md`, `.xlsx`, `.pptx` | 完整复制，不需要理解 |
| **配置** | `.json`, `.yaml` | 作为数据读取，不消耗理解 token |
| **二进制资源** | `.png`, `.ttf`, `.pdf` | AI 无法理解 |
| **样板代码** | 完整的代码模板 | 作为起点，不需要 AI 重新生成 |

### 决策树

```
这个文件需要 AI...
        │
        ├─ 理解其内容？ → references/
        ├─ 执行它？       → scripts/
        └─ 直接复制使用？  → assets/
```

### 记忆公式

```
scripts/    → 可执行的代码
references/ → 需要阅读的知识
assets/     → 直接使用的资源
```
