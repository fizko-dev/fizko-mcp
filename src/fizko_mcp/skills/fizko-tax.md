---
name: fizko-tax
description: "Use this skill for any tax or IVA query: monthly IVA calculations, tax summaries, F29 declarations, sales/purchase documents, honorarios, DDJJ, SII discrepancies, or tax timeline. Triggers on: 'IVA', 'impuestos', 'F29', 'tributario', 'SII', 'facturas', 'boletas', 'honorarios', 'declaracion', 'DDJJ', 'ventas', 'compras'."
mcp-tools:
  - tax_iva
  - tax_summary
  - tax_timeline
  - tax_sales
  - tax_sale
  - tax_purchases
  - tax_purchase
  - tax_documents
  - tax_document
  - tax_documents_summary
  - tax_honorarios
  - tax_contacts
  - tax_contact
  - tax_f29
  - tax_f29_codes
  - tax_f29_export
  - tax_ddjj
  - tax_checker_tributario
  - tax_checker_impuestos
  - accounting_income_statement
  - accounting_classified_balance
---

# Tax & IVA

## REGLA IMPORTANTE: usa rangos, no iteres mes a mes

Para consultas anuales o multi-mes, SIEMPRE usa un solo tool call con rango.

BIEN: `accounting_income_statement(period_from="2025-01", period_to="2025-12")`
MAL: llamar `tax_iva` 12 veces, una por cada mes

## Consultas anuales / resumen

Para "ventas del 2025", "resumen del año", "como fue el 2025":
→ `accounting_income_statement(period_from="2025-01", period_to="2025-12")`
Devuelve ventas, costos, gastos y utilidad neta de todo el año en UNA sola llamada.

Para balance general del año:
→ `accounting_classified_balance(period_from="2025-01", period_to="2025-12")`

## Consultas mensuales

- `tax_iva(period="YYYY-MM")` — IVA débito/crédito/saldo de UN mes
- `tax_summary(period="YYYY-MM")` — Resumen tributario de UN mes
- `tax_timeline()` — Calendario tributario 12 meses (automático)

## Documentos

- `tax_sales(period_year="YYYY", period_month="M")` — Facturas de venta
- `tax_purchases(period_year="YYYY", period_month="M")` — Facturas de compra
- `tax_documents(period="YYYY-MM")` — Todos los documentos del mes
- `tax_documents_summary()` — Resumen por tipo (últimos 3 meses)
- `tax_honorarios(period_year="YYYY")` — Boletas de honorarios del año
- `tax_contacts(search="texto")` — Proveedores/clientes

## Declaraciones

- `tax_f29(year="YYYY")` — Todos los F29 del año
- `tax_f29_codes(period="YYYY-MM")` — Códigos exportables
- `tax_ddjj(year="YYYY")` — Declaraciones juradas

## Verificación

- `tax_checker_tributario(period="YYYY-MM")` — SII vs Fizko (UN mes)
- `tax_checker_impuestos(period="YYYY-MM")` — F29 declarado vs calculado

## Interpretación

- **IVA crédito > débito** → remanente a favor
- **Discrepancias en checker** → documentos faltantes
- **PPM** → pago provisional mensual, se descuenta en operación renta
