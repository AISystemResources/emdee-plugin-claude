# emdee-plugin-claude

The **Emdee plugin for Claude Code + Claude.ai** — a markdown knowledge graph shared by humans and their AI agents. Bundles the [emdee.tech](https://emdee.tech) MCP server + skills that teach vault conventions and workflows.

## What you get

- **MCP connector** — Emdee vault accessible via `https://emdee.tech/api/mcp` (OAuth PKCE flow the first time you connect).
- **Skills** — `emdee-conventions`, `emdee-onboarder`, `emdee-summariser`, `emdee-describe-asset`, `emdee-describe-image`. Auto-loaded into your Claude Code session.
- (Coming in v1.1) — role-specialized skills (`emdee-cmo`, `emdee-cpo`, etc.) + a seed-project-roles CLI verb.

## Install (Claude Code)

```
/plugin marketplace add AISystemResources/emdee-plugin-claude
/plugin install emdee@aisystemresources
/reload-plugins
```

Then run `emdee login` to authorize your vault (OAuth PKCE, opens a browser once).

## Install (Claude.ai)

Settings → Customize → Plugins → Browse → search "emdee" → Install.

## The CLI

The plugin ships **only** the Claude Code integration + skills. The `emdee` CLI (`npm install -g @aisystemresources/emdee`) is a separate install — grab it if you want to use Emdee from any terminal, not just inside Claude Code.

## Sibling plugins

- **[emdee-plugin-codex](https://github.com/AISystemResources/emdee-plugin-codex)** — OpenAI Codex adapter (in progress)
- **[emdee-plugin-gemini](https://github.com/AISystemResources/emdee-plugin-gemini)** — Google Gemini Spark adapter (in progress)

All three consume the same MCP endpoint + same skill definitions. Different vendor manifest, same product.

## Product + docs

- Home + product: [emdee.tech](https://emdee.tech)
- Code (the vault renderer + MCP server + CLI): [AISystemResources/emdee](https://github.com/AISystemResources/emdee)
- License: MIT
