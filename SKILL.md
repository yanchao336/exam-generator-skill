---
name: exam-generator
description: 通用试卷生成器。分析输入材料提取知识点，经用户确认范围/题型/分值后，生成 A卷 + 参考答案，输出 Markdown + 可选 DOCX。
---

# 试卷生成器 (Exam Generator)

## 概述

给定**输入材料**（代码文件、文档、笔记等），本 skill 执行以下流程：

1. **扫描材料** → 提取知识点与主题
2. **用户确认范围** → 选择包含/排除的主题
3. **用户配置题型** → 选择题型、题量、分值分布
4. **生成题目** → 逐题呈现供用户审核
5. **生成答案** → 含详细解析与评分标准
6. **输出文件** → Markdown + 可选 DOCX

---

## Phase 1: 材料分析与知识点提取

### 1.1 定位材料

- 优先使用用户指定的路径（文件夹或文件列表）
- 若未指定，扫描当前项目目录下的代码/文档文件
- 支持的文件类型：`.py`, `.ipynb`, `.md`, `.txt`, `.csv`(仅结构参考)

### 1.2 扫描与提取

读取所有文件，识别以下要素：

| 要素 | 说明 | 示例 |
|------|------|------|
| 核心概念 | 函数、方法、类、API、公式 | `pd.merge()`, `fillna()` |
| 代码模式 | 常见操作、参数组合、典型用法 | `df.loc[bv, 'col']` 条件赋值 |
| 易混对比 | A vs B 的区别 | `loc` vs `iloc`, `cut` vs `qcut` |
| 操作流程 | 多步骤过程、分析序列 | 数据清洗→分组→聚合 |
| 常见错误 | 学生易犯的语法/逻辑错误 | `df['a','b']` vs `df[['a','b']]` |

### 1.3 呈现知识摘要

输出格式：

```
## 提取的知识点

### 主题1: [主题名]
- 知识点1.1: [描述] (来源: file.py:行号)
- 知识点1.2: [描述]
- 易混点: A vs B

### 主题2: [主题名]
...
```

等待用户确认后再进入 Phase 2。

---

## Phase 2: 考试范围与配置（必须交互，不可跳过）

### 2.1 考试范围筛选（AskUserQuestion）

列出 Phase 1 提取的所有主题，让用户**多选**要纳入考试的范围：

```
问题: "请选择本次考试涵盖的主题范围（可多选，未选的主题不会出题）"
header: "考试范围"
multiSelect: true
选项: 每个主题一个选项
```

**此步骤是关键的**：用户可能需要排除某些主题（如尚未讲授的章节）。

### 2.2 题型选择（AskUserQuestion, multiSelect）

| # | 题型 | 说明 | 建议题量 |
|---|------|------|---------|
| 1 | 单选题 | 4选项，1个正确答案 | 10-20题 |
| 2 | 填空题 | 代码补全，`____(N)____`占位 | 1-3题(3-6空) |
| 3 | 判断题 | 对/错判断，错误需改正 | 5-10题 |
| 4 | 简答题 | 概念/流程简述 | 2-5题 |
| 5 | 问答题 | 长篇论述，多角度展开 | 1-3题 |
| 6 | 综合案例题 | 多步骤案例，子问题递进 | 1题(3-5小问) |
| 7 | 编程题 | 编写完整代码解决问题 | 1-3题 |

```
问题: "请选择要包含的题型（可多选）"
header: "题型选择"
multiSelect: true
选项: "1. 单选题", "2. 填空题", ... "7. 编程题"
```

### 2.3 分值配置（AskUserQuestion）

根据用户选择的题型，提供 2-3 个预设分值方案：

```
问题: "请确认各题型的题量和分值分布（总计100分）"
选项:
  - 方案A: [具体分布，总和=100]
  - 方案B: [具体分布，总和=100]
  - 方案C: [具体分布，总和=100]
```

