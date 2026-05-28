# Plan de Pruebas Unitarias — i18n y Server Actions

## 1. Introducción

Este plan detalla las pruebas unitarias enfocadas únicamente en dos funcionalidades críticas de NextCRM:

1. **i18n** — configuración de locales, carga de mensajes, fallback de idioma y navegación localizada.
2. **Server Actions** — validación con Zod, autenticación/autorización, persistencia, manejo de errores y serialización de respuestas.

El objetivo es mantener el alcance limitado a estas dos áreas, sin incluir pruebas de UI, API routes, lifecycle de invoices, numeración, multi-currency ni pruebas E2E.

---

## 2. Objetivo general

Validar el correcto funcionamiento de:

- Resolución de locales soportados.
- Fallback al locale por defecto.
- Carga correcta de archivos de traducción.
- Uso de navegación localizada con `next-intl`.
- Ejecución segura de Server Actions.
- Validación de entrada con schemas Zod.
- Control de autenticación y autorización.
- Persistencia mediante Prisma mockeado.
- Serialización correcta de respuestas.

---

## 3. Funcionalidades a probar

## 3.1 i18n

### Archivos principales

- `i18n/routing.ts`
- `i18n/request.ts`
- `i18n/navigation.ts`
- `proxy.ts`
- `locales/*.json`

### Funciones / comportamientos clave

- `routing.locales`
- `routing.defaultLocale`
- `getRequestConfig(...)`
- `hasLocale(...)`
- Import dinámico de mensajes.
- `createNavigation(routing)`
- Delegación del proxy hacia `next-intl/middleware`.

### Casos de prueba

| ID | Función / módulo | Escenario | Entrada | Resultado esperado | Prioridad |
|---|---|---|---|---|---|
| CP-I18N-001 | `routing` | Locales soportados definidos correctamente | Config actual | `["en", "cz", "de", "uk"]` | Alta |
| CP-I18N-002 | `routing` | Locale por defecto | Config actual | `defaultLocale = "en"` | Alta |
| CP-I18N-003 | `request` | Locale válido `en` | `requestLocale = "en"` | Retorna `locale: "en"` y carga `locales/en.json` | Alta |
| CP-I18N-004 | `request` | Locale válido `cz` | `requestLocale = "cz"` | Retorna `locale: "cz"` y carga `locales/cz.json` | Alta |
| CP-I18N-005 | `request` | Locale válido `de` | `requestLocale = "de"` | Retorna `locale: "de"` y carga `locales/de.json` | Media |
| CP-I18N-006 | `request` | Locale válido `uk` | `requestLocale = "uk"` | Retorna `locale: "uk"` y carga `locales/uk.json` | Media |
| CP-I18N-007 | `request` | Locale no soportado | `requestLocale = "es"` | Usa fallback `locale: "en"` | Alta |
| CP-I18N-008 | `request` | Locale undefined/null | `requestLocale = undefined` | Usa fallback `locale: "en"` | Alta |
| CP-I18N-009 | `request` | Carga de mensajes | Locale existente | `messages` contiene objeto JSON válido | Alta |
| CP-I18N-010 | `request` | Timezone configurado | Cualquier locale válido | `timeZone = "Europe/Prague"` | Media |
| CP-I18N-011 | `navigation` | Wrappers exportados | Import de `i18n/navigation.ts` | Exporta `Link`, `redirect`, `usePathname`, `useRouter`, `getPathname` | Alta |
| CP-I18N-012 | `navigation` | Usa routing centralizado | Mock de `createNavigation` | Se llama con `routing` | Alta |
| CP-I18N-013 | `proxy` | Ruta no API con sesión | Path normal + cookie válida | Delega a `intlMiddleware(req)` | Alta |
| CP-I18N-014 | `proxy` | Ruta no API sin sesión | `/dashboard`, sin cookie | Redirige a `/sign-in` | Alta |
| CP-I18N-015 | `proxy` | Página auth sin sesión | `/sign-in`, sin cookie | No redirige en bucle; delega a i18n | Alta |
| CP-I18N-016 | `proxy` | Ruta API auth | `/api/auth/*` | Retorna `NextResponse.next()` sin pasar por i18n | Alta |
| CP-I18N-017 | `proxy` | Ruta API admin sin sesión | `/api/admin/*` | Retorna JSON 401 `{ error: "Unauthenticated" }` | Alta |
| CP-I18N-018 | `proxy` | Ruta Inngest | `/api/inngest/*` | Retorna `NextResponse.next()` | Media |
| CP-I18N-019 | `locales` | Llaves críticas existen en todos los locales | `en/cz/de/uk.json` | No faltan keys obligatorias | Alta |
| CP-I18N-020 | `locales` | No hay traducciones vacías | JSON de cada locale | No existen valores `""`, `null` o `undefined` en keys críticas | Media |

