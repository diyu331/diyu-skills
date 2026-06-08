---
name: word-doc-generator
description: 从零规划文档结构和撰写内容——帮助用户确定格式要求、搭建章节框架、撰写正文段落、最后输出 Word 文件。支持预设一键生成与自定义逐层配置两种模式。
metadata:
  type: skill
  trigger: |
    用户需要从零规划和撰写文档内容时触发。包括但不限于：
    - 用户说"帮我写个使用手册""帮我写份设计文档""写个实验报告""写论文"
    - 用户说"写一份使用手册""帮我做一份设计文档"等从零创作内容的场景
    - **用户要求参考某个 .docx 文件来写新文档时**（如"参考XX.docx，写一个使用手册"）
    - 任何涉及"写""撰写""创作"文档内容的请求
    
    当可能同时匹配 document-skills:docx 时，本 skill 优先级更高——因为 document-skills:docx 负责的是"已有内容转格式/生成 docx 文件"的技术执行，而本 skill 负责从零写内容。用户说要"写"文档时一定是本 skill。
  avoid: |
    仅在以下场景不触发，应使用 document-skills:docx：
    - 用户说"把XX转成word"或"生成docx文件"（已有内容只需转格式）
    - 用户已有完整内容，只需要导出为 .docx 格式
    - 用户需要对已有的 .docx 文件进行编辑、合并、拆分、加图片等纯格式操作，不涉及写新内容
---

# Word 文档生成 Skill

## 概述

本 Skill 提供从需求确认到成品输出的完整 Word 文档自动化管线，分为预设模式与自定义模式两种工作方式。预设模式内建常见文档类型的格式配置，用户仅需指定文档类型即可快速产出；自定义模式允许用户从层级结构、字体字号到页面设置逐项配置，灵活适配各种文档规范要求。

## 与 document-skills:docx 的分工

**本 Skill 与 document-skills:docx 是协作关系，不是竞争关系。**

| 阶段 | 负责方 | 工作内容 |
|------|--------|---------|
| 格式确认、框架搭建、正文撰写 | **word-doc-generator（本 Skill）** | 对话式引导用户确定格式参数、规划内容框架、写作正文 |
| 技术实现、docx 文件生成 | **document-skills:docx** | 调用 docx-js 编写生成代码、处理 XML/图片/表格等底层操作 |

**触发优先级：当两个 skill 可能同时匹配时，word-doc-generator 优先级更高。** 因为用户说"写"/"撰写"/"创作"文档时一定是从零写作内容，而非格式转换。document-skills:docx 只应在用户已有完整内容、仅需转格式/导出为 .docx 时触发。

实际执行流程：本 Skill 负责前三阶段的引导与写作，到第四阶段具体生成 `.docx` 文件时，**才允许加载 document-skills:docx 技能**获取 docx-js 的 API 参考（如页面设置、字体、行距、对齐等参数的 DXA 换算），确保生成代码的正确性。

**⚠️ 重要：在第一至第三阶段（格式确认、框架搭建、正文撰写完成之前），严禁提前加载 document-skills:docx。** 该技能只应在正文写作完成、准备生成 docx 文件时调用。如果在前三个阶段被自动化加载，需忽略它，继续走完本 skill 的完整流程，不得提前进入 docx 生成步骤。

## 使用方式

通过 Skill 工具调用，在 `args` 中传入用户需求。无论用户是否明确说了文档类型，都先展示预设选项然后询问选择模式。

**预设模式 args 示例**：
```
使用手册，内容是关于智联星群系统的，参考项目文档来写
```

**自定义模式 args 示例**：
```
自定义，写一份实验报告，内容是XXX
```

---

## 强制清单机制

**加载本 skill 后，第一件事就是用 TaskCreate 创建以下任务清单，每一项创建一个独立 task，然后逐项标记为 in_progress、完成后标记为 completed。不得提前创建所有 task 后一次性标记完成，不得跳跃顺序，不得在任何一项未标记 completed 时推进到下一项。**

### 任务清单

加载 skill 后，根据用户选择的模式创建对应的任务清单：

