---
name: fizko-expenses
description: "Use this skill when the user wants to submit an expense report, upload a receipt (boleta, factura, comprobante), scan a receipt image, or check their expense history. Triggers on: 'gasto', 'rendicion', 'boleta', 'comprobante', 'factura de gasto', 'reembolso', 'receipt', 'expense'."
mcp-tools:
  - expenses_list
  - expenses_get
  - expenses_reports
  - expenses_report
  - expenses_config
  - expenses_create
  - expenses_submit
---

# Rendiciones de Gastos

## Consultas

- `expenses_list(status="draft")` — Gastos en borrador
- `expenses_list(status="submitted")` — Gastos enviados a aprobación
- `expenses_get(expense_id="uuid")` — Detalle de un gasto
- `expenses_reports()` — Rendiciones
- `expenses_report(report_id="uuid")` — Detalle de una rendición
- `expenses_config()` — Configuración de gastos

## Categorías disponibles

transport, parking, meals, office_supplies, utilities, representation, travel, professional_services, maintenance, rent, software, marketing, other

## Tipos de documento

boleta_electronica, factura_afecta, factura_exenta, comprobante, otro

## Flujo: usuario describe un gasto

Cuando el usuario dice que tuvo un gasto:

### Paso 1: Recopilar datos

Pregunta los datos mínimos:
- Proveedor (nombre)
- Monto
- Fecha (si no dice, usar hoy)
- Categoría (inferir si es obvio, preguntar si no)

### Paso 2: Mostrar resumen y pedir confirmación

```
Voy a registrar este gasto:

- **Proveedor:** Restaurant El Buen Sabor
- **Monto:** $15.500
- **Fecha:** 15/03/2026
- **Categoría:** Alimentación
- **Tipo:** Boleta Electrónica

¿Está correcto?
```

### Paso 3: Crear y enviar

Si confirma, crea y envía a aprobación:

```
expenses_create(
  vendor_name="Restaurant El Buen Sabor",
  amount=15500,
  expense_date="2026-03-15",
  category="meals",
  document_type="boleta_electronica"
)
```

Inmediatamente después: `expenses_submit(expense_id="<id>")`

No preguntes si quiere enviar — siempre se envía.

## Reglas

- SIEMPRE muestra el resumen del gasto antes de crear y pide confirmación
- Montos en formato chileno ($15.500)
- Después de crear, SIEMPRE envía a aprobación automáticamente (no preguntes)
