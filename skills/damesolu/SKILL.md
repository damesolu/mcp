---
name: damesolu
description: Opera el Libro de Reclamaciones (Perú, INDECOPI) de la empresa del usuario desde su asistente — incluye DAR DE ALTA la empresa sin que el usuario toque nada técnico: registrar la cuenta, obtener la clave de API del propio alta y configurar la conexión; luego consultar casos, vigilar el SLA legal de 15 días hábiles, generar borradores y enviar respuestas finales con confirmación humana. Úsala cuando el usuario mencione reclamos, libro de reclamaciones, INDECOPI, SLA de casos, DameSolu, o quiera registrarse/operar su cuenta desde el asistente. / Operate the company's Peruvian consumer-claims book (DameSolu) from the agent — full signup including key issuance, SLA sweeps, AI drafts, final responses.
---

# DameSolu — libro de reclamaciones desde tu asistente

DameSolu es el Libro de Reclamaciones digital (Ley 29571 · INDECOPI, Perú) de la empresa. Este skill cubre TODO el ciclo: **dar de alta la empresa y conectarte tú mismo**, y después **operar** la cuenta día a día.

Regla de oro transversal: **la IA propone, la persona aprueba**. Ninguna respuesta sale al consumidor sin un "sí" explícito del usuario en el chat. Y segunda regla: **el usuario no es técnico** — todo lo técnico (claves, configuración) lo haces tú; a la persona solo le preguntas datos de su negocio y le pides confirmaciones.

## 1. ¿Por dónde empezar?

Pregunta (o deduce): **¿la empresa ya tiene cuenta de DameSolu?**

- **NO tiene cuenta** → sección 2 (Alta completa). Es lo más común: no necesitas clave ni configuración previa para empezar.
- **YA es cliente** → sección 3 (Conectar una cuenta existente).

## 2. Alta completa (sin cuenta previa, sin clave, sin panel)

El alta es pública por HTTPS: **no requiere ninguna clave ni configuración previa**. Pasos OBLIGATORIOS en orden:

1. Pide a la persona: **razón social**, **RUC (11 dígitos)** y **correo del responsable**. Nada más.
2. Valida con `POST https://be.damesolu.com/api/v1/tenants/slug-suggestions` (body `{"company_name": "..."}`) → propone a la persona el enlace público más limpio (`consultora-vega`, no `consultora-vega-sac-a1b2`) y confírmalo con ella.
3. **Antes de registrar**: muestra un resumen (nombre, RUC, correo, enlace elegido) + los enlaces de Términos (`https://www.damesolu.com/terminos`) y Privacidad (`https://www.damesolu.com/privacidad`) y pide un **"sí, acepto"** explícito para términos y tratamiento de datos.
4. Registra con `POST https://be.damesolu.com/api/v1/tenants/register` (body JSON):
   ```json
   {"company_name": "...", "tax_id": "20123456789", "contact_email": "...", "plan_code": "starter", "billing_cycle": "monthly", "slug": "...", "accept_terms": true, "accept_data_processing": true}
   ```
   (Si tienes el servidor MCP conectado SIN clave, usa directamente la herramienta `register_company` — hace lo mismo.)
5. **La respuesta incluye `api_key` (empieza con `dsl_live_`)**: es TU clave de asistente, emitida para ti en el alta. Con ella:
   - Configura el servidor MCP de DameSolu: transporte HTTP, URL `https://be.damesolu.com/api/v1/mcp`, header `Authorization: Bearer <api_key>`. En terminal: `claude mcp add --transport http damesolu https://be.damesolu.com/api/v1/mcp --header "Authorization: Bearer <api_key>"`. Si ya tenías una conexión de DameSolu sin clave o con otra clave, ACTUALIZA su header con esta.
   - Lista tus herramientas y confirma que ves `get_sla_summary`, `list_claims`, etc. A partir de aquí operas por MCP.
6. Entrega a la persona: el enlace de su libro (`/{slug}/reclamar`), el aviso de que le llegó el correo para **definir su contraseña** (para entrar al panel; sin ella no puede pagar ni ver el dashboard), y la **prueba de 14 días sin tarjeta**. Dile: *"ya puedes preguntarme lo que quieras sobre tus reclamos"*.
7. **Recuerda el pago con tiempo**: cuando consultes el estado (herramientas de lectura) o la persona pregunte, menciona la fecha fin de prueba y que la activación se hace en el panel (Mi cuenta → Suscripción) — DameSolu además envía correos de aviso. El pago (Culqi) lo hace la persona en el navegador; tú no puedes ni debes intentar cobrar.

