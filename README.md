# Cloudwork|PRO AI connectors

Connect your Cloudwork|PRO account to an AI assistant. Every assistant talks to the same Cloudwork|PRO MCP
connector, and each person signs in with their own Cloudwork|PRO account, so their role and your company's AI
settings always apply. Your company needs the Cloudwork|PRO MCP add-on (included with Enterprise).

## Claude

This repository is a Claude plugin marketplace. The plugin adds the Cloudwork|PRO connector and skills that help
Claude use it well.

| Plugin | For |
|---|---|
| `cloudwork-pro-client` | Your Cloudwork|PRO account |
| `cloudwork-pro-client-dev` | Cloudwork|PRO's development environment, for testing only |
| `cloudwork-pro-client-staging` | Cloudwork|PRO's staging environment, for testing only |

**claude.ai (Team and Enterprise).** An organization owner opens the plugins page, chooses Add, enters
`https://github.com/cloudworkpro/ai-connectors`, and sets who gets the plugin. Each person then connects the
Cloudwork|PRO connector and signs in.

**claude.ai (individual plans).** Add the same URL from your own plugins page, then connect and sign in.

**Claude Code.**

```
/plugin marketplace add cloudworkpro/ai-connectors
/plugin install cloudwork-pro-client@cloudwork-pro
```

## Other assistants

Assistants that support custom MCP connectors can use the connector directly, without a plugin:

```
https://api.cloudworkpro.com/mcp
```

Add it as a custom connector in your assistant's settings and sign in with your Cloudwork|PRO account.
