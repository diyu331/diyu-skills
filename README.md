# diyu-skills

个人自制的 Claude Code Skills 合集。

## 技能列表

| Skill | 说明 | 触发场景 |
|-------|------|---------|
| **qu-ai** | Vue + SpringBoot 项目去 AI 痕迹编码规范 | 处理 Vue、SpringBoot 代码，要求去 AI 痕迹、手写风格时 |
| **word-doc-generator** | 从零规划文档结构和撰写内容，输出 Word 文件 | 写使用手册、设计文档、实验报告、毕业论文等时 |

---

## 安装方法

### 方式一：克隆到本地（推荐）

```bash
git clone https://github.com/diyu331/diyu-skills.git
```

### 方式二：下载单个 Skill

如果只需要其中某个 skill，直接下载对应的 `SKILL.md` 文件：

- [qu-ai/SKILL.md](https://raw.githubusercontent.com/diyu331/diyu-skills/main/qu-ai/SKILL.md)
- [word-doc-generator/SKILL.md](https://raw.githubusercontent.com/diyu331/diyu-skills/main/word-doc-generator/SKILL.md)

---

## 使用方式

### 在 Claude Code 中使用

将 skill 放到项目的 `.claude/skills/` 目录下：

```bash
# 进入你的项目目录
cd /path/to/your-project

# 确保 .claude/skills 目录存在
mkdir -p .claude/skills

# 方式 A：从克隆的仓库复制
cp -r /path/to/diyu-skills/qu-ai .claude/skills/
cp -r /path/to/diyu-skills/word-doc-generator .claude/skills/

# 方式 B：直接下载单个 skill
curl -o .claude/skills/qu-ai/SKILL.md \
  https://raw.githubusercontent.com/diyu331/diyu-skills/main/qu-ai/SKILL.md
curl -o .claude/skills/word-doc-generator/SKILL.md \
  https://raw.githubusercontent.com/diyu331/diyu-skills/main/word-doc-generator/SKILL.md
```

然后在 Claude Code 中直接说触发词即可自动加载，或在对话中输入 `/qu-ai` 或 `/word-doc-generator` 手动调用。

**触发词参考：**

| Skill | 触发词 |
|-------|--------|
| **qu-ai** | "去 AI 痕迹"、"手写风格"、"写代码不要像 AI 写的" |
| **word-doc-generator** | "帮我写个使用手册"、"写一份设计文档"、"写个实验报告" |

### 在其他编辑器中使用

Skill 文件是纯 Markdown 格式，可以直接用任意文本编辑器打开阅读。将文件放入编辑器对应的 skills 目录即可（各编辑器的路径和配置方式不同，请参考对应文档）。

---

## 效果预览

### word-doc-generator

![word-doc-generator 效果图](wdg效果图.png)

> word-doc-generator 生成的文档示例 — 三线表、宋体正文、章节目录结构。

---

## 目录结构

```
diyu-skills/
├── README.md
├── wdg效果图.png              # word-doc-generator 效果图
├── qu-ai/
│   └── SKILL.md              # Vue + SpringBoot 去 AI 痕迹编码规范
└── word-doc-generator/
    └── SKILL.md              # Word 文档生成器
```

---

## 许可证

MIT
