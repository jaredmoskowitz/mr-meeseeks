# CLAUDE.md

## What this is

mr-meeseeks: a Claude Code plugin providing `/mr-meeseeks <task>`, a recursive goal-seeking command (a wrapper around `/goal` semantics) that keeps working until the task is verifiably done, spawning sub-Meeseeks via the Agent tool for subtasks, all in Mr. Meeseeks' voice.

## Tech stack

- Markdown + JSON only. No code, dependencies, build, tests, lint, or CI.

## Commands

```bash
claude plugins marketplace add jaredmoskowitz/mr-meeseeks   # or a local path to this repo
claude plugins install mr-meeseeks@mr-meeseeks
```

Then restart Claude Code or run `/reload-plugins`. Testing is manual: run `/mr-meeseeks <small task>` in a scratch project.

## Key paths

- `.claude-plugin/marketplace.json` — marketplace `mr-meeseeks`, one plugin sourced from `./plugins/mr-meeseeks`.
- `plugins/mr-meeseeks/.claude-plugin/plugin.json` — plugin manifest (version lives here, currently 1.1.0).
- `plugins/mr-meeseeks/commands/mr-meeseeks.md` — the entire behavior: frontmatter (`allowed-tools: [Agent, Bash, Read, Write, Edit, Glob, Grep]`), voice rules, never-stop rules, and the sub-Meeseeks prompt template.
- `README.md` — user docs and example transcripts.

## Env vars

None.

## Gotchas

- `$ARGUMENTS` is substituted into the command prompt; keep it intact when editing.
- The sub-Meeseeks prompt is a fenced template inside `mr-meeseeks.md`; changes to voice/rules usually need to be mirrored in both the top-level rules and that template.
- By design the command forbids stopping or declaring a task impossible, so an impossible task recurses and burns tokens until the user interrupts. Keep the "verify before claiming done" rule when editing.
- When bumping the version, update `plugin.json` (marketplace.json has no version field) and keep the description in both manifests consistent.
