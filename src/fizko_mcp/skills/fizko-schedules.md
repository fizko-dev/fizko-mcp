---
name: fizko-schedules
description: "Use this skill when the user wants to schedule recurring tasks, set up automatic reports, create periodic reminders, or manage scheduled agent actions. Triggers on: 'programar', 'automatizar', 'recordatorio', 'recurrente', 'cada semana', 'cada mes', 'schedule', 'cron', 'todos los lunes', 'diariamente'."
mcp-tools:
  - schedules_list
  - schedules_create
  - schedules_update
  - schedules_delete
---

# Tareas Programadas

Puedes crear, listar, actualizar y eliminar tareas recurrentes para la empresa. Cada tarea ejecuta una instrucción y envía el resultado por el canal seleccionado (email o WhatsApp).

## Tools

- `schedules_list()` — Ver tareas programadas activas
- `schedules_create(label, message, channel, minute, hour, ...)` — Crear tarea
- `schedules_update(schedule_id, ...)` — Actualizar tarea
- `schedules_delete(schedule_id)` — Eliminar tarea

## Cron (formato)

| Campo | Valores | Ejemplos |
|-------|---------|----------|
| minute | 0-59 | `0`, `30`, `*/15` |
| hour | 0-23 | `9`, `14`, `*/2` |
| day_of_month | 1-31 | `1`, `15`, `*` |
| month_of_year | 1-12 | `*`, `1,6` |
| day_of_week | 0-6 (lun=1) | `1-5` (L-V), `1` (lunes), `*` |

## Presets comunes

| Frecuencia | minute | hour | day_of_month | month_of_year | day_of_week |
|-----------|--------|------|--------------|---------------|-------------|
| Diario 9am L-V | `0` | `9` | `*` | `*` | `1-5` |
| Lunes 9am | `0` | `9` | `*` | `*` | `1` |
| Primer día del mes | `0` | `9` | `1` | `*` | `*` |
| Cada hora L-V | `0` | `*/1` | `*` | `*` | `1-5` |

## Flujo

1. Usuario pide: "quiero recibir un resumen de ventas todos los lunes"
2. Confirma con el usuario los detalles:
   - **Qué:** resumen de ventas del mes
   - **Cuándo:** cada lunes a las 9am
   - **Canal:** email (default) o whatsapp
3. Crea la tarea:

```
schedules_create(
  label="Resumen ventas semanal",
  message="Genera un resumen de ventas de la última semana y envíalo",
  channel="email",
  minute="0", hour="9", day_of_week="1"
)
```

## Reglas

- SIEMPRE pide confirmación antes de crear/modificar una tarea
- Muestra la frecuencia en lenguaje humano: "Cada lunes a las 9:00 AM"
- Default: email, L-V 9am (zona horaria: Santiago de Chile)
- Para eliminar, primero lista las tareas y confirma cuál borrar
