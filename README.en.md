# Beneficiário Final

### Beneficiário Final for Claude, ChatGPT and AI agents

Identifies the ultimate beneficial owner of a company or person from the CNPJ or CPF, for compliance due diligence. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `Beneficiário Final`, URL `https://api.mcp.ai/p_beneficiario_final`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=beneficiario_final&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9iZW5lZmljaWFyaW9fZmluYWwifQ==)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=beneficiario_final&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_beneficiario_final%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_beneficiario_final
```

---

## 1 tool

| Tool | Description |
|---|---|
| `beneficiario_final_consultar` | Identifica o beneficiário final de uma empresa ou pessoa a partir do CNPJ ou CPF, para diligência de compliance. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_beneficiario_final` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
