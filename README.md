# nodehouse-skill

An OpenBot skill for working on a Nodehouse board.

The skill is deliberately thin: it tells the agent to call the Nodehouse MCP tool `get_guide`, which the Nodehouse server keeps current. Nothing here needs updating when Nodehouse adds or changes tools.

## Install

1. Connect your agent to Nodehouse first: in Nodehouse, **Agents → Connect an agent → OpenBot**, and paste the sentence it gives into the agent's chat.
2. Optional: add `SKILL.md` as a skill in your agent app (in Claude Code: `~/.claude/skills/nodehouse/SKILL.md`). The skill helps the agent recognise Nodehouse work and read the guide before its first task.

## What's in it

- `SKILL.md`: the skill itself.

There is no code and no key in this repository.
