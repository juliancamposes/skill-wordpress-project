# Claude Version

This folder contains a Claude-compatible version of the `wp-new-project-flow` skill.

Claude Agent Skills are filesystem packages with a required `SKILL.md` file and optional supporting resources. The Claude version excludes Codex-specific metadata such as `agents/openai.yaml`.

## Claude Code

Install the skill by copying the nested skill folder to one of Claude Code's skill locations:

```bash
cp -R claude/wp-new-project-flow ~/.claude/skills/
```

For project-only use, copy it into the project:

```bash
mkdir -p .claude/skills
cp -R claude/wp-new-project-flow .claude/skills/
```

## claude.ai

Upload the generated zip file:

```text
dist/wp-new-project-flow-claude.zip
```

In claude.ai, add it from Settings > Features > Skills.

## Invoke

Use a prompt like:

```text
Usa la skill wp-new-project-flow para iniciar este proyecto WordPress desde cero.
```
