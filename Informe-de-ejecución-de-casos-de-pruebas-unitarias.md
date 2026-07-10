# Informe de ejecución de casos de pruebas unitarias — NextCRM

> Sistema bajo prueba: **NextCRM** (`ynoacamino/nextcrm-app`) · Next.js 16 · React 19 · TypeScript  
> Framework de pruebas: **Vitest 4** + mocks (sin base de datos real)  
> Corrida de referencia (CI): [Unit Tests · run 27352067319](https://github.com/ynoacamino/nextcrm-app/actions/runs/27352067319) — ✅ *success* · rama `dev` · commit `8ffc1b0` (merge PR #56)  
> Diseño de casos: [Diseño casos de pruebas unitarias](https://github.com/ynoacamino/nextcrm-app/wiki/Dise%C3%B1o-casos-de--pruebas-unitarias)

**Resumen global:** 520 casos ejecutados · **507 exitosos** · **13 no exitosos** · 0 omitidos · 15 módulos · 78 archivos de prueba.

## 1. Introducción

### 1.1. Propósito

Este informe documenta la **ejecución real** de las pruebas unitarias de la lógica de negocio de NextCRM (server actions del CRM). Deja constancia de los resultados obtenidos por caso, la cobertura alcanzada y los hallazgos, tomando como referencia el catálogo de casos diseñado en el wiki y la corrida de integración continua (CI) que ejecuta Vitest sobre cada *push* y *pull request*.

### 1.2. Alcance

Las pruebas cubren las **entidades núcleo del CRM** (Accounts, Contacts, Leads, Opportunities, Contracts) y sus operaciones (crear, actualizar, *soft delete*, restaurar, listar, consultar, convertir), además de capas de soporte: *getters* con alcance por rol, registro de auditoría (audit log), actividades, productos, listas de objetivos, objetivos, tareas y búsqueda por similitud. Se valida la lógica de negocio de forma aislada mediante *mocks*.

**Fuera de alcance:** pruebas de integración, E2E, funciones de IA / búsqueda semántica, flujos de Inngest, servidor MCP e infraestructura. Estas capas se excluyen deliberadamente del diseño unitario.

### 1.3. Referencias

- ISO/IEC/IEEE 29119 — Estándar internacional de pruebas de software.
- Repositorio NextCRM: <https://github.com/ynoacamino/nextcrm-app>
- Diseño de casos de pruebas unitarias (wiki): <https://github.com/ynoacamino/nextcrm-app/wiki/Dise%C3%B1o-casos-de--pruebas-unitarias>
- Documentación de Vitest: <https://vitest.dev> · React Testing Library: <https://testing-library.com>

## 2. Entorno de pruebas

### 2.1. Configuración

| Elemento | Detalle |
|---|---|
| Framework de pruebas | Vitest 4 (`environment: node`) |
| Ejecución | `vitest run --coverage` (modo no interactivo) |
| Patrón de inclusión | `tests/units/**/*.test.ts` |
| Cobertura | provider **v8**, sobre `actions/crm/**` |
| Variables de entorno | `.env.test` (cargado en `env.setup.ts`) |
| Gestor de paquetes | pnpm |
| Integración continua | GitHub Actions — workflow *Unit Tests* (`vitest.yml`), Node 22 |

### 2.2. Estrategia de *mocking*

Las pruebas son **unitarias puras**: las dependencias externas se reemplazan por *mocks* para aislar la lógica de negocio y obtener ejecuciones deterministas y rápidas, sin servicios reales.

| Dependencia | Mock |
|---|---|
| Base de datos (`@/lib/prisma`) | `prismadb` con métodos `vi.fn()` |
| Autenticación (`@/lib/auth-server`) | `getSession` simulada (sesión presente/ausente) |
| Correo (`@/lib/sendmail`) | `vi.fn()` |
| Eventos (`@/inngest/client`) | `inngest.send` simulado |
| Revalidación (`next/cache`) | `revalidatePath` simulada |
| Auditoría (`@/lib/audit-log`) | `writeAuditLog` simulada |

### 2.3. Limitaciones

- No se valida la integración real con PostgreSQL/Prisma ni con servicios externos (correo, Inngest, autenticación): su comportamiento se asume a partir del contrato simulado.
- No se cubren interfaz de usuario, flujos E2E ni infraestructura de despliegue.
- La cobertura se mide únicamente sobre `actions/crm/**` (lógica de negocio del CRM).

### 2.4. Métodos de prueba aplicados

- **Partición de equivalencia** — entradas válidas e inválidas por campo (p. ej. nombre, correo).
- **Análisis de valores límite** — longitudes de cadena y rangos en los bordes permitidos.
- **Cobertura de ramas (white-box)** — caminos de `diffObjects`, control de versión y flujos de error.
- **Tablas de decisión** — control de acceso por rol (usuario / manager / admin).
- **Verificación de flujos de error** — sesión ausente → `Unauthorized`; validaciones de Zod.
- **Verificación de efectos** — emisión de eventos Inngest, escritura de auditoría y revalidación.

## 3. Resultados de ejecución

Cada módulo presenta: tabla de casos (un caso por *test* ejecutado), evidencia de Vitest (colapsable) y un resumen. **Tipo** = Unitario en todos los casos. **Estado**: ✅ Exitoso · ❌ Fallido · ⚠️ Omitido. *Esperado = Obtenido* en todo caso en verde, por lo que **Defectos = —**.

### 3.1. Leads (Prospectos)

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| LEA-001 | getLeadsByAccountId scope | unauthenticated returns [] and does not query | Unitario | ✅ | Conforme | — |
| LEA-002 | getLeadsByAccountId scope | returns [] when assertCanReadAccount misses (out-of-scope user) | Unitario | ✅ | Conforme | — |
| LEA-003 | getLeadsByAccountId scope | user with account access: scopes leads by accountsIDs + leadReadScopeWhere | Unitario | ✅ | Conforme | — |
| LEA-004 | getLeadsByAccountId scope | manager: where = { accountsIDs, deletedAt:null } (no OR) | Unitario | ✅ | Conforme | — |
| LEA-005 | createLead | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| LEA-006 | createLead | creates lead with correct default fields | Unitario | ✅ | Conforme | — |
| LEA-007 | createLead | sets assigned_to to userId when not provided | Unitario | ✅ | Conforme | — |
| LEA-008 | createLead | maps all fields correctly | Unitario | ✅ | Conforme | — |
| LEA-009 | createLead | sends email notification when assigned_to differs from userId | Unitario | ✅ | Conforme | — |
| LEA-010 | createLead | does NOT send email when assigned_to equals userId | Unitario | ✅ | Conforme | — |
| LEA-011 | createLead | writes audit log on success | Unitario | ✅ | Conforme | — |
| LEA-012 | createLead | sends inngest event on success | Unitario | ✅ | Conforme | — |
| LEA-013 | createLead | revalidates leads path on success | Unitario | ✅ | Conforme | — |
| LEA-014 | createLead | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| LEA-015 | createLead | rejects creation with last_name of 1 character if invalid | Unitario | ❌ | La acción crea el lead sin validar longitud mínima de lastName | BG-013 |
| LEA-016 | deleteLead | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| LEA-017 | deleteLead | returns error when leadId is missing | Unitario | ✅ | Conforme | — |
| LEA-018 | deleteLead | soft deletes lead by setting deletedAt and deletedBy | Unitario | ✅ | Conforme | — |
| LEA-019 | deleteLead | writes audit log with action 'deleted' | Unitario | ✅ | Conforme | — |
| LEA-020 | deleteLead | revalidates leads path on success | Unitario | ✅ | Conforme | — |
| LEA-021 | deleteLead | returns { success: true } on success | Unitario | ✅ | Conforme | — |
| LEA-022 | deleteLead | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| LEA-023 | getLead scope | unauthenticated returns null and does not query lead | Unitario | ✅ | Conforme | — |
| LEA-024 | getLead scope | user out-of-scope returns null (assert miss) | Unitario | ✅ | Conforme | — |
| LEA-025 | getLead scope | owner returns lead detail | Unitario | ✅ | Conforme | — |
| LEA-026 | getLead scope | manager returns lead detail (no OR in assert where) | Unitario | ✅ | Conforme | — |
| LEA-027 | getLeads scope | unauthenticated returns [] and does not query | Unitario | ✅ | Conforme | — |
| LEA-028 | getLeads scope | user role: where includes deletedAt:null and OR with assigned/created/linked-account | Unitario | ✅ | Conforme | — |
| LEA-029 | getLeads scope | user role: returns lead rows from findMany | Unitario | ✅ | Conforme | — |
| LEA-030 | getLeads scope | manager: where = { deletedAt: null } (no OR) | Unitario | ✅ | Conforme | — |
| LEA-031 | restoreLead | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| LEA-032 | restoreLead | non-admin returns Forbidden error | Unitario | ✅ | Conforme | — |
| LEA-033 | restoreLead | manager returns Forbidden error | Unitario | ✅ | Conforme | — |
| LEA-034 | restoreLead | returns error when leadId is missing | Unitario | ✅ | Conforme | — |
| LEA-035 | restoreLead | restores lead by clearing deletedAt and deletedBy | Unitario | ✅ | Conforme | — |
| LEA-036 | restoreLead | writes audit log with action 'restored' | Unitario | ✅ | Conforme | — |
| LEA-037 | restoreLead | revalidates leads and audit-log paths on success | Unitario | ✅ | Conforme | — |
| LEA-038 | restoreLead | returns { success: true } on success | Unitario | ✅ | Conforme | — |
| LEA-039 | restoreLead | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| LEA-040 | updateLead | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| LEA-041 | updateLead | returns error when id is missing | Unitario | ✅ | Conforme | — |
| LEA-042 | updateLead | fetches before state via findUnique with deletedAt:null | Unitario | ✅ | Conforme | — |
| LEA-043 | updateLead | updates lead with correct fields | Unitario | ✅ | Conforme | — |
| LEA-044 | updateLead | sets assigned_to to userId when assigned_to not provided | Unitario | ✅ | Conforme | — |
| LEA-045 | updateLead | calls diffObjects with before and after state | Unitario | ✅ | Conforme | — |
| LEA-046 | updateLead | writes audit log with changes on success | Unitario | ✅ | Conforme | — |
| LEA-047 | updateLead | sends inngest event on success | Unitario | ✅ | Conforme | — |
| LEA-048 | updateLead | revalidates leads path on success | Unitario | ✅ | Conforme | — |
| LEA-049 | updateLead | returns error on prisma failure | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# leads/by-account-id.test.ts
  ✓ unauthenticated returns [] and does not query 4ms
  ✓ returns [] when assertCanReadAccount misses (out-of-scope user) 1ms
  ✓ user with account access: scopes leads by accountsIDs + leadReadScopeWhere 1ms
  ✓ manager: where = { accountsIDs, deletedAt:null } (no OR) 0ms
# leads/create.test.ts
  ✓ unauthenticated returns Unauthorized error 7ms
  ✓ creates lead with correct default fields 3ms
  ✓ sets assigned_to to userId when not provided 1ms
  ✓ maps all fields correctly 1ms
  ✓ sends email notification when assigned_to differs from userId 1ms
  ✓ does NOT send email when assigned_to equals userId 0ms
  ✓ writes audit log on success 1ms
  ✓ sends inngest event on success 0ms
  ✓ revalidates leads path on success 0ms
  ✓ returns error on prisma failure 10ms
  × rejects creation with last_name of 1 character if invalid 9ms
# leads/delete.test.ts
  ✓ unauthenticated returns Unauthorized error 5ms
  ✓ returns error when leadId is missing 1ms
  ✓ soft deletes lead by setting deletedAt and deletedBy 5ms
  ✓ writes audit log with action 'deleted' 1ms
  ✓ revalidates leads path on success 1ms
  ✓ returns { success: true } on success 0ms
  ✓ returns error on prisma failure 14ms
# leads/get.test.ts
  ✓ unauthenticated returns null and does not query lead 6ms
  ✓ user out-of-scope returns null (assert miss) 1ms
  ✓ owner returns lead detail 3ms
  ✓ manager returns lead detail (no OR in assert where) 0ms
# leads/list.test.ts
  ✓ unauthenticated returns [] and does not query 6ms
  ✓ user role: where includes deletedAt:null and OR with assigned/created/linked-account 2ms
  ✓ user role: returns lead rows from findMany 0ms
  ✓ manager: where = { deletedAt: null } (no OR) 0ms
# leads/restore.test.ts
  ✓ unauthenticated returns Unauthorized error 5ms
  ✓ non-admin returns Forbidden error 1ms
  ✓ manager returns Forbidden error 1ms
  ✓ returns error when leadId is missing 0ms
  ✓ restores lead by clearing deletedAt and deletedBy 2ms
  ✓ writes audit log with action 'restored' 1ms
  ✓ revalidates leads and audit-log paths on success 0ms
  ✓ returns { success: true } on success 0ms
  ✓ returns error on prisma failure 7ms
# leads/update.test.ts
  ✓ unauthenticated returns Unauthorized error 4ms
  ✓ returns error when id is missing 0ms
  ✓ fetches before state via findUnique with deletedAt:null 1ms
  ✓ updates lead with correct fields 6ms
  ✓ sets assigned_to to userId when assigned_to not provided 1ms
  ✓ calls diffObjects with before and after state 0ms
  ✓ writes audit log with changes on success 0ms
  ✓ sends inngest event on success 1ms
  ✓ revalidates leads path on success 1ms
  ✓ returns error on prisma failure 5ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 49 | 49 | 48 | 1 | 0 |

### 3.2. Accounts (Cuentas)

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| ACC-001 | createTask | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| ACC-002 | createTask | missing title returns error | Unitario | ✅ | Conforme | — |
| ACC-003 | createTask | missing user returns error | Unitario | ✅ | Conforme | — |
| ACC-004 | createTask | missing priority returns error | Unitario | ✅ | Conforme | — |
| ACC-005 | createTask | missing content returns error | Unitario | ✅ | Conforme | — |
| ACC-006 | createTask | missing account returns error | Unitario | ✅ | Conforme | — |
| ACC-007 | createTask | resend helper error returns error message | Unitario | ✅ | Conforme | — |
| ACC-008 | createTask | creates task with correct data | Unitario | ✅ | Conforme | — |
| ACC-009 | createTask | creates task without dueDateAt | Unitario | ✅ | Conforme | — |
| ACC-010 | createTask | sends notification when user differs from session user | Unitario | ✅ | Conforme | — |
| ACC-011 | createTask | does NOT send notification when user equals session user | Unitario | ✅ | Conforme | — |
| ACC-012 | createTask | sends notifications to account watchers | Unitario | ✅ | Conforme | — |
| ACC-013 | createTask | does NOT notify watchers when session user is the only watcher | Unitario | ✅ | Conforme | — |
| ACC-014 | createTask | revalidates accounts path on success | Unitario | ✅ | Conforme | — |
| ACC-015 | createTask | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| ACC-016 | createAccount | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| ACC-017 | createAccount | missing name returns error | Unitario | ✅ | Conforme | — |
| ACC-018 | createAccount | creates account with correct default fields | Unitario | ✅ | Conforme | — |
| ACC-019 | createAccount | creates account with all fields | Unitario | ✅ | Conforme | — |
| ACC-020 | createAccount | writes audit log on success | Unitario | ✅ | Conforme | — |
| ACC-021 | createAccount | sends inngest event on success | Unitario | ✅ | Conforme | — |
| ACC-022 | createAccount | revalidates accounts path on success | Unitario | ✅ | Conforme | — |
| ACC-023 | createAccount | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| ACC-024 | createAccount | rejects creation with invalid email format | Unitario | ❌ | La acción crea la cuenta sin validar formato de email | BG-001 |
| ACC-025 | createAccount | rejects creation with invalid characters in office_phone | Unitario | ❌ | La acción crea la cuenta sin validar formato de teléfono | BG-002 |
| ACC-026 | createAccount | rejects creation when billing_city exceeds 255 caracteres | Unitario | ❌ | La acción crea la cuenta sin validar longitud de billing_city | BG-003 |
| ACC-027 | deleteAccount | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| ACC-028 | deleteAccount | missing accountId returns error | Unitario | ✅ | Conforme | — |
| ACC-029 | deleteAccount | soft deletes account with correct data | Unitario | ✅ | Conforme | — |
| ACC-030 | deleteAccount | writes audit log on success | Unitario | ✅ | Conforme | — |
| ACC-031 | deleteAccount | revalidates accounts path on success | Unitario | ✅ | Conforme | — |
| ACC-032 | deleteAccount | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| ACC-033 | deleteAccount | rejects deletion with malformed UUID | Unitario | ❌ | La acción elimina sin validar formato UUID | BG-004 |
| ACC-034 | getAccountById | AuthenticationError returns null | Unitario | ✅ | Conforme | — |
| ACC-035 | getAccountById | AuthorizationError returns null | Unitario | ✅ | Conforme | — |
| ACC-036 | getAccountById | non-auth error from requireAuthenticated is thrown | Unitario | ✅ | Conforme | — |
| ACC-037 | getAccountById | non-authz error from assertCanReadAccount is thrown | Unitario | ✅ | Conforme | — |
| ACC-038 | getAccountById | finds account by id with deletedAt null | Unitario | ✅ | Conforme | — |
| ACC-039 | getAccountById | returns null when account not found | Unitario | ✅ | Conforme | — |
| ACC-040 | getAccounts (subdirectory) | AuthenticationError returns Unauthorized | Unitario | ✅ | Conforme | — |
| ACC-041 | getAccounts (subdirectory) | uses accountReadScopeWhere in where clause | Unitario | ✅ | Conforme | — |
| ACC-042 | getAccounts (subdirectory) | returns accounts on success | Unitario | ✅ | Conforme | — |
| ACC-043 | getAccounts (subdirectory) | returns error on unexpected failure | Unitario | ✅ | Conforme | — |
| ACC-044 | getAccounts (rich-shape, page-level) | user role: where merges deletedAt:null + creator/assigned/watcher OR | Unitario | ✅ | Conforme | — |
| ACC-045 | getAccounts (rich-shape, page-level) | manager role: where = { deletedAt: null } (no OR) | Unitario | ✅ | Conforme | — |
| ACC-046 | getAccounts (rich-shape, page-level) | admin role: where = { deletedAt: null } (no OR) | Unitario | ✅ | Conforme | — |
| ACC-047 | getAccounts (rich-shape, page-level) | preserves the rich include shape used by AccountsView (assigned_to_user, contacts, watchers) | Unitario | ✅ | Conforme | — |
| ACC-048 | restoreAccount | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| ACC-049 | restoreAccount | non-admin returns Forbidden error | Unitario | ✅ | Conforme | — |
| ACC-050 | restoreAccount | manager also returns Forbidden error | Unitario | ✅ | Conforme | — |
| ACC-051 | restoreAccount | missing accountId returns error | Unitario | ✅ | Conforme | — |
| ACC-052 | restoreAccount | admin restores account correctly | Unitario | ✅ | Conforme | — |
| ACC-053 | restoreAccount | writes audit log on success | Unitario | ✅ | Conforme | — |
| ACC-054 | restoreAccount | revalidates accounts and audit-log paths | Unitario | ✅ | Conforme | — |
| ACC-055 | restoreAccount | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| ACC-056 | searchAccounts | AuthenticationError returns empty result | Unitario | ✅ | Conforme | — |
| ACC-057 | searchAccounts | uses accountReadScopeWhere in where clause | Unitario | ✅ | Conforme | — |
| ACC-058 | searchAccounts | applies search filter when search is provided | Unitario | ✅ | Conforme | — |
| ACC-059 | searchAccounts | does not apply search filter when search is empty | Unitario | ✅ | Conforme | — |
| ACC-060 | searchAccounts | uses default pagination (skip=0, take=50) | Unitario | ✅ | Conforme | — |
| ACC-061 | searchAccounts | caps take at PAGE_SIZE_MAX (100) | Unitario | ✅ | Conforme | — |
| ACC-062 | searchAccounts | returns accounts, total and hasMore | Unitario | ✅ | Conforme | — |
| ACC-063 | searchAccounts | hasMore is true when there are more results | Unitario | ✅ | Conforme | — |
| ACC-064 | searchAccounts | hasMore is false when no more results | Unitario | ✅ | Conforme | — |
| ACC-065 | searchAccounts | returns error on unexpected failure | Unitario | ✅ | Conforme | — |
| ACC-066 | unwatchAccount | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| ACC-067 | unwatchAccount | missing accountId returns error | Unitario | ✅ | Conforme | — |
| ACC-068 | unwatchAccount | removes watcher using junctionTableHelpers | Unitario | ✅ | Conforme | — |
| ACC-069 | unwatchAccount | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| ACC-070 | updateAccount | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| ACC-071 | updateAccount | missing id returns error | Unitario | ✅ | Conforme | — |
| ACC-072 | updateAccount | updates account with correct data | Unitario | ✅ | Conforme | — |
| ACC-073 | updateAccount | finds before state for diff tracking | Unitario | ✅ | Conforme | — |
| ACC-074 | updateAccount | writes audit log with changes on success | Unitario | ✅ | Conforme | — |
| ACC-075 | updateAccount | handles null before state gracefully | Unitario | ✅ | Conforme | — |
| ACC-076 | updateAccount | sends inngest event on success | Unitario | ✅ | Conforme | — |
| ACC-077 | updateAccount | revalidates accounts path on success | Unitario | ✅ | Conforme | — |
| ACC-078 | updateAccount | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| ACC-079 | watchAccount | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| ACC-080 | watchAccount | missing accountId returns error | Unitario | ✅ | Conforme | — |
| ACC-081 | watchAccount | adds watcher using junctionTableHelpers | Unitario | ✅ | Conforme | — |
| ACC-082 | watchAccount | returns error on prisma failure | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# accounts/create-task.test.ts
  ✓ unauthenticated returns Unauthorized error 5ms
  ✓ missing title returns error 1ms
  ✓ missing user returns error 0ms
  ✓ missing priority returns error 0ms
  ✓ missing content returns error 0ms
  ✓ missing account returns error 0ms
  ✓ resend helper error returns error message 1ms
  ✓ creates task with correct data 12ms
  ✓ creates task without dueDateAt 2ms
  ✓ sends notification when user differs from session user 2ms
  ✓ does NOT send notification when user equals session user 1ms
  ✓ sends notifications to account watchers 1ms
  ✓ does NOT notify watchers when session user is the only watcher 0ms
  ✓ revalidates accounts path on success 0ms
  ✓ returns error on prisma failure 1ms
# accounts/create.test.ts
  ✓ unauthenticated returns Unauthorized error 13ms
  ✓ missing name returns error 1ms
  ✓ creates account with correct default fields 4ms
  ✓ creates account with all fields 7ms
  ✓ writes audit log on success 1ms
  ✓ sends inngest event on success 1ms
  ✓ revalidates accounts path on success 0ms
  ✓ returns error on prisma failure 7ms
  × rejects creation with invalid email format 7ms
  × rejects creation with invalid characters in office_phone 3ms
  × rejects creation when billing_city exceeds 255 characters 3ms
# accounts/delete.test.ts
  ✓ unauthenticated returns Unauthorized error 6ms
  ✓ missing accountId returns error 1ms
  ✓ soft deletes account with correct data 4ms
  ✓ writes audit log on success 1ms
  ✓ revalidates accounts path on success 1ms
  ✓ returns error on prisma failure 5ms
  × rejects deletion with malformed UUID 10ms
# accounts/get-by-id.test.ts
  ✓ AuthenticationError returns null 4ms
  ✓ AuthorizationError returns null 0ms
  ✓ non-auth error from requireAuthenticated is thrown 2ms
  ✓ non-authz error from assertCanReadAccount is thrown 0ms
  ✓ finds account by id with deletedAt null 3ms
  ✓ returns null when account not found 1ms
# accounts/get.test.ts
  ✓ AuthenticationError returns Unauthorized 4ms
  ✓ uses accountReadScopeWhere in where clause 6ms
  ✓ returns accounts on success 0ms
  ✓ returns error on unexpected failure 0ms
# accounts/list.test.ts
  ✓ user role: where merges deletedAt:null + creator/assigned/watcher OR 7ms
  ✓ manager role: where = { deletedAt: null } (no OR) 3ms
  ✓ admin role: where = { deletedAt: null } (no OR) 0ms
  ✓ preserves the rich include shape used by AccountsView (assigned_to_user, contacts, watchers) 1ms
# accounts/restore.test.ts
  ✓ unauthenticated returns Unauthorized error 3ms
  ✓ non-admin returns Forbidden error 0ms
  ✓ manager also returns Forbidden error 2ms
  ✓ missing accountId returns error 0ms
  ✓ admin restores account correctly 3ms
  ✓ writes audit log on success 1ms
  ✓ revalidates accounts and audit-log paths 0ms
  ✓ returns error on prisma failure 8ms
# accounts/search.test.ts
  ✓ AuthenticationError returns empty result 9ms
  ✓ uses accountReadScopeWhere in where clause 14ms
  ✓ applies search filter when search is provided 1ms
  ✓ does not apply search filter when search is empty 1ms
  ✓ uses default pagination (skip=0, take=50) 0ms
  ✓ caps take at PAGE_SIZE_MAX (100) 0ms
  ✓ returns accounts, total and hasMore 0ms
  ✓ hasMore is true when there are more results 0ms
  ✓ hasMore is false when no more results 0ms
  ✓ returns error on unexpected failure 0ms
# accounts/unwatch.test.ts
  ✓ unauthenticated returns Unauthorized error 5ms
  ✓ missing accountId returns error 1ms
  ✓ removes watcher using junctionTableHelpers 2ms
  ✓ returns error on prisma failure 7ms
# accounts/update.test.ts
  ✓ unauthenticated returns Unauthorized error 4ms
  ✓ missing id returns error 2ms
  ✓ updates account with correct data 8ms
  ✓ finds before state for diff tracking 3ms
  ✓ writes audit log with changes on success 1ms
  ✓ handles null before state gracefully 0ms
  ✓ sends inngest event on success 0ms
  ✓ revalidates accounts path on success 0ms
  ✓ returns error on prisma failure 6ms
# accounts/watch.test.ts
  ✓ unauthenticated returns Unauthorized error 5ms
  ✓ missing accountId returns error 1ms
  ✓ adds watcher using junctionTableHelpers 2ms
  ✓ returns error on prisma failure 4ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 82 | 82 | 78 | 4 | 0 |

### 3.3. Contacts (Contactos)

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| CON-001 | getContactsByAccountId scope | unauthenticated returns [] and does not query | Unitario | ✅ | Conforme | — |
| CON-002 | getContactsByAccountId scope | returns [] when assertCanReadAccount misses (out-of-scope user) | Unitario | ✅ | Conforme | — |
| CON-003 | getContactsByAccountId scope | user with account access: scopes contacts by accountsIDs + contactReadScopeWhere | Unitario | ✅ | Conforme | — |
| CON-004 | getContactsByAccountId scope | manager: where = { accountsIDs, deletedAt:null } (no OR) | Unitario | ✅ | Conforme | — |
| CON-005 | getContactsByOpportunityId scope | unauthenticated returns [] and does not query | Unitario | ✅ | Conforme | — |
| CON-006 | getContactsByOpportunityId scope | returns [] when assertCanReadOpportunity misses (out-of-scope user) | Unitario | ✅ | Conforme | — |
| CON-007 | getContactsByOpportunityId scope | user with opportunity access: scopes contacts by opportunity-junction + contactReadScopeWhere | Unitario | ✅ | Conforme | — |
| CON-008 | getContactsByOpportunityId scope | manager: where keeps junction filter and deletedAt:null (no OR) | Unitario | ✅ | Conforme | — |
| CON-009 | createContact | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| CON-010 | createContact | creates contact with correct default fields | Unitario | ✅ | Conforme | — |
| CON-011 | createContact | maps birthday_day/month/year to birthday field | Unitario | ✅ | Conforme | — |
| CON-012 | createContact | sets birthday to null when any birthday field is missing | Unitario | ✅ | Conforme | — |
| CON-013 | createContact | sends email notification when assigned_to differs from userId | Unitario | ✅ | Conforme | — |
| CON-014 | createContact | does NOT send email when assigned_to equals userId | Unitario | ✅ | Conforme | — |
| CON-015 | createContact | does NOT send email when assigned_to is not provided | Unitario | ✅ | Conforme | — |
| CON-016 | createContact | writes audit log on success | Unitario | ✅ | Conforme | — |
| CON-017 | createContact | sends inngest event on success | Unitario | ✅ | Conforme | — |
| CON-018 | createContact | revalidates contacts path on success | Unitario | ✅ | Conforme | — |
| CON-019 | createContact | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| CON-020 | createContact | rejects creation with inconsistent birthday dates (e.g. Feb 31) | Unitario | ❌ | La acción crea el contacto sin validar consistencia de fecha | BG-005 |
| CON-021 | deleteContact | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| CON-021 | deleteContact | returns error when contactId is missing | Unitario | ✅ | Conforme | — |
| CON-022 | deleteContact | soft deletes contact by setting deletedAt and deletedBy | Unitario | ✅ | Conforme | — |
| CON-023 | deleteContact | writes audit log with action 'deleted' | Unitario | ✅ | Conforme | — |
| CON-024 | deleteContact | revalidates contacts path on success | Unitario | ✅ | Conforme | — |
| CON-025 | deleteContact | returns { success: true } on success | Unitario | ✅ | Conforme | — |
| CON-026 | deleteContact | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| CON-027 | getContacts scope | unauthenticated returns [] and does not query | Unitario | ✅ | Conforme | — |
| CON-028 | getContacts scope | user role: where includes deletedAt:null and OR with assigned/created/linked-account | Unitario | ✅ | Conforme | — |
| CON-029 | getContacts scope | user role: returns contact rows from findMany | Unitario | ✅ | Conforme | — |
| CON-030 | getContacts scope | manager: where = { deletedAt: null } (no OR) | Unitario | ✅ | Conforme | — |
| CON-031 | restoreContact | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| CON-032 | restoreContact | non-admin returns Forbidden error | Unitario | ✅ | Conforme | — |
| CON-033 | restoreContact | manager returns Forbidden error | Unitario | ✅ | Conforme | — |
| CON-034 | restoreContact | returns error when contactId is missing | Unitario | ✅ | Conforme | — |
| CON-035 | restoreContact | restores contact by clearing deletedAt and deletedBy | Unitario | ✅ | Conforme | — |
| CON-036 | restoreContact | writes audit log with action 'restored' | Unitario | ✅ | Conforme | — |
| CON-037 | restoreContact | revalidates contacts and audit-log paths on success | Unitario | ✅ | Conforme | — |
| CON-038 | restoreContact | returns { success: true } on success | Unitario | ✅ | Conforme | — |
| CON-039 | restoreContact | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| CON-040 | unlinkOpportunity | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| CON-041 | unlinkOpportunity | returns error when contactId is missing | Unitario | ✅ | Conforme | — |
| CON-042 | unlinkOpportunity | returns error when opportunityId is missing | Unitario | ✅ | Conforme | — |
| CON-043 | unlinkOpportunity | deletes junction record with correct composite key | Unitario | ✅ | Conforme | — |
| CON-044 | unlinkOpportunity | revalidates contacts path on success | Unitario | ✅ | Conforme | — |
| CON-045 | unlinkOpportunity | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| CON-046 | updateContact | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| CON-047 | updateContact | returns error when id is missing | Unitario | ✅ | Conforme | — |
| CON-048 | updateContact | fetches before state via findUnique with deletedAt:null | Unitario | ✅ | Conforme | — |
| CON-049 | updateContact | updates contact with correct fields | Unitario | ✅ | Conforme | — |
| CON-050 | updateContact | maps birthday_day/month/year to birthday field | Unitario | ✅ | Conforme | — |
| CON-051 | updateContact | sets birthday to null when any birthday field is missing | Unitario | ✅ | Conforme | — |
| CON-052 | updateContact | calls diffObjects with before and after state | Unitario | ✅ | Conforme | — |
| CON-053 | updateContact | writes audit log with changes on success | Unitario | ✅ | Conforme | — |
| CON-054 | updateContact | sends inngest event on success | Unitario | ✅ | Conforme | — |
| CON-055 | updateContact | revalidates contacts path on success | Unitario | ✅ | Conforme | — |
| CON-056 | updateContact | returns error on prisma failure | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# contacts/by-account-id.test.ts
  ✓ unauthenticated returns [] and does not query 8ms
  ✓ returns [] when assertCanReadAccount misses (out-of-scope user) 3ms
  ✓ user with account access: scopes contacts by accountsIDs + contactReadScopeWhere 1ms
  ✓ manager: where = { accountsIDs, deletedAt:null } (no OR) 1ms
# contacts/by-opportunity-id.test.ts
  ✓ unauthenticated returns [] and does not query 5ms
  ✓ returns [] when assertCanReadOpportunity misses (out-of-scope user) 1ms
  ✓ user with opportunity access: scopes contacts by opportunity-junction + contactReadScopeWhere 1ms
  ✓ manager: where keeps junction filter and deletedAt:null (no OR) 1ms
# contacts/create.test.ts
  ✓ unauthenticated returns Unauthorized error 17ms
  ✓ creates contact with correct default fields 16ms
  ✓ maps birthday_day/month/year to birthday field 1ms
  ✓ sets birthday to null when any birthday field is missing 0ms
  ✓ sends email notification when assigned_to differs from userId 2ms
  ✓ does NOT send email when assigned_to equals userId 1ms
  ✓ does NOT send email when assigned_to is not provided 0ms
  ✓ writes audit log on success 1ms
  ✓ sends inngest event on success 1ms
  ✓ revalidates contacts path on success 0ms
  ✓ returns error on prisma failure 13ms
  × rejects creation with inconsistent birthday dates (e.g. Feb 31) 9ms
# contacts/delete.test.ts
  ✓ unauthenticated returns Unauthorized error 6ms
  ✓ returns error when contactId is missing 0ms
  ✓ soft deletes contact by setting deletedAt and deletedBy 4ms
  ✓ writes audit log with action 'deleted' 1ms
  ✓ revalidates contacts path on success 0ms
  ✓ returns { success: true } on success 0ms
  ✓ returns error on prisma failure 7ms
# contacts/list.test.ts
  ✓ unauthenticated returns [] and does not query 4ms
  ✓ user role: where includes deletedAt:null and OR with assigned/created/linked-account 1ms
  ✓ user role: returns contact rows from findMany 0ms
  ✓ manager: where = { deletedAt: null } (no OR) 0ms
# contacts/restore.test.ts
  ✓ unauthenticated returns Unauthorized error 3ms
  ✓ non-admin returns Forbidden error 0ms
  ✓ manager returns Forbidden error 0ms
  ✓ returns error when contactId is missing 0ms
  ✓ restores contact by clearing deletedAt and deletedBy 1ms
  ✓ writes audit log with action 'restored' 0ms
  ✓ revalidates contacts and audit-log paths on success 0ms
  ✓ returns { success: true } on success 0ms
  ✓ returns error on prisma failure 4ms
# contacts/unlink-opportunity.test.ts
  ✓ unauthenticated returns Unauthorized error 4ms
  ✓ returns error when contactId is missing 5ms
  ✓ returns error when opportunityId is missing 0ms
  ✓ deletes junction record with correct composite key 2ms
  ✓ revalidates contacts path on success 1ms
  ✓ returns error on prisma failure 7ms
# contacts/update.test.ts
  ✓ unauthenticated returns Unauthorized error 5ms
  ✓ returns error when id is missing 0ms
  ✓ fetches before state via findUnique with deletedAt:null 2ms
  ✓ updates contact with correct fields 2ms
  ✓ maps birthday_day/month/year to birthday field 0ms
  ✓ sets birthday to null when any birthday field is missing 0ms
  ✓ calls diffObjects with before and after state 0ms
  ✓ writes audit log with changes on success 0ms
  ✓ sends inngest event on success 0ms
  ✓ revalidates contacts path on success 0ms
  ✓ returns error on prisma failure 5ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 57 | 57 | 56 | 1 | 0 |

### 3.4. Opportunities (Oportunidades)

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| OPP-001 | createOpportunity | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| OPP-002 | createOpportunity | creates opportunity with correct default fields | Unitario | ✅ | Conforme | — |
| OPP-003 | createOpportunity | sets assigned_to to userId when not provided | Unitario | ✅ | Conforme | — |
| OPP-004 | createOpportunity | parses budget and expected_revenue as floats | Unitario | ✅ | Conforme | — |
| OPP-005 | createOpportunity | parses budget and expected_revenue as undefined when not provided | Unitario | ✅ | Conforme | — |
| OPP-006 | createOpportunity | sends email notification when assigned_to differs from userId | Unitario | ✅ | Conforme | — |
| OPP-007 | createOpportunity | does NOT send email when assigned_to equals userId | Unitario | ✅ | Conforme | — |
| OPP-008 | createOpportunity | writes audit log on success | Unitario | ✅ | Conforme | — |
| OPP-009 | createOpportunity | sends inngest event on success | Unitario | ✅ | Conforme | — |
| OPP-010 | createOpportunity | revalidates opportunities path on success | Unitario | ✅ | Conforme | — |
| OPP-011 | createOpportunity | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| OPP-012 | createOpportunity | rejects creation with non-numeric budget (NaN Injection) | Unitario | ❌ | La acción crea la oportunidad con budget NaN | BG-006 |
| OPP-013 | createOpportunity | rejects creation with negative budget | Unitario | ❌ | La acción crea la oportunidad con budget negativo | BG-007 |
| OPP-014 | createOpportunity | rejects creation with negative expected_revenue | Unitario | ❌ | La acción crea la oportunidad con expected_revenue negativo | BG-008 |
| OPP-015 | createOpportunity | rejects creation with invalid sales_stage value | Unitario | ❌ | La acción crea la oportunidad con sales_stage inválido | BG-009 |
| OPP-016 | createOpportunity | rejects creation with close_date in the far past | Unitario | ❌ | La acción crea la oportunidad con close_date en el pasado lejano | BG-010 |
| OPP-017 | deleteOpportunity | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| OPP-018 | deleteOpportunity | returns error when opportunityId is missing | Unitario | ✅ | Conforme | — |
| OPP-019 | deleteOpportunity | soft deletes opportunity by setting deletedAt and deletedBy | Unitario | ✅ | Conforme | — |
| OPP-020 | deleteOpportunity | writes audit log with action 'deleted' | Unitario | ✅ | Conforme | — |
| OPP-021 | deleteOpportunity | revalidates opportunities path on success | Unitario | ✅ | Conforme | — |
| OPP-022 | deleteOpportunity | returns { success: true } on success | Unitario | ✅ | Conforme | — |
| OPP-023 | deleteOpportunity | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| OPP-024 | getOpportunity scope | unauthenticated returns null and does not query | Unitario | ✅ | Conforme | — |
| OPP-025 | getOpportunity scope | user out-of-scope returns null (assert miss) | Unitario | ✅ | Conforme | — |
| OPP-026 | getOpportunity scope | owner returns opportunity detail | Unitario | ✅ | Conforme | — |
| OPP-027 | getOpportunity scope | manager returns detail (assert where has no OR) | Unitario | ✅ | Conforme | — |
| OPP-028 | getOpportunities scope | unauthenticated returns [] and does not query | Unitario | ✅ | Conforme | — |
| OPP-029 | getOpportunities scope | user role: where includes deletedAt:null and OR with assigned/created/account | Unitario | ✅ | Conforme | — |
| OPP-030 | getOpportunities scope | user role: returns rows from findMany | Unitario | ✅ | Conforme | — |
| OPP-031 | getOpportunities scope | manager: where = { deletedAt: null } (no OR) | Unitario | ✅ | Conforme | — |
| OPP-032 | restoreOpportunity | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| OPP-033 | restoreOpportunity | non-admin returns Forbidden error | Unitario | ✅ | Conforme | — |
| OPP-034 | restoreOpportunity | manager returns Forbidden error | Unitario | ✅ | Conforme | — |
| OPP-035 | restoreOpportunity | returns error when opportunityId is missing | Unitario | ✅ | Conforme | — |
| OPP-036 | restoreOpportunity | restores opportunity by clearing deletedAt and deletedBy | Unitario | ✅ | Conforme | — |
| OPP-037 | restoreOpportunity | writes audit log with action 'restored' | Unitario | ✅ | Conforme | — |
| OPP-038 | restoreOpportunity | revalidates opportunities and audit-log paths on success | Unitario | ✅ | Conforme | — |
| OPP-039 | restoreOpportunity | returns { success: true } on success | Unitario | ✅ | Conforme | — |
| OPP-040 | restoreOpportunity | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| OPP-041 | getExpectedRevenue | returns 0 when no active opportunities | Unitario | ✅ | Conforme | — |
| OPP-042 | getExpectedRevenue | sums budgets in display currency | Unitario | ✅ | Conforme | — |
| OPP-043 | getExpectedRevenue | converts currencies correctly | Unitario | ✅ | Conforme | — |
| OPP-044 | getExpectedRevenue | handles null budget as 0 | Unitario | ✅ | Conforme | — |
| OPP-045 | getExpectedRevenue | uses display currency when opportunity currency is null | Unitario | ✅ | Conforme | — |
| OPP-046 | updateOpportunity | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| OPP-047 | updateOpportunity | returns error when id is missing | Unitario | ✅ | Conforme | — |
| OPP-048 | updateOpportunity | fetches before state via findUnique with deletedAt:null | Unitario | ✅ | Conforme | — |
| OPP-049 | updateOpportunity | updates opportunity with correct fields | Unitario | ✅ | Conforme | — |
| OPP-050 | updateOpportunity | parses budget and expected_revenue as floats | Unitario | ✅ | Conforme | — |
| OPP-051 | updateOpportunity | sets status to ACTIVE | Unitario | ✅ | Conforme | — |
| OPP-052 | updateOpportunity | calls diffObjects with serialized before and after | Unitario | ✅ | Conforme | — |
| OPP-053 | updateOpportunity | writes audit log with changes on success | Unitario | ✅ | Conforme | — |
| OPP-054 | updateOpportunity | sends inngest event on success | Unitario | ✅ | Conforme | — |
| OPP-055 | updateOpportunity | revalidates opportunities path on success | Unitario | ✅ | Conforme | — |
| OPP-056 | updateOpportunity | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| OPP-057 | getUserOpportunities scope | unauthenticated returns [] and does not query | Unitario | ✅ | Conforme | — |
| OPP-058 | getUserOpportunities scope | user querying own id: queries with assigned_to:userId | Unitario | ✅ | Conforme | — |
| OPP-059 | getUserOpportunities scope | user querying someone else: returns [] without query | Unitario | ✅ | Conforme | — |
| OPP-060 | getUserOpportunities scope | manager querying any user: queries with assigned_to:userId | Unitario | ✅ | Conforme | — |
| OPP-061 | getOpportunitiesFullByAccountId scope | unauthenticated returns [] and does not query | Unitario | ✅ | Conforme | — |
| OPP-062 | getOpportunitiesFullByAccountId scope | returns [] when assertCanReadAccount misses (out-of-scope user) | Unitario | ✅ | Conforme | — |
| OPP-063 | getOpportunitiesFullByAccountId scope | user with account access: scopes opportunities by account + opportunityReadScopeWhere | Unitario | ✅ | Conforme | — |
| OPP-064 | getOpportunitiesFullByAccountId scope | manager: where = { account, deletedAt:null } (no OR) | Unitario | ✅ | Conforme | — |
| OPP-065 | getOpportunitiesFullByContactId scope | unauthenticated returns [] and does not query | Unitario | ✅ | Conforme | — |
| OPP-066 | getOpportunitiesFullByContactId scope | returns [] when assertCanReadContact misses (out-of-scope user) | Unitario | ✅ | Conforme | — |
| OPP-067 | getOpportunitiesFullByContactId scope | user with contact access: scopes opportunities by contacts-junction + opportunityReadScopeWhere | Unitario | ✅ | Conforme | — |
| OPP-068 | getOpportunitiesFullByContactId scope | manager: where keeps junction filter and deletedAt:null (no OR) | Unitario | ✅ | Conforme | — |
| OPP-069 | getOpportunitiesFull scope | unauthenticated returns [] and does not query | Unitario | ✅ | Conforme | — |
| OPP-070 | getOpportunitiesFull scope | user role: where includes deletedAt:null and OR scope | Unitario | ✅ | Conforme | — |
| OPP-071 | getOpportunitiesFull scope | user role: returns rows | Unitario | ✅ | Conforme | — |
| OPP-072 | getOpportunitiesFull scope | manager: where = { deletedAt: null } (no OR) | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# opportunities/create.test.ts
  ✓ unauthenticated returns Unauthorized error 5ms
  ✓ creates opportunity with correct default fields 3ms
  ✓ sets assigned_to to userId when not provided 1ms
  ✓ parses budget and expected_revenue as floats 0ms
  ✓ parses budget and expected_revenue as undefined when not provided 0ms
  ✓ sends email notification when assigned_to differs from userId 3ms
  ✓ does NOT send email when assigned_to equals userId 0ms
  ✓ writes audit log on success 3ms
  ✓ sends inngest event on success 1ms
  ✓ revalidates opportunities path on success 0ms
  ✓ returns error on prisma failure 4ms
  × rejects creation with non-numeric budget (NaN Injection) 8ms
  × rejects creation with negative budget 3ms
  × rejects creation with negative expected_revenue 3ms
  × rejects creation with invalid sales_stage value 8ms
  × rejects creation with close_date in the far past 3ms
# opportunities/delete.test.ts
  ✓ unauthenticated returns Unauthorized error 7ms
  ✓ returns error when opportunityId is missing 0ms
  ✓ soft deletes opportunity by setting deletedAt and deletedBy 5ms
  ✓ writes audit log with action 'deleted' 1ms
  ✓ revalidates opportunities path on success 0ms
  ✓ returns { success: true } on success 0ms
  ✓ returns error on prisma failure 5ms
# opportunities/get.test.ts
  ✓ unauthenticated returns null and does not query 9ms
  ✓ user out-of-scope returns null (assert miss) 3ms
  ✓ owner returns opportunity detail 2ms
  ✓ manager returns detail (assert where has no OR) 1ms
# opportunities/list.test.ts
  ✓ unauthenticated returns [] and does not query 5ms
  ✓ user role: where includes deletedAt:null and OR with assigned/created/account 1ms
  ✓ user role: returns rows from findMany 1ms
  ✓ manager: where = { deletedAt: null } (no OR) 0ms
# opportunities/restore.test.ts
  ✓ unauthenticated returns Unauthorized error 6ms
  ✓ non-admin returns Forbidden error 0ms
  ✓ manager returns Forbidden error 1ms
  ✓ returns error when opportunityId is missing 0ms
  ✓ restores opportunity by clearing deletedAt and deletedBy 1ms
  ✓ writes audit log with action 'restored' 0ms
  ✓ revalidates opportunities and audit-log paths on success 0ms
  ✓ returns { success: true } on success 0ms
  ✓ returns error on prisma failure 4ms
# opportunities/revenue.test.ts
  ✓ returns 0 when no active opportunities 8ms
  ✓ sums budgets in display currency 1ms
  ✓ converts currencies correctly 1ms
  ✓ handles null budget as 0 0ms
  ✓ uses display currency when opportunity currency is null 0ms
# opportunities/update.test.ts
  ✓ unauthenticated returns Unauthorized error 7ms
  ✓ returns error when id is missing 1ms
  ✓ fetches before state via findUnique with deletedAt:null 2ms
  ✓ updates opportunity with correct fields 5ms
  ✓ parses budget and expected_revenue as floats 1ms
  ✓ sets status to ACTIVE 0ms
  ✓ calls diffObjects with serialized before and after 1ms
  ✓ writes audit log with changes on success 1ms
  ✓ sends inngest event on success 1ms
  ✓ revalidates opportunities path on success 1ms
  ✓ returns error on prisma failure 7ms
# opportunities/user-opportunities.test.ts
  ✓ unauthenticated returns [] and does not query 4ms
  ✓ user querying own id: queries with assigned_to:userId 5ms
  ✓ user querying someone else: returns [] without query 1ms
  ✓ manager querying any user: queries with assigned_to:userId 0ms
# opportunities/with-includes-by-account-id.test.ts
  ✓ unauthenticated returns [] and does not query 6ms
  ✓ returns [] when assertCanReadAccount misses (out-of-scope user) 1ms
  ✓ user with account access: scopes opportunities by account + opportunityReadScopeWhere 3ms
  ✓ manager: where = { account, deletedAt:null } (no OR) 1ms
# opportunities/with-includes-by-contact-id.test.ts
  ✓ unauthenticated returns [] and does not query 5ms
  ✓ returns [] when assertCanReadContact misses (out-of-scope user) 3ms
  ✓ user with contact access: scopes opportunities by contacts-junction + opportunityReadScopeWhere 1ms
  ✓ manager: where keeps junction filter and deletedAt:null (no OR) 0ms
# opportunities/with-includes.test.ts
  ✓ unauthenticated returns [] and does not query 4ms
  ✓ user role: where includes deletedAt:null and OR scope 6ms
  ✓ user role: returns rows 1ms
  ✓ manager: where = { deletedAt: null } (no OR) 1ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 72 | 72 | 67 | 5 | 0 |

### 3.5. Contracts (Contratos)

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| CTR-001 | createNewContract | unauthenticated returns error via session | Unitario | ✅ | Conforme | — |
| CTR-002 | createNewContract | user not found in db returns error | Unitario | ✅ | Conforme | — |
| CTR-003 | createNewContract | missing title or value returns error | Unitario | ✅ | Conforme | — |
| CTR-004 | createNewContract | creates contract with correct data | Unitario | ✅ | Conforme | — |
| CTR-005 | createNewContract | writes audit log on success | Unitario | ✅ | Conforme | — |
| CTR-006 | createNewContract | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| CTR-007 | deleteContract | unauthenticated returns error via session | Unitario | ✅ | Conforme | — |
| CTR-008 | deleteContract | user not found returns error | Unitario | ✅ | Conforme | — |
| CTR-009 | deleteContract | missing id returns error | Unitario | ✅ | Conforme | — |
| CTR-010 | deleteContract | soft deletes contract by setting deletedAt and deletedBy | Unitario | ✅ | Conforme | — |
| CTR-011 | deleteContract | writes audit log with action 'deleted' | Unitario | ✅ | Conforme | — |
| CTR-012 | deleteContract | returns { data: { id } } on success | Unitario | ✅ | Conforme | — |
| CTR-013 | deleteContract | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| CTR-014 | getContract scope | unauthenticated returns null and does not query contract | Unitario | ✅ | Conforme | — |
| CTR-015 | getContract scope | user out-of-scope returns null (assert miss) | Unitario | ✅ | Conforme | — |
| CTR-016 | getContract scope | user in-scope returns contract detail | Unitario | ✅ | Conforme | — |
| CTR-017 | getContract scope | manager returns contract detail (no OR in assert where) | Unitario | ✅ | Conforme | — |
| CTR-018 | getContractsWithIncludes scope (list-all) | unauthenticated returns [] and does not query | Unitario | ✅ | Conforme | — |
| CTR-019 | getContractsWithIncludes scope (list-all) | user role: where includes deletedAt:null and OR scope | Unitario | ✅ | Conforme | — |
| CTR-020 | getContractsWithIncludes scope (list-all) | manager: where = { deletedAt:null } (no OR) | Unitario | ✅ | Conforme | — |
| CTR-021 | getContractsByAccountId scope (list-by-account) | unauthenticated returns [] and does not query | Unitario | ✅ | Conforme | — |
| CTR-022 | getContractsByAccountId scope (list-by-account) | returns [] when assertCanReadAccount misses (out-of-scope) | Unitario | ✅ | Conforme | — |
| CTR-023 | getContractsByAccountId scope (list-by-account) | user with account access: where merges account + contractReadScopeWhere | Unitario | ✅ | Conforme | — |
| CTR-024 | getContractsByAccountId scope (list-by-account) | manager: where = { account, deletedAt:null } (no OR) | Unitario | ✅ | Conforme | — |
| CTR-025 | restoreContract | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| CTR-026 | restoreContract | non-admin returns Forbidden error | Unitario | ✅ | Conforme | — |
| CTR-027 | restoreContract | manager returns Forbidden error | Unitario | ✅ | Conforme | — |
| CTR-028 | restoreContract | returns error when contractId is missing | Unitario | ✅ | Conforme | — |
| CTR-029 | restoreContract | restores contract by clearing deletedAt and deletedBy | Unitario | ✅ | Conforme | — |
| CTR-030 | restoreContract | writes audit log with action 'restored' | Unitario | ✅ | Conforme | — |
| CTR-031 | restoreContract | revalidates contracts and audit-log paths on success | Unitario | ✅ | Conforme | — |
| CTR-032 | restoreContract | returns { success: true } on success | Unitario | ✅ | Conforme | — |
| CTR-033 | restoreContract | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| CTR-034 | updateContract | unauthenticated returns error via session | Unitario | ✅ | Conforme | — |
| CTR-035 | updateContract | user not found returns error | Unitario | ✅ | Conforme | — |
| CTR-036 | updateContract | missing id returns error | Unitario | ✅ | Conforme | — |
| CTR-037 | updateContract | missing title or value returns error | Unitario | ✅ | Conforme | — |
| CTR-038 | updateContract | fetches before state via findUnique with deletedAt:null | Unitario | ✅ | Conforme | — |
| CTR-039 | updateContract | updates contract with correct data and increments v | Unitario | ✅ | Conforme | — |
| CTR-040 | updateContract | writes audit log with diff on success | Unitario | ✅ | Conforme | — |
| CTR-041 | updateContract | returns error on prisma failure | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# contracts/create.test.ts
  ✓ unauthenticated returns error via session 4ms
  ✓ user not found in db returns error 1ms
  ✓ missing title or value returns error 0ms
  ✓ creates contract with correct data 3ms
  ✓ writes audit log on success 1ms
  ✓ returns error on prisma failure 5ms
# contracts/delete.test.ts
  ✓ unauthenticated returns error via session 7ms
  ✓ user not found returns error 1ms
  ✓ missing id returns error 1ms
  ✓ soft deletes contract by setting deletedAt and deletedBy 7ms
  ✓ writes audit log with action 'deleted' 1ms
  ✓ returns { data: { id } } on success 1ms
  ✓ returns error on prisma failure 7ms
# contracts/get.test.ts
  ✓ unauthenticated returns null and does not query contract 4ms
  ✓ user out-of-scope returns null (assert miss) 1ms
  ✓ user in-scope returns contract detail 1ms
  ✓ manager returns contract detail (no OR in assert where) 1ms
# contracts/list.test.ts
  ✓ unauthenticated returns [] and does not query 7ms
  ✓ user role: where includes deletedAt:null and OR scope 1ms
  ✓ manager: where = { deletedAt:null } (no OR) 2ms
  ✓ unauthenticated returns [] and does not query 1ms
  ✓ returns [] when assertCanReadAccount misses (out-of-scope) 1ms
  ✓ user with account access: where merges account + contractReadScopeWhere 1ms
  ✓ manager: where = { account, deletedAt:null } (no OR) 3ms
# contracts/restore.test.ts
  ✓ unauthenticated returns Unauthorized error 11ms
  ✓ non-admin returns Forbidden error 1ms
  ✓ manager returns Forbidden error 0ms
  ✓ returns error when contractId is missing 0ms
  ✓ restores contract by clearing deletedAt and deletedBy 2ms
  ✓ writes audit log with action 'restored' 1ms
  ✓ revalidates contracts and audit-log paths on success 1ms
  ✓ returns { success: true } on success 0ms
  ✓ returns error on prisma failure 7ms
# contracts/update.test.ts
  ✓ unauthenticated returns error via session 22ms
  ✓ user not found returns error 1ms
  ✓ missing id returns error 0ms
  ✓ missing title or value returns error 0ms
  ✓ fetches before state via findUnique with deletedAt:null 3ms
  ✓ updates contract with correct data and increments v 1ms
  ✓ writes audit log with diff on success 2ms
  ✓ returns error on prisma failure 10ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 41 | 41 | 41 | 0 | 0 |

### 3.6. Getters / Consultas con alcance por rol

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| GET-001 | getAccountProducts | AuthenticationError returns empty array | Unitario | ✅ | Conforme | — |
| GET-002 | getAccountProducts | AuthorizationError returns empty array | Unitario | ✅ | Conforme | — |
| GET-003 | getAccountProducts | returns account products with product details | Unitario | ✅ | Conforme | — |
| GET-004 | getCrMTask | returns task by id with includes | Unitario | ✅ | Conforme | — |
| GET-005 | getCrMTask | returns null when task not found | Unitario | ✅ | Conforme | — |
| GET-006 | getAccountsTasks | returns tasks for account | Unitario | ✅ | Conforme | — |
| GET-007 | getAccountsTasks | returns empty array when no tasks | Unitario | ✅ | Conforme | — |
| GET-008 | getAccount | finds account by id with correct include shape | Unitario | ✅ | Conforme | — |
| GET-009 | getAccount | returns null when account not found | Unitario | ✅ | Conforme | — |
| GET-010 | getAccountsByContactId | returns accounts linked to contact | Unitario | ✅ | Conforme | — |
| GET-011 | getAccountsByContactId | returns empty array when no accounts | Unitario | ✅ | Conforme | — |
| GET-012 | getAccountsByOpportunityId | returns accounts linked to opportunity | Unitario | ✅ | Conforme | — |
| GET-013 | getAccountsByOpportunityId | returns empty array when no accounts | Unitario | ✅ | Conforme | — |
| GET-014 | getCampaigns | returns all campaigns | Unitario | ✅ | Conforme | — |
| GET-015 | getCampaigns | returns empty array when no campaigns | Unitario | ✅ | Conforme | — |
| GET-016 | getContact | AuthenticationError returns null | Unitario | ✅ | Conforme | — |
| GET-017 | getContact | AuthorizationError returns null | Unitario | ✅ | Conforme | — |
| GET-018 | getContact | non-auth error from requireAuthenticated is thrown | Unitario | ✅ | Conforme | — |
| GET-019 | getContact | non-authz error from assertCanReadContact is thrown | Unitario | ✅ | Conforme | — |
| GET-020 | getContact | finds contact by id with correct include shape | Unitario | ✅ | Conforme | — |
| GET-021 | getContact | returns null when contact not found | Unitario | ✅ | Conforme | — |
| GET-022 | getContract | AuthenticationError returns null | Unitario | ✅ | Conforme | — |
| GET-023 | getContract | AuthorizationError returns null | Unitario | ✅ | Conforme | — |
| GET-024 | getContract | non-auth error from requireAuthenticated is thrown | Unitario | ✅ | Conforme | — |
| GET-025 | getContract | non-authz error from assertCanReadContract is thrown | Unitario | ✅ | Conforme | — |
| GET-026 | getContract | finds contract by id with correct include shape | Unitario | ✅ | Conforme | — |
| GET-027 | getContract | returns null when contract not found | Unitario | ✅ | Conforme | — |
| GET-028 | getAllCrmData | fetches all CRM data | Unitario | ✅ | Conforme | — |
| GET-029 | getAllCrmData | maps exchange rates to numbers | Unitario | ✅ | Conforme | — |
| GET-030 | getCurrencies | returns enabled currencies with correct fields | Unitario | ✅ | Conforme | — |
| GET-031 | getCurrencies | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| GET-032 | getIndustries | returns all industries | Unitario | ✅ | Conforme | — |
| GET-033 | getIndustries | returns empty array when no industries | Unitario | ✅ | Conforme | — |
| GET-034 | getOpportunities | AuthenticationError returns empty array | Unitario | ✅ | Conforme | — |
| GET-035 | getOpportunities | uses opportunityReadScopeWhere in where clause | Unitario | ✅ | Conforme | — |
| GET-036 | getOpportunities | returns opportunities on success | Unitario | ✅ | Conforme | — |
| GET-037 | getOpportunitiesByMonth | returns empty object when no opportunities | Unitario | ✅ | Conforme | — |
| GET-038 | getOpportunitiesByMonth | groups opportunities by month | Unitario | ✅ | Conforme | — |
| GET-039 | getOpportunitiesByStage | returns empty object when no opportunities | Unitario | ✅ | Conforme | — |
| GET-040 | getOpportunitiesByStage | groups opportunities by stage name | Unitario | ✅ | Conforme | — |
| GET-041 | getSaleStages | returns sale stages ordered by probability | Unitario | ✅ | Conforme | — |
| GET-042 | getSalesType | returns all sales types | Unitario | ✅ | Conforme | — |
| GET-043 | getTargetList | AuthenticationError returns null | Unitario | ✅ | Conforme | — |
| GET-044 | getTargetList | AuthorizationError returns null | Unitario | ✅ | Conforme | — |
| GET-045 | getTargetList | finds target list by id | Unitario | ✅ | Conforme | — |
| GET-046 | getTargetLists | AuthenticationError returns empty array | Unitario | ✅ | Conforme | — |
| GET-047 | getTargetLists | returns target lists with scope | Unitario | ✅ | Conforme | — |
| GET-048 | getTarget | returns null for invalid UUID format | Unitario | ✅ | Conforme | — |
| GET-049 | getTarget | AuthenticationError returns null | Unitario | ✅ | Conforme | — |
| GET-050 | getTarget | AuthorizationError returns null | Unitario | ✅ | Conforme | — |
| GET-051 | getTarget | finds target by id with correct include shape | Unitario | ✅ | Conforme | — |
| GET-052 | getTargets | AuthenticationError returns empty array | Unitario | ✅ | Conforme | — |
| GET-053 | getTargets | returns targets with scope | Unitario | ✅ | Conforme | — |
| GET-054 | getUserLeads | returns leads assigned to user | Unitario | ✅ | Conforme | — |
| GET-055 | getUserLeads | returns empty array when no leads | Unitario | ✅ | Conforme | — |
| GET-056 | getUserOpportunities | AuthenticationError returns empty array | Unitario | ✅ | Conforme | — |
| GET-057 | getUserOpportunities | user can only fetch their own opportunities | Unitario | ✅ | Conforme | — |
| GET-058 | getUserOpportunities | user can fetch their own opportunities | Unitario | ✅ | Conforme | — |
| GET-059 | getUserOpportunities | manager can fetch opportunities for any user | Unitario | ✅ | Conforme | — |
| GET-060 | getUserOpportunities | admin can fetch opportunities for any user | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# getters/account-products.test.ts
  ✓ AuthenticationError returns empty array 8ms
  ✓ AuthorizationError returns empty array 1ms
  ✓ returns account products with product details 5ms
# getters/account-tasks.test.ts
  ✓ returns task by id with includes 15ms
  ✓ returns null when task not found 1ms
  ✓ returns tasks for account 2ms
  ✓ returns empty array when no tasks 0ms
# getters/account.test.ts
  ✓ finds account by id with correct include shape 5ms
  ✓ returns null when account not found 1ms
# getters/accounts-by-relation.test.ts
  ✓ returns accounts linked to contact 14ms
  ✓ returns empty array when no accounts 1ms
  ✓ returns accounts linked to opportunity 1ms
  ✓ returns empty array when no accounts 0ms
# getters/campaigns.test.ts
  ✓ returns all campaigns 4ms
  ✓ returns empty array when no campaigns 0ms
# getters/contact.test.ts
  ✓ AuthenticationError returns null 3ms
  ✓ AuthorizationError returns null 2ms
  ✓ non-auth error from requireAuthenticated is thrown 2ms
  ✓ non-authz error from assertCanReadContact is thrown 1ms
  ✓ finds contact by id with correct include shape 5ms
  ✓ returns null when contact not found 0ms
# getters/contract.test.ts
  ✓ AuthenticationError returns null 4ms
  ✓ AuthorizationError returns null 0ms
  ✓ non-auth error from requireAuthenticated is thrown 2ms
  ✓ non-authz error from assertCanReadContract is thrown 1ms
  ✓ finds contract by id with correct include shape 3ms
  ✓ returns null when contract not found 0ms
# getters/crm-data.test.ts
  ✓ fetches all CRM data 5ms
  ✓ maps exchange rates to numbers 2ms
# getters/currencies.test.ts
  ✓ returns enabled currencies with correct fields 8ms
  ✓ returns error on prisma failure 1ms
# getters/industries.test.ts
  ✓ returns all industries 5ms
  ✓ returns empty array when no industries 0ms
# getters/opportunities.test.ts
  ✓ AuthenticationError returns empty array 4ms
  ✓ uses opportunityReadScopeWhere in where clause 4ms
  ✓ returns opportunities on success 0ms
  ✓ returns empty object when no opportunities 0ms
  ✓ groups opportunities by month 117ms
  ✓ returns empty object when no opportunities 9ms
  ✓ groups opportunities by stage name 4ms
# getters/sales-meta.test.ts
  ✓ returns sale stages ordered by probability 6ms
  ✓ returns all sales types 1ms
# getters/target-lists.test.ts
  ✓ AuthenticationError returns null 3ms
  ✓ AuthorizationError returns null 1ms
  ✓ finds target list by id 1ms
  ✓ AuthenticationError returns empty array 0ms
  ✓ returns target lists with scope 0ms
# getters/targets.test.ts
  ✓ returns null for invalid UUID format 9ms
  ✓ AuthenticationError returns null 3ms
  ✓ AuthorizationError returns null 1ms
  ✓ finds target by id with correct include shape 6ms
  ✓ AuthenticationError returns empty array 1ms
  ✓ returns targets with scope 1ms
# getters/user-leads.test.ts
  ✓ returns leads assigned to user 5ms
  ✓ returns empty array when no leads 1ms
# getters/user-opportunities.test.ts
  ✓ AuthenticationError returns empty array 4ms
  ✓ user can only fetch their own opportunities 1ms
  ✓ user can fetch their own opportunities 0ms
  ✓ manager can fetch opportunities for any user 0ms
  ✓ admin can fetch opportunities for any user 0ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 60 | 60 | 60 | 0 | 0 |

### 3.7. Audit Log y utilidades transversales

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| AUD-001 | getAuditLogAdmin | AuthenticationError returns Unauthorized | Unitario | ✅ | Conforme | — |
| AUD-002 | getAuditLogAdmin | AuthorizationError returns Forbidden | Unitario | ✅ | Conforme | — |
| AUD-003 | getAuditLogAdmin | returns audit log with pagination | Unitario | ✅ | Conforme | — |
| AUD-004 | getAuditLogAdmin | applies filters correctly | Unitario | ✅ | Conforme | — |
| AUD-005 | getAuditLogByEntity | AuthenticationError returns empty data | Unitario | ✅ | Conforme | — |
| AUD-006 | getAuditLogByEntity | AuthorizationError returns empty data | Unitario | ✅ | Conforme | — |
| AUD-007 | getAuditLogByEntity | returns entries without cursor | Unitario | ✅ | Conforme | — |
| AUD-008 | getAuditLogByEntity | returns entries with cursor when more data | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# audit-log/getters.test.ts
  ✓ AuthenticationError returns Unauthorized 4ms
  ✓ AuthorizationError returns Forbidden 0ms
  ✓ returns audit log with pagination 0ms
  ✓ applies filters correctly 3ms
  ✓ AuthenticationError returns empty data 1ms
  ✓ AuthorizationError returns empty data 0ms
  ✓ returns entries without cursor 1ms
  ✓ returns entries with cursor when more data 1ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 8 | 8 | 8 | 0 | 0 |

### 3.8. Activities (Actividades)

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| ACT-001 | getActivitiesByEntity entity-scope | returns empty when unauthenticated and does not query activities | Unitario | ✅ | Conforme | — |
| ACT-002 | getActivitiesByEntity entity-scope | returns empty when user cannot read the entity | Unitario | ✅ | Conforme | — |
| ACT-003 | getActivitiesByEntity entity-scope | returns activities when user can read the entity | Unitario | ✅ | Conforme | — |
| ACT-004 | getActivitiesByEntity entity-scope | manager can read any entity activity feed | Unitario | ✅ | Conforme | — |
| ACT-005 | createActivity | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| ACT-006 | createActivity | creates activity without links | Unitario | ✅ | Conforme | — |
| ACT-007 | createActivity | creates activity with links | Unitario | ✅ | Conforme | — |
| ACT-008 | createActivity | revalidates paths for all links | Unitario | ✅ | Conforme | — |
| ACT-009 | createActivity | does not revalidate when no links | Unitario | ✅ | Conforme | — |
| ACT-010 | createActivity | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| ACT-011 | deleteActivity | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| ACT-012 | deleteActivity | soft deletes activity with correct data | Unitario | ✅ | Conforme | — |
| ACT-013 | deleteActivity | fetches links before delete for revalidation | Unitario | ✅ | Conforme | — |
| ACT-014 | deleteActivity | revalidates paths for all captured links | Unitario | ✅ | Conforme | — |
| ACT-015 | deleteActivity | returns error on prisma failure | Unitario | ✅ | Conforme | — |
| ACT-016 | updateActivity | unauthenticated returns Unauthorized error | Unitario | ✅ | Conforme | — |
| ACT-017 | updateActivity | updates activity without changing links | Unitario | ✅ | Conforme | — |
| ACT-018 | updateActivity | replaces links when links provided | Unitario | ✅ | Conforme | — |
| ACT-019 | updateActivity | revalidates old and new links without duplicates | Unitario | ✅ | Conforme | — |
| ACT-020 | updateActivity | does not revalidate duplicate links | Unitario | ✅ | Conforme | — |
| ACT-021 | updateActivity | returns error on prisma failure | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# activities/by-entity.test.ts
  ✓ returns empty when unauthenticated and does not query activities 7ms
  ✓ returns empty when user cannot read the entity 1ms
  ✓ returns activities when user can read the entity 2ms
  ✓ manager can read any entity activity feed 0ms
# activities/create.test.ts
  ✓ unauthenticated returns Unauthorized error 8ms
  ✓ creates activity without links 1ms
  ✓ creates activity with links 1ms
  ✓ revalidates paths for all links 3ms
  ✓ does not revalidate when no links 1ms
  ✓ returns error on prisma failure 9ms
# activities/delete.test.ts
  ✓ unauthenticated returns Unauthorized error 4ms
  ✓ soft deletes activity with correct data 3ms
  ✓ fetches links before delete for revalidation 1ms
  ✓ revalidates paths for all captured links 2ms
  ✓ returns error on prisma failure 5ms
# activities/update.test.ts
  ✓ unauthenticated returns Unauthorized error 3ms
  ✓ updates activity without changing links 1ms
  ✓ replaces links when links provided 1ms
  ✓ revalidates old and new links without duplicates 2ms
  ✓ does not revalidate duplicate links 1ms
  ✓ returns error on prisma failure 6ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 21 | 21 | 21 | 0 | 0 |

### 3.9. Account Products (Productos por cuenta)

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| ACP-001 | assignProduct | AuthenticationError returns Unauthorized | Unitario | ✅ | Conforme | — |
| ACP-002 | assignProduct | AuthorizationError returns Forbidden | Unitario | ✅ | Conforme | — |
| ACP-003 | assignProduct | returns error when product not found | Unitario | ✅ | Conforme | — |
| ACP-004 | assignProduct | returns error when product is deleted | Unitario | ✅ | Conforme | — |
| ACP-005 | assignProduct | returns error when product is not active | Unitario | ✅ | Conforme | — |
| ACP-006 | assignProduct | returns error when assignment already exists | Unitario | ✅ | Conforme | — |
| ACP-007 | assignProduct | returns error when end date is before start date | Unitario | ✅ | Conforme | — |
| ACP-008 | assignProduct | returns error when renewal date is before start date | Unitario | ✅ | Conforme | — |
| ACP-009 | assignProduct | creates assignment successfully | Unitario | ✅ | Conforme | — |
| ACP-010 | removeAssignment | AuthenticationError returns Unauthorized | Unitario | ✅ | Conforme | — |
| ACP-011 | removeAssignment | returns error when assignment not found | Unitario | ✅ | Conforme | — |
| ACP-012 | removeAssignment | AuthorizationError returns Forbidden | Unitario | ✅ | Conforme | — |
| ACP-013 | removeAssignment | cancels assignment successfully | Unitario | ✅ | Conforme | — |
| ACP-014 | updateAssignment | AuthenticationError returns Unauthorized | Unitario | ✅ | Conforme | — |
| ACP-015 | updateAssignment | returns error when assignment not found | Unitario | ✅ | Conforme | — |
| ACP-016 | updateAssignment | AuthorizationError returns Forbidden | Unitario | ✅ | Conforme | — |
| ACP-017 | updateAssignment | returns error when end date is before start date | Unitario | ✅ | Conforme | — |
| ACP-018 | updateAssignment | returns error when renewal date is before start date | Unitario | ✅ | Conforme | — |
| ACP-019 | updateAssignment | updates assignment successfully | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# account-products/assign.test.ts
  ✓ AuthenticationError returns Unauthorized 6ms
  ✓ AuthorizationError returns Forbidden 40ms
  ✓ returns error when product not found 1ms
  ✓ returns error when product is deleted 1ms
  ✓ returns error when product is not active 1ms
  ✓ returns error when assignment already exists 1ms
  ✓ returns error when end date is before start date 0ms
  ✓ returns error when renewal date is before start date 0ms
  ✓ creates assignment successfully 1ms
# account-products/remove.test.ts
  ✓ AuthenticationError returns Unauthorized 4ms
  ✓ returns error when assignment not found 1ms
  ✓ AuthorizationError returns Forbidden 0ms
  ✓ cancels assignment successfully 2ms
# account-products/update.test.ts
  ✓ AuthenticationError returns Unauthorized 3ms
  ✓ returns error when assignment not found 0ms
  ✓ AuthorizationError returns Forbidden 0ms
  ✓ returns error when end date is before start date 0ms
  ✓ returns error when renewal date is before start date 0ms
  ✓ updates assignment successfully 1ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 19 | 19 | 19 | 0 | 0 |

### 3.10. Products (Productos)

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| PRD-001 | createProduct | AuthenticationError returns Unauthorized | Unitario | ✅ | Conforme | — |
| PRD-002 | createProduct | AuthorizationError returns Forbidden | Unitario | ✅ | Conforme | — |
| PRD-003 | createProduct | returns error when recurring without billing period | Unitario | ✅ | Conforme | — |
| PRD-004 | createProduct | returns error when SKU already exists | Unitario | ✅ | Conforme | — |
| PRD-005 | createProduct | creates product successfully | Unitario | ✅ | Conforme | — |
| PRD-006 | deleteProduct | AuthenticationError returns Unauthorized | Unitario | ✅ | Conforme | — |
| PRD-007 | deleteProduct | soft deletes product successfully | Unitario | ✅ | Conforme | — |
| PRD-008 | updateProduct | AuthenticationError returns Unauthorized | Unitario | ✅ | Conforme | — |
| PRD-009 | updateProduct | returns error when product not found | Unitario | ✅ | Conforme | — |
| PRD-010 | updateProduct | returns error when SKU already exists | Unitario | ✅ | Conforme | — |
| PRD-011 | updateProduct | returns error when recurring without billing period | Unitario | ✅ | Conforme | — |
| PRD-012 | updateProduct | updates product successfully | Unitario | ✅ | Conforme | — |
| PRD-013 | getProductsFull | AuthenticationError returns empty array | Unitario | ✅ | Conforme | — |
| PRD-014 | getProductsFull | returns products with includes | Unitario | ✅ | Conforme | — |
| PRD-015 | getProduct | AuthenticationError returns null | Unitario | ✅ | Conforme | — |
| PRD-016 | getProduct | returns product by id with includes | Unitario | ✅ | Conforme | — |
| PRD-017 | getProductCategories | returns active categories ordered by order | Unitario | ✅ | Conforme | — |
| PRD-018 | importProducts | throws error when not authenticated | Unitario | ✅ | Conforme | — |
| PRD-019 | importProducts | throws error when not authorized | Unitario | ✅ | Conforme | — |
| PRD-020 | importProducts | throws error when no file provided | Unitario | ✅ | Conforme | — |
| PRD-021 | importProducts | imports valid products successfully | Unitario | ✅ | Conforme | — |
| PRD-022 | importProducts | reports missing required fields | Unitario | ✅ | Conforme | — |
| PRD-023 | importProducts | reports invalid product type | Unitario | ✅ | Conforme | — |
| PRD-024 | importProducts | reports unknown currency | Unitario | ✅ | Conforme | — |
| PRD-025 | importProducts | reports invalid unit price | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# products/crud.test.ts
  ✓ AuthenticationError returns Unauthorized 5ms
  ✓ AuthorizationError returns Forbidden 3ms
  ✓ returns error when recurring without billing period 0ms
  ✓ returns error when SKU already exists 0ms
  ✓ creates product successfully 0ms
  ✓ AuthenticationError returns Unauthorized 0ms
  ✓ soft deletes product successfully 4ms
  ✓ AuthenticationError returns Unauthorized 1ms
  ✓ returns error when product not found 1ms
  ✓ returns error when SKU already exists 0ms
  ✓ returns error when recurring without billing period 0ms
  ✓ updates product successfully 0ms
# products/getters.test.ts
  ✓ AuthenticationError returns empty array 5ms
  ✓ returns products with includes 1ms
  ✓ AuthenticationError returns null 0ms
  ✓ returns product by id with includes 0ms
  ✓ returns active categories ordered by order 3ms
# products/import.test.ts
  ✓ throws error when not authenticated 32ms
  ✓ throws error when not authorized 1ms
  ✓ throws error when no file provided 1ms
  ✓ imports valid products successfully 2ms
  ✓ reports missing required fields 2ms
  ✓ reports invalid product type 1ms
  ✓ reports unknown currency 1ms
  ✓ reports invalid unit price 1ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 25 | 25 | 25 | 0 | 0 |

### 3.11. Similarity (Búsqueda por similitud)

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| SIM-001 | getSimilarAccounts | AuthenticationError returns empty records | Unitario | ✅ | Conforme | — |
| SIM-002 | getSimilarAccounts | AuthorizationError returns empty records | Unitario | ✅ | Conforme | — |
| SIM-003 | getSimilarAccounts | returns no_embedding when no embedding found | Unitario | ✅ | Conforme | — |
| SIM-004 | getSimilarAccounts | returns similar accounts successfully | Unitario | ✅ | Conforme | — |
| SIM-005 | getSimilarContacts | returns no_embedding when no embedding found | Unitario | ✅ | Conforme | — |
| SIM-006 | getSimilarContacts | returns similar contacts successfully | Unitario | ✅ | Conforme | — |
| SIM-007 | getSimilarLeads | returns similar leads successfully | Unitario | ✅ | Conforme | — |
| SIM-008 | getSimilarOpportunities | returns similar opportunities successfully | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# similarity/getters.test.ts
  ✓ AuthenticationError returns empty records 4ms
  ✓ AuthorizationError returns empty records 0ms
  ✓ returns no_embedding when no embedding found 0ms
  ✓ returns similar accounts successfully 0ms
  ✓ returns no_embedding when no embedding found 0ms
  ✓ returns similar contacts successfully 0ms
  ✓ returns similar leads successfully 1ms
  ✓ returns similar opportunities successfully 0ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 8 | 8 | 8 | 0 | 0 |

### 3.12. Target Lists (Listas de objetivos)

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| TGL-001 | createTargetList | unauthenticated returns Unauthorized | Unitario | ✅ | Conforme | — |
| TGL-002 | createTargetList | missing name returns error | Unitario | ✅ | Conforme | — |
| TGL-003 | createTargetList | creates list with targets | Unitario | ✅ | Conforme | — |
| TGL-004 | deleteTargetList | unauthenticated returns Unauthorized | Unitario | ✅ | Conforme | — |
| TGL-005 | deleteTargetList | missing id returns error | Unitario | ✅ | Conforme | — |
| TGL-006 | deleteTargetList | soft deletes list | Unitario | ✅ | Conforme | — |
| TGL-007 | updateTargetList | unauthenticated returns Unauthorized | Unitario | ✅ | Conforme | — |
| TGL-008 | updateTargetList | missing id returns error | Unitario | ✅ | Conforme | — |
| TGL-009 | updateTargetList | returns error when list not found | Unitario | ✅ | Conforme | — |
| TGL-010 | updateTargetList | updates list successfully | Unitario | ✅ | Conforme | — |
| TGL-011 | addTargetsToList | unauthenticated returns Unauthorized | Unitario | ✅ | Conforme | — |
| TGL-012 | addTargetsToList | empty array returns error | Unitario | ✅ | Conforme | — |
| TGL-013 | addTargetsToList | adds targets successfully | Unitario | ✅ | Conforme | — |
| TGL-014 | removeTargetFromList | unauthenticated returns Unauthorized | Unitario | ✅ | Conforme | — |
| TGL-015 | removeTargetFromList | missing targetId returns error | Unitario | ✅ | Conforme | — |
| TGL-016 | removeTargetFromList | removes target successfully | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# target-lists/crud.test.ts
  ✓ unauthenticated returns Unauthorized 5ms
  ✓ missing name returns error 0ms
  ✓ creates list with targets 1ms
  ✓ unauthenticated returns Unauthorized 0ms
  ✓ missing id returns error 0ms
  ✓ soft deletes list 0ms
  ✓ unauthenticated returns Unauthorized 0ms
  ✓ missing id returns error 0ms
  ✓ returns error when list not found 0ms
  ✓ updates list successfully 0ms
  ✓ unauthenticated returns Unauthorized 0ms
  ✓ empty array returns error 0ms
  ✓ adds targets successfully 3ms
  ✓ unauthenticated returns Unauthorized 1ms
  ✓ missing targetId returns error 0ms
  ✓ removes target successfully 0ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 16 | 16 | 16 | 0 | 0 |

### 3.13. Targets (Objetivos)

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| TGT-001 | createTarget | unauthenticated returns Unauthorized | Unitario | ✅ | Conforme | — |
| TGT-002 | createTarget | missing last_name and company returns error | Unitario | ✅ | Conforme | — |
| TGT-003 | createTarget | creates target with last_name | Unitario | ✅ | Conforme | — |
| TGT-004 | createTarget | creates target with company | Unitario | ✅ | Conforme | — |
| TGT-005 | deleteTarget | unauthenticated returns Unauthorized | Unitario | ✅ | Conforme | — |
| TGT-006 | deleteTarget | missing targetId returns error | Unitario | ✅ | Conforme | — |
| TGT-007 | deleteTarget | soft deletes target | Unitario | ✅ | Conforme | — |
| TGT-008 | updateTarget | unauthenticated returns Unauthorized | Unitario | ✅ | Conforme | — |
| TGT-009 | updateTarget | missing id returns error | Unitario | ✅ | Conforme | — |
| TGT-010 | updateTarget | updates target successfully | Unitario | ✅ | Conforme | — |
| TGT-011 | convertTarget | unauthenticated returns error | Unitario | ✅ | Conforme | — |
| TGT-012 | convertTarget | returns error when target not found | Unitario | ✅ | Conforme | — |
| TGT-013 | convertTarget | returns error when no company or last_name | Unitario | ✅ | Conforme | — |
| TGT-014 | convertTarget | returns existing conversion when already converted | Unitario | ✅ | Conforme | — |
| TGT-015 | convertTarget | converts target successfully | Unitario | ✅ | Conforme | — |
| TGT-016 | importTargets | unauthenticated throws error | Unitario | ✅ | Conforme | — |
| TGT-017 | importTargets | throws error when no file | Unitario | ✅ | Conforme | — |
| TGT-018 | importTargets | imports valid targets | Unitario | ✅ | Conforme | — |
| TGT-019 | importTargets | reports missing last_name and company | Unitario | ✅ | Conforme | — |
| TGT-020 | importTargets | rejects import with unsupported file format (.xlsx) | Unitario | ❌ | La importación resuelve en vez de rechazar formato no soportado | BG-011 |
| TGT-021 | importTargets | rejects import with empty mapping | Unitario | ❌ | La importación resuelve sin errores con mapping vacío | BG-012 |
| TGT-022 | suggestMapping | unauthenticated returns error | Unitario | ✅ | Conforme | — |
| TGT-021 | suggestMapping | invalid headers returns error | Unitario | ✅ | Conforme | — |
| TGT-022 | suggestMapping | returns fuzzy mapping for known headers | Unitario | ✅ | Conforme | — |
| TGT-023 | suggestMapping | returns null for unknown headers | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# targets/crud.test.ts
  ✓ unauthenticated returns Unauthorized 12ms
  ✓ missing last_name and company returns error 0ms
  ✓ creates target with last_name 0ms
  ✓ creates target with company 0ms
  ✓ unauthenticated returns Unauthorized 0ms
  ✓ missing targetId returns error 0ms
  ✓ soft deletes target 0ms
  ✓ unauthenticated returns Unauthorized 1ms
  ✓ missing id returns error 0ms
  ✓ updates target successfully 8ms
  ✓ unauthenticated returns error 1ms
  ✓ returns error when target not found 0ms
  ✓ returns error when no company or last_name 0ms
  ✓ returns existing conversion when already converted 0ms
  ✓ converts target successfully 1ms
  ✓ unauthenticated throws error 54ms
  ✓ throws error when no file 2ms
  ✓ imports valid targets 4ms
  ✓ reports missing last_name and company 1ms
  × rejects import with unsupported file format (.xlsx) 105ms
  × rejects import with empty mapping 15ms
  ✓ skips importing rows where both name and company are empty 3ms
  ✓ unauthenticated returns error 1ms
  ✓ invalid headers returns error 0ms
  ✓ returns fuzzy mapping for known headers 1ms
  ✓ returns null for unknown headers 0ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 25 | 25 | 23 | 2 | 0 |

### 3.14. Tasks (Tareas)

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| TSK-001 | addComment | unauthenticated returns Unauthorized | Unitario | ✅ | Conforme | — |
| TSK-002 | addComment | missing taskId returns error | Unitario | ✅ | Conforme | — |
| TSK-003 | addComment | missing comment returns error | Unitario | ✅ | Conforme | — |
| TSK-004 | addComment | returns error when task not found | Unitario | ✅ | Conforme | — |
| TSK-005 | addComment | adds comment successfully | Unitario | ✅ | Conforme | — |
| TSK-006 | assignDocumentToCrmTask | unauthenticated returns Unauthorized | Unitario | ✅ | Conforme | — |
| TSK-007 | assignDocumentToCrmTask | missing documentId returns error | Unitario | ✅ | Conforme | — |
| TSK-008 | assignDocumentToCrmTask | missing taskId returns error | Unitario | ✅ | Conforme | — |
| TSK-009 | assignDocumentToCrmTask | returns error when task not found | Unitario | ✅ | Conforme | — |
| TSK-010 | assignDocumentToCrmTask | assigns document successfully | Unitario | ✅ | Conforme | — |
| TSK-011 | disconnectDocumentFromCrmTask | disconnects document successfully | Unitario | ✅ | Conforme | — |
| TSK-012 | deleteTask | unauthenticated returns Unauthorized | Unitario | ✅ | Conforme | — |
| TSK-013 | deleteTask | missing taskId returns error | Unitario | ✅ | Conforme | — |
| TSK-014 | deleteTask | deletes task with comments and documents | Unitario | ✅ | Conforme | — |
| TSK-015 | getUserCRMTasks | returns tasks for user | Unitario | ✅ | Conforme | — |
| TSK-016 | getUserCRMTasks | returns empty array when no tasks | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# tasks/crud.test.ts
  ✓ unauthenticated returns Unauthorized 6ms
  ✓ missing taskId returns error 0ms
  ✓ missing comment returns error 0ms
  ✓ returns error when task not found 0ms
  ✓ adds comment successfully 0ms
  ✓ unauthenticated returns Unauthorized 0ms
  ✓ missing documentId returns error 0ms
  ✓ missing taskId returns error 0ms
  ✓ returns error when task not found 0ms
  ✓ assigns document successfully 0ms
  ✓ disconnects document successfully 0ms
  ✓ unauthenticated returns Unauthorized 0ms
  ✓ missing taskId returns error 0ms
  ✓ deletes task with comments and documents 2ms
# tasks/user-tasks.test.ts
  ✓ returns tasks for user 12ms
  ✓ returns empty array when no tasks 1ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 16 | 16 | 16 | 0 | 0 |

### 3.15. Example (prueba de humo / smoke test)

| ID | Descripción (función / suite) | Caso de prueba (esperado) | Tipo | Estado | Obtenido | Defectos |
|----|----|----|----|----|----|----|
| EXM-001 | sum | suma dos números positivos | Unitario | ✅ | Conforme | — |
| EXM-002 | sum | suma números negativos | Unitario | ✅ | Conforme | — |
| EXM-003 | sum | suma un positivo y un negativo | Unitario | ✅ | Conforme | — |
| EXM-004 | sum | suma con cero | Unitario | ✅ | Conforme | — |
| EXM-005 | sum | suma números decimales | Unitario | ✅ | Conforme | — |
| EXM-006 | sum | sum(1, 2) = 3 | Unitario | ✅ | Conforme | — |
| EXM-007 | sum | sum(10, 20) = 30 | Unitario | ✅ | Conforme | — |
| EXM-008 | sum | sum(-1, 1) = 0 | Unitario | ✅ | Conforme | — |
| EXM-009 | sum | sum(0, 0) = 0 | Unitario | ✅ | Conforme | — |

<details><summary>Evidencia Vitest</summary>

```
# example/sum.test.ts
  ✓ suma dos números positivos 2ms
  ✓ suma números negativos 0ms
  ✓ suma un positivo y un negativo 0ms
  ✓ suma con cero 0ms
  ✓ suma números decimales 0ms
  ✓ sum(1, 2) = 3 0ms
  ✓ sum(10, 20) = 30 0ms
  ✓ sum(-1, 1) = 0 0ms
  ✓ sum(0, 0) = 0 0ms
```
</details>

| Total de casos | Ejecutados | Exitosos | No exitosos | Omitidos |
|---|---|---|---|---|
| 9 | 9 | 9 | 0 | 0 |

## 4. Cobertura

Cobertura de código medida con `@vitest/coverage-v8` sobre `actions/crm/**`:

| Métrica | Cubierto / Total | % | Umbral | ¿Cumple? |
|---|---|---|---|---|
| Statements (sentencias) | 1394/1556 | 89.58% | 80% | ✅ |
| Branches (ramas) | 732/953 | 76.81% | 70% | ✅ |
| Functions (funciones) | 135/137 | 98.54% | 70% | ✅ |
| Lines (líneas) | 1245/1398 | 89.05% | 80% | ✅ |

Todos los umbrales configurados en `vitest.config.js` se cumplen. Detalle por área de `actions/crm`:

| Área | Statements | Branches | Functions | Lines |
|---|---|---|---|---|
| account | 100.0% | — | 100.0% | 100.0% |
| account-products | 86.8% | 73.7% | 100.0% | 85.7% |
| accounts | 99.3% | 95.1% | 100.0% | 99.3% |
| activities | 94.3% | 76.1% | 100.0% | 93.9% |
| audit-log | 92.7% | 80.0% | 100.0% | 91.2% |
| contacts | 100.0% | 91.4% | 100.0% | 100.0% |
| contracts | 100.0% | 83.3% | 100.0% | 100.0% |
| getters (raíz) | 90.5% | 64.1% | 100.0% | 89.3% |
| leads | 95.9% | 78.1% | 100.0% | 95.4% |
| opportunities | 100.0% | 87.2% | 100.0% | 100.0% |
| opportunity | 100.0% | 83.3% | 100.0% | 100.0% |
| products | 76.3% | 57.7% | 91.7% | 75.9% |
| similarity | 70.0% | 45.2% | 100.0% | 70.8% |
| target-lists | 92.5% | 100.0% | 100.0% | 91.2% |
| targets | 84.6% | 87.5% | 90.0% | 82.7% |
| tasks | 83.8% | 85.7% | 100.0% | 86.7% |

## 5. Conclusiones

- Se ejecutaron **520 casos de prueba unitarios** distribuidos en 15 módulos y 78 archivos; **507 resultaron exitosos** (97.5%) y **13 fallaron** (2.5%). Los casos fallidos corresponden a validaciones de entrada que la lógica de negocio no implementa (formato de email, teléfono, UUID, fechas, valores numéricos negativos, formatos de archivo).

- **Resumen de defectos detectados (BG-001 a BG-013):**

| ID | Módulo | Descripción del defecto |
|---|---|---|
| BG-001 | Accounts/create | No valida formato de email antes de crear |
| BG-002 | Accounts/create | No valida caracteres en office_phone |
| BG-003 | Accounts/create | No valida longitud de billing_city (max 255) |
| BG-004 | Accounts/delete | No valida formato UUID antes de eliminar |
| BG-005 | Contacts/create | No valida consistencia de fechas (ej. 31 de febrero) |
| BG-006 | Opportunities/create | No valida que budget sea numérico (NaN injection) |
| BG-007 | Opportunities/create | No valida que budget sea positivo |
| BG-008 | Opportunities/create | No valida que expected_revenue sea positivo |
| BG-009 | Opportunities/create | No valida valor de sales_stage contra enum |
| BG-010 | Opportunities/create | No valida que close_date no sea en el pasado lejano |
| BG-011 | Targets/import | No rechaza formatos de archivo no soportados (.xlsx) |
| BG-012 | Targets/import | No valida que mapping no esté vacío |
| BG-013 | Leads/create | No valida longitud mínima de lastName (2 caracteres) |

- La cobertura sobre la lógica de negocio del CRM alcanza **89.58% de sentencias, 76.81% de ramas, 98.54% de funciones y 89.05% de líneas**, superando todos los umbrales definidos.

- La estrategia de *mocking* (Prisma, autenticación, correo, Inngest, auditoría, revalidación) permite pruebas deterministas y veloces, enfocadas en la lógica de negocio: validación de sesión, control de versión optimista, *soft delete*, detección de cambios (`diffObjects`) y alcance por rol.

- **Los 13 casos fallidos revelan una capa de validación de entradas ausente** en las server actions del CRM. Se recomienda implementar validación con Zod o similar antes de los calls a Prisma para prevenir datos inválidos en la base de datos.

- La rama con menor cobertura corresponde a *branches* (76.8%): existen caminos condicionales (filtros por rol, validaciones secundarias) aún no ejercitados; se recomienda añadir casos para esos bordes en próximas iteraciones.

- **Observación de CI:** el *runner* emite una advertencia de deprecación de las *actions* basadas en Node 20 (`checkout`, `setup-node`, `pnpm/action-setup`); se recomienda actualizarlas antes de que Node 24 sea el predeterminado.

