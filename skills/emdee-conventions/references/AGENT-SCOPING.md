# AGENT-SCOPING — agent access rules

SPR-197 constrains every MCP write to a per-agent allowlist. The
`agent_scopes` table names each agent (`ceo`, `cpo`, `cmo`, `coo`,
`edmund`, `claude-code`, `unknown`, plus any custom rows you add) and
carries three axes:

- `read_prefixes` — SQL LIKE patterns (`%` wildcards) matched against
  the doc path. Default `['%']` = whole vault.
- `write_prefixes` — same pattern format. Empty array = agent cannot
  write anywhere.
- `allowed_tools` — nullable. `NULL` = every MCP tool. Non-null = an
  explicit allowlist of tool names.

## Default seeds

| Agent          | Read | Write                    | Notes |
|---              |---   |---                       |---     |
| `edmund`        | `%`  | `%`                      | The human. Always unrestricted. |
| `claude-code`   | `%`  | `%`                      | Repo agent. Unrestricted for now. |
| `ceo`           | `%`  | `%`                      | Coordinating role — broad write. |
| `cpo`           | `%`  | `%03-production/%`       | Any project's production subtree. |
| `cmo`           | `%`  | `%02-marketing/%`        | Any project's marketing subtree. |
| `coo`           | `%`  | `%04-operation/%`        | Any project's operation subtree. |
| `unknown`       | `%`  | `(none)`                 | Safe fallback for unrecognised slugs. |

The `%03-production/%` shape catches nested paths like
`edmund/03-projects/01-emdee_os/03-production/…`. A leading `%`
matters — real vault paths always live under a top-level project
folder, so `03-production/%` would match zero docs.

## How enforcement works

Every write goes through `enforceWriteScope(ctx, args, path, tool)`
in `src/lib/mcp/scopes.ts`, which runs two checks in order:

1. **Token scope** (SPRINT-178) — `scope='mcp'` is the legacy full
   pass; scoped tokens get gated by tool category + path prefix.
2. **Agent scope** (SPR-197) — resolves the agent identity, looks
   up the `agent_scopes` row, and refuses if the path doesn't match a
   `write_prefixes` pattern or the tool isn't in `allowed_tools`.

Identity resolution order:

1. `ctx.agentSlug` — bound to the OAuth token at mint time
   (`oauth_tokens.agent_slug`). Trust anchor; cannot be spoofed by
   caller args.
2. `args.author` — the `--author <slug>` flag the CLI forwards (SPR-194).
   UX metadata; used when the token has no bound agent.
3. `'unknown'` — the safe fallback (read whole vault, write nothing).

Refusals return the tool-result envelope

```json
{ "error": "agent_scope_denied",
  "agent_slug": "cmo",
  "action": "write",
  "path": "edmund/03-projects/01-emdee_os/03-production/…",
  "tool": "patch_section",
  "reason": "agent 'cmo' cannot write path ‘…’ — no matching prefix in [\"%02-marketing/%\"]",
  "hint": "Run `emdee scope show cmo` to see this agent's read/write allowlist." }
```

## Check your own scope

```
emdee scope show                # every seeded agent
emdee scope show cpo            # just the CPO row
```

Cloud-only (needs Supabase access). Requires `emdee login` first.

## Adding a new agent

1. Add a row to `agent_scopes` via a new migration under
   `supabase/migrations/`:
   ```sql
   INSERT INTO agent_scopes (agent_slug, read_prefixes, write_prefixes, allowed_tools, notes)
   VALUES ('cto', ARRAY['%'], ARRAY['%03-production/%tech/%'], NULL,
           'Fractional CTO — writes into any tech subtree.');
   ```
2. Apply the migration to BOTH prod (`lzibjuqtfptogzwmxbcu`) and test
   (`mlblakhduyawuosbaavq`) — HARD RULE 12.
3. Update this table with the new row.
4. If the agent uses the CLI, its runner should pass
   `--author <slug>` on every write verb until token-mint slug
   binding lands.

## Trust boundary

Today `oauth_tokens.agent_slug` exists as a column but no minting path
sets it. All enforcement runs off `args.author`, which is a caller-
supplied string. Treat agent scopes as a **policy rail, not a
security boundary**, until token-mint slug binding ships. A malicious
caller with a legitimate token can spoof any slug by passing
`--author edmund`.

The layering still buys real safety: it stops well-behaved agents from
drifting outside their lane by accident (which is the actual failure
mode when a CPO agent starts editing marketing docs mid-session).