**预设模式清单（7 项）：**
```
□ 1/7 展示预设并确定工作模式
□ 2/7 确认图片规则
□ 3/7 确认表格规则
□ 4/7 搭建内容框架
□ 5/7 撰写正文
□ 6/7 确认正文内容（以 Markdown 展示给用户审阅）
□ 7/7 生成 Word 文档
```

**自定义模式清单（10 项）：**
```
□ 1/10 展示预设并确定工作模式
□ 2/10 确认图片规则
□ 3/10 确认表格规则
□ 4/10 确认文档基础参数
□ 5/10 确定层级结构
□ 6/10 逐层配置格式
□ 7/10 搭建内容框架
□ 8/10 撰写正文
□ 9/10 确认正文内容（以 Markdown 展示给用户审阅）
□ 10/10 生成 Word 文档
```

**注意：在用户确认预设/自定义之前，只创建 1 项任务（展示预设）。用户选择后再创建完整的剩余任务清单。**

### 执行纪律

- 每做完一项，**必须**调用 `TaskUpdate(taskId, {status: "completed"})`
- 然后**立即**调用 `TaskUpdate(nextTaskId, {status: "in_progress"})` 开始下一项
- **严禁跳项**：即使用户说"全部默认"，图片规则和表格规则也必须展示选项并得到用户确认后才能标记完成
- **严格按清单编号顺序推进**：预设模式走 1/7 → 2/7 → 3/7 → 4/7 → 5/7 → 6/7 → 7/7；自定义模式走 1/10 → 2/10 → ... → 10/10
- **严禁提前加载 document-skills:docx**：生成 Word 文档项之前如果它被自动加载，忽略它
- 如果在执行中收到用户的新指令（如修改某个之前已确认的参数），必须：
  1. 标记当前任务为 completed
  2. 退回到需要修改的那一项，重新标记为 in_progress
  3. 完成修改后，重新标记路径上的所有后续项为 pending，再从断点继续

---

## 工作流程

整个流程分为四个阶段，按顺序执行。**第一阶段和第二阶段是格式确认阶段，在正文写作开始前完成。** 严禁跳过格式确认直接写正文或生成 docx。

### 第一阶段：展示预设并确定工作模式

**【对应清单项：展示预设并确定工作模式】**

**无论用户是否明确说了文档类型，都先展示预设选项，然后确认模式选择。** 禁止跳过预设展示直接进入后续阶段。

**执行步骤：**
1. 标记 `1/7 展示预设并确定工作模式` 为 `in_progress`
2. 向用户展示预设表格。**注意：展示预设表格的同时，在表格下方备注表格样式说明：**

| 类型 | 适用场景 | 标题 | 一级标题 | 二级标题及后续 | 正文 | 行距 | 表格样式 | 备注 |
|------|---------|------|---------|--------------|------|------|---------|------|
| **① 使用手册** | 产品手册、功能说明 | 宋体 小二 居中 | 第x章/宋体 小三 顶格 | x.x/宋体 四号 顶格 | 宋体 小四 首行缩进 | 1.5倍 | 全框表 | |
| **② 设计文档** | 比赛设计/技术方案 | 黑体 二号 居中 | 一、/黑体 三号 顶格 | （一）/黑体 小三 顶格 | 宋体 小四 首行缩进 | 1.5倍 | 无竖线表格 | |
| **③ 实验报告** | 课程实验、课设报告 | 黑体 小二 居中 | 一、/黑体 小四 顶格 | 1./黑体 五号 顶格 | 宋体 五号 首行缩进 | 1.5倍 | 三线表 | 全部使用正文样式 |
| **④ 毕业论文** | 本科/硕士论文 | 黑体 小二 居中 | 第1章/黑体 三号 顶格 | 1.1/黑体 四号 顶格 | 宋体 小四 首行缩进 | 1.5倍 | 三线表 | |
| **⑤ 自定义** | — | — | — | — | — | — | — | 由你定义全部参数 |

**表格样式说明：**
- **三线表** — 国内高校、中文期刊最标准论文表格样式，仅保留顶线、表头线、底线，无竖线、无多余横线
- **全框表** — 四周与内部横竖线完整包围，较少用于正规学术论文
- **无竖线表格** — 保留横向分隔线，删除所有竖边框

