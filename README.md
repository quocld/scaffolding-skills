# scaffolding-skills

Reusable Claude Code skills for spec-driven product development and design polish.

Each skill is a self-contained directory under this repo's root, ready to be symlinked or copied into `~/.claude/skills/` (user-level) or `<repo>/.claude/skills/` (project-level).

## Skills

### [`spec-driven-workflow-init/`](./spec-driven-workflow-init)
Bootstraps (or retrofits) a repository onto the **OpenSpec → BE → FE → verify → archive** loop with strict defer-discipline, honest tick legend, and capability-slice changes. Ships templates + dependency-free Node enforcement scripts (`check-defer-owner.mjs`, `check-buildplan-honest.mjs`) wired through a pre-commit hook. Works for greenfield and existing codebases.

**Use when:** "init workflow", "set up spec-driven flow", "add OpenSpec to this project".

### [`voco-implement-module/`](./voco-implement-module)
Project-specific worked example of the workflow above — drives the VOCO Phase-1 monorepo (Next.js + Supabase + OpenSpec + build-plan tracker) through the full loop, with the BE-via-Supabase-MCP shortcuts and the dual-repo `apps/web` gitlink dance. Read this if you want a concrete reference for adapting `spec-driven-workflow-init` to a real stack.

### [`ui-ux-promax/`](./ui-ux-promax)
Visual / UX skill for Next.js + React projects. Triggers on product card / hero / nav / cart / checkout / landing / animation / responsive work, and on "output looks generic" recovery.

## Install

User-level (available in every repo):
```bash
mkdir -p ~/.claude/skills
cp -r <skill-name> ~/.claude/skills/
```

Project-level:
```bash
mkdir -p <repo>/.claude/skills
cp -r <skill-name> <repo>/.claude/skills/
```

Claude Code auto-discovers skills from both locations on session start.

## Principles

1. **Decisions before code.** Phase A is closed before any migration or implementation.
2. **Defer needs an owner.** Every line in `## Defer` ends with `→ <change-id>` / `→ build-plan §X` / `→ TICKET-id`. No owner = unfinished scope.
3. **Honest tick.** `[x]` only when scope fully shipped; `[~]` while any defer is open with an owner; `[ ]` if not started.
4. **Archive is real.** Folder moves to `openspec/changes/archive/`; capability spec deltas merge into `openspec/specs/` baseline.

The enforcement scripts in `spec-driven-workflow-init/templates/` exist because rule #2 was violated by a 6-month-old change that shipped with three defers without owners — discovered by audit, not by review. The skill turns review-time vigilance into commit-time enforcement.

## Contributing

Each skill is a directory with `SKILL.md` (required) plus optional `templates/`, `scripts/`, `references/`. Keep prose tight; the verify gate at the bottom of each `SKILL.md` is the contract.
