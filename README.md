# 高考志愿教练 Skill

一个用于辅助高考志愿分析的 Claude Code Skill。

它不是高考志愿填报平台，不预测当年录取分数线，不替代省考试院、学校招生章程和官方系统，也不替用户做最终决定。

它更像一个「志愿决策教练」：帮你把学校、专业、城市、家庭容错率、调剂风险、最差结果和长期出口拆清楚。

> 报考系统告诉你「能不能上」，这个 Skill 帮你判断「上了之后怎么活」。

![高考志愿教练 Skill 使用说明](./gaokao-skill-intro-sheet.png)

---

## 它适合做什么

- 拆清楚你真正纠结的问题
- 分析学校、专业、城市和家庭容错率
- 检查专业组里最差专业能不能接受
- 判断一个选择的代价和最坏情况
- 辅助你配合 AI / Agent / 报考平台做二次分析

## 它不适合做什么

- 不保证某校某专业一定录取
- 不预测当年录取分数线
- 不替代省考试院和学校招生章程
- 不替你做最终决定
- 不把 AI 输出、平台数据、论坛经验当成确定事实

---

## 文件结构

```text
.
├── README.md
├── LICENSE
├── COPY-PASTE-PROMPT.md              # 不安装 Skill 时，复制给任意 AI 使用
├── gaokao-skill-intro-sheet.pdf      # PDF 使用说明
├── gaokao-skill-intro-sheet.png      # 说明页预览图
├── examples/
│   └── sample-input.md               # 示例输入
└── gaokao-zhiyuan-expert/
    ├── SKILL.md                      # Claude Code Skill 主文件
    ├── references/                   # 方法、模板、规则、示例
    ├── tests/
    └── test-prompts.json
```

---

## 使用方式一：安装到 Claude Code

把 `gaokao-zhiyuan-expert/` 文件夹复制到 Claude Code 的 skills 目录：

```text
~/.claude/skills/
```

然后在 Claude Code 里输入：

```text
/gaokao-zhiyuan-expert
```

再补充你的情况，例如：

```text
我是广东物理类考生，分数 500，位次 xxx，家庭普通，想优先就业，但也不想离家太远。帮我判断专业、学校和城市怎么取舍。
```

---

## 使用方式二：直接复制提示词

如果你不会安装 Claude Code Skill，打开：

```text
COPY-PASTE-PROMPT.md
```

把里面的完整提示词复制到任意 AI 工具里，再补充自己的信息即可。

可用工具包括但不限于：Claude、ChatGPT、Gemini、Kimi、通义千问、豆包、元宝、Claude Code、Codex、Trae、OpenClaw、马维斯 WorkBuddy。

---

## 使用前准备这些信息

至少准备：

1. 省份
2. 科类 / 选科
3. 分数和位次，位次比分数更重要
4. 家庭情况 / 容错率
5. 城市偏好
6. 专业偏好
7. 明确排斥的专业
8. 是否接受调剂
9. 目前已有候选学校 / 专业组
10. 最担心的问题
11. 能接受的最差结果

信息越清楚，AI 分析越有价值。

---

## 官方核验提醒

高考志愿是强数据、强时效、强责任场景。

以下信息必须以官方来源为准：

- 当年招生计划
- 院校专业组设置
- 近年录取位次
- 选科要求
- 体检限制
- 单科成绩限制
- 转专业政策
- 学费、校区、培养模式
- 退档规则

优先核验来源：

- 省考试院志愿填报系统
- 学校招生章程
- 阳光高考网
- 学校本科招生网
- 掌上高考 / 夸克高考 / 元宝 / 千问等数据平台，作为辅助，不当最终依据

---

## 一句话边界

别让 AI 替你决定人生。

但可以让 AI 帮你把选择想得更清楚。

## License

MIT License. See [LICENSE](./LICENSE).
