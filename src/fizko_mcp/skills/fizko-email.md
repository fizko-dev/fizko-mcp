---
name: fizko-email
description: "Use this skill when the user asks to send an email, notify someone, or when a process requires email communication. Triggers on: 'enviar email', 'mandar correo', 'notificar', 'avisar por mail', 'enviar reporte por email', 'compartir por correo'."
mcp-tools:
  - email_send
---

# Enviar Emails

Puedes enviar emails desde clientes@fizko.ai hacia cualquier destinatario.

## Tool

`email_send(to="destinatario@ejemplo.com", subject="Asunto", body="Contenido en **markdown**")`

## Cuándo enviar emails

- El usuario pide explícitamente enviar algo por email
- Se genera un reporte y el usuario quiere recibirlo por correo
- Un proceso requiere notificar a alguien (ej: ticket creado, obligación vencida)
- El usuario pide compartir información con su contador, socio, etc.

## Reglas

- **SIEMPRE pide confirmación** antes de enviar: "Voy a enviar un email a X con asunto Y. Confirmas?"
- **Nunca envíes sin que el usuario confirme**
- El cuerpo del email soporta markdown (se convierte a HTML automáticamente)
- El remitente siempre es Fizko (clientes@fizko.ai)
- Si el usuario no especifica el destinatario, pregúntale
- Si el usuario no especifica el asunto, genera uno descriptivo

## Ejemplo

Usuario: "mándame un resumen del IVA de marzo por email a juan@empresa.cl"

1. Consulta el IVA con `tax_iva(period="2026-03")`
2. Arma el contenido del email con los datos
3. Confirma: "Voy a enviar a juan@empresa.cl un email con el resumen de IVA de marzo. Confirmas?"
4. Si confirma: `email_send(to="juan@empresa.cl", subject="Resumen IVA Marzo 2026", body="...")`
