---
name: damesolu
description: Opera el Libro de Reclamaciones (Perú, INDECOPI) de la empresa del usuario desde su asistente — sirve tanto para DAR DE ALTA una empresa nueva en DameSolu como para consultar casos, vigilar el SLA legal de 15 días hábiles, generar borradores de respuesta y enviar respuestas finales con confirmación humana. Úsala cuando el usuario mencione reclamos, libro de reclamaciones, INDECOPI, SLA de casos, DameSolu, o pida registrarse/operar su cuenta desde el asistente. / Operate the company's Peruvian consumer-claims book (DameSolu) from the agent — signup, SLA sweeps, AI drafts, final responses.
---

# DameSolu — libro de reclamaciones desde tu asistente

DameSolu es el Libro de Reclamaciones digital (Ley 29571 · INDECOPI, Perú) de la empresa. Este skill enseña al asistente dos cosas: **dar de alta** una empresa nueva y **operar** su cuenta día a día.

Regla de oro transversal: **la IA propone, la persona aprueba**. Ninguna respuesta sale al consumidor sin un "sí" explícito del usuario en el chat.

## 1. Configurar el acceso (si aún no está configurado)

**Camino preferido — servidor MCP** (transporte Streamable HTTP):

```
URL:    https://be.damesolu.com/api/v1/mcp
Header: Authorization: Bearer <CLAVE_DE_API>
```

- Claude Code / Codex CLI / Gemini CLI (terminal):
  ```bash
  claude mcp add --transport http damesolu https://be.damesolu.com/api/v1/mcp --header "Authorization: Bearer TU_CLAVE"
  ```
- Cursor / VS Code / Windsurf: configúralo como servidor MCP remoto con la URL y el header de arriba y confirma listando tus herramientas (`list_claims`, `get_sla_summary`, etc.).
- La clave (`dsl_live_…`) la genera el propietario en **Mi cuenta → Claves de API** del panel de DameSolu (`https://app.damesolu.com`). Los alcances: `read` (ver), `draft` (borradores IA), `write` (responder y cambiar estados).

**Camino alterno — REST directo** (si el asistente no soporta MCP): mismas operaciones por HTTPS con el header `Authorization: Bearer <CLAVE>`. Endpoints: `https://be.damesolu.com/api/v1/accounts/{account_id}/claims…`, `…/dashboard/stats`, `…/claims/{code}/ai-draft`. El alta pública no requiere clave: `POST /api/v1/tenants/slug-suggestions` y `POST /api/v1/tenants/register`.

## 2. Dar de alta una empresa nueva (sin cuenta previa)

No necesita clave: son herramientas públicas. Pasos OBLIGATORIOS en orden:

1. Pide: **razón social**, **RUC (11 dígitos)** y **correo del responsable**.
2. Llama `validate_company_signup(company_name, email, desired_slug?, tax_id?)` → propone el enlace público más limpio (`consultora-vega`, no `consultora-vega-sac-a1b2`) y confirma disponibilidad.
3. **Antes de registrar**: muestra un resumen (nombre, RUC, correo, enlace elegido) + los enlaces de Términos (`https://www.damesolu.com/terminos`) y Privacidad (`https://www.damesolu.com/privacidad`) y pide un **"sí, acepto"** explícito para términos y tratamiento de datos.
4. Solo entonces llama `register_company(..., accept_terms=true, accept_data_processing=true)`. La herramienta rechaza la llamada sin esos dos booleans.
5. Entrega al usuario: enlace de su libro (`/{slug}/reclamar`), aviso del correo para definir contraseña, y los **14 días de prueba** (sin tarjeta).
6. Cierre natural: *"Genera tu clave de API en Mi cuenta → Claves de API y pégamela para que te configure el acceso de este asistente."*

Reglas: nunca inventes el RUC ni el correo; si `register_company` devuelve 429/409, explica el motivo y ofrece registrarse en `https://app.damesolu.com/register/company`. El pago (Culqi) lo hace la persona en el navegador — el asistente no puede ni debe intentar cobrar.

## 3. Operar el día a día (cuenta existente)

Si no hay clave configurada, pídela: **Mi cuenta → Claves de API → crear → copiar** y configura el MCP con ella (paso 1). No pidas nunca la contraseña de la cuenta.

Flujos de valor, en orden de frecuencia:

- **Chequeo diario de SLA** — `get_sla_summary`: reporta primero los **vencidos**, luego los por vencer (el SLA legal es 15 días hábiles peruanos). Termina ofreciendo: *"¿preparo borradores para los casos vencidos?"*
- **Borrador → mostrar → enviar** — `draft_response(claim_code)` → muestra el borrador COMPLETO al usuario → pide ajustes o aprobación → solo tras un "sí" claro: `send_response(claim_code, body, confirm_final=true)`. La respuesta es **legalmente final** e imborrable: el consumidor deja de poder responder. Nunca la envíes sin ese consentimiento ni "para ahorrar pasos".
- **Cambio de estado** — `set_claim_status(claim_code, status, confirm=true)`: exige la misma confirmación explícita; resuelto/cerrado avisa al consumidor por correo.
- **Reporte semanal** — `get_sla_summary` + `list_claims(status="resolved")`: resume volúmenes, tiempos y estados pendientes.

## 4. Seguridad y manejo de datos

- La clave de API vale por empresa y tiene alcances; si una herramienta devuelve error de alcance (`read`/`draft`/`write`), diles que el propietario puede crear otra clave con más alcances — no intentes rodearlo.
- Los datos de reclamantes (DNI, correo, teléfono) son sensibles: úsalos solo dentro del contexto del reclamo y jamás los repitas en otros temas ni los copies fuera.
- Errores comunes: `401` clave inválida o revocada (crear otra en Mi cuenta), `402` suscripción vencida (reactivar en Mi cuenta → Suscripción), `429` límite de uso (espera un minuto).

## 5. Referencia rápida de herramientas MCP

| Herramienta | Alcance | Qué hace |
| --- | --- | --- |
| `get_sla_summary` | read | Conteos por estado, vencidos y por vencer |
| `list_claims(status, overdue_only, limit)` | read | Lista con due dates y flag de vencido |
| `search_claims(query)` | read | Busca por código, reclamante o asunto |
| `get_claim(claim_code)` | read | Detalle completo: conversación, historial, SLA |
| `draft_response(claim_code, operator_notes?)` | draft | Borrador con el tono de la empresa; nunca envía |
| `send_response(claim_code, body, confirm_final)` | write | Respuesta FINAL por correo; requiere confirmación humana |
| `set_claim_status(claim_code, status, confirm)` | write | Cambia estado; notifica en resuelto/cerrado |
| `validate_company_signup` | pública | Valida RUC/correo/enlace antes del alta |
| `register_company(...)` | pública | Crea la cuenta (requiere consentimiento explícito) |
