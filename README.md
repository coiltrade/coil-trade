# Coil

Coil is the stock market MCP server that gives your AI judgment, not just prices. It scores US stocks and ETFs on a board that refreshes about every 5 minutes during US market hours, and your agent reads it over MCP, HTTP or x402.

Coil is read-only: it places no orders and has no access to your accounts. The live record comes from Coil's own brokerage account, published win or lose.

## Connect your agent

MCP address (free sample, no key, no account):

```
https://mcp.coil.trade/mcp
```

- **Claude:** open Coil in the connector directory, https://claude.ai/directory/connectors/coil, and press Connect. Or add it by hand: Customize, Connectors, Add, Add custom connector, name it "Coil" and paste the address.
- **ChatGPT:** install from the plugin directory, https://chatgpt.com/plugins/plugin_asdk_app_6ae23aaf58248191bc25858dedce26c9. Or open https://chatgpt.com/plugins, press +, choose Add custom MCP server, paste the address and leave authentication off. Custom servers depend on your ChatGPT plan.
- **Claude Code:** `claude mcp add --transport http coil https://mcp.coil.trade/mcp`
- **Codex:** `codex mcp add coil --url https://mcp.coil.trade/mcp`
- **Cursor, VS Code and other MCP apps:** install links and the generic config are at https://coil.trade/connect. For any other client, add a remote HTTP server at the address above.

Coil Live subscribers enter their key as an `X-License-Key` header where the app supports custom headers.

## Products

- **Free:** $0. MCP sample with the morning brief, regime, buy list and single-stock reads.
- **Coil Scanner:** $19/mo or $159/yr, 7 days free. The full board in your browser.
- **Coil Live:** $49/mo or $419/yr, 7 days free. The board and rulebook served to your agent over MCP. Includes Scanner.
- **Coil Mirror:** $99/mo or $999/yr, no trial. A short message after each fill by Coil's engine (beta). Includes Live and Scanner.
- **Coil Brief:** $9/mo or $75/yr, sold on Substack. A daily macro brief by email.

Pay-per-read over x402: endpoints: see https://coil.trade/.well-known/x402

Prices change on the site first. Current plans: https://coil.trade/pricing

## Links

- Site: https://coil.trade
- Public record, the live engine record: https://coil.trade/results
- Learn: https://coil.trade/learn/
- For agents: https://coil.trade/agents
- Manifest: https://coil.trade/.well-known/coil.json
- llms.txt: https://coil.trade/llms.txt
- Open-source harness (separate repo): https://github.com/coiltrade/coil-agent

## Retired

The $29 downloadable engine and dashboard, and Coil Sync, are no longer sold or supported. Coil's current products are the hosted ones above.

## Research, not advice

Research, not advice. Coil is an impersonal publication, not investment advice or a managed account, and it guarantees no result. You can lose money, including all of it in leveraged ETFs. Backtests are research, not returns.