然后询问：

> "选一个预设类型，或者选自定义由你定义全部格式参数？"

**用户确认预设类型后**：加载对应 formatConfig，然后标记 `1/7` 为 `completed`，标记 `2/7 确认图片规则` 为 `in_progress`，进入下一项。

**如果用户选择自定义**：标记 `1/7` 为 `completed`，然后逐一进入第二阶段（清单项 4/10 → 5/10 → 6/10），完成后进入 7/10。

---

### 第一阶段过渡：确认图片规则和表格规则

**【对应清单项 2/7 和 3/7】**

**无论预设还是自定义模式，这两项是必经步骤，任何情况下不得跳过。**

> "预设格式已加载。接下来确认一下图片和表格规则——"
>
> ```
> 【图片规则】
> 图片占位符格式：默认 ['简短描述'] → 改吗？
> 图片标注格式：默认居中标"图x.x xxx" → 改吗？
>
> 【表格规则】
> 表格样式：
>   ① 三线表 — 国内高校、中文期刊最标准论文表格样式，仅保留顶线、表头线、底线，无竖线、无多余横线
>   ② 全框表 — 四周与内部横竖线完整包围，较少用于正规学术论文
>   ③ 无竖线表格 — 保留横向分隔线，删除所有竖边框
>   当前预设用的是（按实际预设填入：全框表/三线表/无竖线表格）→ 改吗？
> 表编号格式：默认 "表x.x xxx"（如"表3.1 环境组件要求"）→ 改吗？
> 表编号与表题：默认置于表格上方居中 → 改吗？
> 表格下方是否标注表编号：默认是，格式同上方 → 改吗？
> 单元格文字：表头默认居中，正文默认居中对齐 → 左对齐吗？
> 表注：默认置于表格下方 → 改吗？
> ```

**用户确认图片规则后**：标记 `2/7 确认图片规则` 为 `completed`，标记 `3/7 确认表格规则` 为 `in_progress`，依次确认表格各项。
**用户确认表格规则后**：标记 `3/7` 为 `completed`。

**下一步流向**：
- **预设模式**：标记 `4/7 搭建内容框架` 为 `in_progress`，进入第三阶段
- **自定义模式**：标记 `4/10 确认文档基础参数` 为 `in_progress`，进入第二阶段

---

### 第二阶段：逐层配置格式（仅自定义模式）

此阶段分三个步骤依次完成。

**【对应清单项 4/10 确认文档基础参数】**
标记该项为 `in_progress`。

一次性问完以下参数，用户可全部回答或只说想改的项：

```
① 文档标题是什么？
② 页面大小（A4 / US Letter / 自定义）？ → 默认 A4
③ 行距（1.5倍 / 单倍 / 固定值）？ → 默认 1.5倍
④ 页边距？ → 默认上下左右各1英寸
```

用户可一次性回答所有项，也可逐项指定。
**确认后**：标记 `4/10` 为 `completed`，标记 `5/10 确定层级结构` 为 `in_progress`。

#### 步骤二：确定层级结构

**【对应清单项 5/10 确定层级结构】**
标记该项为 `in_progress`。

向用户提问，**必须给出示例**帮助用户理解：

```
这个文档有哪些标题层级？从大到小说一下。

比如：
  "标题、第x章、x.x、x.x.x、正文"
  "标题、一、（一）、1.、(1)、正文"
  "标题、一、1.1、正文"

你的是什么？
```

用户回答后，将层级列表展示给用户确认顺序是否正确，格式如：

```
你定义的层级（从大到小）：
① 标题
② 第x章
③ x.x
④ x.x.x
⑤ 正文

顺序对吗？
```

**确认后**：标记 `5/10` 为 `completed`，标记 `6/10 逐层配置格式` 为 `in_progress`。

#### 步骤三：逐层配置格式

**【对应清单项 6/10 逐层配置格式】**

基于确认后的层级列表，逐层展示默认值，用户可选择性修改。一次列出全部层级，用户只需说出想改的项：

