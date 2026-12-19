# Successione in Ordine MCP server

Italian inheritance declaration (dichiarazione di successione) filed online at a fixed price.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://successioneinordine.com/mcp`. Official MCP Registry name: `com.successioneinordine/successioneinordine`. Docs: https://successioneinordine.com/agents

## Tools

- `quote_italian_inheritance_declaration`: Use this when someone must file an Italian dichiarazione di successione (inheritance declaration) with the volture catastali and asks what it costs or by when. Pass the number of heirs, properties and banks. Returns the fixed price line by line (249 € all-in up to 5 heirs, 5 properties, 2 banks; extras listed), what is and is not included, an estimate of the state taxes the heirs pay, the 12-month deadline if the date of death is given, filing time, refunds and the order link. Complex estates (companies, assets abroad, disputes) get a quote-request link instead. Do not use for tax or legal advice. Free.
- `get_italian_inheritance_declaration_details`: Use this when someone asks what Successione in Ordine does, what is included in the 249 € price, which documents the family must gather for an Italian succession, who files it, the limits of the fixed price, or the refund rule. Returns the inclusions, the documents (in Italian with English notes), what the family receives, the extras, the cases that need a quote, filing times and refunds. Do not use for a price on a specific estate: use quote_italian_inheritance_declaration. Free.
- `start_italian_inheritance_declaration_order`: Use this when the family is ready to order the dichiarazione di successione. Returns the order link with the heirs, properties, banks, will, extras and (if given) the date of death filled in, plus the total. On that page they add the deceased's name and town and their own contacts, and pay by card; nothing is created or charged by this call. Do not use only to compare prices: use quote_italian_inheritance_declaration. Free; the service is 249 € all-in up to the included limits.
- `get_italian_inheritance_order_status`: Use this when a family that already ordered asks where their Successione in Ordine order is. Pass the order page link from the confirmation email (successioneinordine.com/ordine/…) or the id in it. Returns the status (awaiting payment, paid and waiting for documents, documents complete, declaration filed, completed with volture, cancelled) with the Italian label and the order page link; no names, emails or estate details. Do not use for new quotes. Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://successioneinordine.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http successioneinordine https://successioneinordine.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/successioneinordine-mcp` then `/plugin install successioneinordine@successioneinordine-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/successioneinordine-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=successioneinordine&config=eyJ1cmwiOiJodHRwczovL3N1Y2Nlc3Npb25laW5vcmRpbmUuY29tL21jcD9zcmM9Y3Vyc29yIn0=)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522successioneinordine%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fsuccessioneinordine.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://successioneinordine.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/successioneinordine-mcp` (skill `italian-inheritance-declaration`)
- **No MCP?** POST JSON to `https://successioneinordine.com/agent-api/v1/<tool>` ([OpenAPI](https://successioneinordine.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://successioneinordine.com/privacy · Support: hello@successioneinordine.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://successioneinordine.com.