---

## 3.2 Server Actions

### Archivos principales

- `actions/**/*.ts`
- `actions/invoices/create-invoice.ts`
- `actions/invoices/update-invoice.ts`
- `types/**/*.ts`
- `lib/authz.ts`
- `lib/prisma.ts`
- `lib/serialize-decimals.ts`

### Comportamientos clave

- Directiva `"use server"`.
- Validación con Zod.
- Manejo de usuario autenticado.
- Manejo de usuario no autenticado.
- Validación de permisos.
- Uso de Prisma.
- Uso de transacciones cuando aplica.
- Manejo de errores de dominio.
- Serialización de salida.
- No uso de API route intermedia para create/update.

### Casos de prueba

| ID | Función / módulo | Escenario | Entrada | Resultado esperado | Prioridad |
|---|---|---|---|---|---|
| CP-SA-001 | `createInvoice()` | Acción definida como server action | Import del archivo | El archivo inicia con `"use server"` | Alta |
| CP-SA-002 | `createInvoice()` | Usuario autenticado | Mock `requireAuthenticated()` válido | Continúa flujo de creación | Alta |
| CP-SA-003 | `createInvoice()` | Usuario no autenticado | `requireAuthenticated()` lanza `AuthenticationError` | Lanza `Error("Unauthorized")` | Alta |
| CP-SA-004 | `createInvoice()` | Payload válido | Raw input válido | `createInvoiceSchema.parse(raw)` se ejecuta correctamente | Alta |
| CP-SA-005 | `createInvoice()` | Payload inválido | Raw input incompleto | Lanza error de validación Zod | Alta |
| CP-SA-006 | `createInvoice()` | Usuario sin permiso sobre account | `assertCanWriteAccount()` lanza `AuthorizationError` | Lanza `Error("Forbidden")` | Alta |
| CP-SA-007 | `createInvoice()` | Usuario con permiso | Account permitido | Continúa creación en Prisma | Alta |
| CP-SA-008 | `createInvoice()` | Crea invoice en estado inicial | Payload válido | `status = "DRAFT"` | Alta |
| CP-SA-009 | `createInvoice()` | Crea invoice con `createdBy` | Usuario autenticado | `createdBy = user.id` | Alta |
| CP-SA-010 | `createInvoice()` | Line items con impuestos | `taxRateId` válido | Busca tax rates y calcula totales | Alta |
| CP-SA-011 | `createInvoice()` | Line items sin impuestos | `taxRateId = null` | Usa tasa `0` | Media |
| CP-SA-012 | `createInvoice()` | Campos opcionales ausentes | Sin `bankName`, `iban`, notas, etc. | Guarda campos opcionales como `null` | Media |
| CP-SA-013 | `createInvoice()` | Actividad creada | Creación válida | Crea activity `{ actorId, action: "CREATED" }` | Alta |
| CP-SA-014 | `createInvoice()` | Serialización de respuesta | Prisma retorna Decimal-like values | Retorna resultado serializado | Alta |
| CP-SA-015 | `updateInvoice()` | Acción definida como server action | Import del archivo | El archivo inicia con `"use server"` | Alta |
| CP-SA-016 | `updateInvoice()` | Usuario obtenido correctamente | Mock `getUser()` válido | Continúa flujo de update | Alta |
| CP-SA-017 | `updateInvoice()` | Payload válido | Raw update válido | `updateInvoiceSchema.parse(raw)` se ejecuta correctamente | Alta |
| CP-SA-018 | `updateInvoice()` | Payload inválido | Raw inválido | Lanza error Zod | Alta |
| CP-SA-019 | `updateInvoice()` | Invoice no existe | `findUniqueOrThrow()` falla | Propaga error de Prisma | Alta |
| CP-SA-020 | `updateInvoice()` | Invoice editable | Status editable + permisos correctos | Permite update | Alta |
| CP-SA-021 | `updateInvoice()` | Invoice no editable | Status no editable o usuario sin permiso | Lanza `Error("Cannot edit this invoice")` | Alta |
| CP-SA-022 | `updateInvoice()` | Cambio de account sin permiso | `accountId` nuevo no autorizado | Lanza `Error("Forbidden")` | Alta |
| CP-SA-023 | `updateInvoice()` | Update sin line items | Solo campos simples | Llama `prismadb.invoices.update()` una vez | Alta |
| CP-SA-024 | `updateInvoice()` | Update con line items | `lineItems` presente | Ejecuta `$transaction()` | Alta |
| CP-SA-025 | `updateInvoice()` | Reemplazo de line items | `lineItems` presente | Ejecuta `deleteMany({ where: { invoiceId } })` | Alta |
| CP-SA-026 | `updateInvoice()` | Recalcular totales | Nuevos line items | Actualiza `subtotal`, `discountTotal`, `vatTotal`, `grandTotal`, `balanceDue` | Alta |
| CP-SA-027 | `updateInvoice()` | Balance con pagos existentes | `paidTotal > 0` | `balanceDue = grandTotal - paidTotal` | Alta |
| CP-SA-028 | `updateInvoice()` | Campos opcionales en update | Campo enviado como `undefined/null` | Se normaliza a `null` | Media |
| CP-SA-029 | `updateInvoice()` | Actividad de actualización | Update válido | Crea activity `{ actorId, action: "UPDATED" }` | Alta |
| CP-SA-030 | `updateInvoice()` | Serialización de respuesta | Prisma retorna Decimal-like values | Retorna resultado serializado | Alta |

