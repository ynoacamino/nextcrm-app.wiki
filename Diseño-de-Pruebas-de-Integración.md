# Diseño de Pruebas de Integración

## Índice
- [1. Introducción](#1-introducción)
- [2. Referencias](#2-referencias)
- [3. Configuración del entorno](#3-configuración-del-entorno)
- [4. Estrategia de pruebas](#4-estrategia-de-pruebas)
- [5. Catálogo de pruebas](#5-catálogo-de-pruebas)
  - [5.2 Catálogo de Auth](#52-catálogo-de-auth-pia)
  - [5.3 Catálogo de Accounts](#53-catálogo-de-accounts-piac)
  - [5.4 Catálogo de Contacts](#54-catálogo-de-contacts-pico)
  - [5.5 Catálogo de Leads](#55-catálogo-de-leads-pile)
  - [5.6 Catálogo de Opportunities](#56-catálogo-de-opportunities-piop)
  - [5.7 Catálogo de Contracts](#57-catálogo-de-contracts-pict)
  - [5.8 Catálogo de Activities](#58-catálogo-de-activities-piact)
  - [5.9 Catálogo de Audit Log](#59-catálogo-de-audit-log-pial)
  - [5.10 Catálogo de Soft Delete](#510-catálogo-de-soft-delete-pisd)
- [6. Matriz de trazabilidad](#6-matriz-de-trazabilidad)
- [7. Análisis de riesgos](#7-análisis-de-riesgos)
- [8. Criterios de finalización](#8-criterios-de-finalización)

---

# 1. Introducción

## 1.1 Propósito

Definir y documentar el conjunto de pruebas de integración que validan la comunicación entre los componentes del sistema NextCRM-App: Server Actions, API Routes, capa de Prisma, base de datos PostgreSQL, sistema de autenticación Better Auth, motor de auditoría y persistencia polimórfica de actividades. El propósito es verificar la consistencia de los datos y el cumplimiento de las reglas de negocio en escenarios reales, sin mocks para las dependencias internas.

## 1.2 Objetivos específicos

- Validar la correcta persistencia de las entidades CRM (Accounts, Contacts, Leads, Opportunities, Contracts, Activities) en PostgreSQL real.
- Verificar que el motor de auditoría (writeAuditLog, diffObjects) registre correctamente los cambios.
- Confirmar que el sistema de autenticación Better Auth (email OTP) otorgue sesiones válidas para invocaciones autenticadas.
- Comprobar que la eliminación lógica (soft delete) y su restauración operen sobre la base de datos real.
- Validar la integridad referencial entre entidades (Account ↔ Contact, Opportunity ↔ Account ↔ Contact, ActivityLinks polimórficos).
- Detectar defectos de borde que las pruebas unitarias con mocks no descubren: transacciones Prisma, orden de operaciones, concurrencia y restricciones de claves foráneas.

## 1.3 Alcance y limitaciones

### 1.3.1 Alcance

El presente diseño cubre los siguientes módulos y operaciones del CRM:

- Autenticación: solicitud de OTP, verificación de OTP, sesión activa y rechazo de sesión inválida.
- Accounts: creación, consulta, actualización, eliminación lógica, restauración por administrador y watch/unwatch.
- Contacts: creación, consulta por ID, actualización, eliminación lógica y listado por cuenta.
- Leads: creación, consulta, actualización, eliminación lógica y conversión a Account + Opportunity.
- Opportunities: creación, consulta, actualización, cambio de etapa y cierre (ganado o perdido).
- Contracts: creación, consulta, actualización y eliminación lógica.
- Activities: creación con vínculo polimórfico a una o varias entidades, consulta por entidad, actualización y cambio de estado.
- Audit Log: verificación de entrada tras update y filtrado por entidad y por usuario.
- Soft Delete: verificación del campo deletedAt, ausencia en listados activos y restauración.

### 1.3.2 Limitaciones

Quedan explícitamente fuera del alcance:

- Pruebas unitarias, cubiertas por tests/units/.
- Pruebas E2E con navegador (Playwright).
- Pruebas de carga, estrés o rendimiento.
- Pruebas de seguridad ofensiva.
- Módulos no CRM: Invoices, Projects, Documents, Email, Campaigns, Reports, MCP server, Inngest, búsqueda semántica con pgvector y enriquecimiento con E2B y Firecrawl.
- Funcionalidades experimentales o no documentadas.
- Pruebas de UI frontend, cubiertas por el informe de pruebas funcionales manuales.

## 1.4 Sistema CRM

NextCRM-App es un CRM open-source full-stack construido con Next.js 16.2.6 (App Router), React 19.2.4, TypeScript 5.9.3, Prisma ORM 7.6 sobre PostgreSQL 17 con extensión pgvector. La autenticación se realiza mediante Better Auth 1.6.2, que soporta email OTP passwordless, Google OAuth y admin plugin.

### 1.4.1 Diferencia arquitectónica clave: Server Actions vs API Routes

El sistema expone dos tipos de puntos de integración:

- Server Actions: ubicadas en actions/crm/<módulo>/*.ts con directiva "use server". Son funciones asíncronas que retornan { data } o { error } y se invocan desde componentes cliente. En la mayoría de los casos no exponen endpoints HTTP directos. No son testeables con curl directo, pero sí con fetch HTTP usando el wire format de Next.js o importando la función en Vitest.
- API Routes: ubicadas en app/api/.../route.ts. Son endpoints HTTP estándar. Solo existen para Auth, Contacts (PATCH), Targets, Campaigns, Invoices (PDF y series), Reports (export), Upload, Inngest y MCP. Son testeables directamente con curl, ky o fetch.

Implicación para el diseño: el grueso de las operaciones CRM (CRUD de Accounts, Leads, Opportunities, Contracts y Activities) reside en Server Actions. Para testearlas con HTTP puro se requieren dos estrategias:

1. Llamada HTTP vía wire format de Next.js, con encabezado Next-Action: <action_id> y método POST. Funciona pero es frágil y requiere conocer los IDs generados en build.
2. Importación directa de la Server Action en un test Vitest y ejecución como función Node, pasando un mock de headers() que devuelva una cookie de sesión real.

Decisión de diseño: este documento adopta la estrategia combinada.

- Pruebas HTTP con ky y curl documentado, aplicadas a endpoints que sí son API Routes (Auth, Contacts PATCH, entre otros).
- Pruebas por invocación directa de Server Action en Vitest, con curl documentado como comentario, aplicadas al resto de operaciones.

En ambos casos la base de datos es real (PostgreSQL expuesto en localhost:5432 por docker-compose.dev.yaml), sin mocks de Prisma y sin mocks de Better Auth. Se utiliza el plugin testUtils({ captureOTP: true }) que captura el OTP en /api/auth/test-otp.

## 1.5 Glosario de convención de identificadores

Todos los casos de integración se identifican con un código PI<XX>-NNN:

| Prefijo | Módulo | Casos planeados |
|---|---|---|
| PIA-NNN | Auth | 4 |
| PIAC-NNN | Accounts | 7 |
| PICO-NNN | Contacts | 5 |
| PILE-NNN | Leads | 6 |
| PIOP-NNN | Opportunities | 6 |
| PICT-NNN | Contracts | 5 |
| PIACT-NNN | Activities | 7 |
| PIAL-NNN | Audit Log | 3 |
| PISD-NNN | Soft Delete transversal | 3 |
| Total | | 46 |

Cada identificador se numera correlativamente de 001 a NNN dentro de su prefijo. El sufijo numérico no codifica prioridad ni tipo de caso; esa información se documenta explícitamente en la sección 6.

---

# 2. Referencias

1. Estándares de Ingeniería de Software y Pruebas
   - ISO/IEC/IEEE 29119: estándar internacional para pruebas de software, que cubre conceptos, procesos, documentación y técnicas de diseño de pruebas.

2. Documentación del Proyecto NextCRM
   - Plan de Pruebas de Integración de NextCRM: documento de gestión de la fase de integración con estrategia de mocking reducida y base de datos real.
   - Diseño de Casos de Prueba Unitarios de NextCRM: definición de unidades, técnicas de caja negra y caja blanca, y estrategia de mocking para pruebas unitarias.
   - Diseño de Casos de Prueba Funcionales de NextCRM: casos de prueba funcionales manuales (RF y CPF) y su trazabilidad.
   - Informe de Ejecución de Pruebas Unitarias: resultados cuantitativos de la suite unitaria (495 casos, 100% de éxito) y métricas de cobertura.
   - Informe de Errores de Pruebas Funcionales: catálogo de los 17 defectos detectados en pruebas funcionales manuales.

3. Documentación técnica externa
   - Better Auth: framework de autenticación con plugins de email OTP y admin.
   - Prisma ORM: cliente y migraciones para PostgreSQL.
   - Next.js Server Actions: convenciones de invocación y revalidación de caché.
   - Vitest: framework de pruebas unitarias y de integración.
   - ky: cliente HTTP minimalista basado en fetch.

---

# 3. Configuración del entorno

## 3.1 Entorno técnico

| Componente | Versión | Propósito |
|---|---|---|
| Next.js | 16.2.6 | Framework de la aplicación |
| React | 19.2.4 | Capa de UI |
| TypeScript | 5.9.3 | Tipado estático |
| Prisma ORM | 7.6 | ORM sobre PostgreSQL |
| PostgreSQL | 17 | Base de datos relacional |
| Better Auth | 1.6.2 | Autenticación |
| Vitest | 4.1.8 | Test runner de integración |
| Node | ≥ 22.12.0 | Runtime de Vitest y herramientas |
| ky | ^2.0.2 | Cliente HTTP ergonómico para los tests |
| jq | última estable | Parseo de respuestas en scripts bash (alternativa a Vitest) |
| curl | última estable | Ejecución manual de referencia |

## 3.2 Stack de pruebas

- Vitest como test runner principal.
- ky como cliente HTTP. Razones de su elección:
  - Sintaxis concisa.
  - Hooks para extraer cookies y aplicar reintentos controlados.
  - Tipado fuerte con TypeScript.
  - Como alternativa nativa se puede usar fetch de Node 22 con la misma estructura.

## 3.3 Estrategia de autenticación para los tests

El proyecto usa Better Auth con email OTP passwordless. Para que los tests Vitest obtengan una sesión válida sin enviar correos reales, se aprovecha la utilidad de captura OTP disponible solo en desarrollo:

- Plugin activo solo en dev y test: testUtils({ captureOTP: true }), definido en lib/auth.ts.
- Endpoint de captura: GET /api/auth/test-otp?email=<email>, definido en app/api/auth/test-otp/route.ts.
- Flujo por test, implementado en el helper tests/integration/helpers/auth.ts.

Requisito: la variable de entorno NODE_ENV debe ser distinta de production y TEST_USER_EMAIL debe apuntar a un usuario válido con userStatus igual a ACTIVE. La semilla inicial debe crear este usuario o bien se debe generar mediante el endpoint admin de Better Auth durante el setup.

## 3.4 Prerrequisitos de base de datos y servidor

### 3.4.1 Antes de correr la suite

- Levantar los servicios con los puertos expuestos al host mediante `docker compose -f docker-compose.dev.yaml up -d`.
- Verificar la salud de los servicios: MinIO, Inngest y PostgreSQL.
- Aplicar las migraciones de Prisma con pnpm exec prisma migrate deploy.
- Ejecutar el seed de datos básicos con pnpm exec prisma db seed, si existe.
- Levantar la aplicación en modo dev con NODE_ENV=development pnpm dev.

### 3.4.2 Datos de prueba mínimos (fixtures)

Antes de cada suite, el archivo setup.ts debe garantizar la existencia de:

| Entidad | Cantidad | Identificador en fixture |
|---|---|---|
| Usuario admin | 1 | admin@example.com |
| Cuenta base | 1 | Empresa Demo SAC |
| Contacto base | 1 | Juan Pérez, asociado a la cuenta base |
| Lead base | 1 | Carlos Mendoza |
| Opportunity base | 1 | Venta inicial, asociada a la cuenta y en etapa QUALIFICATION |
| Contract base | 1 | Contrato Demo, asociado a la cuenta |
| Activity base | 1 | Nota de prueba vinculada a la cuenta |

Los tests que requieran datos adicionales los crean en su beforeAll y los limpian en su afterAll.

### 3.4.3 Aislamiento entre suites

- Cada archivo de test usa prismadb directo para aserciones de post-condición, pero las mutaciones se realizan exclusivamente a través de la Server Action o API Route bajo prueba.
- Los tests de soft delete y restore deben ejecutarse al final de su módulo, nunca en paralelo con otros que modifiquen las mismas entidades.

---

# 4. Estrategia de pruebas

## 4.1 Enfoque

Se adopta un enfoque Bottom-Up combinado con aislamiento por módulo:

1. Nivel 0 (datos base): setup.ts crea los fixtures listados en 3.4.2.
2. Nivel 1 (operaciones sin dependencias cruzadas): CRUD básico de cada entidad, correspondiente a los prefijos PIAC, PICO, PILE, PIOP y PICT.
3. Nivel 2 (operaciones compuestas): conversión de Lead, multi-link de Activity y restore.
4. Nivel 3 (transversal): Audit Log y Soft Delete, que verifican la integridad del patrón a través de todas las entidades.

Orden de ejecución dentro de la suite: PIA, PIAC, PICO, PILE, PIOP, PICT, PIACT, PIAL y PISD.

## 4.2 Estrategia de mocking

| Dependencia | Mockeada | Razón |
|---|---|---|
| @/lib/prisma (prismadb) | No | La prueba de integración debe validar la persistencia real. |
| next/cache (revalidatePath) | No | Se ejecuta; su efecto se valida con un fetch posterior. |
| @/lib/auth-server (getSession) | No | Se invoca con cookie real. |
| inngest (inngest.send) | Sí | Evita disparar jobs asíncronos que contaminen la base de datos. |
| lib/audit-log (writeAuditLog) | No | Se valida que registre correctamente, pues es parte del alcance. |
| lib/sendmail | Sí (stub) | No se envían correos reales. |
| API externas (OpenAI, E2B, Firecrawl) | No aplicables | Están fuera del alcance de las pruebas. |
| next/headers | Sí (parcial) | En tests que importan Server Actions directamente se mockea headers() para devolver la cookie capturada. En tests con fetch HTTP no es necesario. |
| next/navigation | Sí (parcial) | redirect() se mockea como no-op. |

## 4.3 Criterios de aprobación

Pasa:

- La Server Action o API Route retorna `{ data: ... }` con el objeto esperado, o HTTP 2xx con el body correcto.
- Los datos se persisten correctamente en PostgreSQL, verificable mediante un prismadb.<entidad>.findUnique posterior.
- El Audit Log registra la entrada correspondiente en los casos que aplique.
- Los headers y la forma de la respuesta cumplen con el contrato documentado.

Observación: no constituye falla, pero requiere análisis.

- La API responde correctamente pero con un comportamiento ambiguo, por ejemplo, devuelve 200 cuando la convención sugeriría 201, o el mensaje no distingue entre creado y actualizado.
- La latencia supera los 500 ms, umbral orientativo y no excluyente.
- La respuesta omite campos opcionales esperados pero no críticos.

No pasa:

- La Server Action retorna `{ error: ... }` cuando se esperaba éxito.
- HTTP status igual o mayor a 400 de forma inesperada.
- La base de datos no refleja los cambios, lo que sugiere rollback silencioso o condición de carrera.
- El Audit Log no registra cuando debería hacerlo.
- Una clave foránea falla, lo que indica falta de validación o problema de orden de operaciones.
- Se produce un error no controlado, es decir, un throw que escapa del try/catch de la acción.

## 4.4 Módulos seleccionados y conteo de casos

| Módulo | Prefijo | Casos planeados | Casos unitarios relacionados |
|---|---|---|---|
| Auth | PIA | 4 | Cobertura E2E sin unit dedicado |
| Accounts | PIAC | 7 | U-ACC-01..11 |
| Contacts | PICO | 5 | U-CON-01..08 |
| Leads | PILE | 6 | U-LEA-01..07 |
| Opportunities | PIOP | 6 | U-OPP-01..08 |
| Contracts | PICT | 5 | U-CON-01..06 |
| Activities | PIACT | 7 | U-ACT-01..02 |
| Audit Log | PIAL | 3 | U-AUD-01..04 |
| Soft Delete | PISD | 3 | Transversal |
| Total | | 46 | |

---

# 5. Catálogo de pruebas

## 5.1 Resumen general

El presente diseño contempla 46 casos de prueba de integración distribuidos en 9 módulos, con un balance de 37 casos positivos y 9 casos negativos. El módulo de Activities concentra la mayor cantidad de casos (7) debido a su carácter polimórfico y a su condición de foco del trabajo de testing del equipo. Los módulos transversales (Audit Log y Soft Delete) verifican patrones que aplican a todas las entidades CRM.

- Auth (PIA): 4 casos, 3 positivos y 1 negativo.
- Accounts (PIAC): 7 casos, 5 positivos y 2 negativos.
- Contacts (PICO): 5 casos, 4 positivos y 1 negativo.
- Leads (PILE): 6 casos, 5 positivos y 1 negativo.
- Opportunities (PIOP): 6 casos, 5 positivos y 1 negativo.
- Contracts (PICT): 5 casos, 4 positivos y 1 negativo.
- Activities (PIACT): 7 casos, 6 positivos y 1 negativo.
- Audit Log (PIAL): 3 casos positivos de verificación de invariantes.
- Soft Delete (PISD): 3 casos, 2 positivos y 1 negativo.

## 5.2 Catálogo de Auth (PIA)

El módulo de autenticación cubre el flujo completo de Better Auth basado en email OTP passwordless. Los casos validan tanto el camino feliz de obtención de sesión como los rechazos por OTP inválido, con el fin de asegurar que el resto de pruebas pueda autenticarse de manera confiable.

- PIA-001 Solicitar OTP para email registrado.
- PIA-002 Verificar OTP válido y obtener cookie de sesión.
- PIA-003 Verificar OTP inválido y rechazar autenticación.
- PIA-004 Validar sesión activa con cookie en endpoint protegido.

## 5.3 Catálogo de Accounts (PIAC)

Cubre el ciclo de vida completo de una cuenta CRM, incluyendo la creación, consulta, actualización, eliminación lógica, restauración por administrador, gestión de observadores y listados paginados. Es el módulo de mayor cobertura por su rol como entidad central a la que se vinculan contactos, oportunidades, contratos y actividades.

- PIAC-001 Crear cuenta con datos válidos.
- PIAC-002 Obtener cuenta por ID.
- PIAC-003 Actualizar cuenta existente.
- PIAC-004 Eliminación lógica (soft delete) de cuenta.
- PIAC-005 Restaurar cuenta eliminada con rol admin.
- PIAC-006 Registrar y desregistrar watch sobre cuenta.
- PIAC-007 Listar cuentas con paginación y filtros.

## 5.4 Catálogo de Contacts (PICO)

Cubre la gestión de contactos asociados a cuentas, así como la actualización de campos permitidos. Se incluye el caso de listado por cuenta para validar la integridad referencial con la entidad Accounts.

- PICO-001 Crear contacto asociado a cuenta.
- PICO-002 Obtener contacto por ID.
- PICO-003 Actualizar campos permitidos del contacto.
- PICO-004 Eliminación lógica de contacto.
- PICO-005 Listar contactos por cuenta.

## 5.5 Catálogo de Leads (PILE)

Cubre la gestión de prospectos y, de manera destacada, el caso transaccional de conversión de un lead en una cuenta y una oportunidad. Este flujo es el más complejo del módulo por su naturaleza atómica: o se crean ambas entidades, o ninguna.

- PILE-001 Crear lead con datos válidos.
- PILE-002 Obtener lead por ID.
- PILE-003 Actualizar lead.
- PILE-004 Eliminación lógica de lead.
- PILE-005 Conversión de lead en Account + Opportunity, transaccional.
- PILE-006 Listar leads con filtros.

## 5.6 Catálogo de Opportunities (PIOP)

Cubre la gestión de oportunidades comerciales, incluyendo el cambio de etapa en el pipeline y los cierres como ganada o perdida. Se presta atención particular al manejo de campos Decimal (budget, expected_revenue) por su interacción con la utilidad serializeDecimals.

- PIOP-001 Crear opportunity asociada a cuenta.
- PIOP-002 Obtener opportunity por ID.
- PIOP-003 Actualizar opportunity.
- PIOP-004 Cambiar etapa del pipeline.
- PIOP-005 Cerrar opportunity como ganada.
- PIOP-006 Cerrar opportunity como perdida.

## 5.7 Catálogo de Contracts (PICT)

Cubre la gestión de contratos, incluyendo la adición de line items que modifican el valor total del contrato. Se valida la persistencia de campos Decimal y la relación con la cuenta asociada.

- PICT-001 Crear contract asociado a cuenta.
- PICT-002 Obtener contract por ID.
- PICT-003 Actualizar contract.
- PICT-004 Agregar line item a contract.
- PICT-005 Eliminación lógica de contract.

## 5.8 Catálogo de Activities (PIACT)

Es el módulo foco del trabajo de testing del equipo. Cubre la creación de actividades con uno o múltiples vínculos polimórficos (Account + Contact + Opportunity simultáneamente), consulta, actualización, cambios de estado y eliminación. El caso PIACT-002 es crítico: valida que una sola actividad pueda asociarse a varias entidades a través de la tabla crm_ActivityLinks, que constituye la funcionalidad diferenciadora del módulo.

- PIACT-001 Crear activity vinculada a una sola entidad.
- PIACT-002 Crear activity vinculada a múltiples entidades simultáneamente.
- PIACT-003 Obtener activity por ID.
- PIACT-004 Actualizar activity.
- PIACT-005 Cambiar status de activity (scheduled, completed, cancelled).
- PIACT-006 Listar activities filtradas por entidad.
- PIACT-007 Eliminación lógica de activity.

## 5.9 Catálogo de Audit Log (PIAL)

Verifica que el motor de auditoría (writeAuditLog y diffObjects) registre correctamente las operaciones de creación, actualización con diff y filtrado por entidad. Estos casos son transversales al resto: cada operación CRUD del CRM produce, en teoría, una entrada en crm_AuditLog que estos tests validan.

- PIAL-001 Verificar entrada de creación tras create.
- PIAL-002 Verificar entrada de update con changes (diff) tras update.
- PIAL-003 Filtrar entradas de log por usuario y entidad.

## 5.10 Catálogo de Soft Delete (PISD)

Verifica el patrón de eliminación lógica implementado en todas las entidades CRM (deletedAt y deletedBy). Estos casos son transversales: deben ejecutarse contra múltiples entidades (Account, Contact, Lead, Opportunity, Contract, Activity) para confirmar que el patrón se aplica de forma consistente en todo el modelo de datos.

- PISD-001 Verificar que el campo deletedAt se establece al eliminar.
- PISD-002 Verificar que la entidad eliminada no aparece en listados activos.
- PISD-003 Verificar que la restauración limpia deletedAt y la entidad reaparece.

---

# 6. Matriz de trazabilidad

## 6.1 Trazabilidad INT → Server Action / API Route → Caso unitario relacionado

| ID INT | Server Action / API Route | Caso unitario relacionado |
|---|---|---|
| PIA-001 | POST /api/auth/sign-in/email-otp | — |
| PIA-002 | POST /api/auth/sign-in/verify-otp | — |
| PIA-003 | POST /api/auth/sign-in/verify-otp (negativo) | — |
| PIA-004 | middleware de proxy.ts | — |
| PIAC-001 | createAccount | U-ACC-01 |
| PIAC-002 | getAccountById | U-ACC-02 |
| PIAC-003 | updateAccount | U-ACC-03 |
| PIAC-004 | deleteAccount | U-ACC-04 |
| PIAC-005 | restoreAccount | U-ACC-05 |
| PIAC-006 | watchAccount / unwatchAccount | U-ACC-06 |
| PIAC-007 | getAccounts | U-ACC-07 |
| PICO-001 | createContact | U-CON-01 |
| PICO-002 | getter de contacto | U-CON-02 |
| PICO-003 | updateContact / PATCH /api/crm/contacts/[id] | U-CON-03 |
| PICO-004 | deleteContact | U-CON-04 |
| PICO-005 | getter filtrado | U-CON-05 |
| PILE-001 | createLead | U-LEA-01 |
| PILE-002 | getter de lead | U-LEA-02 |
| PILE-003 | updateLead | U-LEA-03 |
| PILE-004 | deleteLead | U-LEA-04 |
| PILE-005 | conversión de lead (transaccional) | U-LEA-05 |
| PILE-006 | getLeads | U-LEA-06 |
| PIOP-001 | createOpportunity | U-OPP-01 |
| PIOP-002 | getter de opportunity | U-OPP-02 |
| PIOP-003 | updateOpportunity | U-OPP-03 |
| PIOP-004 | updateOpportunity (sales_stage) | U-OPP-04 |
| PIOP-005 | cierre ganado | U-OPP-05 |
| PIOP-006 | cierre perdido | U-OPP-06 |
| PICT-001 | createNewContract | U-CON-01 |
| PICT-002 | getter de contract | U-CON-02 |
| PICT-003 | updateContract | U-CON-03 |
| PICT-004 | addLineItem (contract) | U-CLI-01 |
| PICT-005 | deleteContract | U-CON-04 |
| PIACT-001 | createActivity (1 link) | U-ACT-01 |
| PIACT-002 | createActivity (N links) | U-ACT-01 |
| PIACT-003 | getter de activity | U-ACT-02 |
| PIACT-004 | updateActivity | U-ACT-02 |
| PIACT-005 | updateActivity (status) | U-ACT-02 |
| PIACT-006 | getActivitiesByEntity | U-ACT-02 |
| PIACT-007 | deleteActivity | U-ACT-02 |
| PIAL-001 | writeAuditLog (created) | U-AUD-01 |
| PIAL-002 | writeAuditLog + diffObjects (updated) | U-AUD-01, U-AUD-02 |
| PIAL-003 | getAuditLogByEntity / getAuditLogAdmin | U-AUD-03 |
| PISD-001 | deleteX (todas) | transversal |
| PISD-002 | getX (filtro) | transversal |
| PISD-003 | restoreX (todas) | transversal |

## 6.2 Trazabilidad inversa (cobertura de Server Actions)

| Server Action | Casos de integración que la cubren |
|---|---|
| createAccount | PIAC-001 |
| getAccountById | PIAC-002 |
| updateAccount | PIAC-003 |
| deleteAccount | PIAC-004 |
| restoreAccount | PIAC-005 |
| watchAccount, unwatchAccount | PIAC-006 |
| getAccounts | PIAC-007, PISD-002 |
| createContact | PICO-001 |
| updateContact | PICO-003 |
| deleteContact | PICO-004 |
| getter de contactos | PICO-002, PICO-005 |
| createLead | PILE-001 |
| updateLead | PILE-003 |
| deleteLead | PILE-004 |
| conversión de lead | PILE-005 |
| getLeads | PILE-006 |
| createOpportunity | PIOP-001 |
| updateOpportunity | PIOP-003, PIOP-004, PIOP-005, PIOP-006 |
| deleteOpportunity | PISD-001, PISD-002 |
| getter de opportunities | PIOP-002 |
| createNewContract | PICT-001 |
| updateContract | PICT-003 |
| deleteContract | PICT-005 |
| addLineItem (contract) | PICT-004 |
| createActivity | PIACT-001, PIACT-002 |
| updateActivity | PIACT-004, PIACT-005 |
| deleteActivity | PIACT-007 |
| getActivitiesByEntity | PIACT-003, PIACT-006 |
| writeAuditLog | PIAL-001, PIAL-002 y todos los updates y deletes |
| diffObjects | PIAL-002 |
| getAuditLogByEntity | PIAL-003 |
| Acciones de restore | PISD-003 |

---

# 7. Análisis de riesgos

## 7.1 Matriz Probabilidad × Impacto

| ID | Riesgo | Probabilidad | Impacto | Severidad | Mitigación |
|---|---|---|---|---|---|
| R-01 | La cookie de Better Auth se invalida entre suites por expiración o reinicio del servidor. | 3 | 4 | 12 | setup.ts regenera la cookie en beforeAll. Los tests de larga duración aplican re-autenticación. |
| R-02 | Las migraciones de Prisma cambian entre ejecuciones y rompen los seeds y fixtures. | 2 | 5 | 10 | Bloquear la versión del schema en CI y taggear el commit del schema utilizado. |
| R-03 | Tests en paralelo (workers de Vitest) generan colisiones en datos compartidos, por ejemplo, mismo name de cuenta. | 4 | 3 | 12 | Usar sufijo aleatorio por suite (Date.now() + random) en nombres únicos. Configurar Vitest con pool forks y singleFork true para esta suite. |
| R-04 | Las Server Actions invocan revalidatePath, que modifica la caché de Next.js, pero al no haber petición HTTP real el efecto no es observable. | 5 | 1 | 5 | Documentar que la verificación de revalidatePath se realiza con spy o mock, no con efecto observable. |
| R-05 | Las Server Actions usan next/headers, que solo funciona dentro del contexto de Next. Mockearlo en Vitest requiere cuidado. | 4 | 3 | 12 | El helper helpers/auth.ts envuelve la creación del contexto de headers de manera uniforme. |
| R-06 | La base de datos real expone problemas de rendimiento no visibles con mocks, como transacciones lentas o locks. | 3 | 3 | 9 | Documentar la latencia en observaciones, no como falla. |
| R-07 | Los jobs de Inngest (crm/account.saved y otros) disparan embeddings que pueden tardar minutos y modificar la base de datos durante el test. | 4 | 4 | 16 | Stub de inngest.send que registra la llamada pero no envía el evento real. |
| R-08 | El plugin testUtils de Better Auth solo está activo cuando NODE_ENV es distinto de production. Si accidentalmente la suite corre con NODE_ENV=production, los tests de Auth fallan todos. | 2 | 5 | 10 | vitest.integration.config.js fuerza NODE_ENV=test y verifica la presencia del plugin. |
| R-09 | prisma db seed puede no existir o no crear el usuario admin con userStatus=ACTIVE. | 3 | 4 | 12 | setup.ts valida la presencia del admin y, si falta, lo crea mediante endpoint admin de Better Auth o directo en base de datos. |
| R-10 | El comando curl documentado puede divergir de la invocación real de Vitest si el formato del wire format de Next.js cambia. | 3 | 2 | 6 | Marcar los curls como referencia y validarlos periódicamente contra el bundle compilado. |
| R-11 | Los tests que importan Server Actions ejecutan revalidatePath con paths hardcodeados que pueden no existir en esta versión. | 2 | 2 | 4 | Usar vi.fn() para reemplazar revalidatePath en setup.ts cuando se importe la acción directamente. |

Severidad total: 12 riesgos. Ninguno alcanza el rango crítico (≥20). Uno se clasifica como alto (R-07 con 16), nueve como medios (5 a 12) y uno como bajo (R-11 con 4).

---

# 8. Criterios de finalización

La suite se considera completa cuando se cumplen las siguientes condiciones:

- Cobertura: los 46 casos planeados están escritos y se ejecutan al menos una vez.
- Tasa de éxito mínima: igual o superior al 90% de casos en estado Pasa en la primera ejecución.
- Casos críticos sin fallas: los 5 casos marcados como críticos (PIA-002, PIAC-001, PILE-005, PIACT-002 y PIAL-002) deben pasar siempre.
- Cero defectos críticos abiertos: cualquier defecto que rompa una Server Action (HTTP 500, fallo de transacción o pérdida de datos) debe estar corregido antes de cerrar la suite.
- CI verde: el comando pnpm test:integration se ejecuta en GitHub Actions en cada PR con la base de datos real levantada mediante Docker Compose.
- Reporte de defectos generado: si la tasa de éxito es inferior al 100%, se genera un Informe-de-Ejecución-de-Pruebas-de-Integración.md y, si hay defectos, un Informe-de-Errores-de-Integración.md siguiendo el mismo formato de los informes de unitarias y funcionales.
