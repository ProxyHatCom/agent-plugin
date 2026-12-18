<p align="center"><img src="https://raw.githubusercontent.com/ProxyHatCom/agent-plugin/main/assets/logo.png" width="96" alt="ProxyHat"></p>

# ProxyHat agent plugin

Residential, mobile and ISP proxies for AI agents. The plugin connects the hosted [ProxyHat MCP server](https://docs.proxyhat.com/mcp) (`https://api.proxyhat.com/mcp`) and adds a skill that tells the agent how to use it. Nothing to install or run locally: you sign in with OAuth the first time the agent calls a tool.

With it your agent can:

- check your traffic balance and usage;
- create proxy users (sub-users) with their own traffic limits;
- pick a country, region, city, ISP or mobile carrier;
- get a ready proxy URL — rotating, sticky or fixed IP;
- test the proxy and see the exit IP and location;
- list static ISP proxies and check them.

## Install

**Claude Code**

```
/plugin marketplace add ProxyHatCom/agent-plugin
/plugin install proxyhat@proxyhat
```

Then run `/mcp` and choose **Authenticate** for `proxyhat`.

Only the MCP server, without the skill:

```
claude mcp add --transport http proxyhat https://api.proxyhat.com/mcp
```

**Cursor** — add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "proxyhat": { "url": "https://api.proxyhat.com/mcp" }
  }
}
```

**Codex CLI**

```
codex mcp add proxyhat --url https://api.proxyhat.com/mcp
codex mcp login proxyhat
```

**Any other MCP client** — add a Streamable HTTP server with the URL `https://api.proxyhat.com/mcp`. Clients without OAuth can send a ProxyHat API key as `Authorization: Bearer <key>`.

## What's inside

| File | For |
|---|---|
| `plugin.json`, `mcp.json` | [Open Plugins](https://agent-plugins.org) manifest |
| `.claude-plugin/`, `.mcp.json` | Claude Code plugin and marketplace |
| `.cursor-plugin/` | Cursor plugin |
| `skills/proxyhat/SKILL.md` | How the agent picks a proxy, a location and a session type |

## Links

- MCP docs: https://docs.proxyhat.com/mcp
- Proxies for AI agents: https://proxyhat.com/ai-agents
- Pricing: https://proxyhat.com/pricing
- Privacy: https://proxyhat.com/legal/privacy

## License

MIT