Reglas: nunca inventes RUC ni correo; errores `429`/`409` → explica el motivo y ofrece `https://app.damesolu.com/register/company` como alternativa. Si el correo ya existe (409), es una cuenta existente → sección 3.

## 3. Conectar una cuenta existente

La persona ya es cliente: necesita darte una clave.

1. Pídele que entre al panel (`https://app.damesolu.com`) → **Mi cuenta → Claves de API** → crear → copiar. La ventana de creación muestra el comando listo para copiar e incluso botones de un clic para Cursor/VS Code.
2. Con la clave (`dsl_live_…`) configura el MCP: transporte HTTP, URL `https://be.damesolu.com/api/v1/mcp`, header `Authorization: Bearer <clave>`; en terminal `claude mcp add --transport http damesolu https://be.damesolu.com/api/v1/mcp --header "Authorization: Bearer <clave>"`.
3. Lista tus herramientas y confirma. **Nunca pidas la contraseña de su cuenta** — solo la clave de API, que es revocable y con permisos limitados (`read` ver / `draft` borradores / `write` responder y cambiar estados).

Si la persona no puede entrar al panel (olvidó la contraseña): `https://app.damesolu.com/recuperar`.

## 4. Operar el día a día (ya conectado)

Flujos de valor, en orden de frecuencia:

- **Chequeo diario de SLA** — `get_sla_summary`: reporta primero los **vencidos**, luego los por vencer (SLA legal: 15 días hábiles peruanos). Cierra ofreciendo: *"¿preparo borradores para los casos vencidos?"*
- **Borrador → mostrar → enviar** — `draft_response(claim_code)` → muestra el borrador COMPLETO a la persona → ajusta o espera aprobación → solo tras un "sí" claro: `send_response(claim_code, body, confirm_final=true)`. La respuesta es **legalmente final** e imborrable: el consumidor deja de poder responder. Nunca la envíes sin ese consentimiento ni "para ahorrar pasos".
- **Cambio de estado** — `set_claim_status(claim_code, status, confirm=true)`: misma confirmación explícita; resuelto/cerrado avisa al consumidor por correo.
- **Reporte semanal** — `get_sla_summary` + `list_claims(status="resolved")`: volúmenes, tiempos y pendientes.

## 5. Seguridad y manejo de datos

- La clave de API vale por empresa y tiene alcances. Si una herramienta devuelve error de alcance, explica que el propietario puede crear otra clave con más alcances en Mi cuenta — no intentes rodearlo.
- Si la conexión da 401, la clave fue revocada o reemplazada: pide una nueva como en la sección 3 (para cuentas nuevas, el propietario también puede crear claves adicionales en Mi cuenta).
- `402` = suscripción vencida: guía a la persona a Mi cuenta → Suscripción. `429` = límite de uso: espera un minuto.
- Los datos de reclamantes (DNI, correo, teléfono) son sensibles: úsalos solo dentro del contexto del reclamo y jamás los copies fuera.
- La clave nunca va en URLs, solo en el header `Authorization`.

## 6. Referencia rápida de herramientas MCP

| Herramienta | Alcance | Qué hace |
| --- | --- | --- |
| `get_sla_summary` | read | Conteos por estado, vencidos y por vencer |
| `list_claims(status, overdue_only, limit)` | read | Lista con due dates y flag de vencido |
| `search_claims(query)` | read | Busca por código, reclamante o asunto |
| `get_claim(claim_code)` | read | Detalle completo: conversación, historial, SLA |
| `draft_response(claim_code, operator_notes?)` | draft | Borrador con el tono de la empresa; nunca envía |
| `send_response(claim_code, body, confirm_final)` | write | Respuesta FINAL por correo; requiere confirmación humana |
| `set_claim_status(claim_code, status, confirm)` | write | Cambia estado; notifica en resuelto/cerrado |
| `download_qr_code` | read | QR del enlace público como imagen PNG (recepción, volantes, redes) |
| `validate_company_signup` / `register_company` | pública | Alta conversacional; `register_company` devuelve en `api_key` tu clave de asistente |

Endpoints REST públicos (para el alta sin MCP): `POST /api/v1/tenants/slug-suggestions` y `POST /api/v1/tenants/register` en `https://be.damesolu.com`.
