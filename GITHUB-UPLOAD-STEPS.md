# GitHub 上传步骤

## 推荐方式：网页上传

适合第一次发布，最不容易误传私人文件。

1. 打开 GitHub。
2. 新建仓库。
3. Repository name 填：

```text
gaokao-zhiyuan-expert
```

4. 选择 `Public`。
5. 不要勾选自动生成 README、LICENSE、.gitignore，因为本目录已经准备好了。
6. 创建仓库。
7. 进入仓库后，点击：

```text
Add file -> Upload files
```

8. 上传本目录里的所有文件和文件夹：

```text
README.md
LICENSE
.gitignore
COPY-PASTE-PROMPT.md
PACKAGE-MANIFEST.md
GITHUB-UPLOAD-STEPS.md
gaokao-skill-intro-sheet.pdf
gaokao-skill-intro-sheet.png
examples/
gaokao-zhiyuan-expert/
```

9. Commit message 写：

```text
Initial release of gaokao zhiyuan expert skill
```

10. 点击 Commit changes。

---

## 命令行方式

只在这个目录里执行，不要去上级目录执行。

```bash
# 先进入你本机的 gaokao-zhiyuan-expert-github 目录
cd "你的/gaokao-zhiyuan-expert-github/目录"

git init

git add README.md LICENSE .gitignore COPY-PASTE-PROMPT.md PACKAGE-MANIFEST.md GITHUB-UPLOAD-STEPS.md gaokao-skill-intro-sheet.pdf gaokao-skill-intro-sheet.png examples gaokao-zhiyuan-expert

git commit -m "Initial release of gaokao zhiyuan expert skill"

git branch -M main

git remote add origin 你的GitHub仓库地址

git push -u origin main
```

注意：不要用 `git add .`，避免误传隐藏文件或临时文件。

---

## 发布 Release

仓库上传后，可以再发一个 Release：

1. 进入 GitHub 仓库。
2. 点击右侧 `Releases`。
3. 点击 `Create a new release`。
4. Tag 写：

```text
v1.0.0
```

5. Title 写：

```text
高考志愿教练 Skill v1.0.0
```

6. Release notes 写：

```md
这是高考志愿教练 Skill 的首个公开版本。

包含：

- Claude Code Skill 主文件
- 复制即用提示词
- PDF 使用说明
- 示例输入

注意：本 Skill 只用于辅助分析，不替代官方数据、学校招生章程和最终人工决策。
```

7. 可以上传 `gaokao-skill-intro-sheet.pdf` 作为附件。

---

## 发布前最后检查

确认没有这些内容：

```text
.git/
.claude/
.archive/
.DS_Store
*.bak.*
results.tsv
references/research/
私人截图
本机临时路径
个人身份信息
```
