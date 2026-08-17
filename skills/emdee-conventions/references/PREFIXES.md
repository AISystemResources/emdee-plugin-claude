# PREFIXES — the 3-letter doc taxonomy

Every non-hub doc in a project's `03-production/` tree uses a 3-letter prefix + a number. The prefix declares the doc's kind; the number is the identifier. Never mix kinds in one file.

## Taxonomy

| Prefix | Kind | Numbering | Notes |
|---|---|---|---|
| `SIG` | Signal | Chronological, monotonic | Customer-grounded evidence. Entry point that triages into a sprint. |
| `SPR` | Sprint | Chronological, monotonic | One shippable unit of work. Spec lives under `02-sprints/`. |
| `LRN` | Learning | Chronological, monotonic | Distilled rule earned from doing. Read before touching a new surface. |
| `LOG` | Log | Chronological, monotonic | Shipped-sprint history / post-hoc record. |
| `DEC` | Decision | Chronological, monotonic | Architectural or product decision record (ADR-style). |
| `ARC` | Architecture | Numbered by domain | Structural/system reference doc. Not chronological — pick a stable number per architectural surface. |
| `PAT` | Pattern | Numbered by domain | Reusable code/design pattern. Not chronological. |
| `RUN` | Ralph-run | Chronological, monotonic | Autonomous agent run record — inputs, iterations, outcome. |

## Chronological vs numbered-by-domain

- **Chronological (`SIG` / `SPR` / `LRN` / `LOG` / `DEC` / `RUN`):** append-only ledger. Numbers rise strictly with time. Gaps from abandoned or renumbered docs are OK — the number is just an ID.
- **Numbered-by-domain (`ARC` / `PAT`):** stable, per-surface. Pick the next unused number in that domain; the number encodes place, not time.

## Rules

- **Per-project scope.** `SPR-042` in `01-emdee_os` is unrelated to `SPR-042` in `02-whatelz_ai`. Numbers restart per project.
- **Monotonic within a kind.** Don't reuse a number even if the doc is trashed. Move to `graveyard/` and skip that ID.
- **Gaps are OK.** If `SPR-057` was cancelled before it shipped, `SPR-058` still lands next. No renumbering.
- **Filename encodes both.** `SPR-196-SKILL-SPLIT.md`, not `196-skill-split.md` or `SPR-SKILL-SPLIT.md`.
- **Title includes the parent chain prefix.** `EMDEE_OS — SPR-196 — split emdee-conventions skill`. Renderer strips ancestor prefix for display.

## When to pick which

- New customer signal, PR feedback, support ticket → `SIG`.
- Shippable work with acceptance criteria → `SPR`.
- Rule earned by getting burned → `LRN`.
- Post-mortem or record of a shipped sprint → `LOG`.
- "We chose X over Y for reasons Z" → `DEC`.
- Reference doc for a subsystem shape → `ARC`.
- Reusable code/design idiom → `PAT`.
- Autonomous run log (Ralph loops) → `RUN`.
