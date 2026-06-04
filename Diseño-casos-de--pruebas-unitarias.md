# Diseño de Casos de Prueba Unitarios — NextCRM (Módulo CRM)

> **Equipo:** Pseudoxyops perpulchra
> **Proyecto:** NextCRM · CRM open-source sobre Next.js 16 / React 19 / TypeScript / Prisma 7 / PostgreSQL

---

## Tabla de contenidos

- [1. Introducción](#1-introducción)
  - [1.1. Propósito](#11-propósito)
  - [1.2. Alcance](#12-alcance)
  - [1.3. Referencias](#13-referencias)
- [2. Unidades y Requisitos Técnicos a Cubrir](#2-unidades-y-requisitos-técnicos-a-cubrir)
- [3. Metodología de Diseño](#3-metodología-de-diseño)
  - [3.1. Técnicas de Caja Negra (Validaciones de Entrada)](#31-técnicas-de-caja-negra-validaciones-de-entrada)
  - [3.2. Técnicas de Caja Blanca (Cobertura de Ramas y Lógica)](#32-técnicas-de-caja-blanca-cobertura-de-ramas-y-lógica)
  - [3.3. Estrategia de Mocking y Aislamiento](#33-estrategia-de-mocking-y-aislamiento)
- [4. Catálogo de Casos de Prueba Unitarios](#4-catálogo-de-casos-de-prueba-unitarios)
  - [4.1. Estructura de los Casos de Prueba](#41-estructura-de-los-casos-de-prueba)
  - [4.2. Capa Transversal: Auditoría y Utilidades (`diffObjects`)](#42-capa-transversal-auditoría-y-utilidades-diffobjects)
  - [4.3. Módulo de Leads (Prospectos y Conversión)](#43-módulo-de-leads-prospectos-y-conversión)
  - [4.4. Módulo de Accounts (Cuentas)](#44-módulo-de-accounts-cuentas)
  - [4.5. Módulo de Contacts (Contactos)](#45-módulo-de-contacts-contactos)
  - [4.6. Módulo de Opportunities (Oportunidades)](#46-módulo-de-opportunities-oportunidades)
  - [4.7. Módulo de Contracts (Contratos y Fechas)](#47-módulo-de-contracts-contratos-y-fechas)

---

## 1. Introducción

### 1.1. Propósito

El propósito de este documento es definir y estructurar el **diseño de casos de prueba unitarios** para el núcleo del sistema **NextCRM**, con el fin de asegurar la calidad técnica y la corrección de la lógica de negocio mediante la aplicación de técnicas de prueba de caja negra y caja blanca. Este diseño busca validar que cada unidad de código (Server Actions, funciones puras y esquemas de validación) opere de forma **aislada** y responda correctamente ante datos válidos, valores límite y escenarios de error, utilizando **dobles de prueba** (mocks, stubs) para sustituir dependencias como la base de datos Prisma o servicios de Next.js.

### 1.2. Alcance

El alcance de este documento se limita exclusivamente a las pruebas unitarias de las piezas que componen el **CRM Básico** y las **Capas Transversales** de NextCRM:

*   **Entidades CRM Core:** Gestión de Cuentas (Accounts), Contactos (Contacts), Leads (Prospectos), Oportunidades (Opportunities) y Contratos (Contracts), incluyendo sus Server Actions y validaciones.
*   **Lógica Transversal:** Motor de auditoría (`diffObjects`), lógica de borrado lógico (*soft delete*) y el ensamblado de vínculos de actividades.
*   **Exclusiones:** Se excluyen explícitamente las pruebas de integración, sistema, E2E, y funciones avanzadas como la IA (agente E2B), búsqueda semántica (pgvector), procesos de Inngest y el servidor MCP.

### 1.3. Referencias

*   **ISO/IEC/IEEE 29119:** Estándar internacional para pruebas de software.
*   **Plan de Pruebas Unitarias — NextCRM (v1.1):** Documento de gestión (Vitest/RTL, no Jest).
*   **Repositorio NextCRM (Fork):** `https://github.com/ynoacamino/nextcrm-app`.
*   **Documentación de Vitest:** `https://vitest.dev/` — API de mocking: `vi.mock`, `vi.fn`, `vi.spyOn`.
*   **Documentación de React Testing Library:** `https://testing-library.com/docs/react-testing-library/intro/`.

---

## 2. Unidades y Requisitos Técnicos a Cubrir

| Módulo | Cód. | Ubicación | Nombre | Descripción | Prioridad |
|--------|------|-----------|--------|-------------|-----------|
| **Cuentas** | U-ACC-01 | `actions/crm/accounts/create-account.ts` | `createAccount` | Creación, validación, email, inngest, revalidate | Alta |
| **Cuentas** | U-ACC-02 | `actions/crm/accounts/update-account.ts` | `updateAccount` | Actualización con control de concurrencia (v), diffObjects | Alta |
| **Cuentas** | U-ACC-03 | `actions/crm/accounts/delete-account.ts` | `deleteAccount` | Soft delete (deletedAt/deletedBy) | Media |
| **Cuentas** | U-ACC-04 | `actions/crm/accounts/restore-account.ts` | `restoreAccount` | Restauración (solo admin) | Media |
| **Cuentas** | U-ACC-05 | `actions/crm/accounts/get-accounts.ts` | `getAccounts` | Scope por rol (user → OR filters, manager/admin → sin restricción) | Alta |
| **Cuentas** | U-ACC-06 | `actions/crm/accounts/get-account.ts` | `getAccount` | Fetch individual con assert de acceso | Media |
| **Contactos** | U-CON-01 | `actions/crm/contacts/create-contact.ts` | `createContact` | Creación, mapeo birthday_day/month/year → birthday, email | Alta |
| **Contactos** | U-CON-02 | `actions/crm/contacts/update-contact.ts` | `updateContact` | Actualización, diffObjects, mapeo de birthday | Alta |
| **Contactos** | U-CON-03 | `actions/crm/contacts/delete-contact.ts` | `deleteContact` | Soft delete | Media |
| **Contactos** | U-CON-04 | `actions/crm/contacts/restore-contact.ts` | `restoreContact` | Restauración (solo admin) | Media |
| **Contactos** | U-CON-05 | `actions/crm/contacts/unlink-opportunity.ts` | `unlinkOpportunity` | Eliminar vínculo con oportunidad (junction table) | Media |
| **Contactos** | U-CON-06 | `actions/crm/get-contacts.ts` | `getContacts` | Scope por rol | Alta |
| **Contactos** | U-CON-07 | `actions/crm/get-contacts-by-accountId.ts` | `getContactsByAccountId` | Scope por account + junction | Media |
| **Contactos** | U-CON-08 | `actions/crm/get-contacts-by-opportunityId.ts` | `getContactsByOpportunityId` | Scope por oportunidad + junction | Media |
| **Leads** | U-LEA-01 | `actions/crm/leads/create-lead.ts` | `createLead` | Creación, email, inngest, revalidate | Alta |
| **Leads** | U-LEA-02 | `actions/crm/leads/update-lead.ts` | `updateLead` | Actualización con diffObjects e inngest | Alta |
| **Leads** | U-LEA-03 | `actions/crm/leads/delete-lead.ts` | `deleteLead` | Soft delete | Media |
| **Leads** | U-LEA-04 | `actions/crm/leads/restore-lead.ts` | `restoreLead` | Restauración (solo admin) | Media |
| **Leads** | U-LEA-05 | `actions/crm/leads/convert-lead.ts` | `convertLead` | Conversión a contacto/cuenta/oportunidad, detección de duplicados | Alta |
| **Leads** | U-LEA-06 | `actions/crm/get-leads.ts` | `getLeads` | Scope por rol | Alta |
| **Leads** | U-LEA-07 | `actions/crm/get-leads-by-accountId.ts` | `getLeadsByAccountId` | Scope por account | Media |
| **Oportunidades** | U-OPP-01 | `actions/crm/opportunities/create-opportunity.ts` | `createOpportunity` | Creación, parsing de budget/revenue como floats, email | Alta |
| **Oportunidades** | U-OPP-02 | `actions/crm/opportunities/update-opportunity.ts` | `updateOpportunity` | Actualización, forzado de status: ACTIVE, diffObjects | Alta |
| **Oportunidades** | U-OPP-03 | `actions/crm/opportunities/delete-opportunity.ts` | `deleteOpportunity` | Soft delete | Media |
| **Oportunidades** | U-OPP-04 | `actions/crm/opportunities/restore-opportunity.ts` | `restoreOpportunity` | Restauración (solo admin) | Media |
| **Oportunidades** | U-OPP-05 | `actions/crm/get-opportunities.ts` | `getOpportunities` | Scope por rol | Alta |
| **Oportunidades** | U-OPP-06 | `actions/crm/get-opportunities-with-includes.ts` | `getOpportunitiesFull` | Lista con includes, scope por rol | Media |
| **Oportunidades** | U-OPP-07 | `actions/crm/get-opportunities-with-includes-by-accountId.ts` | `getOpportunitiesFullByAccountId` | Por account + includes + scope | Media |
| **Oportunidades** | U-OPP-08 | `actions/crm/get-opportunities-with-includes-by-contactId.ts` | `getOpportunitiesFullByContactId` | Por contact junction + includes + scope | Media |
| **Contratos** | U-CTR-01 | `actions/crm/contracts/create-new-contract.ts` | `createNewContract` | Creación con validación de campos requeridos, v:0 | Alta |
| **Contratos** | U-CTR-02 | `actions/crm/contracts/update-contract.ts` | `updateContract` | Actualización con incremento de v, diffObjects | Alta |
| **Contratos** | U-CTR-03 | `actions/crm/contracts/delete-contract.ts` | `deleteContract` | Soft delete | Media |
| **Contratos** | U-CTR-04 | `actions/crm/contracts/restore-contract.ts` | `restoreContract` | Restauración (solo admin), revalidatePath doble | Media |
| **Contratos** | U-CTR-05 | `actions/crm/get-contracts.ts` | `getContractsWithIncludes` | Lista con includes, scope por rol | Media |
| **Contratos** | U-CTR-06 | `actions/crm/get-contracts.ts` | `getContractsByAccountId` | Por account + includes + scope | Media |
| **Actividades** | U-ACT-01 | `actions/crm/activities/get-activities-by-entity.ts` | `getActivitiesByEntity` | Feed de actividades por entidad | Media |
| **Actividades** | U-ACT-02 | `actions/crm/activities/create-activity.ts` | `createActivity` | Creación con ensamblado de vínculos a múltiples entidades | Media |
| **Auditoría** | U-AUD-01 | `lib/audit-log.ts` | `diffObjects` | Función pura de diff entre dos objetos | Alta |
| **Auditoría** | U-AUD-02 | `lib/audit-log.ts` | `writeAuditLog` | Escritura del payload de auditoría | Media |
| **Transversal** | U-TRA-01 | `lib/create-safe-action.ts` | `createSafeAction` | Wrapper de Server Actions (validación Zod + manejo de errores) | Alta |
| **Transversal** | U-TRA-02 | `lib/auth-server.ts` | `getSession` | Obtención de sesión de usuario (Better Auth) | Alta |

---

## 3. Metodología de Diseño

Para garantizar una cobertura técnica superior al 85% de las unidades core de NextCRM, se emplean las siguientes técnicas:

### 3.1. Técnicas de Caja Negra (Validaciones de Entrada)

*   **Partición de Equivalencia:** Clasificar entradas en grupos válidos/inválidos. En Contratos: title vacío vs no vacío; en Oportunidades: budget parseable como float vs no parseable (`"abc"` → NaN).
*   **Análisis de Valores Límite:** Validar bordes (name/title de longitud 0, 1, 255, 256; budget = 0, negativo; birthday_day = 0, 31, 32).
*   **Tablas de Decisión:** Modelar reglas de acceso donde el resultado depende de sesión null / usuario sin acceso / usuario con rol admin.

### 3.2. Técnicas de Caja Blanca (Cobertura de Ramas y Lógica)

*   **Cobertura de Caminos (Branch Coverage):** `diffObjects` tiene filtrado de `INTERNAL_FIELDS` y manejo de objetos anidados — probar todas las ramas: cambios detectados, sin cambios, campos protegidos, valores null/undefined.
*   **Prueba de Flujos de Error:** Verificar que ante Prisma reject, la unidad devuelva `{ error: "..." }` estructurado y no una excepción no controlada.
*   **Transición de Estados:** Opportunity fuerza `status: ACTIVE` en cada update; Contract validaciones de fecha de vigencia (`startDate` ≤ `endDate`).

### 3.3. Estrategia de Mocking y Aislamiento

| Dependencia | Módulo a mockear | Razón |
|------------|---------------------|--------|
| Base de datos | `@/lib/prisma` (`prismadb`) | Controlar	 y excepciones; evitar acceso a PostgreSQL real |
| Sesión | `@/lib/auth-server` (`getSession`) | Controlar usuario autenticado, rol y sesión null |
| Revalidación | `next/cache` (`revalidatePath`) | Verificar que se llama sin ejecutarla |
| Email | `@/lib/sendmail` | Evitar envío de emails reales |
| Eventos | `@/inngest/client` (`inngest.send`) | Verificar dispatch sin ejecutar |
| Audit log | `@/lib/audit-log` (`writeAuditLog`, `diffObjects`) | Verificar sin persistir realmente |
| Moneda | `@/lib/currency` | Controlar rates mockeados |
| Wrapper | `@/lib/create-safe-action` | Solo se mockea cuando no es el sujeto bajo prueba |

---

## 4. Catálogo de Casos de Prueba Unitarios

### 4.1. Estructura de los Casos de Prueba

| ID | Título | Precondición | Entrada | Esperado | Técnica | Prioridad |
|----|--------|---------------|---------|----------|---------|-----------|

---

### 4.2. Capa Transversal: Auditoría y Utilidades (`diffObjects`)

**`diffObjects` (U-AUD-01)** — Función pura de diff. Casos:

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-AUD-01 | Objetos planos con cambios | Ninguna | Dos objetos con un campo diferente | `{ b: [2, 3] }` | Alta |
| CP-AUD-02 | Campos sin cambios no aparecen | Ninguna | Dos objetos idénticos | `{}` | Alta |
| CP-AUD-03 | Objetos anidados diff recursivo | Ninguna | Objetos con nested properties | `{ "user.name": ["A", "B"] }` | Alta |
| CP-AUD-04 | INTERNAL_FIELDS excluidos | Ninguna | updatedAt, v, createdAt cambiados | `{}` | Alta |
| CP-AUD-05 | null/undefined incluidos si cambian | Ninguna | null → valor | `{ a: [null, "value"] }` | Alta |
| CP-AUD-06 | Sin cambios objeto vacío | Ninguna | Dos objetos iguales | `{}` | Alta |

**`createSafeAction` (U-TRA-01)** — Wrapper de Server Actions. Casos:

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-TRA-01 | Schema Zod válido ejecuta handler | Schema Zod válido | Datos que pasan validación | Handler ejecuta con datos validados | Alta |
| CP-TRA-02 | Validación Zod falla devuelve error | Schema Zod inválido | Datos que fallan validación | `{ error: { issues: [...] } }` | Alta |
| CP-TRA-03 | Handler lanza excepción devuelve error | Handler arroja error | Datos válidos pero handler falla | `{ error: "..." }` genérico | Alta |
| CP-TRA-04 | Sesión inyectada al handler | Sesión disponible | Request con sesión | `ctx.user.id` disponible | Alta |

**`getSession` (U-TRA-02)** — Sesión. Casos:

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-TRA-05 | Sin sesión retorna null | Sin sesión | Request sin sesión | `null` | Alta |
| CP-TRA-06 | Sesión válida retorna user | Sesión válida | Request con sesión válida | `{ user: { id, role } }` | Alta |

---

### 4.3. Módulo de Leads (Prospectos y Conversión)

**`createLead` (U-LEA-01):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-LEA-01 | Sin sesión retorna Unauthorized | Sin sesión | Request sin sesión | `{ error: "Unauthorized" }` | Alta |
| CP-LEA-02 | Crea registro con v:1 y timestamps | Sesión válida | Datos válidos | Registro creado con v:1, createdBy, updatedBy | Alta |
| CP-LEA-03 | assigned_to defaultea al userId | Sesión válida | Sin assigned_to | `assigned_to` = userId | Alta |
| CP-LEA-04 | Mapea accountIDs a accountsIDs | Sesión válida | `{ accountIDs: [...] }` | `{ accountsIDs: [...] }` | Alta |
| CP-LEA-05 | Email enviado si assigned_to diferente | Sesión válida | assigned_to ≠ userId | Email enviado | Alta |
| CP-LEA-06 | Email no enviado si assigned_to igual | Sesión válida | assigned_to = userId | Email no enviado | Alta |
| CP-LEA-07 | Audit log generado con action created | Sesión válida | Lead creado | Log con action "created" | Alta |
| CP-LEA-08 | Inngest event enviado | Sesión válida | Lead creado | Evento "crm/lead.saved" enviado | Alta |
| CP-LEA-09 | RevalidatePath ejecutado | Sesión válida | Lead creado | Path de leads revalidado | Alta |
| CP-LEA-10 | Prisma error retorna mensaje | Sesión válida | Prisma falla | `{ error: "Failed to create lead" }` | Alta |

**`updateLead` (U-LEA-02):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-LEA-11 | Sin sesión retorna Unauthorized | Sin sesión | Request sin sesión | `{ error: "Unauthorized" }` | Alta |
| CP-LEA-12 | Sin id retorna error | Sesión válida | Sin id | `{ error: "id is required" }` | Alta |
| CP-LEA-13 | Fetch previo filtra por deletedAt null | Sesión válida | id válido | Registro actual obtenido | Alta |
| CP-LEA-14 | diffObjects invocado con antes y después | Sesión válida | Datos a actualizar | diffObjects(before, after) llamado | Alta |
| CP-LEA-15 | Version incrementa en 1 | Sesión válida | datos válidos | v → v+1 | Alta |
| CP-LEA-16 | Audit log generado con changes | Sesión válida | cambios detectados | Log con changes detectados | Alta |
| CP-LEA-17 | Prisma error retorna mensaje | Sesión válida | Prisma falla | `{ error: "Failed to update lead" }` | Alta |

**`deleteLead` / `restoreLead` (U-LEA-03, U-LEA-04):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-LEA-18 | deleteLead sin sesión retorna Unauthorized | Sin sesión | Request sin sesión | `{ error: "Unauthorized" }` | Alta |
| CP-LEA-19 | deleteLead id vacío retorna error | Sesión válida | id vacío | `{ error: "leadId is required" }` | Alta |
| CP-LEA-20 | deleteLead ejecuta soft delete | Sesión válida | id válido | Registro con deletedAt y deletedBy | Alta |
| CP-LEA-21 | deleteLead genera audit log y revalida | Sesión válida | delete exitoso | `{ success: true }` + audit log + revalidatePath | Alta |
| CP-LEA-22 | restoreLead no admin retorna Forbidden | Sesión user no admin | Intentar restaurar | `{ error: "Forbidden" }` | Alta |
| CP-LEA-23 | restoreLead admin limpia soft delete | Sesión admin | id válido | deletedAt y deletedBy = null | Alta |

**`convertLead` (U-LEA-05):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-LEA-24 | Sin sesión retorna Unauthorized | Sin sesión | Request sin sesión | `{ error: "Unauthorized" }` | Alta |
| CP-LEA-25 | Conversión genera contacto | Sesión válida | Datos lead válidos | Contacto creado con mapeo de campos | Alta |
| CP-LEA-26 | Conversión genera cuenta | Sesión válida | lead.company existe | Cuenta creada con nombre desde company | Alta |
| CP-LEA-27 | Email duplicado retorna error | Sesión válida | Email ya existe | `{ error: "Contact with this email already exists" }` | Alta |
| CP-LEA-28 | Inngest event enviado | Sesión válida | Conversión exitosa | Evento "crm/lead.converted" enviado | Alta |

**Scope getters (`getLeads`, `getLead`, `getLeadsByAccountId`):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-LEA-29 | getLeads sin sesión retorna vacío | Sin sesión | Request sin sesión | `[]` | Alta |
| CP-LEA-30 | getLeads rol user filtra por acceso | Sesión user | Request con rol user | Donde deletedAt null Y (assigned_to OR createdBy OR watchers) | Alta |
| CP-LEA-31 | getLeads rol manager sin filtro OR | Sesión manager | Request con rol manager | Donde deletedAt null sin filtro OR | Alta |
| CP-LEA-32 | getLead user sin acceso retorna null | Sesión user | id no accesible | `null` | Alta |
| CP-LEA-33 | getLead owner retorna registro | Sesión válida | id accesible | Registro completo | Alta |
| CP-LEA-34 | getLeadsByAccountId sin acceso retorna vacío | Sesión user | Account sin acceso | `[]` | Media |
| CP-LEA-35 | getLeadsByAccountId con acceso retorna filtrado | Sesión user | Account con acceso | `{ accountsIDs, deletedAt: null, OR: [...] }` | Media |

---

### 4.4. Módulo de Accounts (Cuentas)

**`createAccount` (U-ACC-01):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-ACC-01 | Sin sesión retorna Unauthorized | Sin sesión | Request sin sesión | `{ error: "Unauthorized" }` | Alta |
| CP-ACC-02 | Crea registro con v:0 y timestamps | Sesión válida | Datos válidos | Registro creado con v:0, createdBy, updatedBy | Alta |
| CP-ACC-03 | assigned_to defaultea al userId | Sesión válida | Sin assigned_to | `assigned_to` = userId | Alta |
| CP-ACC-04 | Email enviado si assigned_to diferente | Sesión válida | assigned_to ≠ userId | Email enviado | Alta |
| CP-ACC-05 | Email no enviado si assigned_to igual | Sesión válida | assigned_to = userId | Email no enviado | Alta |
| CP-ACC-06 | Inngest event enviado | Sesión válida | Account creada | Evento "crm/account.saved" enviado | Alta |
| CP-ACC-07 | RevalidatePath ejecutado y Prisma error manejado | Sesión válida | Account creada o error | Path revalidado o mensaje de error | Alta |

**`updateAccount` (U-ACC-02):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-ACC-08 | Sin sesión retorna Unauthorized | Sin sesión | Request sin sesión | `{ error: "Unauthorized" }` | Alta |
| CP-ACC-09 | Sin id retorna error | Sesión válida | Sin id | `{ error: "id is required" }` | Alta |
| CP-ACC-10 | Fetch previo filtra por deletedAt null | Sesión válida | id válido | Registro actual obtenido | Alta |
| CP-ACC-11 | Version incrementa control concurrencia | Sesión válida | datos válidos | v → v+1 | Alta |
| CP-ACC-12 | diffObjects invocado y audit log generado | Sesión válida | datos a actualizar | diffObjects(before, after) + log | Alta |
| CP-ACC-13 | RevalidatePath ejecutado y Prisma error manejado | Sesión válida | Update exitoso o error | Path revalidado o mensaje de error | Alta |

**`deleteAccount` / `restoreAccount` (U-ACC-03, U-ACC-04):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-ACC-14 | deleteAccount soft delete con audit log | Sesión válida | id válido | `{ deletedAt, deletedBy }` + log + `{ success: true }` | Media |
| CP-ACC-15 | restoreAccount no admin retorna Forbidden | Sesión user no admin | Intentar restaurar | `{ error: "Forbidden" }` | Media |
| CP-ACC-16 | restoreAccount admin limpia soft delete | Sesión admin | id válido | deletedAt y deletedBy = null + revalidatePath | Media |

**Scope getters:**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-ACC-17 | getAccounts sin sesión retorna vacío | Sin sesión | Request sin sesión | `[]` | Alta |
| CP-ACC-18 | getAccounts rol user filtra por acceso | Sesión user | Request con rol user | Donde deletedAt null Y (assigned_to OR createdBy OR watchers) | Alta |
| CP-ACC-19 | getAccounts rol manager/admin sin filtro OR | Sesión manager/admin | Request con rol manager/admin | Donde deletedAt null sin filtro OR | Alta |
| CP-ACC-20 | getAccounts incluye relaciones ricas | Sesión válida | Request con include | Include assigned_to_user, contacts, watchers | Media |
| CP-ACC-21 | getAccount user sin acceso retorna null | Sesión user | id no accesible | `null` | Media |
| CP-ACC-22 | getAccount in-scope retorna registro | Sesión válida | id accesible | Registro completo | Media |

---

### 4.5. Módulo de Contacts (Contactos)

**`createContact` (U-CON-01):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-CON-01 | Sin sesión retorna Unauthorized | Sin sesión | Request sin sesión | `{ error: "Unauthorized" }` | Alta |
| CP-CON-02 | Crea registro con v:0 y timestamps | Sesión válida | Datos válidos | Registro creado con v:0, createdBy, updatedBy | Alta |
| CP-CON-03 | Mapea birthday_day/month/year a birthday | Sesión válida | birthday_day, birthday_month, birthday_year | birthday = "DD/MM/YYYY" | Alta |
| CP-CON-04 | Birthday null si algún campo falta | Sesión válida | Campos de birthday incompletos | birthday = null | Alta |
| CP-CON-05 | Email enviado si assigned_to diferente | Sesión válida | assigned_to ≠ userId | Email enviado | Alta |
| CP-CON-06 | Email no enviado si assigned_to igual o no provee | Sesión válida | assigned_to = userId o no existe | Email no enviado | Alta |
| CP-CON-07 | Audit log generado e inngest event enviado | Sesión válida | Contacto creado | Log con action "created" + evento "crm/contact.saved" | Alta |
| CP-CON-08 | RevalidatePath ejecutado y Prisma error manejado | Sesión válida | Contacto creado o error | Path revalidado o mensaje de error | Alta |

**`updateContact` (U-CON-02):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-CON-09 | Sin sesión retorna Unauthorized | Sin sesión | Request sin sesión | `{ error: "Unauthorized" }` | Alta |
| CP-CON-10 | Sin id retorna error | Sesión válida | Sin id | `{ error: "id is required" }` | Alta |
| CP-CON-11 | Fetch previo filtra por deletedAt null | Sesión válida | id válido | Registro actual obtenido | Alta |
| CP-CON-12 | Mapeo birthday igual que create | Sesión válida | birthday_day, birthday_month, birthday_year | birthday = "DD/MM/YYYY" o null | Alta |
| CP-CON-13 | diffObjects invocado y audit log generado | Sesión válida | datos a actualizar | diffObjects(before, after) + log | Alta |
| CP-CON-14 | inngest event enviado y revalidatePath ejecutado | Sesión válida | Update exitoso | Evento enviado + path revalidado | Alta |
| CP-CON-15 | Prisma error retorna mensaje | Sesión válida | Prisma falla | `{ error: "Failed to update contact" }` | Alta |

**`deleteContact` / `restoreContact` (U-CON-03, U-CON-04):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-CON-16 | restoreContact no admin retorna Forbidden | Sesión user no admin | Intentar restaurar | `{ error: "Forbidden" }` | Alta |
| CP-CON-17 | restoreContact admin limpia soft delete | Sesión admin | id válido | deletedAt y deletedBy = null + revalidatePath | Alta |

**`unlinkOpportunity` (U-CON-05):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-CON-18 | Sin sesión retorna Unauthorized | Sin sesión | Request sin sesión | `{ error: "Unauthorized" }` | Media |
| CP-CON-19 | Id faltante retorna error | Sesión válida | Sin contactId u opportunityId | Mensaje de error | Media |
| CP-CON-20 | Elimina junction con clave compuesta | Sesión válida | contactId + opportunityId | Junction eliminada de la tabla | Media |

**Scope getters:**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-CON-21 | getContacts sin sesión retorna vacío | Sin sesión | Request sin sesión | `[]` | Alta |
| CP-CON-22 | getContacts rol user filtra por acceso | Sesión user | Request con rol user | Donde deletedAt null Y (assigned_to OR createdBy OR watchers) | Alta |
| CP-CON-23 | getContacts rol manager sin filtro OR | Sesión manager | Request con rol manager | Donde deletedAt null sin filtro OR | Alta |
| CP-CON-24 | getContactsByAccountId filtra por account | Sesión user | AccountId válido | assertCanReadAccount + filtro account + scope | Alta |
| CP-CON-25 | getContactsByOpportunityId filtra por junction | Sesión user | OpportunityId válido | Junction + filtro + scope OR | Alta |

---

### 4.6. Módulo de Opportunities (Oportunidades)

**`createOpportunity` (U-OPP-01):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-OPP-01 | Sin sesión retorna Unauthorized | Sin sesión | Request sin sesión | `{ error: "Unauthorized" }` | Alta |
| CP-OPP-02 | Crea con status ACTIVE y timestamps | Sesión válida | Datos válidos | status = ACTIVE + createdBy, updatedBy | Alta |
| CP-OPP-03 | Parsing budget y expected_revenue como floats | Sesión válida | budget o expected_revenue como strings | Valores convertidos a float | Alta |
| CP-OPP-04 | Budget y revenue undefined si no se proveen | Sesión válida | Sin budget/revenue | budget = undefined, expected_revenue = undefined | Alta |
| CP-OPP-05 | Email enviado si assigned_to diferente | Sesión válida | assigned_to ≠ userId | Email enviado | Alta |
| CP-OPP-06 | Email no enviado si assigned_to igual | Sesión válida | assigned_to = userId | Email no enviado | Alta |
| CP-OPP-07 | Audit log generado e inngest event enviado | Sesión válida | Oportunidad creada | Log + evento "crm/opportunity.saved" | Alta |
| CP-OPP-08 | RevalidatePath ejecutado y Prisma error manejado | Sesión válida | Creación exitosa o error | Path revalidado o mensaje de error | Alta |

**`updateOpportunity` (U-OPP-02):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-OPP-09 | Sin sesión retorna Unauthorized | Sin sesión | Request sin sesión | `{ error: "Unauthorized" }` | Alta |
| CP-OPP-10 | Sin id retorna error | Sesión válida | Sin id | `{ error: "id is required" }` | Alta |
| CP-OPP-11 | Fetch previo filtra por deletedAt null | Sesión válida | id válido | Registro actual obtenido | Alta |
| CP-OPP-12 | Fuerza status ACTIVE en cada update | Sesión válida | datos válidos | status = ACTIVE siempre | Alta |
| CP-OPP-13 | Parsing budget/revenue como floats | Sesión válida | budget/revenue como strings | Valores convertidos a float | Alta |
| CP-OPP-14 | diffObjects invocado y audit log generado | Sesión válida | datos a actualizar | diffObjects(before, after) + log | Alta |
| CP-OPP-15 | inngest event enviado y revalidatePath ejecutado | Sesión válida | Update exitoso | Evento enviado + path revalidado | Alta |
| CP-OPP-16 | Prisma error retorna mensaje | Sesión válida | Prisma falla | `{ error: "Failed to update opportunity" }` | Alta |

**`deleteOpportunity` / `restoreOpportunity` (U-OPP-03, U-OPP-04):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-OPP-17 | restoreOpportunity no admin retorna Forbidden | Sesión user no admin | Intentar restaurar | `{ error: "Forbidden" }` | Alta |
| CP-OPP-18 | restoreOpportunity admin revalida paths | Sesión admin | id válido | deletedAt/deletedBy = null + revalidate opportunities y audit-log | Alta |

**Scope getters:**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-OPP-19 | getOpportunities sin sesión retorna vacío | Sin sesión | Request sin sesión | `[]` | Alta |
| CP-OPP-20 | getOpportunities rol user filtra por acceso | Sesión user | Request con rol user | Donde deletedAt null Y (assigned_to OR createdBy OR watchers) | Alta |
| CP-OPP-21 | getOpportunities rol manager sin filtro OR | Sesión manager | Request con rol manager | Donde deletedAt null sin filtro OR | Alta |
| CP-OPP-22 | getUserOpportunities consulta su propio id | Sesión user | userId propio | Filtrado por userId | Alta |
| CP-OPP-23 | getUserOpportunities consulta otro id retorna vacío | Sesión user | userId diferente | `[]` | Alta |
| CP-OPP-24 | getOpportunitiesFullByAccountId filtra por account | Sesión user | AccountId válido | Account filter + scope OR | Media |
| CP-OPP-25 | getOpportunitiesFullByContactId filtra por junction | Sesión user | ContactId válido | Junction filter + scope OR | Media |

---

### 4.7. Módulo de Contracts (Contratos y Fechas)

**`createNewContract` (U-CTR-01):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-CTR-01 | Sin sesión retorna error | Sin sesión | Request sin sesión | `{ error: "User not logged in." }` | Alta |
| CP-CTR-02 | Usuario no existe en DB retorna error | Sesión válida | Usuario no encontrado | `{ error: "User not found." }` | Alta |
| CP-CTR-03 | Title vacío retorna error validación | Sesión válida | Title vacío | `{ error: "Please fill in all the required fields." }` | Alta |
| CP-CTR-04 | Value faltante retorna error validación | Sesión válida | Value faltante | `{ error: "Please fill in all the required fields." }` | Alta |
| CP-CTR-05 | Crea registro con v:0 y createdBy | Sesión válida | Datos válidos | Registro creado con v:0 y createdBy | Alta |
| CP-CTR-06 | Audit log generado y error manejado | Sesión válida | Contract creado | Log con action "created" + mensaje estructurado | Alta |

**`updateContract` (U-CTR-02):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-CTR-07 | Sin sesión retorna error | Sin sesión | Request sin sesión | `{ error: "User not logged in." }` | Alta |
| CP-CTR-08 | Usuario no encontrado retorna error | Sesión válida | Usuario no encontrado | `{ error: "User not found." }` | Alta |
| CP-CTR-09 | Id faltante retorna error | Sesión válida | Sin id | `{ error: "No contract ID provided." }` | Alta |
| CP-CTR-10 | Title o value vacío retorna error validación | Sesión válida | Title o value vacío | Error de validación | Alta |
| CP-CTR-11 | Fetch previo filtra por deletedAt null | Sesión válida | id válido | Registro actual obtenido | Alta |
| CP-CTR-12 | Version incrementa v → v+1 | Sesión válida | datos válidos | v incrementa en 1 | Alta |
| CP-CTR-13 | diffObjects invocado y audit log con changes | Sesión válida | datos a actualizar | diffObjects(before, after) + log con changes | Alta |
| CP-CTR-14 | Error manejado con mensaje estructurado | Sesión válida | Prisma falla | Mensaje de error estructurado | Alta |

**`deleteContract` / `restoreContract` (U-CTR-03, U-CTR-04):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-CTR-15 | deleteContract soft delete con audit log | Sesión válida | id válido | `{ deletedAt, deletedBy }` + log + `{ data: { id } }` | Media |
| CP-CTR-16 | restoreContract no admin retorna Forbidden | Sesión user no admin | Intentar restaurar | `{ error: "Forbidden" }` | Media |
| CP-CTR-17 | restoreContract admin revalida paths | Sesión admin | id válido | deletedAt/deletedBy = null + revalidate contracts y audit-log | Media |

---

**`getContractsWithIncludes` / `getContractsByAccountId` (U-CTR-05, U-CTR-06):**

| ID | Título | Precondición | Entrada | Esperado | Prioridad |
|----|--------|---------------|---------|----------|-----------|
| CP-CTR-18 | getContracts sin sesión retorna vacío | Sin sesión | Request sin sesión | `[]` | Media |
| CP-CTR-19 | getContracts filtra por scope y deletedAt null | Sesión válida | Request con rol | Include relaciones + filtro por rol + deletedAt null | Media |
| CP-CTR-20 | getContractsByAccountId filtra por account | Sesión user | AccountId válido | Account filter + include + scope | Media |

---

