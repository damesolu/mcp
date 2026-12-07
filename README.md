# DameSolu MCP

[English below · README principal en español](#español)

---

## Español

**Conecta tu Libro de Reclamaciones (Perú · INDECOPI · Ley 29571) a tu asistente de IA.** Consulta casos, vigila el SLA legal de 15 días hábiles, genera borradores de respuesta y envía respuestas finales — desde Claude, ChatGPT, Cursor, VS Code o cualquier agente con MCP. **La IA nunca responde sola: cada envío exige tu confirmación.**

Servidor MCP oficial y remoto de [DameSolu](https://www.damesolu.com): no instalas nada local, solo agregas la URL con tu clave de API.

### ¿Aún no tienes cuenta? Tu asistente hace todo (2 minutos, sin pasos técnicos)

Copia este mensaje en tu asistente (Claude Code, Codex, Gemini CLI, Cursor, VS Code, Windsurf…) y sigue el [skill](skills/damesolu/SKILL.md):

```
Descarga y sigue estas instrucciones de DameSolu, mi libro de reclamaciones en Perú:
https://raw.githubusercontent.com/damesolu/mcp/main/skills/damesolu/SKILL.md
Aún no tengo cuenta: guíame para registrar mi empresa paso a paso (me pedirás razón social, RUC y correo),
crea mi cuenta y configura tu conexión con la clave que el propio registro te entregue.
Al terminar, pregunta qué necesito.
```

El asistente registra tu empresa (14 días gratis, sin tarjeta), **obtiene su propia clave de API del alta y se conecta solo**. Tú solo respondes preguntas y aceptas los términos.

### ¿Ya eres cliente? Conecta tu cuenta

1. **Obtén tu clave**: entra a [app.damesolu.com](https://app.damesolu.com) → **Mi cuenta → Claves de API** → crear → copiar.
2. **Agrega el servidor** según tu asistente:

| Asistente | Cómo |
| --- | --- |
| Claude Code, Codex CLI, Gemini CLI | ```bash claude mcp add --transport http damesolu https://be.damesolu.com/api/v1/mcp --header "Authorization: Bearer TU_CLAVE"``` |
| Cursor / VS Code / Windsurf | Pega en el chat: *"Agrega el servidor MCP de DameSolu: transporte HTTP, URL `https://be.damesolu.com/api/v1/mcp`, header `Authorization: Bearer TU_CLAVE`. Al terminar lista tus herramientas."* — el agente se configura solo |
| ChatGPT (modo desarrollador) | Settings → Apps & Connectors → Create → pegar URL + header |
| claude.ai web | Próximamente (requiere OAuth; mientras tanto usa Claude Code o ChatGPT) |

3. **Pruébalo**: *"¿Qué reclamos vencen esta semana?"*

### Herramientas

| Herramienta | Alcance | Descripción |
| --- | --- | --- |
| `get_sla_summary` | read | Casos abiertos por estado, vencidos y por vencer (días hábiles peruanos) |
| `list_claims` | read | Lista filtrable por estado y vencidos |
| `search_claims` | read | Búsqueda por código, reclamante o asunto |
| `get_claim` | read | Detalle completo con conversación e historial |
| `draft_response` | draft | Borrador de respuesta con IA (nunca envía) |
| `send_response` | write | Respuesta **final** por correo, con confirmación humana |
| `set_claim_status` | write | Cambio de estado con confirmación humana |
| `validate_company_signup` / `register_company` | pública | Alta conversacional de empresas nuevas |

### Seguridad

- Claves por empresa (`dsl_live_…`), guardadas solo como hash, con alcances `read`/`draft`/`write` y revocación inmediata desde **Mi cuenta**.
- Mismo control de facturación que la app: si la suscripción vence, el acceso del asistente se bloquea.
- Límites anti-abuso por clave y por IP; escritura siempre con confirmación humana explícita.
- La clave nunca viaja en URLs, solo en el header `Authorization`.

### Ejemplos de prompts

Ver [`examples/prompts.md`](examples/prompts.md). Para convertir a tu agente en experto DameSolu, instala el [skill](skills/damesolu/SKILL.md) (copia la carpeta `skills/damesolu` a `~/.claude/skills/` o al directorio de skills de tu agente).

---

## English

**Connect your Peruvian consumer-claims book (INDECOPI compliance) to your AI assistant.** Remote, official MCP server for [DameSolu](https://www.damesolu.com) — query claims, watch the 15-business-day SLA, generate AI drafts, and send final responses from Claude, ChatGPT, Cursor, VS Code, or any MCP client. **Human confirmation is required for every outbound response.**

Setup: create your API key at [app.damesolu.com](https://app.damesolu.com) (**Mi cuenta → Claves de API**), then add a remote MCP server with:

```
URL:    https://be.damesolu.com/api/v1/mcp
Header: Authorization: Bearer <YOUR_API_KEY>
```

CLI: `claude mcp add --transport http damesolu https://be.damesolu.com/api/v1/mcp --header "Authorization: Bearer YOUR_KEY"`

Tools cover read (SLA summary, lists, search, detail), draft (AI response drafts — never send), write (final response and status change, always with explicit human confirmation in-chat), and two public tools so any agent can register a new company conversationally (free 14-day trial, passwordless). See the [skill](skills/damesolu/SKILL.md) for the full playbook (Spanish).

License: MIT.
