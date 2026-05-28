# Plan de Pruebas - NextCRM Invoice Management

## Resumen Ejecutivo

Este documento detalla la estrategia de pruebas unitarias e integración para tres funcionalidades críticas del módulo de facturas (invoices) en NextCRM:

1. **Sistema de Pagos** - Registrar pagos parciales/completos con cálculo automático de saldo
2. **Duplicación & Cancelación** - Duplicar facturas y cancelarlas con auditoría
3. **Envío por Email** - Enviar facturas vía Resend con plantillas React Email

---

## 1️⃣ FUNCIONALIDAD: Sistema de Pagos (`addPayment`)

### 1.1 Descripción Funcional
- **Propósito**: Registrar pagos contra una factura emitida
- **Entrada**: ID de factura, cantidad, fecha de pago, método, referencia y nota (opcional)
- **Salida**: Factura actualizada con nuevo estado y balance calculado
- **Transacción**: Atómica (usar Prisma transaction)

### 1.2 Casos de Prueba

#### ✅ Casos Exitosos

| ID | Caso | Input | Expected Output | Notas |
|---|---|---|---|---|
| P1 | Pago completo (100% de balance) | 100 USD sobre factura de 100 USD | status = `PAID`, balanceDue = 0 | Transición directa a PAID |
| P2 | Pago parcial (50% de balance) | 50 USD sobre factura de 100 USD | status = `PARTIALLY_PAID`, balanceDue = 50 | Factura queda en PARTIALLY_PAID |
| P3 | Múltiples pagos parciales | Pago 1: 30 USD, Pago 2: 70 USD | Pago 1 → PARTIALLY_PAID, Pago 2 → PAID | Transición correcta |
| P4 | Pago con referencia y nota | amount: 50, reference: "REF123", note: "Via Bank" | Campos guardados en BD | Metadata capturada |
| P5 | Auto-cálculo de balanceDue | paidTotal recibido, grandTotal conocido | balanceDue = max(0, grandTotal - paidTotal) | Nunca negativo |
| P6 | Registro de actividad (audit trail) | Pago de 50 USD | activity creada con action="PAYMENT_ADDED", meta={amount, method} | Auditoría completa |

#### ❌ Casos de Error

| ID | Caso | Condición | Expected Error | Validación |
|---|---|---|---|---|
| P7 | Pago en factura DRAFT | Intento de pagar factura no emitida | "Cannot add payment to this invoice" | canAddPayment() retorna false |
| P8 | Pago sin permisos | Usuario sin rol admin intenta pagar factura ajena | "Cannot add payment to this invoice" | Validación de permisos |
| P9 | Monto negativo | amount: -50 | Schema validation error | Zod schema rechaza |
| P10 | Factura no existe | invoiceId: "invalid-id" | Prisma throws NotFound | findUniqueOrThrow lanza |
| P11 | Pago excesivo | Pago de 150 USD sobre factura de 100 USD | balanceDue = 0 (se captura el pago) | Sistema permite sobrepago |

### 1.3 Datos de Entrada (Fixtures)

```json
{
  "invoiceId": "inv-123-uuid",
  "amount": 50.00,
  "paidAt": "2024-01-15T10:30:00Z",
  "method": "Bank Transfer",
  "reference": "TXN-2024-001",
  "note": "Paid via company account"
}
```

### 1.4 Assertions Clave

```typescript
- expect(updated.status).toBe("PARTIALLY_PAID" | "PAID")
- expect(updated.balanceDue).toBeGreaterThanOrEqual(0)
- expect(updated.paidTotal).toBe(expectedTotal)
- Verificar activity creada con action="PAYMENT_ADDED"
- Verificar Decimal serialization (no objetos Decimal en retorno)
```

---

## 2️⃣ FUNCIONALIDAD: Duplicación & Cancelación

### 2.1 Duplicación (`duplicateInvoice`)

#### Descripción Funcional
- **Propósito**: Crear una copia de factura existente como DRAFT
- **Entrada**: ID de factura origen
- **Salida**: Nueva factura en status DRAFT con:
  - Mismo tipo, cuenta, líneas, términos de pago
  - Nuevo ID
  - `originalInvoiceId` referenciando la factura origen
  - `paidTotal = 0`, `balanceDue = grandTotal`
  - Activity con action="DUPLICATED"

#### Casos de Prueba

| ID | Caso | Precondición | Expected | Notas |
|---|---|---|---|---|
| D1 | Duplicar factura ISSUED | Factura existente ISSUED | Nueva factura DRAFT, sin número | Licencia limpia |
| D2 | Copiar líneas correctamente | 3 líneas en origen | 3 líneas idénticas en copia | Posición, descripción, cantidades exactas |
| D3 | Preservar términos de pago | bankAccount, dueDate, etc. | Copiados exactamente | Sin modificaciones |
| D4 | Set originalInvoiceId | Duplicar "inv-abc" | Nueva.originalInvoiceId = "inv-abc" | Trazabilidad |
| D5 | Activity DUPLICATED registrada | Duplicar "inv-abc" | activity.action = "DUPLICATED", meta.sourceInvoiceId = "inv-abc" | Auditoría |
| D6 | User sin permisos rechazado | Usuario B intenta duplicar factura de Usuario A | "Forbidden" | Validación de lectura + escritura |
| D7 | Factura CANCELLED puede duplicarse | Status = CANCELLED | Nueva factura creada | Permite copiar incluso canceladas |

