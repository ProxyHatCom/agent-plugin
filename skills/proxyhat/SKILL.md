---
name: proxyhat
description: Use when a task needs a proxy — scraping a site that blocks datacenter IPs, checking how a page looks from another country or city, rotating IPs for search results, or keeping one IP for a login session. Gets ready residential, mobile or ISP proxy URLs from the ProxyHat MCP server.
---

# ProxyHat proxies

The ProxyHat MCP server (`https://api.proxyhat.com/mcp`) gives you proxy URLs on residential, mobile and ISP IPs. The user signs in with OAuth the first time a tool is called.

## Get a working proxy

1. `get_account` — check the traffic balance and how much is free to assign (`available_to_assign_gb`).
2. `list_sub_users` — reuse an existing sub-user. If there is none, `create_sub_user` with a traffic limit taken from the free balance. The proxy works a few seconds after it is created.
3. `list_locations` — find the location code you need (country, then region, then city; ISPs need a country). Search by name with `query`.
4. `get_proxy_url` — returns a ready URL plus a `connection_id`. Nothing is charged for this call; change the settings and call again for another location.
5. `test_proxy` with that `connection_id` — shows the exit IP, country and city and whether the country matches. It spends a few KB of the sub-user's traffic.

## Pick the session type

- `rotating` — a new IP on every request. Best for search engines and wide crawls.
- `sticky` — the same IP for `sticky_minutes`. Use for logins, carts, multi-step flows.
- `norotate` — the IP never changes.

Use one `session_id` per parallel worker and keep it to 4–5 connections per session; more parallel tunnels on one session start to fail.

A city needs its region too. Set `mobile` for mobile carrier IPs.

## Traffic and money

- `get_usage` — traffic for the last 24 hours, 7 days or 30 days.
- When the balance runs low: `list_plans`, then `get_checkout_link`. The user opens the link and pays; never pay on their behalf. After a purchase, raise the sub-user's limit with `update_sub_user`: buying only adds to the account balance.

## Static ISP proxies

`list_isp_proxies` lists static IPs bought for a fixed term; `test_isp_proxy` checks each protocol on one of them.

Docs: https://docs.proxyhat.com/mcp