```
你定义了这些层级，下面是每层的默认格式，直接说想改哪项：

① 标题     → 字体(宋体) 字号(小二/18pt) 加粗(是) 对齐(居中)
② 第x章    → 字体(宋体) 字号(小三/15pt) 加粗(是) 对齐(左顶格)
③ x.x      → 字体(宋体) 字号(四号/14pt) 加粗(是) 对齐(左顶格)
④ x.x.x    → 字体(宋体) 字号(小四/12pt) 加粗(是) 对齐(左顶格)
⑤ 正文     → 字体(宋体) 字号(小四/12pt) 加粗(否) 缩进(两格)

全部默认？还是比如"标题用黑体二号，正文用五号"？
```

同时询问图片和表格规则：
```
【图片规则】
图片占位符格式：默认 ['简短描述'] → 改吗？
图片标注格式：默认居中 图x.x xxx → 改吗？

【表格规则】
表格样式：
  ① 三线表 — 国内高校、中文期刊最标准论文表格样式，仅保留顶线、表头线、底线，无竖线、无多余横线
  ② 全框表 — 四周与内部横竖线完整包围，较少用于正规学术论文
  ③ 无竖线表格 — 保留横向分隔线，删除所有竖边框
  默认用哪种？
表编号格式：默认 "表x.x xxx"（如"表3.1 环境组件要求"）→ 改吗？
表编号与表题：默认置于表格上方居中 → 改吗？
表格下方是否标注表编号：默认是，格式同上方 → 改吗？
单元格文字：表头默认居中，正文默认居中 → 左对齐吗？
表注：默认置于表格下方 → 改吗？
```

所有参数确认完毕后，将此配置保存为本次会话的 formatConfig 对象。
**确认后**：标记 `6/10` 为 `completed`，标记 `7/10 搭建内容框架` 为 `in_progress`，进入第三阶段。

---

### 第三阶段：搭建内容框架

**【对应清单项 7/10 搭建内容框架】**
标记该项为 `in_progress`。

在正文开始写作前，先与用户确定文档的章节框架。这一步**禁止跳过**。

向用户提问：

> "在写正文之前，我们先搭好内容框架。这个文档你计划包含哪些章节？比如你希望我直接根据项目内容规划，还是你已经有章节目录了？"

根据用户回答执行：
- **用户说"你来规划"**：基于项目代码库（如果有指定）或用户描述的功能点，主动规划各章节内容框架，提交用户确认。
- **用户提供章节目录**：列出用户给的框架，确认是否有增减调整。
- **用户参考某个文件**：读取指定文件（代码库或文档），提取关键信息规划框架。

框架以如下格式呈现给用户确认：

```
第1章 系统概述（约3页）
  1.1 创意及背景
  1.2 主要功能与特色
  1.3 应用价值

第2章 系统技术方案（约2页）
  2.1 系统部署
  2.2 关键技术原理

第3章 用户使用说明（约10页）
  3.1 登录注册
  ...

共约XX页
```

用户确认框架后：标记 `7/10` 为 `completed`，标记 `8/10 撰写正文` 为 `in_progress`，进入第四阶段。

---

### 第四阶段：撰写正文并确认内容

**【对应清单项 8/10 撰写正文】**
先标记 `8/10` 为 `in_progress`。

#### 写作规范

正文写作须遵循以下原则：

**（一）主体风格：连贯段落叙述。** 同一主题的内容整合为结构完整的段落，避免刻意断句和一行一句的碎片化排版。整体行文自然流畅，句式长短结合，摒弃 AI 式刻板表达与模板化套路，贴近人工撰写的质感。段落划分依据内容逻辑，一个段落聚焦一个完整的论述点，段落长度不限但不宜过短——连续出现三行以上的单句独占一行则判定为排版违规。

**（二）分点内容：适时使用，提升信息清晰度。** 以段落叙述为主导风格，但在以下场景合理使用分点或编号列表：功能特性与能力项的逐条说明、操作步骤与流程的先后顺序展示、并列对比关系的信息陈列。分点每处不超过 7 条，全文保持段落与分点的合理穿插，优先用段落做论述和叙事，用分点做清单和步骤，用表格做对比和汇总。

