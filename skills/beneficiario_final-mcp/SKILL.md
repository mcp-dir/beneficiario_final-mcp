---
name: beneficiario_final-mcp
description: Skill da REST API do Beneficiário Final na MCP.AI: 1 endpoint em /api/beneficiario_final. Identifica o beneficiário final de uma empresa ou pessoa a partir do CNPJ ou CPF, para diligência de compliance. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Beneficiário Final — REST API skill

Você tem acesso à **Beneficiário Final** REST API na MCP.AI.

> Identifica o beneficiário final de uma empresa ou pessoa a partir do CNPJ ou CPF, para diligência de compliance. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/beneficiario_final
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/beneficiario_final/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"Cnpj":"...","Cpf":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/beneficiario_final/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `beneficiario_final_consultar`

Identifica o beneficiário final de uma empresa ou pessoa a partir do CNPJ ou CPF, para diligência de compliance. _(POST /api/beneficiario_final/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `Cnpj` | string | Sim | Parâmetro de consulta "Cnpj". |
| `Cpf` | string | Sim | Parâmetro de consulta "Cpf". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_beneficiario_final` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
