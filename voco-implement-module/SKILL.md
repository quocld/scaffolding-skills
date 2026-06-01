---
name: voco-implement-module
description: Use when implementing or continuing a VOCO Phase-1 module (M1–M12, the build-plan items ①–⑧) end-to-end — turning an OpenSpec change into applied Supabase schema, wired apps/web FE, and ticked build-plan status. Triggers when asked to "build/triển khai module Mx", "làm tiếp module", apply migrations, or wire a prototype page to Supabase.
---

# Implementing a VOCO module (OpenSpec → BE → FE → verify)

## Overview
VOCO ships one **capability slice** per OpenSpec change. A module (M1–M12) can host N changes (e.g. `m7-ai-cv-bio` then `m7-ai-cv-extras`); never cram two unrelated slices into one change. The proven loop is: **write OpenSpec → implement BE (Supabase MCP) → implement FE (apps/web) → test+review each step → update status → archive → commit**. Decisions are resolved BEFORE code. Provisional data never reaches production.

Source of truth: `voco-docs/` submodule (WBS/architecture/scope); per-slice planning: `openspec/changes/<id>/`; baseline of shipped capabilities: `openspec/specs/`; cross-slice dashboard: `docs/build-plan.md`; conventions: root `CLAUDE.md`. When WBS conflicts with Bible/Brief, WBS + scope `D-xx` win.

**Single direction of truth.** A change in `openspec/changes/<id>/` is the live plan. `openspec/specs/` represents what is in production now (updated on archive). `docs/build-plan.md` is a *derived* dashboard — never tick a row green based on intent; tick from `tasks.md` reality.

## The loop (per module)
1. **OpenSpec** — `pnpm exec openspec new change <id>`; write `proposal.md` (Why/What/Capabilities/Impact), `design.md` (decisions + conventions), `tasks.md` (Phase A decisions → B deliverables → C verify), and one `specs/<capability>/spec.md` per capability (`## ADDED Requirements` → `### Requirement` → `#### Scenario` WHEN/THEN). Run `openspec validate <id> --strict`.
2. **Phase A — decisions FIRST.** Resolve every open choice; record in `decisions.md`/`design.md`. Mark unresolved as `PENDING`; use `FALLBACK_DU` only when a fallback path is documented. Do NOT write migrations until blocking decisions are recorded. A decision MUST NOT appear simultaneously as `[x] decided` in `tasks.md` Phase A and inside `## Defer` / `## Deferred` — pick one. If "X is in scope" was decided, X must also be in Phase B; if X is deferred, the decision row stays `[ ] PENDING` or is rewritten to scope only what ships.
3. **BE via Supabase MCP** (cloud dev/staging, project ref in `.mcp.json`):
   - **Write `supabase/migrations/NNNN_<slug>.sql` FIRST**, then `apply_migration(name, sql)` with the exact same body. File-first prevents schema-cloud parity drift (cloud applied but file forgotten, or vice versa). Use the next sequential number; check with `mcp__supabase__list_migrations` if unsure.
   - Edge functions: write `supabase/functions/<name>/index.ts`. Supabase MCP cannot deploy them — deploy via CLI: `SUPABASE_ACCESS_TOKEN=<pat> supabase functions deploy <names...> --project-ref <ref>`. Secrets via `supabase secrets set KEY=VAL --project-ref <ref>`; vault entries via `execute_sql vault.create_secret(...)`.
   - `execute_sql` for seed; `generate_typescript_types` → overwrite `packages/db/src/types/supabase.ts`.
   - Verify with `execute_sql`: table count, `pg_policies` count, `rowsecurity` on every `public.*` table, seed row counts, cron jobs in `cron.job`, vault secrets in `vault.decrypted_secrets`.
   - **Storage gotcha:** direct `DELETE FROM storage.objects` is blocked by trigger `protect_objects_delete`. Cron-driven cleanup must go through Storage REST API (call from edge fn via service role, dispatched by pg_cron → `net.http_post` with vault-stored URL + worker secret). See `0031_cv_cleanup_cron.sql` for the canonical pattern.