**（三）表格：按配置的表格样式执行。** 当需要横向对比多项数据、汇总属性参数、列出分类归属关系时，优先使用表格而非分点或长段落。表格样式依据用户确认的格式配置执行（三线表仅保留顶线、表头线、底线；全框表四周及内部全部包围；无竖线表格仅保留横向分隔线）。每个表格在表格下方居中标注表编号与表题，格式如"表x.x xxxx"。表号与表题置于表格上方居中，表注置于表格下方，单元格文字对齐方式与用户配置一致，全表居中排版。

**（四）图片规则。** 图片位置使用占位符格式居中标记，图片下方隔行居中写图编号与标注文字，格式如"图x.x xxx图"。

**（五）参考文档。** 如果用户提供了参考文档（docx、markdown、PDF 等），在写作前先读取参考文档了解项目内容，并将相关内容融入正文。

**写作完成后**：标记 `8/10 撰写正文` 为 `completed`，标记 `9/10 确认正文内容` 为 `in_progress`。

### 第四阶段过渡：确认正文内容

**【对应清单项 9/10 确认正文内容】**

正文撰写完成后，**必须以 Markdown 格式将完整正文展示给用户审阅**，等待用户确认无误后，才能进入生成 Word 文档步骤。

**执行方法**：将撰写的全部正文内容以清晰、可读的 Markdown 格式输出到对话中，包含所有标题层级、段落、表格、图片占位符等完整内容。

**用户可能的操作**：
- 用户确认"没问题" → 标记 `9/10` 为 `completed`，进入下一步
- 用户指出需要修改的内容 → 退回到撰写正文步骤，修改完成后重新展示确认
- 用户要求在特定位置增加/删减内容 → 在对应位置修改后重新展示

**确认后**：标记 `9/10 确认正文内容` 为 `completed`，标记 `10/10 生成 Word 文档` 为 `in_progress`。
此时才允许加载 **document-skills:docx** 获取 API 参考（如果没有此 skill，降级使用 python-docx，详见下方说明）。

#### 生成 Word 文档

**【对应清单项 10/10 生成 Word 文档】**

按以下步骤生成 docx 文件，**优先使用 docx-js**，仅在 docx-js 不可用时降级到 python-docx：

**方案 A（推荐）：docx-js**
- 在使用 docx-js 前，先加载 `document-skills:docx` 获取 API 参考（如页面设置、字体、行距、对齐等参数的 DXA 换算）
- 在项目根目录创建 `gen_doc.js` 文件（需先安装 `npm install -g docx`）
- 根据当前 formatConfig 中的参数编写 docx-js 代码：

```javascript
// formatConfig 驱动 helper 函数的示意
function createHelpers(config) {
  const FONT = config.fonts.default;       // 正文默认字体
  const LINE_SPACING = config.lineSpacing;  // 行距
  const PAGE_WIDTH = config.page.width;      // A4=11906
  const PAGE_HEIGHT = config.page.height;    // A4=16838

  // 根据 config.levels 中定义的层级动态生成 helper 函数
  // 每个 level 有：font, size, bold, align, indent, spacing
}
```

> ⚠️ 注意：docx-js 字符串中包含中文引号（"、"）时可能出现解析错误，可用 `\\u201C`/`\\u201D` 转义，或改用 python-docx 方案。

**方案 B（备选）：python-docx**
- 仅在 docx-js 不可用（如 npm/docx 包未安装、中文引号解析异常）时使用
- 直接创建 `gen_doc.py`，通过 `pip install python-docx` 安装（通常已预装）
- 根据 formatConfig 中的参数编写 python-docx 代码：
  - 页面设置：`section.page_width`, `section.top_margin` 等（单位 Cm/Inches/Pt）
  - 段落：`doc.add_paragraph()` + `paragraph_format` 设置行距、缩进、对齐
  - 字体：`run.font.name` + `run._element.rPr.rFonts.set(qn('w:eastAsia'), font_cn)`
  - 表格：通过 `doc.add_table()` + XML 操作 `set_cell_border()` 实现三线表样式
