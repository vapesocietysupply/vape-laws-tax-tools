# Vape Laws & Tax Tools

A free, read-only MCP server for U.S. vape laws and excise taxes, from [Vape Society Supply](https://vapesocietysupplies.com/). Add it to your AI assistant, then ask in plain words about vape taxes, shipping rules, licenses, filing deadlines and law changes in every state and Washington, D.C.

- **Server address:** `https://mcp.vapesocietysupplies.com/mcp`
- **Connection:** Streamable HTTP, with no sign-in, account or API key, and nothing to install
- **Full guide:** [Vape Laws & Tax Tools for AI assistants](https://vapesocietysupplies.com/vape-laws-tax-tools/)
- **Official MCP Registry name:** `com.vapesocietysupplies/vape-tools`

This repository holds the server’s documentation. The server itself runs at the address above.

## Add it to your AI assistant

In your AI app, add a custom connector (an MCP server), paste the server address and choose no sign-in.

| App | Where to add it |
| --- | --- |
| ChatGPT | Plugins › + › Add custom MCP server › Create as a plugin |
| Claude | Settings › Connectors › Add custom connector |
| Perplexity | Profile › All settings › Connectors › + Custom connector › Remote (paid plans) |
| Gemini CLI | Run `gemini mcp add --transport http vape-tools https://mcp.vapesocietysupplies.com/mcp` |
| Microsoft Copilot Studio | Your agent › Tools › Add a tool › New tool › Model Context Protocol |
| Mistral’s Le Chat | Side panel › Intelligence › Connectors › + Add Connector › Custom MCP Connector |
| GitHub Copilot in VS Code | Command Palette › MCP: Add Server › HTTP |

Apps that use an `mcpServers` config file can add:

```json
{
  "mcpServers": {
    "vape-laws-tax-tools": {
      "url": "https://mcp.vapesocietysupplies.com/mcp"
    }
  }
}
```

## Tools

| Tool | What it answers |
| --- | --- |
| `vape_tax` | The state and local excise tax on vapes and nicotine pouches, for an online order or a store’s wholesale order, one product or up to 20 at once. Each estimate shows how the tax is figured, who charges it and the state’s official source. |
| `check_shipping` | Which kinds of vape products can ship to a state or ZIP code under its laws, with state directory lists, flavor bans and city and county rules. |
| `search_guides`, `list_guides`, `read_guide` | Our guides to state vape laws, excise taxes, the PACT Act, vaping basics and coil and pod compatibility, with their last-updated dates. |
| `find_coils` | Which replacement coils and pods fit a vape kit, pod system, mod or tank. |
| `state_licenses` | The licenses, permits and registrations a business needs to sell vapes in a state, with the agency, fee and renewal. |
| `filing_deadlines` | When a state’s vape tax returns are due, plus the PACT Act report due by the 10th of each month. |
| `law_changes` | Dated changes to vape laws and taxes by state, coming ones first, each with its official source. |

The tools only read information, so they can’t see or change any order, cart or account. To keep them fast for everyone, each connection can only make so many requests per minute, hour and day.

## Try asking

- “What’s the vape tax on two 60 mL bottles of e-liquid shipped to Chicago?”
- “Can disposable vapes ship to Iowa?”
- “What licenses do I need to sell vapes in Pennsylvania?”
- “When is my next Ohio vape tax return due?”
- “What vape law changes are coming in the next six months?”
- “What coils fit a SMOK TFV18?”

## Privacy

Vape Laws & Tax Tools never asks who you are. We keep counts only: which tool, when, whether it worked and the assistant’s name. We don’t keep the questions. See our [Privacy Policy](https://vapesocietysupplies.com/privacy-policy/).

## Questions or a wrong answer?

If your AI assistant gives an answer that looks wrong, tell us on our [contact page](https://vapesocietysupplies.com/contact-us/) and we’ll check it.

## About

Vape Laws & Tax Tools is published by Vape Society Supply (IPurchase Online dba Vape Society Supplies), Columbia, Missouri, for adults 21 and older and for businesses. Laws and tax rates change, so check the date and the official source each answer gives.

General information, not legal or tax advice. Please consult a legal or tax advisor.