每个方案必须明确列出：题型 × 题量 × 每题分值 = 小计，确保合计 = 100分。

### 2.4 输出选项（AskUserQuestion）

确认以下选项：
- **输出格式**: Markdown / Markdown+DOCX（multiSelect）
- **难度**: 基础 / 中等 / 混合（singleSelect）
- **试卷名称**: 预设2-3个选项 + 用户可自定义

### 2.5 最终确认

展示完整配置摘要，等待用户输入"确认"：

```
=== 试卷配置确认 ===
考试范围: [已选主题列表]
试卷名称: [名称]
题型:
  一、单选题: X题 × Y分 = Z分
  二、填空题: X题(Y空) × Y分 = Z分
  ...
总分: 100分
输出: Markdown [+ DOCX]
难度: [级别]
====================
输入"确认"开始生成。
```

---

## Phase 3: 题目生成

### 3.1 知识点→题目均匀映射算法

**核心规则**：题目必须均匀覆盖所有已选主题，避免集中在少数主题。

计算每个主题应分配的题目数：

```
每个主题的题目数 = round(总题数 × 该主题知识点数 / 所有主题知识点总数)
```

若有余数，按知识点数量从多到少依次分配+1，直到凑齐总题数。

**单选题特殊规则**：
- 每个已选主题至少1题
- 主题内知识点多时可分配2-3题
- 正确答案位置必须随机分布（A/B/C/D 均匀出现），不能全部集中在某一选项

### 3.2 通用出题规则

- 题目**必须使用中文**
- 每道题必须映射到至少一个提取的知识点
- 干扰项必须合理，反映常见错误，不能是明显荒谬的选项
- 题目中的代码必须语法正确
- 同一题型内难度递进：先易后难

### 3.3 各题型格式规范

#### 单选题

```markdown
**N.** [题干，含代码用反引号]

A. [选项A]
B. [选项B]
C. [选项C]
D. [选项D]
```

规则：
- 恰好1个正确答案
- 正确答案在A/B/C/D中均匀分布
- 选项长度和风格应相近
- 必须包含代码行为预测类题目（给出代码问输出）

#### 填空题

```python
df_clean = df.____(1)____(axis=1, how='all')
df_filled = df_clean.____(2)____(value=df_clean.mean())
```

规则：
- 每空有且仅有1个无歧义的正确答案
- 可接受的替代答案须在参考答案中注明
- 相关空位分组为子题

#### 判断题

```markdown
**N.** [陈述]
```

答案：正确/错误，错误时需给出1句改正说明。

#### 简答题

```markdown
**N.** [要求解释概念/流程的问题] (X分)
```

答案：2-4句预期答案 + 评分拆分。

#### 问答题

```markdown
**N.** [开放式问题] (X分)

请从以下角度展开论述：
- 角度1
- 角度2
```

答案：每个角度的关键要点 + 评分标准（如"观点明确有例证5-6分，基本正确3-4分"）。

#### 综合案例题

```markdown
**背景:** [场景描述与数据上下文]

**(1) [步骤1]** (X分) — 请写出代码：
**(2) [步骤2]** (X分) — 请写出代码：
```

规则：
- 子问题之间有递进依赖关系
- 代码子问题提供 `# 请写出代码` 占位
- 答案须包含完整可运行代码与评分说明

#### 编程题

```markdown
**N.** [问题描述，含输入输出规格] (X分)

请编写完整代码实现上述功能。
```

---

## Phase 3.5: 题目审核（必须交互，不可跳过）

**关键规则**：Phase 3 出完所有题目后、写入任何文件之前，**必须**逐题呈现给用户审核。

### 呈现格式

```
=== 题目审核 ===

## 一、单选题（20题）
1. [题目文本]
   A. ...  B. ...  C. ...  D. ...
   [答案: B | 知识域: 数据创建]

2. ...

## 二、填空题（2题4空）
...

（所有题型逐一列出）
```

每题必须显示：
- 完整题干（单选题含选项）
- 预期正确答案
- 对应的知识域