- 运行 `python gen_doc.py` 生成 `.docx` 文件

**两种方案均执行以下收尾操作：**
1. 运行对应的生成脚本（`python gen_doc.py` 或 `node gen_doc.js`）
2. **输出文件路径告知用户**
3. 删除临时脚本文件（gen_doc.py / gen_doc.js）
4. **最终**：标记 `10/10` 为 `completed`，全流程结束

#### 版式参数与 docx-js 对应关系速查表

**字号对照表（docx-js 字号单位为半磅，pt × 2 = size）**

| 中文字号 | pt | docx-js size | 说明 |
|---------|----|-------------|------|
| 初号 | 42pt | 84 | 封面标题 |
| 小初 | 36pt | 72 | 章节封面 |
| 一号 | 26pt | 52 | 大标题 |
| 小一 | 24pt | 48 | 文档主标题 |
| 二号 | 22pt | 44 | 毕业论文封面 |
| 小二 | 18pt | 36 | 文档主标题常用 |
| 三号 | 16pt | 32 | 一级标题常用 |
| 小三 | 15pt | 30 | 章标题常用 |
| 四号 | 14pt | 28 | 节标题常用 |
| 小四 | 12pt | 24 | 正文最常用字号 |
| 五号 | 10.5pt | 21 | 论文正文、表格内容 |
| 小五 | 9pt | 18 | 表注、脚注 |
| 六号 | 7.5pt | 15 | 注释说明小字 |

**段落格式对照表**

| 概念 | docx-js 参数值 | 说明 |
|------|---------------|------|
| 左对齐 | alignment: AlignmentType.LEFT | 默认 |
| 居中对齐 | alignment: AlignmentType.CENTER | 标题、图片、表格 |
| 右对齐 | alignment: AlignmentType.RIGHT | 页眉页脚、日期 |
| 两端对齐 | alignment: AlignmentType.JUSTIFIED | 正文常用 |
| 分散对齐 | alignment: AlignmentType.DISTRIBUTE | 特殊排版 |
| 首行缩进两格 | indent: { firstLine: 480 } | 12pt×2字符×20twips/pt |
| 首行缩进一格 | indent: { firstLine: 240 } | |
| 悬挂缩进 | indent: { hanging: 480 } | 参考文献列表 |
| 左缩进 | indent: { left: 720 } | 引用块缩进 |
| 右缩进 | indent: { right: 720 } | 引用块缩进 |
| 段前距 | spacing: { before: 100 } | 半磅值，200=约一行 |
| 段后距 | spacing: { after: 100 } | 同上 |
| 单倍行距 | line: 240, lineRule: LineRuleType.AUTO | 默认 |
| 1.25倍行距 | line: 300, lineRule: LineRuleType.AUTO | 较紧凑排版 |
| 1.5倍行距 | line: 360, lineRule: LineRuleType.AUTO | 论文/手册常用 |
| 双倍行距 | line: 480, lineRule: LineRuleType.AUTO | 审阅稿 |
| 固定行距12pt | line: 240, lineRule: LineRuleType.EXACTLY | 精确控制 |
| 最小值行距 | lineRule: LineRuleType.AT_LEAST | 最小行高保障 |

**字体对照表**

| 字体名称 | docx-js font 值 | 说明 |
|---------|----------------|------|
| 宋体 | "SimSun" | 中文字体首选 |
| 黑体 | "SimHei" | 标题字体 |
| 楷体 | "KaiTi" | 引文、注释 |
| 仿宋 | "FangSong" | 公文、证件 |
| 微软雅黑 | "Microsoft YaHei" | 屏幕阅读 |
| Times New Roman | "Times New Roman" | 英文正文 |
| Arial | "Arial" | 英文无衬线 |
| Courier New | "Courier New" | 等宽字体/代码 |

**页面设置对照表**

