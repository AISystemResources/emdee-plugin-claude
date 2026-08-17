# WRITE-DISCIPLINE — rules for every vault write

Read before any write to the vault. These rules keep OCC (optimistic concurrency control) intact, keep authorship attributable, and keep destructive ops non-destructive.

## OCC hydration (`--expected-hash`)

Every destructive write (`patch-section`, `patch-preamble`, `move-doc`, `write-doc`) is version-guarded. The write payload carries `--expected-hash <hash>` from a prior read.

- **Post-SPR-193 (CLI 0.9+): the server auto-hydrates the expected hash** when the CLI omits it — it reads the current section hash and stamps the payload server-side. Day-to-day you no longer need to run `get-doc` before every patch.
- **`--no-auto-hash` escape hatch:** pass it when you *have* a hash and want the classic OCC contract (stale hash → `version_conflict`, refetch + retry). Use it on multi-step edits where you read once and want to detect that someone raced you.
- A stale hash still returns `version_conflict`. Refetch, reconcile, retry.

## `--author <slug>` (SPR-194)

Every write verb (`patch-section`, `append-section`, `create-child`, `add-association`, `move-doc`, `rename-doc`, `trash-doc`, `restore-doc`, `delete-doc`, `write-doc`, `distill-doc`, `materialize-subgroup`, `split-doc`, `patch-preamble`) accepts `--author <slug>`.

- Slug format = agent name (kebab-case) or `edmund` for the human.
  - Examples: `--author claude-code`, `--author edmund`, `--author whatelzai-cmo`.
- The slug lands in vault attribution columns (`created_by` / `updated_by`). Skipping it leaves the row null and forfeits the audit trail.
- **Convention: always pass `--author` on every write.** Agents pass their own slug; humans pass `edmund`.

## Preview rule (destructive overwrites)

- **`write-doc` is destructive**: it replaces the file wholesale and silently drops any section not in the new payload. **Always run `write-doc-preview` first** to see the diff, then run `write-doc` with the same payload.
- `patch-section`, `append-section`, `create-child`, `add-association`, `patch-preamble` are non-destructive at the section level — no preview required (still respect OCC).

## Asset docs (images / videos / audio / PDFs)

For asset docs, use the universal sidecar shape (`.md` doc + binary in a per-type Supabase bucket) documented in **ARC-004-ASSET-LIBRARY**. Video, audio, and PDF links in doc bodies render inline previews in the vault via URL-extension detection (`[video](url.mp4)`, `[audio](url.mp3)`, `[PDF](url.pdf)`); images keep the classic `![alt](url.png)` shape. Vault docs are always `.md` — never upload a raw binary as if it were a doc (LRN-007 / SPR-201).

## Empty-write refusal

The CLI refuses empty-payload writes: `write-doc` with a zero-byte body, `patch-section` with empty content, etc. If you meant to clear a section, `patch-section` with a single space or an explicit stub — never an empty string. If you meant to delete the doc, `trash-doc`.

## Reciprocal-edges rule

For any relationship section (`## Child of`, `## Parent of`, `## Associated with`), prefer the atomic multi-side tool over raw `patch-section`:

| Instead of… | Use… |
|---|---|
| Two `patch-section` calls (child's Child of + parent's Parent of) | `emdee create-child` |
| Two `patch-section` calls on both docs' Associated with | `emdee add-association` |
| Three `patch-section` calls to reparent | `emdee move-doc` |
| Search+replace across every doc referencing a title | `emdee rename-doc` |

If you must `patch-section` a relationship heading, patch both sides in the same turn. No exceptions — an asymmetric edge fires `asymmetric_parent_edge` / `asymmetric_child_edge` and mis-renders the graph.

## Per-project Supabase MCP pattern

Every project that reads/writes its own Supabase project should scope its MCP registration to `.claude/settings.local.json` at the repo root — not to the global user-level settings. Reasoning:

- The MCP project-ref is repo-specific; global registration cross-contaminates (an agent in `emdee/` picks up `whatelz_ai`'s Supabase and writes to the wrong DB).
- `.claude/settings.local.json` is gitignored and per-checkout — matches how project-scoped API keys live.
- The pattern: one `mcp__<projectslug>_supabase` server per repo, registered in that repo's `.claude/settings.local.json`, with `SUPABASE_ACCESS_TOKEN` sourced from a local `.env` file. Never put the token in a checked-in file.

## Learnings this flows from

- **LRN-001 — git checkout leaks background-agent uncommitted work to the new branch.** Use `git worktree add` (or Agent-tool worktree isolation) when running parallel agents; never share a checkout.
- **LRN-002 — GITHUB_TOKEN does not trigger downstream workflows.** CI-triggered pushes with the default token won't fire follow-on workflows; use a PAT or `workflow_dispatch` when chaining.
- **LRN-003 — esbuild traverses Next internals.** Bundling scripts that import from `next/*` can drag the whole framework in; keep script imports narrow.
- **LRN-004 — npm Trusted Publisher OIDC checklist.** Provenance-verified publish requires the repository field + workflow filename + npm version matrix all lining up.
- **LRN-005 — static `next/*` imports die on Node 24.** Prefer dynamic imports for Next runtime helpers (e.g. `next/cache`) in CLI code that ships to end-user Node versions.
