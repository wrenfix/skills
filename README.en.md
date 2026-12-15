# Skills

[简体中文](./README.md) · **English**

I collect and maintain these skills for the AI coding agents I use every day. You can install each skill independently. For full instructions, open `SKILL.md` in the corresponding folder under [`skills/`](./skills/).

## Available skills

| Skill | What it does | Reference |
| --- | --- | --- |
| [`commit`](./skills/commit/SKILL.md) | Reviews Git changes and commits them with an English message that uses Conventional Commits and an emoji prefix. | [Types, emoji, and examples](./skills/commit/references/conventional-commits.md) |

## Install for Codex

With Git and Node.js installed, run this command from the root of the project where you want to use the skill.

```sh
npx skills add wrenfix/skills --skill commit --agent codex
```

The command installs the skill for the current project. Append `--global` to use it across projects. If you have a local clone of this repository, you can replace `wrenfix/skills` with its path, such as `../skills`.

## Use `commit`

**If nothing is staged, the skill runs `git add -A` to stage all changes.** To commit only selected files, stage them with `git add` first and review the selection with `git status`.

Enter `$commit` in a Codex conversation to let the skill infer the commit type, write a one-line subject in English, and create the commit. Use `$commit --style=full` to include a body and footer.

You can also specify the type with `--type`. For example, after you edit the installation instructions, `$commit --type=docs` might produce the following subject.

```text
📝 docs: Update Codex installation instructions
```