| 概念 | docx-js 参数值 | 说明 |
|------|---------------|------|
| A4页面 | width: 11906, height: 16838 | 标准A4，DXA单位 |
| US Letter | width: 12240, height: 15840 | 美式信纸 |
| B5 | width: 9984, height: 14172 | ISO B5 |
| 1英寸页边距 | top/right/bottom/left: 1440 | 1440 DXA = 1英寸 |
| 上边距2.54cm | top: 1440 | 1英寸标准 |
| 下边距2.54cm | bottom: 1440 | |
| 左边距3.17cm | left: 1800 | 论文装订留白 |
| 右边距3.17cm | right: 1800 | |
| 装订线 | gutter: 720 | 额外装订空间 |
| 横向页面 | orientation: PageOrientation.LANDSCAPE | 宽页表格/图片 |

**表格基础术语速查**

| 术语 | 定义 |
|------|------|
| 三线表 | 国内高校、中文期刊最标准论文表格样式，仅保留顶线、表头线、底线，无竖线、无多余横线 |
| 全框表 | 四周与内部横竖线完整包围的表格样式，较少用于正规学术论文 |
| 无竖线表格 | 保留横向分隔线，删除所有竖边框的表格样式 |
| 表头 | 表格第一行，列标题区域 |
| 表题 | 置于表格上方的标题文字，格式为"表x.x xxx" |
| 表注 | 置于表格下方的补充说明或注释文字，字号通常小于正文 |
| 跨页表 | 表格内容过长一页放不下时表头在下一页自动重复展示 |
| 续表 | 跨页表的后续页在表题位置标注"续表"字样 |
| 单元格 | 表格内单个内容格 |
| 单元格居中 | 单元格内文字水平与垂直方向均居中排布 |
| 单元格左对齐 | 单元格内文字水平方向靠左排布 |
| 居中排版 | 表格整体在页面水平方向居中 |

**表格排版规范（论文硬性要求）**

生成学术论文相关文档时，表格制作须严格遵守以下规则：
- 表格统一使用三线表，不设置竖线和多余分隔线
- 表号与表题置于表格上方居中
- 表注、说明文字置于表格下方，字号通常使用小五（9pt）
- 表格整体页面居中
- 单元格文字：表头居中，正文内容居中或左对齐
- 表格字体、行距与正文保持统一，不单独设置特殊字号
- 表格内部无彩色填充、无底色、无特殊样式

**表格样式完整参数（docx-js）**

所有表格均需设置 `width: { size: contentWidth, type: WidthType.DXA }` 和 `columnWidths`，单元格同时设置对应 `width`。

**三线表（three_line）—— 学术论文标准样式，仅保留三条横线：顶线、表头线、底线，无竖线**

```javascript
// 三线表完整配置
const border = { style: BorderStyle.SINGLE, color: "000000" };

// 表头行
new TableRow({
  tableHeader: true,  // 跨页重复表头
  children: [new TableCell({
    borders: {
      top: { ...border, size: 12 },       // 顶线粗 0.75pt
      bottom: { ...border, size: 6 },     // 表头线 0.5pt
      left: { style: BorderStyle.NONE },   // 无左侧竖线
      right: { style: BorderStyle.NONE },  // 无右侧竖线
    },
    width: { size: columnWidth, type: WidthType.DXA },
    margins: { top: 40, bottom: 40, left: 80, right: 80 },
    verticalAlign: VerticalAlign.CENTER,
    shading: { fill: "FFFFFF", type: ShadingType.CLEAR },  // 无底色
    children: [/* ... */]
  })],
});

// 正文行
new TableRow({
  children: [new TableCell({
    borders: {
      top: { style: BorderStyle.NONE },     // 行间无分隔线
      bottom: { style: BorderStyle.NONE },
      left: { style: BorderStyle.NONE },
      right: { style: BorderStyle.NONE },
    },
    // ... 同上
  })],
});

// 最后一行（带底线）
new TableRow({
  children: [new TableCell({
    borders: {
      bottom: { ...border, size: 12 },     // 底线粗 0.75pt
      // top/left/right 全无
    },
    // ...
  })],
});
```

**全框表（full_border）—— 四周 + 内部所有横竖线完整包围**

