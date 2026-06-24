# GitHub 发布清单

发布时间：2026-06-24

## 仓库定位

`gaokao-zhiyuan-expert` 是一个高考志愿决策教练 Skill。

它不是官方招生数据库，不保证录取，不替代省考试院、学校招生章程和官方志愿填报系统。它的作用是帮助用户用 AI / Agent 分析志愿选择：学校、专业、城市、家庭容错率、专业组最差专业、就业出口和最终取舍。

## 建议仓库名

```text
gaokao-zhiyuan-expert
```

## 公开文件

```text
README.md
LICENSE
.gitignore
COPY-PASTE-PROMPT.md
PACKAGE-MANIFEST.md
gaokao-skill-intro-sheet.pdf
gaokao-skill-intro-sheet.png
examples/
└── sample-input.md
gaokao-zhiyuan-expert/
├── SKILL.md
├── references/
├── tests/
└── test-prompts.json
```

## 不应公开的内容

```text
.git/
.claude/
.archive/
.DS_Store
*.bak.*
results.tsv
references/research/
任何私人截图
任何本机临时路径文件
任何个人身份信息
```

## 发布建议

1. 先把本目录作为 GitHub 仓库根目录。
2. 不要从上级目录执行 `git add .`。
3. 第一次提交前先检查文件清单。
4. GitHub Release 可以额外上传压缩包和 PDF。

## 分享时可以这样说

> 我把一个高考志愿教练 Skill 放到 GitHub 了。它不是志愿填报神器，也不替你做最终决定。它更像一个 AI 志愿教练，帮你把学校、专业、城市、家庭容错率、调剂风险和最差结果拆清楚。懂 Claude Code 的可以安装 Skill，不懂的直接复制提示词给任意 AI 用。关键数据还是要以省考试院和学校招生章程为准。