4. **FE in `apps/web`** (SEPARATE git repo `voco/voco.git`, not a submodule of monorepo). Wire prototype pages to Supabase via `@voco/db` clients + Server Actions. Replace fake `action="/route"` forms, not the markup.
5. **Test + review each step** — `pnpm typecheck && pnpm lint && pnpm build`; runtime check with `pnpm dev` (HTTP-level: render + guard redirects); dispatch a subagent code-review before declaring done; fix findings.
6. **Status + tick** — update the change `tasks.md`, then update `docs/build-plan.md` (US rows + tracker) from it. Tick legend is strict:
   - `[x]` = **every item in proposal's scope shipped**; zero open Defer for that row. Production-ready.
   - `[~]` = code merged but at least one item in scope is deferred *with named owner* (see Defer discipline). Stays `[~]` until owner ships.
   - `[ ]` = not started.
   "Defer:" text in the note column does NOT upgrade `[~]` to `[x]`. The note column is documentation, not authorization.

7. **Archive** — once a change ships (every defer has an owner, no `[ ]` left in Phase B):
   - Apply each `## ADDED Requirements` block from `openspec/changes/<id>/specs/<cap>/spec.md` to `openspec/specs/<cap>/spec.md` (append or merge). This keeps the spec baseline = production reality.
   - Move the change folder to `openspec/changes/archive/<YYYY-MM>-<id>/`.
   - The archived path becomes the canonical reference in build-plan notes. Active vs archived must be distinguishable from `ls openspec/changes/`.

8. **Commit** — split by concern: `feat(<id>): BE migrations + edge fns` · `feat(<id>): FE wiring` · `docs(<id>): openspec + build-plan` · `chore(<id>): archive`. FE commits in `apps/web` (own remote), monorepo bumps gitlink — see Commit discipline below.

## Defer discipline (before archiving)

Every line item in proposal `## Impact | Defer` and `tasks.md ## Deferred` MUST have a written owner *inline on the same line*. Three acceptable owner formats:
1. **Follow-up change id**: `→ m<id>-<slug>` referencing a change folder that already exists in `openspec/changes/`. Example: `Defer: DOCX parse → m7-ai-cv-extras`.
2. **Build-plan row**: `→ build-plan §⑨a [ ] DOCX` referencing a real `[ ]` line under that section (its own row, NOT merged into the note column of a `[x]` row).
3. **External ticket**: `→ VOCO-123` or `→ #45` (Linear/GH).

A line like `Defer: DOCX, tagline, cleanup` (no arrow, no owner) is unfinished scope, not defer — either ship it or delete it from the proposal.

**Why this rule exists.** `m7-ai-cv-bio` archived with 3 defer-without-owner in 2026-Q1; rediscovered by an audit 6 months later, mid-feature. Don't repeat.

## Module-change topology

- 1 module = N changes; each change is a single capability slice. Name `m<id>-<slug>` where `<slug>` is the capability, not the module name.
- ❌ `m1-auth-onboarding` + `m1-onboarding-wizard` (both span M1, scopes overlap) → confusing, prefer `m1-auth-signup`, `m1-onboarding-wizard`, `m1-auth-oauth-google`.
- ❌ `m11-rgpd` + `m11-i18n-foundation` (different capabilities, same module id, both vague) → already separate scopes, fine; just keep slug specific.
- ✅ `m7-ai-cv-bio` (US-005 baseline) → archived → `m7-ai-cv-extras` (DOCX + extract + retention). Each slice has its own change, its own archive.

## DB conventions (architecture §2/§3)
- 24 tables baseline (22 D-23 + `audiences_taxonomy`/`speaker_audiences`). ENUMs are native `CREATE TYPE`. PK `gen_random_uuid()` (pgcrypto in `extensions`).
- `org_id` ONLY on tenant-roots: `speakers`, `events`, `subscriptions`, `audit_log` (dormant Phase 1). `deleted_at` on PII tables.
- RLS on 100% `public.*`: owner (`auth.uid()=auth_user_id`), public (`public_visible AND status='active' AND deleted_at IS NULL`), admin (`is_admin()`), service_role via BYPASSRLS (no explicit policy needed). Helpers `owns_speaker`/`speaker_is_public` are SECURITY DEFINER with `set search_path`.
- pgvector `vector(1536)` + HNSW; extensions available on cloud: vector, pg_cron, pgmq, pgcrypto, pg_stat_statements, pgtap.

