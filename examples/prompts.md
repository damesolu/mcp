# Prompts de ejemplo para tu asistente

Con la clave configurada (ver README), estos prompts cubren el día a día. Todos funcionan con el servidor MCP; con el [skill de DameSolu](../skills/damesolu/SKILL.md) instalado, el asistente además conoce los flujos completos.

## Registro (sin cuenta previa)

- "Ayúdame a registrarme en DameSolu para mi empresa, Inversiones Andina SAC. Mi RUC es 20601234567 y mi correo es gerencia@inversionesandina.pe"
- "Quiero un libro de reclamaciones para Consultora Vega SAC. ¿Qué enlace público me sugieres? ¿Y me generas el código QR para recepción?"

## Chequeo diario de SLA

- "¿Qué reclamos vencen esta semana?"
- "Dame el resumen de SLA y prepárame borradores para los casos vencidos"
- "¿Algún caso está fuera del plazo legal?"

## Responder casos

- "Muéstrame el detalle del reclamo LR-abc12345-6789abcdef"
- "Prepara un borrador de respuesta para ese caso, con tono empático"
- "Perfecto, envíala así" ← solo después de mostrarle el texto completo al usuario

## Reportes

- "Hazme el reporte semanal de reclamos: abiertos, resueltos y tiempos"
- "¿Qué casos asignados están por vencer en los próximos 3 días hábiles?"

## Cuenta

- "¿Está activa mi suscripción o debo pagar ya?" (con clave de alcance read)
- "Revísame si mi clave de asistente sigue funcionando"