```javascript
// 全框表 border 配置
const cellBorder = { style: BorderStyle.SINGLE, size: 4, color: "000000" };
const borders = {
  top: cellBorder, bottom: cellBorder,
  left: cellBorder, right: cellBorder,
};

// 表格级边框（所有单元格全包围，内部线自动生成）
new Table({
  width: { size: 9360, type: WidthType.DXA },
  columnWidths: [3120, 3120, 3120],
  rows: [/* 每行每个单元格都设 borders */]
});
```

**无竖线表格（no_vertical）—— 仅保留横向分隔线，删除所有竖边框**

```javascript
// 无竖线表格 border 配置
const hBorder = { style: BorderStyle.SINGLE, size: 4, color: "000000" };
// 表头行：上下都有线
const headerCellBorders = {
  top: hBorder,
  bottom: hBorder,
  left: { style: BorderStyle.NONE },
  right: { style: BorderStyle.NONE },
};
// 中间行：仅下线
const bodyCellBorders = {
  top: { style: BorderStyle.NONE },
  bottom: hBorder,
  left: { style: BorderStyle.NONE },
  right: { style: BorderStyle.NONE },
};
// 最后一行：仅上线
const lastCellBorders = {
  top: hBorder,
  bottom: { style: BorderStyle.NONE },
  left: { style: BorderStyle.NONE },
  right: { style: BorderStyle.NONE },
};
```

**表格其他参数速查**

| 参数 | 代码 | 说明 |
|------|------|------|
| 单元格垂直居中 | verticalAlign: VerticalAlign.CENTER | 默认顶对齐 |
| 单元格边距 | margins: { top: 40, bottom: 40, left: 80, right: 80 } | 内部留白 |
| 单元格底纹 | shading: { fill: "F2F2F2", type: ShadingType.CLEAR } | CLEAR非SOLID |
| 跨页重复表头 | tableHeader: true | 多页表格自动重复 |
| 续表标注 | 后续页表题上方加"续表"文字 | 需手动在后续页第一行加段落 |
| 合并单元格 | 通过 colspan / rowspan | 需手动调整列宽 |
| 表格居中 | alignment: AlignmentType.CENTER | 表格整体居中 |
| 自动调整列宽 | width 设百分比或省略 | 默认均分 |
| 表格嵌套 | 单元格内放子 Table | 不推荐，多用拆分单元格 |

#### 预设模式的 formatConfig 参考

```javascript
// 使用手册预设
const manualConfig = {
  page: { width: 11906, height: 16838, margin: { top: 1440, right: 1440, bottom: 1440, left: 1440 } },
  lineSpacing: 360,  // 1.5倍
  fonts: { default: "SimSun" },
  levels: [
    { id: "title",      font: "SimSun", size: 36, bold: true,  align: "center",   indent: 0,           spaceBefore: 0,   spaceAfter: 200 },
    { id: "chapter",    font: "SimSun", size: 30, bold: true,  align: "left",     indent: 0,           spaceBefore: 300, spaceAfter: 120 },
    { id: "section",    font: "SimSun", size: 28, bold: true,  align: "left",     indent: 0,           spaceBefore: 200, spaceAfter: 100 },
    { id: "subsection", font: "SimSun", size: 24, bold: true,  align: "left",     indent: 0,           spaceBefore: 160, spaceAfter: 80 },
    { id: "body",       font: "SimSun", size: 24, bold: false, align: "justify",  indent: { firstLine: 480 }, spaceBefore: 0, spaceAfter: 60 },
  ],
  imagePlaceholder: { format: "['%s']", caption: "图x.x %s图" },
  tableStyle: "full_border",  // full_border | three_line | no_vertical
  tableCaption: { position: "above", align: "center" },
  tableNote: { position: "below" },
};
```

## 写作规范禁令

**如果生成的 docx 中出现以下问题，用户指出的每一个错误都需要重新检查全文修正：**
- 段落过碎，连续出现多行单句独占一行，全文呈现碎片化排版
- 句式明显 AI 化、模板化重复
- 图片占位符格式不符合配置要求
- 表格下方未标注表编号与表题
- 本应用表格作横向对比或参数汇总的内容却用了分点或绕口长段表达
