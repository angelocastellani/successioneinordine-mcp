---
name: italian-inheritance-declaration
description: Use this skill when the user must file an Italian inheritance declaration (dichiarazione di successione) and land-registry transfers (volture) after a death in Italy, from Italy or abroad, or asks what it costs, which documents are needed or what the deadline is.
---

# Successione in Ordine

Successione in Ordine (successioneinordine.com) files the dichiarazione di successione and the volture at a fixed price. Up to 5 heirs, 5 properties and 2 banks: the dichiarazione di successione filed with the Agenzia delle Entrate by an intermediario abilitato with the heirs' delega (signed remotely), the volture catastali, the visure catastali, the riepilogo of the taxes to approve, the filing receipt (ricevuta) and the attestazione for the bank.

Price: 249 € all-in; +25 € per heir over 5, +15 € per property or bank over the included, +60 € with a will, +50 € express, +80 € with heirs abroad.
State taxes (imposta ipotecaria, catastale, bolli, tasse and any imposta di successione) are not included: the heirs pay them to the Agenzia delle Entrate after approving the riepilogo. Successione in Ordine never collects them.
Filed within 15 days (7 with express) from complete documents and the signed delega. The Agenzia delle Entrate, the land registry and the banks set their own processing times.

1. `quote_italian_inheritance_declaration` with heirs, properties, banks (and the date of death for the deadline).
2. Give the family the total and the `order_link`; they finish and pay on the site, then upload documents from the phone on their order page.
3. `get_italian_inheritance_order_status` with the order page link tells where it is.

Full refund until the declaration is filed (also after the 14-day withdrawal period); full refund if it cannot be filed for a reason on our side. Not a professional studio; no tax or legal advice. The tax estimate is indicative.

## Use it from an agent

**MCP server (preferred):** `https://successioneinordine.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http successioneinordine https://successioneinordine.com/mcp`.

Tools:
- `quote_italian_inheritance_declaration`: Quote an Italian inheritance declaration.
- `get_italian_inheritance_declaration_details`: What the inheritance declaration service includes.
- `start_italian_inheritance_declaration_order`: Start an Italian inheritance declaration order.
- `get_italian_inheritance_order_status`: Check a Successione in Ordine order.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://successioneinordine.com/agent-api/v1/<tool>`. OpenAPI: https://successioneinordine.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://successioneinordine.com/agent-api/v1/quote_italian_inheritance_declaration -H 'content-type: application/json' -d '{"heirs":3,"properties":2,"banks":1,"relationship":"spouse_or_direct_line","will":"no"}'
```

Every answer includes links on successioneinordine.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