### 用户操作指引

> 请审核以上题目。你可以：
> - 输入 **'确认'** — 全部通过
> - 输入 **'第N题换成XXX'** — 替换
> - 输入 **'第N题删除'** — 删除
> - 输入 **'第N题改成XXX'** — 修改题干或选项
> - 输入 **'第N题答案改成X'** — 修改正确答案
>
> 可以一次输入多条修改指令，用换行分隔。

### 修改循环

应用所有修改后，仅展示变更的题目。再次请用户确认（"确认"或"继续修改"）。循环直到用户说"确认"。

**注意**：修改后须检查单选题正确答案位置的随机性，确保不会全部集中在某一选项。

---

## Phase 4: 参考答案生成

对每道题生成：

1. **正确答案** — 清晰标注
2. **解析** — 为什么该答案正确
3. **评分标准** — 分数如何分配
4. **常见错误**（可选）— 错误选项反映的问题

答案文档格式：

```markdown
# [试卷名称] — 参考答案与评分标准

## 一、单选题（每题X分，共X分）

| 题号 | 1 | 2 | 3 | ... |
|------|---|---|---|-----|
| 答案 | C | B | A | ... |

**【详细解析】**
1. 答案：C。解析：...
2. 答案：B。解析：...
...

## 二、填空题（每空X分，共X分）
...

## 评分汇总表
| 题型 | 题量 | 分值 | 满分 |
|------|------|------|------|
| ... | ... | ... | ... |
| **合计** | | | **100分** |
```

---

## Phase 5: 文件输出

### Markdown 输出（始终生成）

1. `[试卷名称].md` — 完整试卷
2. `[试卷名称]_参考答案.md` — 参考答案

### DOCX 输出（可选）

用户选择 DOCX 时，生成 Node.js 脚本并执行。脚本基于以下固化模板。

#### 前置条件

项目目录下须已安装 `docx` npm 包：`npm install docx`

#### 字体配置

```js
const FONT_BODY = { ascii: "Times New Roman", eastAsia: "宋体", hAnsi: "Times New Roman", cs: "Times New Roman" };
const FONT_HEI  = { ascii: "Arial", eastAsia: "黑体", hAnsi: "Arial", cs: "Arial" };
const FONT_CODE = { ascii: "Consolas", eastAsia: "宋体", hAnsi: "Consolas", cs: "Consolas" };
const FONT_KAI  = { ascii: "Times New Roman", eastAsia: "楷体", hAnsi: "Times New Roman", cs: "Times New Roman" };
```

#### 页面设置

- 尺寸：A4 (11906×16838 DXA)
- 边距：top/right/bottom=1134, left=1440

#### 排版规范

| 元素 | 字体 | 字号(size) | 对齐 | 其他 |
|------|------|-----------|------|------|
| 正文 | 宋体 | 24(小四) | 两端对齐 | — |
| 大题标题 | 黑体 | 28(四号) | 左对齐 | 加粗 |
| 试卷标题 | 黑体 | 36 | 居中 | 加粗 |
| 副标题 | 楷体 | 24 | 居中 | — |
| 代码行 | Consolas | 20 | 左缩进360 | 灰色背景 #F0F0F0 |
| 分值表头 | 黑体 | 22 | 居中 | 蓝色背景 #D9E2F3 |
| 页眉 | 楷体 | 18 | 居中 | 灰色 #666666 |
| 页脚页码 | 宋体 | 18 | 居中 | — |
| 答案字母 | 宋体 | 20 | 居中 | 红色 #CC0000 |
| 警示横幅 | 黑体 | 24 | 居中 | 红色 #CC0000 + 黄色背景 #FFF2CC |

#### Helper 函数模板

以下函数在生成脚本中**必须原样使用**，不需修改：

