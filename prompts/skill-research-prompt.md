# Skills 研究提示词模板

使用此提示词可以生成类似 `skill-creator-comparison` 的技能研究报告。

---

## 提示词模板

```
请帮我研究 [技能名称] 相关的 Claude Code Skills，要求如下：

## 研究目标

1. **搜索热门项目**：在 GitHub 上搜索排行榜前三的 [技能名称] 相关 Skills 项目
2. **下载并翻译**：将核心文件（SKILL.md 及 references）翻译成中文
3. **对比分析**：比较各项目的方法论、特点、优缺点
4. **生成报告**：创建标准化的文件夹结构和对比文档

## 输出结构

请在项目中创建以下文件夹结构：

```
[技能名称]-comparison/
├── COMPARISON.md                    # 对比分析主文档
├── [项目1名称]/                     # 第一个项目
│   ├── SKILL_CN.md                  # 中文翻译
│   └── references/                  # 参考文件（如有）
├── [项目2名称]/                     # 第二个项目
│   └── SKILL_CN.md
├── [项目3名称]/                     # 第三个项目
│   └── SKILL_CN.md
└── [项目N名称]/                     # 其他项目（如有）
    └── SKILL_CN.md
```

## COMPARISON.md 必须包含

1. **项目概览表格**
   - 项目名称、Stars、维护者、特点

2. **详细对比**
   - 每个项目的核心特点、方法论、适用场景

3. **核心差异总结表格**
   - 方法论、测试要求、文档长度、独特贡献、目标用户等维度

4. **推荐选择**
   - 不同场景下应该选择哪个项目

5. **文件结构对比**
   - 展示每个项目的目录结构差异

6. **学习建议**
   - 入门路径和实践建议

7. **参考链接**
   - 所有项目的 GitHub 链接

## 翻译规范

1. **保留原始格式**：YAML frontmatter、代码块、Markdown 结构
2. **专业术语**：
   - Skill → 技能
   - SKILL.md → 保持原样
   - Context window → 上下文窗口
   - Progressive disclosure → 渐进式披露
   - TDD (Test-Driven Development) → 测试驱动开发
3. **代码示例**：保持英文，仅翻译注释
4. **链接**：保留原始链接

## 研究方法

1. 使用 WebSearch 搜索 GitHub 上的相关项目
2. 使用 mcp__zread 工具读取仓库结构和文件内容
3. 关注 Stars 数量、维护活跃度、社区反馈
4. 识别每个项目的独特方法论和最佳实践
```

---

## 使用示例

### 示例 1：研究 skill-creator

```
请帮我研究 skill-creator 相关的 Claude Code Skills，要求如下：

## 研究目标

1. 搜索排行榜前三的 skill-creator 项目
2. 下载并翻译核心文件
3. 对比分析各项目的方法论差异
4. 生成 skill-creator-comparison 文件夹
```

### 示例 2：研究 frontend-design

```
请帮我研究 frontend-design 相关的 Claude Code Skills，要求如下：

## 研究目标

1. 搜索 GitHub 上热门的前端设计 Skills
2. 下载并翻译核心文件
3. 对比分析各项目的设计方法论
4. 生成 frontend-design-comparison 文件夹
```

### 示例 3：研究 mcp-builder

```
请帮我研究 mcp-builder 相关的 Claude Code Skills，要求如下：

## 研究目标

1. 搜索 GitHub 上热门的 MCP 服务器构建 Skills
2. 下载并翻译核心文件
3. 对比分析各项目的 MCP 构建方法论
4. 生成 mcp-builder-comparison 文件夹
```

---

## 输出质量检查清单

完成研究后，请确认：

- [ ] 每个项目都有中文翻译的 SKILL_CN.md
- [ ] COMPARISON.md 包含完整的对比表格
- [ ] 识别了每个项目的独特方法论
- [ ] 提供了明确的选择建议
- [ ] 所有 GitHub 链接正确
- [ ] 文件夹结构规范

---

## 常用技能搜索关键词

| 技能类别 | 搜索关键词 |
|----------|-----------|
| 技能创建 | skill-creator, writing-skills |
| 前端设计 | frontend-design, ui-designer |
| 文档处理 | pdf, pptx, docx, markdown |
| 代码审查 | code-review, testing |
| 调试 | debugging, troubleshooting |
| MCP 构建 | mcp-builder, mcp-server |
| GitHub 操作 | github-ops, git-workflow |
| 规划与任务 | planning, brainstorming, superpowers |

---

## 扩展：多技能对比研究

如果需要同时研究多个相关技能：

```
请帮我研究以下 Claude Code Skills，并生成综合对比报告：

1. skill-creator（技能创建）
2. frontend-design（前端设计）
3. mcp-builder（MCP 构建）

要求：
- 每个技能单独创建 [技能名]-comparison 文件夹
- 额外生成 SKILLS-OVERVIEW.md 总结所有技能
- 分析技能之间的协作关系
```

---

**提示词版本**：1.0
**创建日期**：2026-02-21
**适用项目**：jacky-skills-learning