## Commit discipline (dual-repo)
- FE changes commit in `apps/web` (its own remote); `git fetch` + `git rebase origin/main` before push (other devs active). Stash pre-existing WIP you didn't author; never commit others' uncommitted files.
- Then in monorepo: `git add apps/web` to bump the gitlink pointer + commit BE/specs/docs. Split commits by concern (tooling / openspec / schema / FE-pointer).
- `.mcp.json` carries a token → gitignored; commit `.mcp.json.example` instead. Never bump the apps/web pointer to a tree that fails `build`.

## Common mistakes (hit for real)
- Brevo: SMTP relay needs the **SMTP key (`xsmtpsib-…`)**, NOT the API key (`xkeysib-…`); wrong key → `Error sending confirmation email` (HTTP 500 on signup). Hosted Supabase can't send mail without working custom SMTP.
- `@supabase/ssr` middleware `setAll` must write cookies to **both** `request.cookies` and `response.cookies`, or session refresh desyncs.
- Localized chip arrays are `readonly` tuples → component props must be `readonly string[]`.
- Provisional `voco-docs/data/*` are gitignored under `data/` — narrow the ignore; **dev/staging seed only, never production** until PM sign-off (`FALLBACK_DU`→`DECIDED`).
- After wiring auth, the `(app)` screens still render MOCK data (e.g. "Yann Arthus-Bertrand") — that is deferred data-wiring (M2/M7), not "done".
- `storage.objects` has trigger `protect_objects_delete` blocking direct SQL `DELETE`. Cleanup jobs MUST go through Storage REST API (edge fn + service role). pg_cron dispatches via `net.http_post` + vault-stored secret. Pattern: `0031_cv_cleanup_cron.sql` + `functions/cv-cleanup/`.
- Supabase MCP exposes `apply_migration`/`execute_sql` but NOT edge fn deploy. After writing `functions/<name>/`, deploy via CLI with PAT — agents cannot finish a BE slice through MCP alone.
- Build-plan tick `[x]` with `Defer:` notes in same row = lie. Use `[~]` until the deferred owner ships. (See `m7-ai-cv-bio` regression.)
- A change folder still in `openspec/changes/<id>/` (not under `archive/`) is *in flight*, regardless of how green its `tasks.md` looks. Move-to-archive is the production signal.

## Open decisions to carry
- **C2 admin claim** (M12): `is_admin()` reads `auth.jwt()->>'role'='admin'` — needs a GoTrue access-token hook to actually populate it.
- **Architect ratify 24 tables** (audiences exceed D-23's 22) in `architecture.md §2`.

## Verify gate (before declaring "done")

Run in order; do not skip even when confident:

1. `pnpm exec openspec validate <id> --strict` — passes.
2. `pnpm typecheck && pnpm lint && pnpm build` — all clean (warnings ok, errors not).
3. **MCP parity** — `mcp__supabase__list_migrations` count matches `ls supabase/migrations/*.sql | wc -l`. Cron jobs / vault secrets / RLS coverage verified via `execute_sql`.
4. **Edge fn deployed** if the change introduced one; secrets set; vault entries seeded if pg_cron dispatches via pg_net.
5. **Runtime check** — `pnpm dev`, hit the new pages; assert guard redirects + render 200.
6. **Subagent code-review** dispatched via `Agent(subagent_type=Explore)` on the diff; findings fixed (`[x] 3.4` in tasks.md).
7. **Defer audit** — every line in `## Defer`/`## Deferred` matches an owner pattern (see Defer discipline). No "Defer:" text in build-plan note column without a `[ ]` row, sibling change, or ticket id.
8. **Phase A vs Defer consistency** — no decision row is `[x]` decided while its subject sits in Defer.
9. **Tick honesty** — build-plan row uses `[~]` if any defer remains, only `[x]` when everything in proposal scope shipped.
10. **Archive** — change folder moved to `openspec/changes/archive/<YYYY-MM>-<id>/` and `openspec/specs/<cap>/spec.md` baseline updated. Skipping this leaves the next agent confused about what is shipped.

Only after all 10 → declare done and proceed to commit.
