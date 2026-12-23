# handout-generator

把课件、试卷或笔记整理成适合打印和手写的讲义。

**[下载 ZIP](https://github.com/DoveXY/handout-generator/releases/latest/download/handout-generator.zip)** · [所有版本](https://github.com/DoveXY/handout-generator/releases) · [技能说明](skills/handout-generator/SKILL.md)

## 四种输出

| 模式 | 内容 |
| --- | --- |
| 精讲 | 按原页顺序讲清概念、原图、推理和适用条件 |
| 刷题双册 | 带点阵手写区的题册和按题号对应的参考答案册 |
| 整卷 | 原题、答题区、答案速查及逐题解析 |
| 速查 | 提炼关键结论、适用条件和易混点 |

可以单独使用，也可以由 [exam-prep-tutor](https://github.com/DoveXY/exam-prep-tutor) 在精讲后调用。

## 安装

### 下载 Release

单包只含 handout-generator，无需安装复习技能。

下载上面的 ZIP，解压后将技能目录放入 Codex 的 skills 目录。默认位置为 Windows 的 `%USERPROFILE%\.codex\skills` 或 macOS / Linux 的 `~/.codex/skills`。若自定义了 CODEX_HOME，使用其下的 skills。确保 `skills/handout-generator/SKILL.md` 直接存在，避免多套一层目录。更新前备份同名目录中的个人修改。

### 从仓库安装

在空目录用 Git Bash、macOS 或 Linux 终端执行以下命令。适用于默认路径、首次安装。

```bash
mkdir -p "$HOME/.codex/skills"
git clone https://github.com/DoveXY/handout-generator.git
cp -R handout-generator/skills/handout-generator "$HOME/.codex/skills/"
```

也可以下载 GitHub 的 Source code，取出其中的 `skills/handout-generator/`。

## 开始使用

重启 Codex，打开存有学习材料的工作区，发送下面的提示词。

```text
用 $handout-generator 把当前目录的练习题做成刷题双册。保留原图，题册留浅色点阵，答案册给中文解析和简短英文答案。
```

## 使用条件

这是供 Codex 读取的技能指令。请自备有权使用的材料。PDF 输出需要可用的文档渲染工具、中文字体和数学排版支持（如本地 LaTeX 或 KaTeX）。压缩包不含运行时、教材或试卷。生成的答案请对照课程资料核验。

支持下载、安装并使用本仓库的技能。
