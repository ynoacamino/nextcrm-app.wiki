
## 1. Introducción

Este plan detalla las pruebas unitarias para las tres funcionalidades críticas del módulo Invoices en NextCRM:

- **Invoice Series** — auto-numeración con templates configurables (e.g., `INV-2026-0001`)
- **Multi-Currency** — manejo de múltiples monedas con tasas de cambio
- **Status Lifecycle** — ciclo de vida de estados con validaciones de permisos

---

## 2. Objetivo general

Validar el correcto funcionamiento de:

- Generación de números de serie con templates y contadores
- Conversión de monedas y manejo de tasas de cambio
- Transiciones de estado y permisos de edición

---

# 3. Funcionalidades a probar

## 3.1 Invoice Series (Numeración)

**Archivo:** `lib/invoices/numbering.ts`

### Funciones clave

- `formatNumber(template, year, counter)` — aplica template con placeholders
- `consumeNextNumber(tx, seriesId, now)` — consume y actualiza contador

### Casos de prueba

| ID | Función | Escenario | Entrada | Resultado esperado | Prioridad |
|---|---|---|---|---|---|
| CP-001 | formatNumber() | Template válido sin placeholders | `{template: "INV", year: 2026, counter: 1}` | `"INV"` (sin cambios) | Alta |
| CP-002 | formatNumber() | Template con `{YYYY}` | `{template: "INV-{YYYY}-{###}", year: 2026, counter: 5}` | `"INV-2026-005"` | Alta |
| CP-003 | formatNumber() | Template con múltiples `{####}` | `{template: "{#####}-{YYYY}", year: 2025, counter: 42}` | `"00042-2025"` | Media |
| CP-004 | formatNumber() | Múltiples `{YYYY}` | `{template: "{YYYY}{YYYY}-{###}", year: 2026, counter: 1}` | `"20262026-001"` | Baja |
| CP-005 | formatNumber() | Counter con padding | `{template: "FAC-{##}", year: 2026, counter: 8}` | `"FAC-08"` | Alta |
| CP-006 | consumeNextNumber() | Primer consumo del año | `{seriesId: "series-1", year: 2026, contador actual: 0}` | `{number: "INV-2026-001", seriesId: "series-1"}` | Alta |
| CP-007 | consumeNextNumber() | Consumo consecutivo | `{mismo seriesId, 5 consumos}` | Números: `001, 002, 003, 004, 005` | Alta |
| CP-008 | consumeNextNumber() | Cambio de año (`resetPolicy: YEARLY`) | `{seriesId: "series-1", cambio de 2025 a 2026}` | Counter resetea a 1, número es `"INV-2026-001"` | Alta |
| CP-009 | consumeNextNumber() | ResetPolicy `NO_RESET` | `{policy: "NO_RESET", cambio de año}` | Counter continúa incrementando | Media |
| CP-010 | consumeNextNumber() | Transacción concurrente | `{2 llamadas simultáneas}` | Ambas obtienen números únicos | Alta |

---

## 3.2 Multi-Currency (Cambio de divisas)

### Archivos

- `lib/invoices/fx.ts` — fetch de tasas
- `lib/currency-format.ts` — formateo
- `__tests__/lib/currency.test.ts` — tests existentes

### Funciones clave

- `fetchFxRate(from, to, on?)` — obtiene tasa desde API
- `convertAmount(amount, rates, from, to)` — convierte monto
- `formatCurrency(amount, currencyCode)` — formatea según locale

### Casos de prueba

| ID | Función | Escenario | Entrada | Resultado esperado | Prioridad |
|---|---|---|---|---|---|
| CP-011 | fetchFxRate() | Conversión EUR→USD válida | `{from: "EUR", to: "USD"}` | Decimal ~ `1.084` | Alta |
| CP-012 | fetchFxRate() | Conversión a la misma moneda | `{from: "USD", to: "USD"}` | `Decimal(1)` (sin API call) | Alta |
| CP-013 | fetchFxRate() | Tasa histórica válida | `{from: "EUR", to: "USD", on: Date(2025-01-15)}` | Tasa para fecha específica | Media |
| CP-014 | fetchFxRate() | Moneda no soportada | `{from: "EUR", to: "XXX"}` | Lanza error `"FX rate EUR->XXX not found"` | Media |
| CP-015 | fetchFxRate() | API retorna error | `{API falla con 500}` | Lanza error con status | Alta |
| CP-016 | convertAmount() | Conversión EUR→USD | `{amount: 100, rates: [...], from: "EUR", to: "USD"}` | `~108.4 (Decimal)` | Alta |
| CP-017 | convertAmount() | Conversión con monto decimal | `{amount: 99.99, rates: [...], from: "USD", to: "EUR"}` | Precisión decimal mantenida | Alta |
| CP-018 | convertAmount() | Conversión a misma moneda | `{from: "USD", to: "USD"}` | Retorna el monto sin cambios | Alta |
| CP-019 | convertAmount() | Monto cero | `{amount: 0, ...}` | `Decimal(0)` | Baja |
| CP-020 | formatCurrency() | USD en locale `en-US` | `{amount: 1234.56, code: "USD"}` | `"$1,234.56"` | Alta |
| CP-021 | formatCurrency() | EUR en locale `de-DE` | `{amount: 1234.56, code: "EUR"}` | `"1.234,56 €"` (formato alemán) | Media |
| CP-022 | formatCurrency() | Moneda sin locale map | `{amount: 100, code: "XXX"}` | Usa default `en-US`, retorna `"$100.00 XXX"` | Baja |

---

## 3.3 Status Lifecycle (Estados y Permisos)

**Archivo:** `types/invoice.ts + actions/invoices/*.ts`

