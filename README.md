> [!NOTE]
> **This repository has moved.** Its content, history, and issues now live in
> [schoen-lab](https://github.com/mtschoen/schoen-lab) under
> `packages/project_tracker/skills/capture-idea/`, because it ships alongside the tool it depends on: a skill
> whose value collapses without a specific tool belongs with that tool, not
> in a set that advertises itself as portable.
> See [skills-dev#25](https://github.com/mtschoen/skills-dev) for the rationale.
> This repository is archived and read-only.

# capture-idea

A skill that externalizes a brainstorming conversation into a durable, project-tracker-indexed project folder - turning "we were just talking about a cool idea" into a folder on disk with the conversation substance, an elevator pitch, and a starter plan.

## When it fires

The user signals they want to save an idea: "capture this as a project", "let's start a folder for this", "jot this down as an idea", "put this somewhere I won't forget", "I want to come back to this later".

It sits between `superpowers:brainstorming` (which explores an idea) and `superpowers:writing-plans` (which produces an implementation plan): brainstorm → capture-idea → later maybe → writing-plans.

## What it does

Confirms intent, proposes a kebab-case folder name, creates the folder via project-tracker's `create_project` MCP tool, and writes summary files derived from the conversation (typically `README.md`, `BRAINSTORM.md`, `PLAN.md`). Uses the project-tracker MCP server when available; otherwise creates the folder directly and records it in `~/.project-tracker/projects.json`.

The authoritative spec is [`SKILL.md`](SKILL.md).

**Repo:** <https://github.com/mtschoen/skills-capture-idea>