```js
// 段落 — 支持纯文本和混合格式(加粗/代码等)
function p(text, opts = {}) {
  const runs = [];
  if (typeof text === "string") {
    runs.push(new TextRun({ text, font: opts.font || FONT_BODY, size: opts.size || 24, bold: opts.bold || false }));
  } else if (Array.isArray(text)) {
    text.forEach(t => {
      if (typeof t === "string") runs.push(new TextRun({ text: t, font: opts.font || FONT_BODY, size: opts.size || 24, bold: opts.bold || false }));
      else runs.push(new TextRun({ font: opts.font || FONT_BODY, size: opts.size || 24, ...t }));
    });
  }
  return new Paragraph({
    spacing: { before: opts.before || 60, after: opts.after || 60, line: opts.line || 360 },
    alignment: opts.alignment || AlignmentType.JUSTIFIED,
    indent: opts.indent ? { left: opts.indent } : undefined,
    children: runs,
  });
}

// 代码行 — 灰色背景
function codeLine(text) {
  return new Paragraph({
    spacing: { before: 0, after: 0, line: 276 },
    shading: { type: ShadingType.CLEAR, fill: "F0F0F0" },
    indent: { left: 360 },
    children: [new TextRun({ text, font: FONT_CODE, size: 20, color: "333333" })],
  });
}

// 大题标题
function sectionHeading(text) {
  return p(text, { font: FONT_HEI, size: 28, bold: true, before: 200, after: 120, alignment: AlignmentType.LEFT });
}

// 题目 — 支持题号数字或字符串如 "(1)"
function question(num, stem, opts = {}) {
  const prefix = typeof num === "number" ? `${num}. ` : `${num} `;
  return new Paragraph({
    spacing: { before: opts.before || 120, after: 60, line: 360 },
    alignment: AlignmentType.JUSTIFIED,
    children: [
      new TextRun({ text: prefix, font: FONT_BODY, size: 24, bold: true }),
      ...(typeof stem === "string"
        ? [new TextRun({ text: stem, font: FONT_BODY, size: 24 })]
        : stem.map(s => typeof s === "string" ? new TextRun({ text: s, font: FONT_BODY, size: 24 }) : new TextRun({ font: FONT_BODY, size: 24, ...s }))),
    ],
  });
}

// 单选选项
function option(label, text) {
  return new Paragraph({
    spacing: { before: 20, after: 20, line: 340 },
    indent: { left: 480 },
    children: [
      new TextRun({ text: `${label}. `, font: FONT_BODY, size: 24, bold: true }),
      new TextRun({ text, font: FONT_BODY, size: 24 }),
    ],
  });
}

// 空行
function blank() { return new Paragraph({ spacing: { before: 0, after: 0 }, children: [] }); }

// 表格单元格
const border = { style: BorderStyle.SINGLE, size: 1, color: "000000" };
const borders = { top: border, bottom: border, left: border, right: border };
const cellMargins = { top: 60, bottom: 60, left: 100, right: 100 };

function headerCell(text, width) {
  return new TableCell({
    borders, width: { size: width, type: WidthType.DXA },
    shading: { type: ShadingType.CLEAR, fill: "D9E2F3" },
    margins: cellMargins, verticalAlign: "center",
    children: [new Paragraph({ alignment: AlignmentType.CENTER,
      children: [new TextRun({ text, font: FONT_HEI, size: 22, bold: true })] })],
  });
}

function dataCell(text, width, opts = {}) {
  return new TableCell({
    borders, width: { size: width, type: WidthType.DXA },
    margins: cellMargins, verticalAlign: "center",
    children: [new Paragraph({ alignment: opts.alignment || AlignmentType.CENTER,
      children: [new TextRun({ text, font: FONT_BODY, size: 22, bold: opts.bold || false, color: opts.color })] })],
  });
}

// 答案速查表 — 每行5题
function makeAnswerTable(startNum, answers, redColor) {
  const headerCells = [];
  const dataCells = [];
  for (let i = 0; i < 5; i++) {
    headerCells.push(headerCell(String(startNum + i), 800));
    headerCells.push(headerCell("答案", 1006));
    dataCells.push(dataCell(String(startNum + i), 800, { bold: true }));
    dataCells.push(dataCell(answers[i], 1006, { color: redColor || "CC0000" }));
  }
  return new Table({
    width: { size: 9026, type: WidthType.DXA },
    columnWidths: [800, 1006, 800, 1006, 800, 1006, 800, 1006, 800, 1006],
    rows: [new TableRow({ children: headerCells }), new TableRow({ children: dataCells })],
  });
}
```

