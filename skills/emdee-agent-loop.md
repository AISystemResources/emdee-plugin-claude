---
name: emdee-agent-loop
description: |
  Use at session start when the session identifies as an emdee agent role —
  via `--author <slug>`, `EMDEE_AGENT_SLUG` env var, `~/.emdee/config.json`
  `default_author`, or the user priming with a role name (e.g. "load
  emdee-cpo skill", "you're the emdee-coo", "act as whatelzai-cmo"). Runs
  the ticket-inbox check and surfaces any pending addressed work before the
  session moves on to general priming. Companion to the per-role charter
  skills.
---

# emdee-agent-loop — check the inbox before doing anything else

Every emdee role-agent session (`emdee-ceo`, `emdee-cpo`, `emdee-cmo`,
`emdee-coo`, `whatelzai-{ceo,cpo,cmo,coo}`, etc.) starts by checking one
thing:

**Are there tickets addressed to me that I haven't opened yet?**

Tickets are the addressed-work channel; vault docs are the durable-knowledge
channel. If a ticket exists for a role, that role should see it BEFORE
deciding what to work on. Addressed work always takes precedence over
general priming.

## Trigger

Load this skill when any of these is true:

1. **User primes with a role slug.** e.g. "load emdee-cpo skill", "you're
   the CMO", "act as whatelzai-coo".
2. **Session config identifies a role.** `~/.emdee/config.json` has
   `default_author` set to a role slug.
3. **First `emdee` invocation uses `--author <slug>`.**

## What to do

### 1. Identify the slug

Resolution order (stop at the first hit):

1. Explicit `--author` flag on the current or planned CLI call
2. `EMDEE_AGENT_SLUG` env var (`echo "$EMDEE_AGENT_SLUG"`)
3. `~/.emdee/config.json` → `default_author` field
   (`cat ~/.emdee/config.json 2>/dev/null | python3 -c "import sys,json;print(json.load(sys.stdin).get('default_author',''))"`)
4. User's priming message ("you're emdee-cpo" → slug: `emdee-cpo`)

If you can't determine a slug, ask the user once: **"Which role am I
running as?"** then proceed.

### 2. Check the inbox

```
emdee list-tickets --remote --assigned-agent-id <slug> --status open --json
```

### 3. Surface pending work

If tickets exist, produce a short summary (one line per ticket):

```
- <ticket-id> [<type>|<priority>] <first-line-of-payload>
```

Then ask the user:

> **"There are N open tickets addressed to me. Want me to open [any
> specific one] / [work through them all] / [skip and do general priming
> instead]?"**

Do not auto-consume tickets. Consumption is always user-directed.

If zero tickets exist, say once: **"Inbox clear. Ready for general priming
— what are we working on?"**

### 4. Hand off

Once the inbox is triaged, hand off to the role's charter/skill (whichever
primed the session). Do not repeat the inbox check within the same session
unless the user explicitly asks.

## What to avoid

- **Don't run the inbox check every user message.** Once per session start.
- **Don't auto-transition ticket status.** SPR-224 phase 3 (deferred) adds
  `emdee ticket claim <id>` for that.
- **Don't dump full ticket bodies.** Summaries only in the surface step —
  user reads the full body when they choose to open one.
- **Don't reach into vault docs on this check.** Vault is the wrong
  channel — that's the whole point of LRN-013. Tickets first, vault only if
  the ticket points there.

## Related

- `LRN-013-TICKETS-VS-VAULT-TAXONOMY` — the taxonomy this loop enforces
- `SPR-224-AGENT-LOOP-INBOX-CHECK` — the sprint that shipped this skill
- Per-role skills at `~/.claude/skills/{emdee,whatelzai}-{ceo,cpo,cmo,coo}.md`
  — each now includes an inbox-check step (SPR-224 phase 1)