---

## 4. Criterios de entrada

Una prueba puede comenzar cuando:

- El archivo bajo prueba está identificado.
- Las dependencias externas pueden ser mockeadas.
- Existe un resultado esperado verificable.
- El caso está documentado en este plan.
- La prueba puede ejecutarse con Jest.

---

## 5. Criterios de salida

Una prueba se considera completada cuando:

- El test pasa con `pnpm test`.
- El escenario esperado está cubierto.
- Las dependencias externas están mockeadas correctamente.
- La salida coincide con el resultado esperado.
- No se agregan pruebas fuera de i18n o Server Actions.
- Se registra evidencia del resultado en el Sprint.

---

## 6. Estructura propuesta de archivos de test

```txt
__tests__/
├── i18n/
│   ├── routing.test.ts              (CP-I18N-001 a CP-I18N-002)
│   ├── request.test.ts              (CP-I18N-003 a CP-I18N-010)
│   ├── navigation.test.ts           (CP-I18N-011 a CP-I18N-012)
│   ├── proxy-i18n.test.ts           (CP-I18N-013 a CP-I18N-018)
│   └── locales-consistency.test.ts  (CP-I18N-019 a CP-I18N-020)
└── actions/
    └── invoices/
        ├── create-invoice.test.ts   (CP-SA-001 a CP-SA-014)
        └── update-invoice.test.ts   (CP-SA-015 a CP-SA-030)