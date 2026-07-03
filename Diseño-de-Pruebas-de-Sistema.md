# Diseño de Pruebas de Sistema

> **Equipo:** Pseudoxyops perpulchra
> **Proyecto:** NextCRM · CRM open-source sobre Next.js 16 / React 19 / TypeScript / Prisma 7 / PostgreSQL

---

## Índice

- [1. Introducción](#1-introducción)
- [2. Referencias](#2-referencias)
- [3. Configuración del entorno](#3-configuración-del-entorno)
- [4. Estrategia de pruebas](#4-estrategia-de-pruebas)
- [5. Catálogo de pruebas](#5-catálogo-de-pruebas)
  - [5.2 Auth](#52-auth-pes-auth)
  - [5.3 Accounts](#53-accounts-pes-acc)
  - [5.4 Contacts](#54-contacts-pes-con)
  - [5.5 Leads](#55-leads-pes-lea)
  - [5.6 Opportunities](#56-opportunities-pes-opp)
  - [5.7 Contracts](#57-contracts-pes-ctr)
  - [5.8 Products](#58-products-pes-prd)
  - [5.9 Targets](#59-targets-pes-tgt)
  - [5.10 Target Lists](#510-target-lists-pes-tgl)
  - [5.11 Tasks](#511-tasks-pes-tsk)
  - [5.12 Activities](#512-activities-pes-act)
  - [5.13 Account-Products](#513-account-products-pes-acp)
  - [5.14 Audit Log](#514-audit-log-pes-aud)
  - [5.15 Control de acceso](#515-control-de-acceso-pes-perm)
  - [5.16 Ciclo de venta completo](#516-ciclo-de-venta-completo-pes-full)
- [6. Matriz de trazabilidad](#6-matriz-de-trazabilidad)
- [7. Análisis de riesgos](#7-análisis-de-riesgos)
- [8. Criterios de finalización](#8-criterios-de-finalización)

---

# 1. Introducción

## 1.1 Propósito

Definir y documentar el conjunto de pruebas de sistema (E2E) que validan el comportamiento completo del CRM básico de NextCRM desde la perspectiva del usuario, ejecutando flujos de principio a fin en un navegador real (Chromium vía Playwright) contra la aplicación desplegada. A diferencia de las pruebas unitarias e integración, estas pruebas no mockean ninguna capa interna del sistema; únicamente se stubean los sistemas externos no controlables.

## 1.2 Alcance y limitaciones

### 1.2.1 Alcance

El presente diseño cubre los siguientes módulos y operaciones del CRM:

- Auth: login con OTP, persistencia de sesión, cierre de sesión.
- Accounts: creación, consulta, edición, eliminación lógica, búsqueda y validaciones de formulario.
- Contacts: creación vinculada a cuenta, edición, eliminación lógica y validaciones.
- Leads: creación, edición, eliminación lógica y validaciones.
- Opportunities: creación, edición, eliminación lógica, cambio de etapa y validaciones.
- Contracts: creación, edición, eliminación lógica y validaciones.
- Products: creación, edición, eliminación lógica y validaciones.
- Targets: creación, edición, eliminación lógica y validaciones.
- Target Lists: creación, eliminación y validaciones.
- Tasks: creación desde entidad padre, eliminación y validaciones.
- Activities: creación desde detalle de entidad, verificación en feed y validaciones.
- Account-Products: asignación de producto a cuenta, eliminación y validaciones.
- Audit Log: verificación de entradas tras crear y modificar entidades.
- Control de acceso: permisos por rol (admin, manager, user).
- Ciclo de venta completo: flujo entre múltiples entidades.

### 1.2.2 Limitaciones

- Pruebas unitarias y de integración, cubiertas en documentos separados.
- Pruebas de carga, estrés o rendimiento.
- Pruebas de accesibilidad, responsive o multi-navegador.
- Pruebas de seguridad ofensiva.
- Módulos no CRM: Invoices, Projects, Documents, Email, Campaigns, Reports, MCP server, Inngest, búsqueda semántica y enriquecimiento con IA.

## 1.3 Referencias

1. ISO/IEC/IEEE 29119 — Estándar internacional para pruebas de software.
2. Plan de Pruebas de Sistema — NextCRM.
3. Diseño de Pruebas de Integración — NextCRM.
4. Diseño de Casos de Prueba Funcionales — NextCRM.
5. Repositorio NextCRM (fork): `https://github.com/ynoacamino/nextcrm-app`.
6. Código fuente de pruebas E2E: `tests/e2e/`.
7. Configuración de Playwright: `playwright.config.ts`.
8. Documentación de Playwright: `https://playwright.dev`.

## 1.4 Sistema CRM

NextCRM es un CRM open-source full-stack construido con Next.js 16, React 19, TypeScript, Prisma ORM 7 sobre PostgreSQL 17. La autenticación se realiza mediante Better Auth con email OTP passwordless.

Las pruebas de sistema se ejecutan contra la aplicación completa desplegada en `http://localhost:3001`, con base de datos real y autenticación real. No se mockea ninguna capa interna.

## 1.5 Glosario de convención de identificadores

Todos los casos de sistema se identifican con un código PES-<MOD>-NNN:

| Prefijo | Módulo |
|---|---|
| PES-AUTH-NNN | Auth |
| PES-ACC-NNN | Accounts |
| PES-CON-NNN | Contacts |
| PES-LEA-NNN | Leads |
| PES-OPP-NNN | Opportunities |
| PES-CTR-NNN | Contracts |
| PES-PRD-NNN | Products |
| PES-TGT-NNN | Targets |
| PES-TGL-NNN | Target Lists |
| PES-TSK-NNN | Tasks |
| PES-ACT-NNN | Activities |
| PES-ACP-NNN | Account-Products |
| PES-AUD-NNN | Audit Log |
| PES-PERM-NNN | Control de acceso |
| PES-FULL-NNN | Ciclo de venta completo |

---

# 2. Referencias

1. Estándares de Ingeniería de Software y Pruebas
   - ISO/IEC/IEEE 29119: estándar internacional para pruebas de software.

2. Documentación del Proyecto NextCRM
   - Plan de Pruebas de Sistema: documento de gestión de la fase de sistema con estrategia E2E.
   - Diseño de Pruebas de Integración: 140 casos de integración con BD real y Server Actions.
   - Diseño de Casos de Prueba Funcionales: 26 funcionalidades y 134 casos de catálogo.
   - Diseño de Casos de Prueba Unitarios: unidades, técnicas de caja negra/caja blanca y mocking.

3. Documentación técnica externa
   - Playwright: framework de pruebas E2E con navegador real.
   - Better Auth: framework de autenticación con email OTP.
   - Prisma ORM: cliente y migraciones para PostgreSQL.

---

# 3. Configuración del entorno

## 3.1 Stack técnico

| Componente | Versión | Propósito |
|---|---|---|
| Playwright | `@playwright/test` | Framework de pruebas E2E |
| Chromium | Última estable | Navegador de pruebas |
| Node.js | ≥ 22.12.0 | Runtime |
| pnpm | Última estable | Gestor de paquetes |
| Next.js | 16.2.6 | Framework de la aplicación |
| PostgreSQL | 17 | Base de datos real |
| Better Auth | 1.6.2 | Autenticación |
| TypeScript | 5.9.3 | Tipado estático |

## 3.2 Arquitectura de pruebas

La suite E2E utiliza el patrón Page Object Model con la siguiente jerarquía:

- `BaseListPage`: operaciones comunes de listados (buscar, filtrar, click en fila, menú de acciones, borrado).
- `BaseFormPage`: operaciones comunes de formularios (guardar, validar errores).
- `BaseDetailPage`: operaciones comunes de detalle (nombre, menú, tabs, edición).
- Page Objects por entidad: `AccountListPage`, `AccountFormPage`, `AccountDetailPage`, etc.

## 3.3 Flows y Factories

- Flows: funciones reutilizables que ejecutan operaciones completas (ej: `createAccount`, `createLead`, `createOpportunity`). internally navegan al formulario, llenan datos y guardan.
- Factories: generadores de datos únicos con valores realistas (ej: `AccountFactory`, `LeadFactory`). Usan `unique()` para evitar colisiones entre tests.

## 3.4 Fixtures y autenticación

- `auth.setup.ts`: ejecuta login una vez vía API OTP y guarda el storage state en `tests/e2e/.auth/user.json`.
- `fixtures/auth.ts`: fixture `adminPage` que inyecta sesión autenticada.
- `fixtures/crm.ts`: fixtures que crean entidades CRM predefinidas (`account`, `contact`, `lead`, etc.).
- `fixtures/roles.ts`: fixtures para tests de permisos con sesiones de admin, manager y user.

## 3.5 Prerrequisitos

- La aplicación debe estar desplegada y accesible en `http://localhost:3001`.
- La base de datos PostgreSQL debe estar sincronizada con el esquema de Prisma.
- Debe existir un usuario admin válido (`admin@example.com`) para el flujo de OTP.
- Playwright debe estar instalado (`npx playwright install chromium`).

---

# 4. Estrategia de pruebas

## 4.1 Enfoque

Se adopta un enfoque ascendente (bottom-up):

1. Nivel 1: CRUD básico de cada entidad en navegador.
2. Nivel 2: Validaciones de formulario y borrado lógico.
3. Nivel 3: Capas transversales (auditoría, actividades, permisos).
4. Nivel 4: Flujos entre módulos (ciclo de venta completo).

## 4.2 Estrategia de mocking

| Dependencia | Mockeada | Razón |
|---|---|---|
| Base de datos | No | Se valida persistencia real |
| Server Actions | No | Se invocan a través de la UI |
| Autenticación Better Auth | No | Flujo real de OTP |
| revalidatePath | No | Se ejecuta; su efecto se verifica en la UI |
| Proveedor de email OTP | Sí (stub) | No se envían correos reales |
| Servicios de IA (E2B, Firecrawl) | Sí | Externos no controlables |
| MCP | Sí | Externo no controlable |
| Inngest | Sí (stub) | Evita jobs asíncronos |

## 4.3 Criterios de aprobación

Pasa:
- La operación CRUD se completa exitosamente en la UI.
- Los datos se persisten correctamente y son visibles en listados o detalle.
- La validación de formulario rechaza entradas inválidas con el mensaje esperado.
- El borrado lógico excluye el registro de listados activos.
- La auditoría registra la entrada correspondiente.
- Los permisos por rol se respetan (admin, manager, user).

No pasa:
- La UI muestra un error no controlado (500, exception).
- Los datos no se persisten o se pierden tras navegación.
- La validación no rechaza entradas que deberían ser rechazadas.
- El borrado lógico no excluye el registro de listados.
- Un rol no autorizado puede realizar operaciones restringidas.

## 4.4 Módulos seleccionados y conteo de casos

| Módulo | Prefijo | Casos |
|---|---|---|
| Auth | PES-AUTH | 4 |
| Accounts | PES-ACC | 14 |
| Contacts | PES-CON | 9 |
| Leads | PES-LEA | 9 |
| Opportunities | PES-OPP | 9 |
| Contracts | PES-CTR | 8 |
| Products | PES-PRD | 7 |
| Targets | PES-TGT | 5 |
| Target Lists | PES-TGL | 3 |
| Tasks | PES-TSK | 5 |
| Activities | PES-ACT | 5 |
| Account-Products | PES-ACP | 5 |
| Audit Log | PES-AUD | 3 |
| Control de acceso | PES-PERM | 8 |
| Ciclo de venta completo | PES-FULL | 2 |
| **Total** | | **96** |

---

# 5. Catálogo de pruebas

## 5.1 Resumen general

El presente diseño contempla 96 casos de prueba de sistema distribuidos en quince módulos. Los módulos transversales de Audit Log y Control de acceso verifican el comportamiento correcto a través de todas las entidades.

---

## 5.2 Auth (PES-AUTH)

La autenticación se realiza mediante Better Auth con email OTP. Los casos validan login exitoso, rechazo de credenciales inválidas, persistencia de sesión y cierre de sesión.

- PES-AUTH-001 Login exitoso con OTP válido.
  - Precondiciones: usuario admin registrado en la BD de pruebas.
  - Pasos: navegar a `/sign-in`, ingresar email, solicitar OTP, capturar OTP vía API de test, ingresarlo.
  - Resultado esperado: redirección a `/en/crm/accounts`, sesión activa visible.

- PES-AUTH-002 Rechazo de OTP inválido.
  - Precondiciones: usuario admin registrado.
  - Pasos: navegar a `/sign-in`, ingresar email, solicitar OTP, ingresar código incorrecto.
  - Resultado esperado: mensaje de error, sin redirección.

- PES-AUTH-003 Persistencia de sesión en páginas protegidas.
  - Precondiciones: sesión autenticada via storage state.
  - Pasos: navegar a `/en/crm/accounts`, `/en/crm/contacts`, `/en/crm/leads`.
  - Resultado esperado: todas las páginas cargan sin redirigir a login.

- PES-AUTH-004 Cierre de sesión.
  - Precondiciones: sesión autenticada.
  - Pasos: cerrar sesión, intentar navegar a `/en/crm/accounts`.
  - Resultado esperado: redirección a `/sign-in`.

---

## 5.3 Accounts (PES-ACC)

Cubre el ciclo de vida completo de una cuenta en la UI: creación, edición, eliminación, búsqueda y validaciones de formulario.

- PES-ACC-001 Crear cuenta con todos los campos y verificar status Active.
  - Precondiciones: sesión de admin autenticada.
  - Pasos: navegar a lista de cuentas, hacer click en "Add new account", llenar name, email, website, phone, description, annual_revenue, billing_street, billing_city, billing_country. Guardar.
  - Resultado esperado: cuenta creada, visible en listado, status "Active" en detalle.

- PES-ACC-002 Editar cuenta existente y verificar cambio.
  - Precondiciones: cuenta creada previamente.
  - Pasos: abrir detalle de la cuenta, click en editar, modificar name, guardar.
  - Resultado esperado: nombre actualizado visible en detalle.

- PES-ACC-003 Eliminar cuenta y verificar desaparición de lista.
  - Precondiciones: cuenta creada previamente.
  - Pasos: en listado, abrir menú de la cuenta, click en Delete, confirmar.
  - Resultado esperado: cuenta ya no visible en listado.

- PES-ACC-004 Borrado lógico: cuenta eliminada no aparece en lista activa ni en búsquedas.
  - Precondiciones: cuenta creada y eliminada.
  - Pasos: recargar listado, buscar por nombre de la cuenta eliminada.
  - Resultado esperado: cuenta no visible en listado ni en resultados de búsqueda.

- PES-ACC-005 Rechazar name vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario de nueva cuenta, dejar name vacío, intentar guardar.
  - Resultado esperado: mensaje de error indicando name requerido.

- PES-ACC-006 Rechazar email con formato inválido.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name válido y email "invalido", guardar.
  - Resultado esperado: mensaje de error indicando email inválido.

- PES-ACC-007 Rechazar website con formato inválido.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name válido y website "no-es-url", guardar.
  - Resultado esperado: mensaje de error indicando URL inválida.

- PES-ACC-008 Rechazar name mayor a 100 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name de 101 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando límite de 100 caracteres.

- PES-ACC-009 Rechazar office_phone mayor a 50 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name válido y phone de 51 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando límite de 50 caracteres.

- PES-ACC-010 Rechazar description mayor a 1000 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name válido y description de 1001 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando límite de 1000 caracteres.

- PES-ACC-011 Verificar cuenta en listado tras creación.
  - Precondiciones: cuenta creada con nombre único.
  - Pasos: navegar a lista de cuentas.
  - Resultado esperado: cuenta visible en la tabla.

- PES-ACC-012 Verificar detalle de cuenta muestra campos correctos.
  - Precondiciones: cuenta creada con todos los campos.
  - Pasos: hacer click en la cuenta desde el listado.
  - Resultado esperado: name, email, website, phone, description visibles en detalle.

- PES-ACC-013 Búsqueda de cuentas por nombre.
  - Precondiciones: cuenta creada con nombre único.
  - Pasos: en listado, ingresar nombre en el campo de búsqueda y presionar Enter.
  - Resultado esperado: solo la cuenta coincidente aparece en resultados.

- PES-ACC-014 Búsqueda de cuenta inexistente retorna lista vacía.
  - Precondiciones: sesión de admin.
  - Pasos: en listado, buscar "NombreQueNoExiste12345".
  - Resultado esperado: no se muestran resultados.

---

## 5.4 Contacts (PES-CON)

Cubre la gestión de contactos asociados a cuentas, incluyendo creación, edición, eliminación y validaciones.

- PES-CON-001 Crear contacto vinculado a cuenta y verificar vínculo.
  - Precondiciones: cuenta existente.
  - Pasos: crear contacto con assigned_account apuntando a la cuenta existente.
  - Resultado esperado: contacto creado, en detalle se muestra el vínculo con la cuenta.

- PES-CON-002 Editar contacto existente.
  - Precondiciones: contacto creado.
  - Pasos: abrir detalle, editar, modificar last_name, guardar.
  - Resultado esperado: last_name actualizado visible.

- PES-CON-003 Eliminar contacto desde listado.
  - Precondiciones: contacto creado.
  - Pasos: en listado, abrir menú, Delete, confirmar.
  - Resultado esperado: contacto no visible en listado.

- PES-CON-004 Borrado lógico: contacto eliminado no aparece en lista activa.
  - Precondiciones: contacto creado y eliminado.
  - Pasos: recargar listado.
  - Resultado esperado: contacto no visible.

- PES-CON-005 Rechazar last_name vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario de contacto, ingresar last_name vacío, guardar.
  - Resultado esperado: mensaje de error indicando last_name requerido.

- PES-CON-006 Rechazar email con formato inválido.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar last_name válido y email "invalido", guardar.
  - Resultado esperado: mensaje de error indicando email inválido.

- PES-CON-007 Verificar contacto en listado tras creación.
  - Precondiciones: contacto creado con nombre único.
  - Pasos: navegar a lista de contactos.
  - Resultado esperado: contacto visible en la tabla.

- PES-CON-008 Verificar vínculo contacto-cuenta en detalle.
  - Precondiciones: contacto vinculado a una cuenta.
  - Pasos: abrir detalle del contacto.
  - Resultado esperado: nombre de la cuenta asociada visible en el detalle.

- PES-CON-009 Búsqueda de contactos por nombre.
  - Precondiciones: contacto creado con last_name único.
  - Pasos: en listado, ingresar last_name en el campo de búsqueda y presionar Enter.
  - Resultado esperado: solo el contacto coincidente aparece en resultados.

---

## 5.5 Leads (PES-LEA)

Cubre la gestión de leads: creación, edición, eliminación y validaciones.

- PES-LEA-001 Crear lead con datos válidos.
  - Precondiciones: sesión de admin.
  - Pasos: navegar a leads, crear lead con last_name, email y company.
  - Resultado esperado: lead creado y visible en listado.

- PES-LEA-002 Editar lead existente.
  - Precondiciones: lead creado.
  - Pasos: abrir detalle, editar, modificar last_name, guardar.
  - Resultado esperado: last_name actualizado visible.

- PES-LEA-003 Eliminar lead y verificar desaparición.
  - Precondiciones: lead creado.
  - Pasos: en listado, menú, Delete, confirmar.
  - Resultado esperado: lead no visible en listado.

- PES-LEA-004 Borrado lógico: lead eliminado no aparece en lista activa.
  - Precondiciones: lead creado y eliminado.
  - Pasos: recargar listado.
  - Resultado esperado: lead no visible.

- PES-LEA-005 Rechazar last_name vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario de lead, ingresar last_name vacío, guardar.
  - Resultado esperado: mensaje de error indicando last_name requerido.

- PES-LEA-006 Rechazar last_name mayor a 30 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar last_name de 31 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando límite de 30 caracteres.

- PES-LEA-007 Rechazar email con formato inválido.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar last_name válido y email "invalido", guardar.
  - Resultado esperado: mensaje de error indicando email inválido.

- PES-LEA-008 Rechazar phone mayor a 15 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar last_name válido y phone de 16 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando límite de 15 caracteres.

- PES-LEA-009 Verificar lead en listado tras creación.
  - Precondiciones: lead creado con last_name único.
  - Pasos: navegar a lista de leads.
  - Resultado esperado: lead visible en la tabla con los datos correctos.

---

## 5.6 Opportunities (PES-OPP)

Cubre la gestión de oportunidades: creación, edición, eliminación, cambio de etapa y validaciones.

- PES-OPP-001 Crear oportunidad con datos válidos.
  - Precondiciones: sesión de admin.
  - Pasos: navegar a oportunidades, crear con name, budget, currency y close_date.
  - Resultado esperado: oportunidad creada y visible en listado.

- PES-OPP-002 Editar oportunidad existente.
  - Precondiciones: oportunidad creada.
  - Pasos: abrir detalle, editar, modificar name, guardar.
  - Resultado esperado: name actualizado visible.

- PES-OPP-003 Eliminar oportunidad y verificar desaparición.
  - Precondiciones: oportunidad creada.
  - Pasos: en listado, menú, Delete, confirmar.
  - Resultado esperado: oportunidad no visible en listado.

- PES-OPP-004 Borrado lógico: oportunidad eliminada no aparece en lista activa.
  - Precondiciones: oportunidad creada y eliminada.
  - Pasos: recargar listado.
  - Resultado esperado: oportunidad no visible.

- PES-OPP-005 Rechazar name vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, dejar name vacío, guardar.
  - Resultado esperado: mensaje de error indicando name requerido.

- PES-OPP-006 Rechazar close_date vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name válido y close_date vacío, guardar.
  - Resultado esperado: mensaje de error indicando close_date requerido.

- PES-OPP-007 Verificar oportunidad en listado tras creación.
  - Precondiciones: oportunidad creada con nombre único.
  - Pasos: navegar a lista de oportunidades.
  - Resultado esperado: oportunidad visible en la tabla.

- PES-OPP-008 Verificar detalle de oportunidad muestra campos correctos.
  - Precondiciones: oportunidad creada con todos los campos.
  - Pasos: hacer click en la oportunidad desde el listado.
  - Resultado esperado: name, budget, currency, close_date visibles en detalle.

- PES-OPP-009 Cambio de etapa de oportunidad.
  - Precondiciones: oportunidad creada en etapa inicial.
  - Pasos: en detalle de la oportunidad, cambiar la etapa de ventas.
  - Resultado esperado: etapa actualizada visible en el detalle.

---

## 5.7 Contracts (PES-CTR)

Cubre la gestión de contratos: creación, edición, eliminación y validaciones.

- PES-CTR-001 Crear contrato con datos válidos.
  - Precondiciones: sesión de admin.
  - Pasos: navegar a contratos, crear con title, value y currency.
  - Resultado esperado: contrato creado y visible en listado.

- PES-CTR-002 Editar contrato existente.
  - Precondiciones: contrato creado.
  - Pasos: abrir menú desde listado, Update, modificar title, guardar.
  - Resultado esperado: title actualizado visible.

- PES-CTR-003 Eliminar contrato y verificar desaparición.
  - Precondiciones: contrato creado.
  - Pasos: en listado, menú, Delete, confirmar.
  - Resultado esperado: contrato no visible en listado.

- PES-CTR-004 Borrado lógico: contrato eliminado no aparece en lista activa.
  - Precondiciones: contrato creado y eliminado.
  - Pasos: recargar listado, buscar por título.
  - Resultado esperado: contrato no visible.

- PES-CTR-005 Rechazar title con menos de 3 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar title de 2 caracteres y currency, guardar.
  - Resultado esperado: mensaje de error indicando mínimo 3 caracteres.

- PES-CTR-006 Rechazar title mayor a 255 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar title de 256 caracteres y currency, guardar.
  - Resultado esperado: mensaje de error indicando límite de 255 caracteres.

- PES-CTR-007 Rechazar value vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar title válido, value vacío y currency, guardar.
  - Resultado esperado: mensaje de error indicando value requerido.

- PES-CTR-008 Rechazar description mayor a 255 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar title válido, currency y description de 256 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando límite de 255 caracteres.

---

## 5.8 Products (PES-PRD)

Cubre la gestión de productos: creación, edición, eliminación y validaciones.

- PES-PRD-001 Crear producto con datos válidos.
  - Precondiciones: sesión de admin.
  - Pasos: navegar a productos, crear con name, sku, unit_price, currency y type.
  - Resultado esperado: producto creado y visible en listado.

- PES-PRD-002 Editar producto existente.
  - Precondiciones: producto creado.
  - Pasos: abrir menú, Update, modificar name, guardar.
  - Resultado esperado: name actualizado visible.

- PES-PRD-003 Eliminar producto y verificar desaparición.
  - Precondiciones: producto creado.
  - Pasos: en listado, menú, Delete, confirmar.
  - Resultado esperado: producto no visible en listado.

- PES-PRD-004 Rechazar name vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, dejar name vacío, guardar.
  - Resultado esperado: mensaje de error indicando name requerido.

- PES-PRD-005 Rechazar SKU mayor a 100 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name válido, sku de 101 caracteres y unit_price, guardar.
  - Resultado esperado: mensaje de error indicando límite de 100 caracteres.

- PES-PRD-006 Rechazar name mayor a 255 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name de 256 caracteres y unit_price, guardar.
  - Resultado esperado: mensaje de error indicando límite de 255 caracteres.

- PES-PRD-007 Borrado lógico: producto eliminado no aparece en lista activa.
  - Precondiciones: producto creado y eliminado.
  - Pasos: recargar listado de productos.
  - Resultado esperado: producto no visible en listado.

---

## 5.9 Targets (PES-TGT)

Cubre la gestión de targets: creación, edición, eliminación y validaciones.

- PES-TGT-001 Crear target con datos válidos.
  - Precondiciones: sesión de admin.
  - Pasos: navegar a targets, crear con last_name y company.
  - Resultado esperado: target creado y visible en listado.

- PES-TGT-002 Editar target existente.
  - Precondiciones: target creado.
  - Pasos: abrir menú, Update, modificar last_name, guardar.
  - Resultado esperado: last_name actualizado visible.

- PES-TGT-003 Eliminar target y verificar desaparición.
  - Precondiciones: target creado.
  - Pasos: en listado, buscar, menú, Delete, confirmar.
  - Resultado esperado: target no visible en listado.

- PES-TGT-004 Rechazar target sin last_name ni company.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, dejar last_name y company vacíos, guardar.
  - Resultado esperado: mensaje de error indicando last_name o company requerido.

- PES-TGT-005 Verificar target en listado tras creación.
  - Precondiciones: target creado con nombre único.
  - Pasos: navegar a lista de targets.
  - Resultado esperado: target visible en la tabla.

---

## 5.10 Target Lists (PES-TGL)

Cubre la creación y eliminación de listas de targets.

- PES-TGL-001 Crear lista de targets con nombre válido.
  - Precondiciones: sesión de admin.
  - Pasos: navegar a target lists, crear con name.
  - Resultado esperado: lista creada y visible en listado.

- PES-TGL-002 Eliminar lista de targets.
  - Precondiciones: lista creada.
  - Pasos: en listado, menú, Delete, confirmar.
  - Resultado esperado: lista no visible en listado.

- PES-TGL-003 Rechazar name vacío al crear lista.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, dejar name vacío, guardar.
  - Resultado esperado: mensaje de error indicando name requerido.

---

## 5.11 Tasks (PES-TSK)

Cubre la creación y eliminación de tareas CRM desde el detalle de una cuenta.

- PES-TSK-001 Crear tarea desde detalle de cuenta.
  - Precondiciones: cuenta existente, sesión de admin.
  - Pasos: abrir detalle de cuenta, click en "+" de Tasks, llenar title, content, priority y assignedTo, guardar.
  - Resultado esperado: tarea creada.

- PES-TSK-002 Eliminar tarea CRM.
  - Precondiciones: tarea existente en una cuenta.
  - Pasos: en detalle de cuenta, localizar tarea, eliminar.
  - Resultado esperado: tarea eliminada, ya no visible en la sección de Tasks.

- PES-TSK-003 Rechazar title con menos de 3 caracteres.
  - Precondiciones: cuenta existente, sesión de admin.
  - Pasos: abrir formulario de tarea, ingresar title de 2 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando mínimo 3 caracteres.

- PES-TSK-004 Rechazar content con menos de 3 caracteres.
  - Precondiciones: cuenta existente, sesión de admin.
  - Pasos: abrir formulario de tarea, ingresar content de 2 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando mínimo 3 caracteres.

- PES-TSK-005 Verificar tarea en sección de Tasks de la cuenta.
  - Precondiciones: tarea creada en una cuenta.
  - Pasos: abrir detalle de la cuenta, revisar sección de Tasks.
  - Resultado esperado: tarea visible con título y prioridad correctos.

---

## 5.12 Activities (PES-ACT)

Cubre la creación de actividades desde el detalle de una entidad y verificación en el feed.

- PES-ACT-001 Crear actividad desde detalle de cuenta.
  - Precondiciones: cuenta existente, sesión de admin.
  - Pasos: abrir detalle de cuenta, click en pestaña Activities, click en Log Activity, seleccionar type "call", ingresar title y date, guardar.
  - Resultado esperado: actividad creada y visible en el feed de Activities.

- PES-ACT-002 Verificar actividad en feed tras creación.
  - Precondiciones: actividad creada con título único.
  - Pasos: en detalle de cuenta, pestaña Activities.
  - Resultado esperado: actividad visible en el feed con el título correcto.

- PES-ACT-003 Eliminar actividad.
  - Precondiciones: actividad existente en una cuenta.
  - Pasos: en feed de Activities, localizar actividad, eliminar.
  - Resultado esperado: actividad eliminada, ya no visible en el feed.

- PES-ACT-004 Rechazar title vacío en actividad.
  - Precondiciones: cuenta existente, sesión de admin.
  - Pasos: abrir formulario de actividad, dejar title vacío, guardar.
  - Resultado esperado: mensaje de error indicando title requerido.

- PES-ACT-005 Verificar tipo de actividad en el feed.
  - Precondiciones: actividad de tipo "meeting" creada en una cuenta.
  - Pasos: en detalle de cuenta, pestaña Activities, revisar el feed.
  - Resultado esperado: actividad visible con el tipo "meeting" y el título correcto.

---

## 5.13 Account-Products (PES-ACP)

Cubre la asignación de productos a cuentas con validaciones de estado, cantidad y fechas.

- PES-ACP-001 Asignar producto activo a cuenta con datos válidos.
  - Precondiciones: producto ACTIVE existente, cuenta activa, sesión de admin.
  - Pasos: en detalle de cuenta, assign product, seleccionar producto, ingresar quantity 1 y fechas coherentes, guardar.
  - Resultado esperado: asignación creada, producto visible en la sección de productos de la cuenta.

- PES-ACP-002 Rechazar asignación con quantity 0.
  - Precondiciones: producto ACTIVE, cuenta activa, sesión de admin.
  - Pasos: intentar asignar producto con quantity 0.
  - Resultado esperado: mensaje de error indicando cantidad mínima 1.

- PES-ACP-003 Rechazar asignación duplicada del mismo producto.
  - Precondiciones: producto ya asignado activamente a la cuenta.
  - Pasos: intentar asignar el mismo producto nuevamente.
  - Resultado esperado: mensaje de error indicando producto ya asignado.

- PES-ACP-004 Rechazar asignación con end_date anterior a start_date.
  - Precondiciones: producto ACTIVE, cuenta activa, sesión de admin.
  - Pasos: asignar producto con start_date "2026-12-31" y end_date "2026-01-01".
  - Resultado esperado: mensaje de error indicando fechas incoherentes.

- PES-ACP-005 Cancelar asignación de producto.
  - Precondiciones: producto asignado activamente a la cuenta.
  - Pasos: en detalle de cuenta, localizar asignación, cancelar.
  - Resultado esperado: asignación en estado CANCELLED, ya no activa.

---

## 5.14 Audit Log (PES-AUD)

Verifica el registro de auditoría al crear y modificar entidades.

- PES-AUD-001 Verificar entrada de auditoría al crear cuenta.
  - Precondiciones: sesión de admin.
  - Pasos: crear cuenta con nombre único, navegar a Audit Log.
  - Resultado esperado: entrada visible con acción "created" y el nombre de la cuenta.

- PES-AUD-002 Verificar entrada de auditoría al editar cuenta.
  - Precondiciones: cuenta existente.
  - Pasos: editar la cuenta cambiando el name, navegar a Audit Log.
  - Resultado esperado: entrada visible con acción "updated" y los campos modificados.

- PES-AUD-003 Verificar diff de campos en auditoría.
  - Precondiciones: cuenta existente con name original.
  - Pasos: editar el name de la cuenta, abrir entrada de auditoría.
  - Resultado esperado: diff muestra el valor anterior y el nuevo valor del campo name.

---

## 5.15 Control de acceso (PES-PERM)

Verifica que los permisos por rol se respetan en la UI para operaciones críticas.

- PES-PERM-001 Admin puede restaurar cuenta eliminada.
  - Precondiciones: cuenta eliminada lógicamente, sesión de admin.
  - Pasos: en listado de cuentas eliminadas, hacer click en Restore.
  - Resultado esperado: cuenta restaurada, visible en listado activo.

- PES-PERM-002 User no puede restaurar cuenta eliminada.
  - Precondiciones: cuenta eliminada lógicamente, sesión de user.
  - Pasos: navegar al listado de cuentas.
  - Resultado esperado: botón de Restore no visible o deshabilitado.

- PES-PERM-003 Manager puede eliminar cuenta.
  - Precondiciones: cuenta activa, sesión de manager.
  - Pasos: en listado, abrir menú de la cuenta, click en Delete, confirmar.
  - Resultado esperado: cuenta eliminada lógicamente.

- PES-PERM-004 User no puede restaurar contacto eliminado.
  - Precondiciones: contacto eliminado, sesión de user.
  - Pasos: navegar al listado de contactos.
  - Resultado esperado: botón de Restore no visible.

- PES-PERM-005 User no puede restaurar lead eliminado.
  - Precondiciones: lead eliminado, sesión de user.
  - Pasos: navegar al listado de leads.
  - Resultado esperado: botón de Restore no visible.

- PES-PERM-006 User no puede restaurar contrato eliminado.
  - Precondiciones: contrato eliminado, sesión de user.
  - Pasos: navegar al listado de contratos.
  - Resultado esperado: botón de Restore no visible.

- PES-PERM-007 User no puede crear productos.
  - Precondiciones: sesión de user.
  - Pasos: navegar a productos.
  - Resultado esperado: botón de "New Product" no visible.

- PES-PERM-008 User no puede eliminar target list.
  - Precondiciones: target list existente, sesión de user.
  - Pasos: navegar a target lists, abrir menú de una lista.
  - Resultado esperado: opción de Delete no visible.

---

## 5.16 Ciclo de venta completo (PES-FULL)

Verifica flujos completos entre múltiples entidades del CRM.

- PES-FULL-001 Ciclo de vida completo de una oportunidad.
  - Precondiciones: sesión de admin.
  - Pasos: crear cuenta, crear contacto, crear producto, crear oportunidad, crear contrato. Verificar que todos los registros están relacionados y visibles en sus respectivos listados y detalles.
  - Resultado esperado: todas las entidades creadas, visibles y relacionadas correctamente.

- PES-FULL-002 Verificar navegación a reportes de ventas.
  - Precondiciones: datos del ciclo de venta creados.
  - Pasos: navegar a `/en/reports/sales`.
  - Resultado esperado: página de reportes carga correctamente con datos.

---

# 6. Matriz de trazabilidad

## 6.1 Trazabilidad E2E → Server Action → Caso de integración relacionado

| ID E2E | Server Action / Flujo | Caso de integración |
|---|---|---|
| PES-AUTH-001 | Auth OTP flow | PIA-006, PIA-007 |
| PES-AUTH-002 | Auth OTP flow | PIA-009 |
| PES-AUTH-003 | Auth session | PIA-012 |
| PES-AUTH-004 | Auth sign-out | PIA-019 |
| PES-ACC-001 | createAccount | PIAC-001, PIAC-002 |
| PES-ACC-002 | updateAccount | PIAC-008 |
| PES-ACC-003 | deleteAccount | PIAC-010 |
| PES-ACC-004 | getAccounts (soft delete) | PIAC-012, PIAC-021 |
| PES-ACC-005..010 | createAccount (validaciones) | PIAC-001 |
| PES-ACC-011 | getAccounts | PIAC-019, PIAC-020 |
| PES-ACC-013 | searchAccounts | PIAC-019 |
| PES-CON-001 | createContact | PICO-001, PICO-002 |
| PES-CON-002 | updateContact | PICO-008 |
| PES-CON-003 | deleteContact | PICO-010 |
| PES-CON-004 | getContacts (soft delete) | PICO-012 |
| PES-LEA-001 | createLead | PILE-001, PILE-002 |
| PES-LEA-002 | updateLead | PILE-008 |
| PES-LEA-003 | deleteLead | PILE-010 |
| PES-LEA-004 | getLeads (soft delete) | PILE-012 |
| PES-OPP-001 | createOpportunity | PIOP-001, PIOP-002 |
| PES-OPP-002 | updateOpportunity | PIOP-008 |
| PES-OPP-003 | deleteOpportunity | PIOP-010 (soft delete) |
| PES-CTR-001 | createNewContract | PICT-001 |
| PES-CTR-002 | updateContract | PICT-006 |
| PES-CTR-003 | deleteContract | PICT-011 |
| PES-PRD-001 | createProduct | — |
| PES-PRD-002 | updateProduct | — |
| PES-PRD-003 | deleteProduct | — |
| PES-TGT-001 | createTarget | — |
| PES-TGT-002 | updateTarget | — |
| PES-TGT-003 | deleteTarget | — |
| PES-TGL-001 | createTargetList | — |
| PES-TSK-001 | createTask | — |
| PES-ACT-001 | createActivity | PIACT-001, PIACT-002 |
| PES-ACP-001 | assignProduct | PIPR-004, PIPR-005 |
| PES-AUD-001 | createAccount → AuditLog | PIAL-001 |
| PES-AUD-002 | updateAccount → AuditLog | PIAL-002 |
| PES-PERM-001 | restoreAccount (admin) | PIAC-013 |
| PES-PERM-002 | restoreAccount (user) | PIAC-016 |
| PES-FULL-001 | Flujo completo | PILE-013..016 |

## 6.2 Trazabilidad E2E → Requisito funcional

| ID E2E | Requisito funcional |
|---|---|
| PES-ACC-001 | RF-ACC-01 |
| PES-ACC-002 | RF-ACC-02 |
| PES-ACC-003, PES-ACC-004 | RF-ACC-03 |
| PES-CON-001 | RF-CON-01 |
| PES-CON-002 | RF-CON-02 |
| PES-CON-003, PES-CON-004 | RF-CON-03 |
| PES-LEA-001 | RF-LEA-01 |
| PES-LEA-002 | RF-LEA-02 |
| PES-LEA-003, PES-LEA-004 | RF-LEA-03 |
| PES-OPP-001 | RF-OPP-01 |
| PES-OPP-002 | RF-OPP-02 |
| PES-CTR-001 | RF-CTR-01 |
| PES-CTR-002 | RF-CTR-02 |
| PES-PRD-001 | RF-PRO-01 |
| PES-PRD-002 | RF-PRO-02 |
| PES-TGT-001 | RF-TGT-01 |
| PES-TSK-001 | RF-TAS-01 |
| PES-ACT-001 | RF-ACT-01 |
| PES-ACP-001 | RF-ACP-01 |

---

# 7. Análisis de riesgos

## 7.1 Matriz Probabilidad × Impacto

| ID | Riesgo | Probabilidad | Impacto | Severidad | Mitigación |
|---|---|---|---|---|---|
| R-01 | Flaky tests por timing, animaciones o cargas lentas | 4 | 4 | 16 | Usar `waitFor` explícitos; `retries: 2` en CI; selectores semánticos (`getByRole`). |
| R-02 | Fragilidad ante cambios de UI: selectores, rutas o estructura | 4 | 4 | 16 | Page Objects centralizados; selectores semánticos; actualizar POM antes que tests. |
| R-03 | Lentitud de ejecución de la suite E2E | 4 | 3 | 12 | `fullyParallel: true`; separar suite rápida de completa; Chromium solo. |
| R-04 | Dependencia de la aplicación desplegada | 3 | 5 | 15 | Verificar salud del servidor; configurar `webServer` en local; `retries` en CI. |
| R-05 | Autenticación OTP como cuello de botella | 3 | 4 | 12 | Storage state reutilizado; minimizar re-autenticaciones; fallback manual. |
| R-06 | Datos de prueba contaminan la BD | 3 | 4 | 12 | `unique()` por test; limpieza post-test; BD efímera o aislamiento por usuario. |
| R-07 | Cobertura incompleta de journeys críticos | 3 | 4 | 12 | Priorizar flujos de mayor impacto; mapear journeys contra entidades. |
| R-08 | Oportunidades y Account-Products sin tests previos | 3 | 3 | 9 | Implementar en primera iteración; priorizar sobre entidades ya cubiertas. |
| R-09 | Curva de aprendizaje del equipo en Playwright | 3 | 3 | 9 | Sesión de inducción (sección 7.3 del plan); patrones compartidos. |
| R-10 | Expansión de alcance hacia módulos no CRM | 2 | 3 | 6 | Mantener alcance estricto en CRM básico. |

---

# 8. Criterios de finalización

La suite se considera completa cuando se cumplen las siguientes condiciones:

- Cobertura: los 96 casos implementados están escritos y se ejecutan al menos una vez.
- Tasa de éxito mínima: igual o superior al 90% de casos en estado Pasa en la primera ejecución.
- Casos críticos sin fallas: PES-AUTH-001, PES-ACC-001, PES-LEA-001, PES-OPP-001 y PES-FULL-001 deben pasar siempre.
- Cero defectos críticos abiertos: cualquier defecto que rompa una operación CRUD (error 500, pérdida de datos) debe estar corregido antes de cerrar la suite.
- CI verde: el comando de pruebas E2E se ejecuta en GitHub Actions en cada PR con la aplicación desplegada.
- Tasa de tests flaky inferior al 5%.
- Reporte de defectos generado si la tasa de éxito es inferior al 100%.
