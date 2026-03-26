---
name: fizko-banking
description: "Use this skill for bank movement queries: viewing pending movements, checking reconciliation status, finding reconciliation suggestions. Triggers on: 'movimientos', 'bancarios', 'banco', 'pendientes', 'conciliaciones'."
mcp-tools:
  - banking_movements
  - banking_movement
  - banking_suggestions
  - banking_status
  - banking_list_reconciliations
---

# Bank Movements

## Consultas

- `banking_movements(status="pending", period="YYYY-MM")` — Movimientos pendientes
- `banking_movements(type="abonos", period="YYYY-MM")` — Solo abonos (créditos)
- `banking_movements(type="cargos", period="YYYY-MM")` — Solo cargos (débitos)
- `banking_movement(movement_id="uuid")` — Detalle de un movimiento
- `banking_suggestions(movement_id="uuid")` — Sugerencias de conciliación
- `banking_status(period="YYYY-MM")` — Estado de conciliación
- `banking_list_reconciliations(period="YYYY-MM")` — Conciliaciones completadas

## Workflow típico

1. `banking_movements(status="pending")` → ver pendientes
2. `banking_suggestions(movement_id="uuid")` → buscar posibles matches
3. `banking_status()` → verificar progreso

## Nota

Este skill es de solo lectura. Para clasificar, conciliar, contabilizar o modificar movimientos bancarios, el usuario debe hacerlo desde la plataforma web.