### 2.2 Cancelación (`cancelInvoice`)

#### Descripción Funcional
- **Propósito**: Marcar factura como CANCELLED con auditoría
- **Entrada**: ID de factura
- **Salida**: Factura con status="CANCELLED" y activity audit trail

#### Casos de Prueba

| ID | Caso | Precondición | Expected | Notas |
|---|---|---|---|---|
| C1 | Cancelar factura DRAFT | Status = DRAFT | Status → CANCELLED | Permitido en DRAFT |
| C2 | Cancelar factura ISSUED | Status = ISSUED | Status → CANCELLED | Permitido en ISSUED |
| C3 | Cancelar factura PARTIALLY_PAID | Status = PARTIALLY_PAID | Status → CANCELLED | Permitido aunque tenga pagos |
| C4 | Activity registrada | Cancelar "inv-xyz" | activity.action = "CANCELLED", actorId = userId | Auditoría |
| C5 | No permitir re-cancelación | Status = CANCELLED | Error: "Cannot cancel this invoice" | Idempotencia |
| C6 | Validar permisos | Usuario sin permisos | "Cannot cancel this invoice" | canCancelInvoice() |
| C7 | Factura PAID no cancelable | Status = PAID | Error: "Cannot cancel this invoice" | Negocio: facturas pagadas son finales |

---

## 3️⃣ FUNCIONALIDAD: Envío por Email (`sendInvoiceEmail`)

### 3.1 Descripción Funcional
- **Propósito**: Enviar factura por email usando Resend con plantilla React Email
- **Entrada**: ID de factura, email destino, asunto (opcional), mensaje (opcional)
- **Salida**: Email enviado + activity registrada + status actualizado a SENT (si ISSUED)
- **Integración**: Resend API + React Email + S3 (PDF storage)

### 3.2 Casos de Prueba

#### ✅ Casos Exitosos

| ID | Caso | Input | Expected | Notas |
|---|---|---|---|---|
| E1 | Email básico enviado | factura ISSUED, email válido | resend.emails.send() llamado, status → SENT | Happy path |
| E2 | PDF adjunto en email | factura con pdfStorageKey | Attachment con PDF binario adjunto | Descarga de S3 simulada |
| E3 | Asunto y mensaje custom | subject, message en input | Email con asunto y mensaje personalizados | Custom overrides |
| E4 | Asunto por defecto | Sin subject en input | Asunto = "Invoice {number} — {accountName}" | Template default |
| E5 | Mensaje por defecto | Sin message en input | body = "Please find attached your invoice..." | Template default |
| E6 | React Email template render | Invocar InvoiceEmail con props | HTML válido renderizado | render() llamado |
| E7 | Activity registrada SENT | Status = ISSUED pre-email | activity.action = "SENT", meta = {to, subject} | Auditoría + status change |
| E8 | Activity registrada EMAIL_SENT | Status ≠ ISSUED pre-email | activity.action = "EMAIL_SENT" (no status change) | Status preservado si no ISSUED |
| E9 | User language en template | user.userLanguage = "es" | Template recibe userLanguage prop | Internacionalización |

#### ❌ Casos de Error

| ID | Caso | Condición | Expected | Validación |
|---|---|---|---|---|
| E10 | PDF no generado | pdfStorageKey = null | "Invoice PDF not generated yet" | Check antes de enviar |
| E11 | Descarga de PDF falla | S3 retorna null | "Failed to retrieve invoice PDF" | Error handling |
| E12 | Email destino inválido | to: "not-an-email" | Resend rechaza | Validación previa (optional) |
| E13 | Usuario sin permisos | canReadInvoice() retorna false | "Forbidden" | Validación de autorización |
| E14 | Factura no existe | invoiceId: "invalid" | Prisma throws NotFound | findUniqueOrThrow |
| E15 | Resend API falla | API key inválida | Error propagated | Manejo de excepciones |

### 3.3 Datos de Entrada (Fixtures)

```json
{
  "invoiceId": "inv-456-uuid",
  "to": "customer@example.com",
  "subject": "Payment Due - Invoice INV-2024-001",
  "message": "Hello, please review the attached invoice."
}
```

### 3.4 Mocks Requeridos

```typescript
- resend.emails.send() → Promise<{ success: true }>
- getInvoicePdfStream() → AsyncIterable<Uint8Array>
- InvoiceEmail() component → JSX
- render() → HTML string
- prismadb.invoices.update() → Updated invoice
```

---

## 4️⃣ COBERTURA DE PRUEBAS INTEGRADAS

### 4.1 Flujo End-to-End: Factura Completa