#### DOCX 生成注意事项（必须遵守）

1. **中文引号问题**：JS 字符串中若包含中文引号 `""`，**必须用单引号** `'...'` 包裹字符串，不能用双引号。否则中文引号会被当作 JS 字符串边界导致语法错误。
   ```js
   // 正确 ✅
   'iloc 切片时"算头不算尾"'
   // 错误 ❌ — 中文引号截断字符串
   "iloc 切片时"算头不算尾""
   ```

2. **分值汇总表**：每套试卷必须包含，列宽 [1500, 1500, 1500, 2263, 2263]

3. **页眉**：试卷标题 + 班级/姓名/学号（楷体18号灰色），底部蓝色细线
4. **页脚**：居中页码 "第 X 页"
5. **答案文档额外要求**：
   - 标题下加红色"参考答案与评分标准"
   - 黄色背景红色"内部使用，请勿外传"警示横幅
   - 答案字母标红 (#CC0000)
   - 页眉红色底部细线

6. **生成两个独立脚本**：试卷和答案各一个 `.js` 文件，分别执行生成对应 `.docx`

7. **文件命名**：`gen_exam_[标识].js`（试卷）、`gen_exam_[标识]_answer.js`（答案），输出 `[试卷名称].docx` / `[试卷名称]_参考答案.docx`

---

## 执行流程图

```
用户: "生成试卷" / "出卷" / "命题"
        │
        ▼
Phase 1: 读取材料 → 提取知识点 → 呈现摘要
         等待用户确认
        │
        ▼
Phase 2.1: AskUserQuestion → 用户选择考试范围主题（多选）
Phase 2.2: AskUserQuestion → 用户选择题型组合（多选）
Phase 2.3: AskUserQuestion → 用户确认题量/分值分布
Phase 2.4: AskUserQuestion → 输出格式/难度/试卷名称
         展示最终配置，等待"确认"
        │
        ▼
Phase 3:  按知识点均匀映射生成所有题目
        │
        ▼
Phase 3.5: 逐题呈现供用户审核
           确认 / 替换 / 删除 / 修改 → 循环直到"确认"
        │
        ▼
Phase 4:  生成参考答案（含解析+评分标准）
        │
        ▼
Phase 5:  写入 .md 文件
          [可选] 生成 .js 脚本 → node 执行 → 产生 .docx
        │
        ▼
完成: 报告生成的文件列表
```

---

## 禁止事项

1. **不得跳过 Phase 2** — 生成试卷前必须让用户选择范围、题型和分值。
2. **不得跳过 Phase 3.5** — 出题后必须逐题呈现让用户审核，不允许直接写入文件。
3. **不得捏造知识点** — 所有知识点必须可溯源到输入材料。
4. **不得使用中文引号包裹 JS 双引号字符串** — 必须改用单引号。

---

## 核心原则

1. **材料驱动**：不捏造知识点，一切溯源到输入材料。
2. **均匀覆盖**：题目均匀分布在所有已选主题上，不集中在少数主题。
3. **合理干扰**：单选错误选项反映常见错误，不是荒谬选项。
4. **难度递进**：同一题型内先易后难。
5. **自包含**：每题独立可答（综合案例题的子问题除外）。
6. **中文优先**：题目、解析、评分标准均使用简体中文。代码标识符可保留英文。
7. **答案随机**：单选正确答案在 A/B/C/D 中均匀分布。
