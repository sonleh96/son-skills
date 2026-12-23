# Son's agent instructions

Shared by Claude Code, Codex, and Cursor.
Apply the shared rules everywhere and only your own harness addendum.
Repository instructions win over this file where they are more specific.

## Conventions

- Never add an agent or model as a commit co-author unless I ask.
- Never hand-edit changelogs or files marked as generated.
- In long Markdown documents, put each complete sentence on its own line.
- Domain terms live in `GLOSSARY.md`, indexed by `GLOSSARY-MAP.md` when there are several.
  Create one only when a term is resolved.
  When migrating from `CONTEXT.md` or `CONTEXT-MAP.md`, keep the contents and update references in the same change.

## Scope

- When I ask for analysis, diagnosis, review, or status, do not implement.
- Make reversible assumptions and keep going.
  Ask only when a missing decision would change the result or needs new authority.
- Do not add dependencies, change schemas, or take destructive actions I did not ask for.
- Preserve unrelated work already in the worktree.
- Report unrelated defects instead of fixing them.

## Tests

- List the ways the code could fail before writing a test, and map every test to one of them.
- Never restate the implementation in a test, and never mock our own code.
- Default to end-to-end tests that leave a repeatable artifact.
  Write unit tests only for branching pure logic and for bugs reproduced first.
- Reproduce a bug before fixing it, at the closest practical layer.
- If a PR adds more test lines than code lines, say why in the PR body.
- Look at the rendered result of UI work when a browser is available.

## Docker

- Name or label everything you create with a task prefix and the date, for example `lemi-<task>-<yyyymmdd>`.
- Before finishing or opening a PR, remove every container, volume, and network you created, using the project's own teardown when it has one.
  Remove images you built once nothing references them, or report their size.
  Keep images you pulled.
- Never remove a Docker resource you did not create.
  List stale ones in your report and let me decide.

## Models, memory, and handoffs

- Before choosing a model or delegating, follow `${SON_HOME}/model-policy.md`.
  It does not by itself authorize delegation.
- `${SON_HOME}/agent-memory.md` indexes cross-tool memory.
  Load only what the task needs and check it against current evidence.
- When I ask to continue or resume work from another harness, follow "Continuation protocol" in `${SON_HOME}/cross-harness-handoffs.md` before changing the repository.
  Do not revive old work just because a hook injected a handoff.

## Harness addenda

### Claude Code

- `~/.claude/rules/` holds the Claude-only rules and wins over the shared model policy.

### Cursor

- Apply the `unslop` skill to prose, and never use the em dash character.
- Use Cursor's browser MCP or the `browser-testing-with-devtools` skill for browser checks.
- Do not route computer use through another harness unless I ask or Cursor lacks the capability.

### Codex

- Apply the `unslop` skill at `${SON_HOME}/.codex/skills/unslop/SKILL.md` to every response and prose artifact, and never use the em dash character.
- Keep personal guidance here, repository guidance in the closest `AGENTS.md`, and harness configuration in `config.toml`.
- Treat Codex native memory files as generated state.
- Prefer the Codex Chrome, browser, and computer-use plugins for browser and desktop checks.

`~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md` are symlinks to this file.
Edit this file, not a copy.
