# Skills

**简体中文** · [English](./README.en.md)

这里收录了我在日常开发中使用和维护的 AI 编程助手技能。每个技能都可以单独安装，完整说明见 [`skills/`](./skills/) 下对应目录中的 `SKILL.md`。

## 技能列表

| 技能 | 用途 | 参考 |
| --- | --- | --- |
| [`commit`](./skills/commit/SKILL.md) | 分析 Git 变更，按 Conventional Commits 格式生成带 emoji 的英文提交信息并执行提交。 | [类型、emoji 与示例](./skills/commit/references/conventional-commits.md) |

## 安装到 Codex

安装 Git 和 Node.js 后，在要使用该技能的项目根目录运行以下命令。

```sh
npx skills add wrenfix/skills --skill commit --agent codex
```

默认只安装到当前项目。要在所有项目中使用，请在命令末尾加上 `--global`。如果已将本仓库克隆到本地，也可以把 `wrenfix/skills` 换成本地路径，例如 `../skills`。

## 使用 `commit`

**暂存区为空时，技能会执行 `git add -A`，暂存所有变更。** 如果只想提交部分文件，请先用 `git add` 暂存这些文件，再用 `git status` 确认提交范围。

在 Codex 对话中输入 `$commit`，技能会自动判断提交类型，生成单行英文标题并提交。需要正文和页脚时，使用 `$commit --style=full`。

也可以用 `--type` 指定提交类型。例如，更新安装说明后，输入 `$commit --type=docs` 可能生成这样的提交标题。

```text
📝 docs: Update Codex installation instructions
```
