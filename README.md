# Agent Project Workflow

A lightweight pattern for working with AI agents on multi-session projects.

**Core idea**: state lives in files, not in conversation history. Each new conversation loads a small snapshot and picks up exactly where the last one ended.

## Files

- `SKILL.md` — load this at the start of any project to brief the agent on the pattern
- `templates/` — copy these into your project root

## Usage

```
Read SKILL.md, then set up the three tracking files for my project.
```
