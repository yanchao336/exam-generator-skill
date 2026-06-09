---
name: exam-generator
description: 通用试卷生成器。分析输入材料提取知识点，经用户确认范围/题型/分值后，生成 A卷 + 参考答案，输出 Markdown + 可选 DOCX。
version: 1.0.0
author: Wang Yanchao
tags: [exam, education, chinese, docx, markdown]
---

# 试卷生成器 (Exam Generator)

通用试卷生成器。给定输入材料（代码文件、文档、笔记等），自动提取知识点，经用户确认后生成完整试卷 + 参考答案。

## 功能特点

- **材料驱动**：从任意代码/文档文件中提取知识点，不捏造
- **范围筛选**：用户可选择/排除考试主题（如排除未讲授章节）
- **7种题型**：单选、填空、判断、简答、问答、综合案例、编程
- **题目审核**：逐题呈现供用户确认，支持替换/删除/修改
- **均匀覆盖**：知识点→题目自动均匀映射，不偏科
- **双格式输出**：Markdown + 可选 DOCX（含完整排版模板）

## 使用方法

在 Claude Code 中输入 `/exam-generator` 或说"生成试卷"、"出卷"、"命题"。

## 工作流程

```
Phase 1: 扫描材料 → 提取知识点 → 呈现摘要
Phase 2: 考试范围筛选 → 题型选择 → 分值配置 → 输出选项
Phase 3: 题目生成（知识点均匀映射）
Phase 3.5: 逐题审核（支持替换/删除/修改）
Phase 4: 参考答案（含解析+评分标准）
Phase 5: 输出 Markdown + 可选 DOCX
```

## DOCX 输出

内置完整排版模板：
- A4 页面，宋体/黑体/楷体/Consolas 字体
- 代码灰色背景块、分值蓝色表头
- 答案文档红字 + "内部使用，请勿外传"警示
- 页眉页脚自动生成

## 安装

```bash
# 方法1：手动安装
mkdir -p ~/.claude/skills/exam-generator
cp SKILL.md ~/.claude/skills/exam-generator/SKILL.md

# 方法2：git clone
git clone https://github.com/aeroant336/exam-generator-skill.git
mkdir -p ~/.claude/skills/exam-generator
cp exam-generator-skill/SKILL.md ~/.claude/skills/exam-generator/SKILL.md
```

## 适用场景

- 高校课程期中/期末考试出卷
- 培训机构测试题生成
- 编程课程上机考试命题
- 任何需要从教学材料中系统化出题的场景

## 要求

- Claude Code CLI
- DOCX 输出需要项目目录安装 `docx` npm 包：`npm install docx`

## License

MIT