```
1. Crear factura en DRAFT
2. Emitir (DRAFT → ISSUED)
3. Enviar por email (ISSUED → SENT)
4. Recibir pago parcial (SENT → PARTIALLY_PAID)
5. Recibir pago final (PARTIALLY_PAID → PAID)
6. Crear factura duplicada
7. Cancelar duplicada (DRAFT → CANCELLED)
```

**Expected**: Todas las transiciones y auditorías registradas correctamente.

### 4.2 Flujo de Error: Validaciones en Cascada

```
1. Intento sin autenticación → Error
2. Intento de usuario no autorizado → Forbidden
3. Intento en estado inválido → Cannot perform action
```

---

## 5️⃣ MÉTRICAS DE COBERTURA

### Unit Tests Mínimos Requeridos

| Funcionalidad | # Casos | Coverage Target |
|---|---|---|
| addPayment() | 11 | >95% (rutas, validaciones, cálculos) |
| duplicateInvoice() | 7 | >90% (lectura, creación, auditoría) |
| cancelInvoice() | 7 | >90% (validaciones, transición, auditoría) |
| sendInvoiceEmail() | 15 | >92% (permisos, rendering, API, auditoría) |
| **TOTAL** | **40+** | **>90%** |

---

## 6️⃣ ARQUITECTURA DE PRUEBAS

### 6.1 Estructura de Directorios

```
actions/invoices/
├── add-payment.ts
├── duplicate-invoice.ts
├── cancel-invoice.ts
├── send-invoice-email.ts
└── __tests__/
    ├── add-payment.test.ts          ← NUEVO
    ├── cancel-invoice.test.ts       ← NUEVO
    ├── duplicate-invoice.test.ts    ← EXISTENTE (mejorado)
    ├── send-invoice-email.test.ts   ← NUEVO
    └── fixtures.ts                  ← Datos compartidos

__tests__/
└── invoices/
    ├── lifecycle.test.ts            ← Integración (existente)
    └── payment-workflow.test.ts     ← Integración (NUEVO)
```

### 6.2 Convenciones

- **Nombres**: `{function}.test.ts` en `__tests__/` o `__tests__/` paralelo
- **Setup/Teardown**: Limpiar BD después de cada test
- **Mocks**: Resend, S3, Auth, FX rates
- **Fixtures**: Invoices, payments, users en `fixtures.ts`
- **Assertions**: Zod validation, Decimal serialization, activity logs

### 6.3 Stack de Testing

- **Framework**: Jest
- **Language**: TypeScript
- **DB**: PostgreSQL (con Prisma)
- **Assertion**: Jest built-in + Custom helpers

---

## 7️⃣ EJECUCIÓN DE PRUEBAS

### 7.1 Comandos

```bash
# Todas las pruebas de facturas
pnpm test __tests__/invoices

# Pruebas de funcionalidad específica
pnpm test add-payment.test.ts
pnpm test cancel-invoice.test.ts
pnpm test duplicate-invoice.test.ts
pnpm test send-invoice-email.test.ts

# Con cobertura
pnpm test --coverage --testPathPattern="invoices"

# Watch mode
pnpm test --watch --testPathPattern="invoices"
```

### 7.2 Criterios de Aceptación

- ✅ Todos los tests pasan
- ✅ Cobertura >90% en las 4 funciones
- ✅ No hay warnings en linter
- ✅ Serialización Decimal correcta
- ✅ Transacciones atómicas verificadas
- ✅ Auditoría completa en todos los casos

---

## 8️⃣ RIESGOS Y MITIGACIONES

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Decimal.js serialization falla | Media | Alto | Mock serializeDecimals, verificar cada retorno |
| Resend API timeout | Baja | Medio | Mock Resend, timeout en test config |
| S3 stream errors | Baja | Medio | Mock getInvoicePdfStream, test chunk handling |
| Transaction isolation issues | Media | Alto | Usar transacciones reales en BD test |
| Permission edge cases | Media | Medio | Matriz de permisos exhaustiva |

---

## 9️⃣ TIMELINE ESTIMADO

| Fase | Actividades | Duración |
|---|---|---|
| **Plan & Setup** | Arquitectura, fixtures | 30 min |
| **Payments Tests** | P1-P11 implementación | 45 min |
| **Dup/Cancel Tests** | D1-D7, C1-C7 implementación | 40 min |
| **Email Tests** | E1-E15 implementación | 50 min |
| **Integration Tests** | Flujos E2E | 30 min |
| **Validation & Polish** | Coverage, linting, docs | 25 min |
| **TOTAL** | | **3.5 horas** |

---

## 🔟 REFERENCIAS

- Archivo de definiciones de tipos: `types/invoice.ts`
- Acciones actuales: `actions/invoices/*.ts`
- Tests existentes: `__tests__/invoices/lifecycle.test.ts`
- Permisos: `lib/invoices/permissions.ts`
- Serialización: `lib/serialize-decimals.ts`

---

**Versión**: 1.0  
**Fecha**: 2024-01-28  
**Autor**: Test Planning  
**Estado**: 🟢 Ready for Implementation