### Estados permitidos

- `DRAFT` → editable
- `ISSUED` → cambio de estado
- `PARTIALLY_PAID / PAID` → inmutable
- `CANCELLED` → terminal

### Casos de prueba

| ID | Escenario | Entrada | Resultado esperado | Prioridad |
|---|---|---|---|---|
| CP-023 | Crear factura en DRAFT | `createInvoiceSchema` válido | Invoice con `status = "DRAFT"` | Alta |
| CP-024 | Actualizar factura DRAFT | `updateInvoiceSchema` válido, `status = DRAFT` | Actualización permitida | Alta |
| CP-025 | Intentar actualizar factura ISSUED | `updateInvoiceSchema`, `status = ISSUED` | Lanza error `"Cannot edit non-draft invoice"` | Alta |
| CP-026 | Transición DRAFT → ISSUED | `issueInvoiceSchema` válido | Status cambia a `"ISSUED"`, `issueDate` asignado | Alta |
| CP-027 | Añadir pago (ISSUED → PARTIALLY_PAID) | `addPaymentSchema {amount: 50, total: 100}` | `Status = "PARTIALLY_PAID", amountPaid = 50` | Alta |
| CP-028 | Completar pago (PARTIALLY_PAID → PAID) | `addPaymentSchema {amount: 50 (remaining)}` | `Status = "PAID", amountPaid = total` | Alta |
| CP-029 | Cancelar factura DRAFT | `cancelInvoiceSchema desde DRAFT` | `Status = "CANCELLED"` | Media |
| CP-030 | Cancelar factura ISSUED | `cancelInvoiceSchema desde ISSUED` | `Status = "CANCELLED"` | Media |
| CP-031 | Intentar editar factura PAID | Cualquier update request | Lanza error, status no cambia | Alta |
| CP-032 | Validar permisos de usuario no-admin | `updateInvoice, user !== creator` | Lanza error `403 Forbidden` | Alta |
| CP-033 | Validar permisos de admin | `updateInvoice, user = admin` | Actualización permitida | Alta |

---

# 4. Criterios de entrada

Una prueba puede comenzar cuando:

- El módulo (`lib/invoices/`, `actions/invoices/`, `types/invoice.ts`) está identificado
- El escenario es testeable con mocks de Prisma y fetch
- El caso de prueba está documentado en la tabla anterior
- El resultado esperado es verificable

---

# 5. Criterios de salida

Una prueba se considera completada cuando:

- El test se ejecuta correctamente con `pnpm test`
- Cubre el escenario esperado
- Devuelve el resultado correcto
- Se documenta con evidencia en el Sprint
- Pasó sin errores en Jest

---

# 6. Estructura de archivos de test

```plaintext
__tests__/
├── lib/
│   └── invoices/
│       ├── numbering.test.ts       (CP-001 a CP-010)
│       ├── fx.test.ts              (CP-011 a CP-019)
│       └── currency-format.test.ts (CP-020 a CP-022)
└── actions/
    └── invoices/
        └── status-lifecycle.test.ts (CP-023 a CP-033)
```

---

# 7. Ejemplo: Estructura de test para numbering.test.ts

```ts
describe("Invoice Series Numbering", () => {
  describe("formatNumber", () => {
    it("CP-001: should return template unchanged when no placeholders", () => {
      const result = formatNumber("INV", 2026, 1);
      expect(result).toBe("INV");
    });

    it("CP-002: should format template with {YYYY} and {###}", () => {
      const result = formatNumber("INV-{YYYY}-{###}", 2026, 5);
      expect(result).toBe("INV-2026-005");
    });

    it("CP-007: should increment counter on consecutive calls", async () => {
      const mockTx = createMockTransaction();
      const results = [];

      for (let i = 0; i < 5; i++) {
        const { number } = await consumeNextNumber(mockTx, "series-1");
        results.push(number);
      }

      expect(results).toEqual([
        "INV-2026-001",
        "INV-2026-002",
        "INV-2026-003",
        "INV-2026-004",
        "INV-2026-005",
      ]);
    });
  });
});
```

---

# 8. Herramientas y mocks

- Jest para ejecución
- ts-jest para TypeScript
- Mock de `Prisma.TransactionClient` para `consumeNextNumber()`
- Mock de `fetch` para `fetchFxRate()`
- Mock de `next-intl` para `formatCurrency()` con locales

---

# 9. Fases de ejecución

## Fase 1: Pruebas de Numeración (CP-001 a CP-010)

Implementar:

```plaintext
__tests__/lib/invoices/numbering.test.ts
```

Ejecutar:

```bash
pnpm test __tests__/lib/invoices/numbering.test.ts
```

---

## Fase 2: Pruebas de Divisas (CP-011 a CP-022)

Implementar:

```plaintext
__tests__/lib/invoices/fx.test.ts
```

Actualizar:

```plaintext
currency-format.test.ts
```

Ejecutar:

```bash
pnpm test __tests__/lib/invoices/
```

---

## Fase 3: Pruebas de Ciclo de Vida (CP-023 a CP-033)

Implementar:

```plaintext
__tests__/actions/invoices/status-lifecycle.test.ts
```

Ejecutar:

```bash
pnpm test __tests__/actions/invoices/status-lifecycle.test.ts
```

---

## Fase 4: Validación completa

Ejecutar:

```bash
pnpm test -- --testPathPattern="invoices"
```

Validar cobertura:

```bash
pnpm test -- --coverage
```

---

# 10. Evidencias y seguimiento

Se registrará:

- Número de tests pasados/fallidos
- Cobertura de código por módulo
- Errores encontrados y corregidos
- Estado en el Sprint (`Pendiente → En progreso → Completado`)
