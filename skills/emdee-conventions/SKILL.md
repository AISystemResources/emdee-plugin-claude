---
name: emdee-conventions
description: |
  Use whenever reading or writing an EMDEE vault via the `emdee` CLI. Covers
  the 5-node OS layer, doc shape (H1 + blockquote + relationship sections),
  edge discipline, path conventions, and pointers to on-demand references
  for prefix taxonomy, write-discipline, and agent scoping.
---

# EMDEE conventions — core (always loaded)

You are working inside an EMDEE vault. Every doc is plain markdown. Humans browse it through the Next.js renderer at [emdee.tech](https://emdee.tech); you read and write the same files through the `emdee` CLI. The vault is the source of truth — anything you say must trace back to a file the user wrote.

## Session-start reading order

1. Read the project's `LEARNINGS` hub for the surface you're about to touch.
2. Read the relevant `CONTEXT` / project root doc so you know the "why".
3. Only then start writing. Skip either step and you'll re-derive a rule the vault already encodes.

## The 5-node OS layer (virtual system nodes)

Every vault has 5 canonical top-level docs plus one owner node. **These are virtual** — they appear in every read without being on disk. Edit them and your version wins.

| Node | Purpose |
|---|---|
| `EMDEE` | Vault root |
| `VAULT` | Private notes, projects, knowledge |
| `SHARED` | Content shared into this vault (cloud only) |
| `GRAVEYARD` | Archived / retired docs |
| `ASSETS` | Images, videos, audio, documents (legacy: `IMAGES`, still resolvable for one release) |
| `<YOUR-NAME>` | Personal subtree, one per user, uppercase |

## Doc shape

```md
# TITLE

> One-line blockquote summary — routing sees this.

## Child of
* [[PARENT]]

## Parent of
* [[CHILD1]]

## Associated with
* [[CROSS-TREE-NODE]] — optional prose

## Notes
Freeform content.
```

Rules the lint enforces: one parent per doc, no sibling associations (share a parent already), reciprocal edges (both sides), first wiki-link on a bullet = declared edge, sibling order derived (never declared).

## Path conventions

- **Filenames UPPERCASE with HYPHENS:** `EDMUND.md`, `HANDSTAND-BALANCE-DRILL.md`.
- **Folders lowercase:** `edmund/personal/philosophy/CLARITY-IS-POWER.md`.
- **Hub sits next to folder:** `edmund/personal/PHILOSOPHY.md` (hub) + `edmund/personal/philosophy/*` (children).

## Vault protocol at a glance

- **Write via the `emdee` CLI + tools, never blind chat.** Every durable decision, rule, or fact goes into a named doc immediately.
- **Reciprocal edges:** prefer atomic multi-side tools (`create-child`, `add-association`, `move-doc`, `materialize-subgroup`) over raw `patch-section` on relationship headings. If you must patch a `## Child of`, patch the parent's `## Parent of` in the same turn.
- **Append over overwrite:** prefer `append-section` / `patch-section` / `create-child`. `write-doc` silently drops any section not in the new payload — always run `write-doc-preview` first.
- `--remote` routes through the authenticated cloud vault; omit for local mode.

## On-demand references

Load these when the task calls for them. Don't preload — they cost tokens.

- **`references/PREFIXES.md`** — read when authoring a new doc that uses a 3-letter prefix (SIG / SPR / ARC / LRN / LOG / DEC / PAT / RUN). Covers taxonomy, numbering, chronological-vs-domain rules.
- **`references/WRITE-DISCIPLINE.md`** — read before any write. Covers OCC hydration (`--expected-hash`), the `--author` flag, preview requirements, empty-write refusal, per-project Supabase MCP pattern, and the LRN-001..005 rules those flow from.
- **`references/AGENT-SCOPING.md`** — read when adding or modifying an agent's vault access (CEO / CPO / CMO / COO).

## When in doubt

- `emdee lint-doc --path X --remote` — surface every warning code the doc trips.
- `emdee get-doc --path X --remote --full` — see current state including per-section hashes.
- Read the source of truth: `emdee get-doc --path "edmund/03-projects/01-emdee_os/03-production/03-LEARNINGS.md" --remote --full`.
