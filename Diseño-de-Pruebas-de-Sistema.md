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
  - [5.2 Accounts](#53-accounts-pe-a)
  - [5.3 Contacts](#54-contacts-pe-c)
  - [5.4 Leads](#55-leads-pe-l)
  - [5.5 Opportunities](#56-opportunities-pe-o)
  - [5.6 Contracts](#57-contracts-pe-ct)
  - [5.7 Products](#58-products-pe-p)
  - [5.8 Targets](#59-targets-pe-tg)
  - [5.9 Target Lists](#510-target-lists-pe-tl)
  - [5.10 Tasks](#511-tasks-pe-t)
  - [5.11 Activities](#512-activities-pe-ac)
  - [5.12 Audit Log](#513-audit-log-pe-au)
  - [5.13 Control de acceso](#514-control-de-acceso-pe-r)
  - [5.14 Ciclo de venta completo](#515-ciclo-de-venta-completo-e2e-full)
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

- Accounts: creación, edición, eliminación lógica y validaciones de formulario.
- Contacts: creación vinculada a cuenta, edición, eliminación lógica y validaciones.
- Leads: creación, edición, eliminación lógica y validaciones.
- Opportunities: creación, edición, eliminación lógica y validaciones.
- Contracts: creación, edición, eliminación lógica y validaciones.
- Products: creación, eliminación lógica y validaciones.
- Targets: creación, edición, eliminación lógica y validaciones.
- Target Lists: creación y eliminación.
- Tasks: creación desde entidad padre y validaciones.
- Activities: creación desde detalle de entidad, verificación en feed y validaciones.
- Audit Log: verificación de entradas tras crear entidades.
- Control de acceso: permisos por rol (admin, manager, user).
- Ciclo de venta completo: flujos entre múltiples entidades.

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

Todos los casos de sistema se identifican con un código según el módulo al que pertenecen:

| Prefijo | Módulo |
|---|---|
| PE-A-NNN | Accounts |
| PE-C-NNN | Contacts |
| PE-L-NNN | Leads |
| PE-O-NNN | Opportunities |
| PE-CT-NNN | Contracts |
| PE-P-NNN | Products |
| PE-TG-NNN | Targets |
| PE-TL-NNN | Target Lists |
| PE-T-NNN | Tasks |
| PE-AC-NNN | Activities |
| PE-R-NNN | Control de acceso |
| PE-AU-NNN | Audit Log |
| E2E-FULL-NNN | Ciclo de venta completo |

---

# 2. Referencias

1. Estándares de Ingeniería de Software y Pruebas
   - ISO/IEC/IEEE 29119: estándar internacional para pruebas de software.

2. Documentación del Proyecto NextCRM
   - Plan de Pruebas de Sistema: documento de gestión de la fase de sistema con estrategia E2E.
   - Diseño de Pruebas de Integración: casos de integración con BD real y Server Actions.
   - Diseño de Casos de Prueba Funcionales: funcionalidades y casos de catálogo.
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

- Flows: funciones reutilizables que ejecutan operaciones completas (ej: `createAccount`, `createLead`, `createOpportunity`). Internamente navegan al formulario, llenan datos y guardan.
- Factories: generadores de datos únicos con valores realistas. Usan `unique()` para evitar colisiones entre tests.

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
| Accounts | PE-A | 9 |
| Contacts | PE-C | 5 |
| Leads | PE-L | 7 |
| Opportunities | PE-O | 5 |
| Contracts | PE-CT | 7 |
| Products | PE-P | 5 |
| Targets | PE-TG | 4 |
| Target Lists | PE-TL | 2 |
| Tasks | PE-T | 2 |
| Activities | PE-AC | 2 |
| Audit Log | PE-AU | 2 |
| Control de acceso | PE-R | 6 |
| Ciclo de venta completo | E2E-FULL | 15 |
| **Total** | | **64** |

---

# 5. Catálogo de pruebas

## 5.1 Resumen general

El presente diseño contempla 64 casos de prueba de sistema distribuidos en trece módulos. Los módulos transversales de Audit Log y Control de acceso verifican el comportamiento correcto a través de todas las entidades.

---

## 5.2 Accounts (PE-A)

Cubre el ciclo de vida completo de una cuenta en la UI: creación, edición, eliminación y validaciones de formulario.

- PE-A-001 Crear cuenta con todos los campos y verificar status Active.
  - Precondiciones: sesión de admin autenticada.
  - Pasos: navegar a lista de cuentas, hacer click en "Add new account", llenar name, email, website, phone, description, annual_revenue, billing_street, billing_city, billing_country. Guardar.
  - Resultado esperado: cuenta creada, visible en listado, status "Active" en detalle.

- PE-A-002 Editar cuenta existente y verificar cambio.
  - Precondiciones: cuenta creada previamente.
  - Pasos: abrir detalle de la cuenta, click en editar, modificar name, guardar.
  - Resultado esperado: nombre actualizado visible en detalle.

- PE-A-003 Eliminar cuenta y verificar desaparición de lista.
  - Precondiciones: cuenta creada previamente.
  - Pasos: en listado, abrir menú de la cuenta, click en Delete, confirmar.
  - Resultado esperado: cuenta ya no visible en listado.

- PE-A-004 Rechazar name vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario de nueva cuenta, dejar name vacío, intentar guardar.
  - Resultado esperado: mensaje de error indicando name requerido.

- PE-A-005 Rechazar email con formato inválido.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name válido y email "invalido", guardar.
  - Resultado esperado: mensaje de error indicando email inválido.

- PE-A-006 Rechazar website con formato inválido.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name válido y website "no-es-url", guardar.
  - Resultado esperado: mensaje de error indicando URL inválida.

- PE-A-007 Rechazar name mayor a 100 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name de 101 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando límite de 100 caracteres.

- PE-A-008 Rechazar office_phone mayor a 50 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name válido y phone de 51 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando límite de 50 caracteres.

- PE-A-009 Rechazar description mayor a 1000 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name válido y description de 1001 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando límite de 1000 caracteres.

---

## 5.3 Contacts (PE-C)

Cubre la gestión de contactos asociados a cuentas, incluyendo creación, edición, eliminación y validaciones.

- PE-C-001 Crear contacto vinculado a cuenta y verificar vínculo.
  - Precondiciones: cuenta existente.
  - Pasos: crear contacto con assigned_account apuntando a la cuenta existente.
  - Resultado esperado: contacto creado, en detalle se muestra el vínculo con la cuenta.

- PE-C-002 Editar contacto existente.
  - Precondiciones: contacto creado.
  - Pasos: abrir detalle, editar, modificar last_name, guardar.
  - Resultado esperado: last_name actualizado visible.

- PE-C-003 Eliminar contacto y verificar desaparición de lista.
  - Precondiciones: contacto creado.
  - Pasos: en listado, abrir menú, Delete, confirmar.
  - Resultado esperado: contacto no visible en listado.

- PE-C-004 Rechazar last_name vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario de contacto, ingresar last_name vacío, guardar.
  - Resultado esperado: mensaje de error indicando last_name requerido.

- PE-C-005 Rechazar email con formato inválido.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar last_name válido y email "invalido", guardar.
  - Resultado esperado: mensaje de error indicando email inválido.

---

## 5.4 Leads (PE-L)

Cubre la gestión de leads: creación, edición, eliminación y validaciones.

- PE-L-001 Crear lead con datos válidos.
  - Precondiciones: sesión de admin.
  - Pasos: navegar a leads, crear lead con last_name, email y company.
  - Resultado esperado: lead creado y visible en listado.

- PE-L-002 Editar lead existente.
  - Precondiciones: lead creado.
  - Pasos: abrir detalle, editar, modificar last_name, guardar.
  - Resultado esperado: last_name actualizado visible.

- PE-L-003 Eliminar lead y verificar desaparición.
  - Precondiciones: lead creado.
  - Pasos: en listado, menú, Delete, confirmar.
  - Resultado esperado: lead no visible en listado.

- PE-L-004 Rechazar last_name vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario de lead, ingresar last_name vacío, guardar.
  - Resultado esperado: mensaje de error indicando last_name requerido.

- PE-L-005 Rechazar last_name mayor a 30 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar last_name de 31 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando límite de 30 caracteres.

- PE-L-006 Rechazar email con formato inválido.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar last_name válido y email "invalido", guardar.
  - Resultado esperado: mensaje de error indicando email inválido.

- PE-L-007 Rechazar phone mayor a 15 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar last_name válido y phone de 16 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando límite de 15 caracteres.

---

## 5.5 Opportunities (PE-O)

Cubre la gestión de oportunidades: creación, edición, eliminación y validaciones.

- PE-O-001 Crear oportunidad con datos válidos.
  - Precondiciones: sesión de admin.
  - Pasos: navegar a oportunidades, crear con name, budget, currency y close_date.
  - Resultado esperado: oportunidad creada y visible en listado.

- PE-O-002 Editar oportunidad existente.
  - Precondiciones: oportunidad creada.
  - Pasos: abrir detalle, editar, modificar name, guardar.
  - Resultado esperado: name actualizado visible.

- PE-O-003 Eliminar oportunidad y verificar desaparición.
  - Precondiciones: oportunidad creada.
  - Pasos: en listado, menú, Delete, confirmar.
  - Resultado esperado: oportunidad no visible en listado.

- PE-O-004 Rechazar name vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, dejar name vacío, guardar.
  - Resultado esperado: mensaje de error indicando name requerido.

- PE-O-005 Rechazar close_date vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name válido y close_date vacío, guardar.
  - Resultado esperado: mensaje de error indicando close_date requerido.

---

## 5.6 Contracts (PE-CT)

Cubre la gestión de contratos: creación, edición, eliminación y validaciones.

- PE-CT-001 Crear contrato con datos válidos.
  - Precondiciones: sesión de admin.
  - Pasos: navegar a contratos, crear con title, value y currency.
  - Resultado esperado: contrato creado y visible en listado.

- PE-CT-002 Editar contrato existente.
  - Precondiciones: contrato creado.
  - Pasos: abrir menú desde listado, Update, modificar title, guardar.
  - Resultado esperado: title actualizado visible.

- PE-CT-003 Eliminar contrato y verificar desaparición.
  - Precondiciones: contrato creado.
  - Pasos: en listado, menú, Delete, confirmar.
  - Resultado esperado: contrato no visible en listado.

- PE-CT-004 Rechazar title con menos de 3 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar title de 2 caracteres y currency, guardar.
  - Resultado esperado: mensaje de error indicando mínimo 3 caracteres.

- PE-CT-005 Rechazar title mayor a 255 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar title de 256 caracteres y currency, guardar.
  - Resultado esperado: mensaje de error indicando límite de 255 caracteres.

- PE-CT-006 Rechazar value vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar title válido, value vacío y currency, guardar.
  - Resultado esperado: mensaje de error indicando value requerido.

- PE-CT-007 Rechazar description mayor a 255 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar title válido, currency y description de 256 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando límite de 255 caracteres.

---

## 5.7 Products (PE-P)

Cubre la gestión de productos: creación, eliminación y validaciones.

- PE-P-001 Crear producto con datos válidos.
  - Precondiciones: sesión de admin.
  - Pasos: navegar a productos, crear con name, sku, unit_price, currency y type.
  - Resultado esperado: producto creado y visible en listado.

- PE-P-002 Eliminar producto y verificar desaparición.
  - Precondiciones: producto creado.
  - Pasos: en listado, menú, Delete, confirmar.
  - Resultado esperado: producto no visible en listado.

- PE-P-003 Rechazar name vacío.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, dejar name vacío, guardar.
  - Resultado esperado: mensaje de error indicando name requerido.

- PE-P-004 Rechazar SKU mayor a 100 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name válido, sku de 101 caracteres y unit_price, guardar.
  - Resultado esperado: mensaje de error indicando límite de 100 caracteres.

- PE-P-005 Rechazar name mayor a 255 caracteres.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, ingresar name de 256 caracteres y unit_price, guardar.
  - Resultado esperado: mensaje de error indicando límite de 255 caracteres.

---

## 5.8 Targets (PE-TG)

Cubre la gestión de targets: creación, edición, eliminación y validaciones.

- PE-TG-001 Crear target con datos válidos.
  - Precondiciones: sesión de admin.
  - Pasos: navegar a targets, crear con last_name y company.
  - Resultado esperado: target creado y visible en listado.

- PE-TG-002 Editar target existente.
  - Precondiciones: target creado.
  - Pasos: abrir menú, Update, modificar last_name, guardar.
  - Resultado esperado: last_name actualizado visible.

- PE-TG-003 Eliminar target y verificar desaparición.
  - Precondiciones: target creado.
  - Pasos: en listado, buscar, menú, Delete, confirmar.
  - Resultado esperado: target no visible en listado.

- PE-TG-004 Rechazar target sin last_name ni company.
  - Precondiciones: sesión de admin.
  - Pasos: abrir formulario, dejar last_name y company vacíos, guardar.
  - Resultado esperado: mensaje de error indicando last_name o company requerido.

---

## 5.9 Target Lists (PE-TL)

Cubre la creación y eliminación de listas de targets.

- PE-TL-001 Crear lista de targets con nombre válido.
  - Precondiciones: sesión de admin.
  - Pasos: navegar a target lists, crear con name.
  - Resultado esperado: lista creada y visible en listado.

- PE-TL-002 Eliminar lista de targets y verificar desaparición.
  - Precondiciones: lista creada.
  - Pasos: en listado, menú, Delete, confirmar.
  - Resultado esperado: lista no visible en listado.

---

## 5.10 Tasks (PE-T)

Cubre la creación de tareas CRM desde el detalle de una cuenta y validaciones de formulario.

- PE-T-001 Crear tarea vinculada a cuenta.
  - Precondiciones: cuenta existente, sesión de admin.
  - Pasos: abrir detalle de cuenta, click en "+" de Tasks, llenar title, content, priority y assignedTo, guardar.
  - Resultado esperado: tarea creada.

- PE-T-002 Rechazar title con menos de 3 caracteres.
  - Precondiciones: cuenta existente, sesión de admin.
  - Pasos: abrir formulario de tarea, ingresar title de 2 caracteres, guardar.
  - Resultado esperado: mensaje de error indicando mínimo 3 caracteres.

---

## 5.11 Activities (PE-AC)

Cubre la creación de actividades desde el detalle de una entidad, verificación en el feed y validaciones.

- PE-AC-001 Crear actividad y verificar en feed.
  - Precondiciones: cuenta existente, sesión de admin.
  - Pasos: abrir detalle de cuenta, click en pestaña Activities, click en Log Activity, seleccionar type "call", ingresar title y date, guardar. Verificar en feed.
  - Resultado esperado: actividad creada y visible en el feed de Activities.

- PE-AC-002 Rechazar title vacío en actividad.
  - Precondiciones: cuenta existente, sesión de admin.
  - Pasos: abrir formulario de actividad, dejar title vacío, guardar.
  - Resultado esperado: mensaje de error indicando title requerido.

---

## 5.12 Audit Log (PE-AU)

Verifica el registro de auditoría al crear entidades.

- PE-AU-001 Ciclo completo crear — eliminar cuenta.
  - Precondiciones: sesión de admin.
  - Pasos: crear cuenta, eliminarla, verificar que desaparece del listado.
  - Resultado esperado: cuenta eliminada del listado activo.

- PE-AU-002 Verificar registro de auditoría al crear cuenta.
  - Precondiciones: sesión de admin.
  - Pasos: crear cuenta con nombre único, navegar a Audit Log.
  - Resultado esperado: entrada visible con acción "created" y el nombre de la cuenta.

---

## 5.13 Control de acceso (PE-R)

Verifica que los permisos por rol se respetan en la UI para operaciones críticas. Utiliza fixtures de roles (`fixtures/roles.ts`) con sesiones de admin, manager y user.

- PE-R-001 User no puede restaurar cuenta eliminada.
  - Precondiciones: sesión de user.
  - Pasos: navegar al listado de cuentas.
  - Resultado esperado: botón de Restore no visible.

- PE-R-002 User no puede restaurar contacto eliminado.
  - Precondiciones: sesión de user.
  - Pasos: navegar al listado de contactos.
  - Resultado esperado: botón de Restore no visible.

- PE-R-003 User no puede restaurar lead eliminado.
  - Precondiciones: sesión de user.
  - Pasos: navegar al listado de leads.
  - Resultado esperado: botón de Restore no visible.

- PE-R-004 User no puede restaurar contrato eliminado.
  - Precondiciones: sesión de user.
  - Pasos: navegar al listado de contratos.
  - Resultado esperado: botón de Restore no visible.

- PE-R-005 User no puede eliminar productos.
  - Precondiciones: sesión de user.
  - Pasos: navegar a productos.
  - Resultado esperado: botón de "New Product" no visible.

- PE-R-006 User no puede eliminar target list.
  - Precondiciones: sesión de user.
  - Pasos: navegar a target lists, abrir menú de una lista.
  - Resultado esperado: opción de Delete no visible.

---

## 5.14 Ciclo de venta completo (E2E-FULL)

Verifica flujos completos entre múltiples entidades del CRM. Cada test ejecuta un escenario end-to-end con `test.setTimeout(60_000)`.

- E2E-FULL-001 Ciclo de venta completo (Admin).
  - Precondiciones: sesión de admin.
  - Pasos: crear cuenta, contacto, producto, oportunidad, contrato. Verificar en reporte de ventas.
  - Resultado esperado: todas las entidades creadas, visibles y relacionadas correctamente.

- E2E-FULL-002 Conversión de Lead (Admin).
  - Precondiciones: sesión de admin.
  - Pasos: crear lead, simular conversión creando account + contact, agregar actividad.
  - Resultado esperado: lead convertido, cuenta y contacto creados, actividad registrada.

- E2E-FULL-003 Pipeline de ventas con producto (Manager).
  - Precondiciones: sesión de manager.
  - Pasos: manager crea producto, oportunidad, contrato. Admin verifica visibilidad.
  - Resultado esperado: entidades creadas por manager visibles para admin.

- E2E-FULL-004 Target List como campaña (Admin).
  - Precondiciones: sesión de admin.
  - Pasos: crear targets, target list, verificar ambos y simular conversión a account.
  - Resultado esperado: targets y lista creados, conversión exitosa.

- E2E-FULL-005 Actividades y tareas en Account.
  - Precondiciones: sesión de admin.
  - Pasos: crear account, agregar actividad y tarea, verificar en el feed.
  - Resultado esperado: actividad y tarea visibles en el feed de la cuenta.

- E2E-FULL-006 Borrado lógico y restauración (Admin).
  - Precondiciones: sesión de admin.
  - Pasos: crear account, eliminar, verificar en audit log y restaurar.
  - Resultado esperado: cuenta eliminada, entrada en auditoría, cuenta restaurada visible.

- E2E-FULL-007 Control de permisos multi-rol (Admin vs User).
  - Precondiciones: sesiones de admin y user.
  - Pasos: user no puede restaurar ni eliminar, admin sí puede.
  - Resultado esperado: permisos respetados según rol.

- E2E-FULL-008 Auditoría completa (Admin).
  - Precondiciones: sesión de admin.
  - Pasos: crear, editar, eliminar account y verificar acciones en audit log.
  - Resultado esperado: entradas de auditoría para crear, editar y eliminar.

- E2E-FULL-009 Contrato con lifecycle completo (Manager).
  - Precondiciones: sesión de manager.
  - Pasos: manager crea, edita, elimina contrato y valida errores.
  - Resultado esperado: ciclo de vida completo del contrato ejecutado por manager.

- E2E-FULL-010 Oportunidad con lifecycle de estados (Admin).
  - Precondiciones: sesión de admin.
  - Pasos: crear oportunidad, editar, crear contrato y verificar en reportes.
  - Resultado esperado: oportunidad editada, contrato creado, ambos visibles en reportes.

- E2E-FULL-011 Asignación de producto a cuenta (Admin).
  - Precondiciones: sesión de admin.
  - Pasos: crear producto y cuenta, verificar ambos en sus listados.
  - Resultado esperado: producto y cuenta creados y visibles.

- E2E-FULL-012 Lead con verificación de detalle.
  - Precondiciones: sesión de admin.
  - Pasos: crear lead y verificar en listado y detalle.
  - Resultado esperado: lead visible en listado con datos correctos en detalle.

- E2E-FULL-013 Colaboración multi-rol (Manager + User).
  - Precondiciones: sesiones de manager y admin.
  - Pasos: manager crea account, admin crea contrato y ambos verifican.
  - Resultado esperado: entidades creadas por distintos roles visibles para ambos.

- E2E-FULL-014 Borrado en cascada lógico (Admin).
  - Precondiciones: sesión de admin.
  - Pasos: crear account, contact y activity, eliminar account y verificar en audit.
  - Resultado esperado: account eliminada, entradas de auditoría registradas.

- E2E-FULL-015 Reporte de ventas con datos completos (Admin).
  - Precondiciones: sesión de admin.
  - Pasos: crear datos completos del ciclo de venta y verificar en reporte de ventas.
  - Resultado esperado: reporte muestra datos correctos del ciclo completo.

---

# 6. Matriz de trazabilidad

## 6.1 Trazabilidad E2E → Server Action → Caso de integración relacionado

| ID E2E | Server Action / Flujo | Caso de integración |
|---|---|---|
| PE-A-001 | createAccount | PIAC-001, PIAC-002 |
| PE-A-002 | updateAccount | PIAC-008 |
| PE-A-003 | deleteAccount | PIAC-010 |
| PE-A-004..009 | createAccount (validaciones) | PIAC-001 |
| PE-C-001 | createContact | PICO-001, PICO-002 |
| PE-C-002 | updateContact | PICO-008 |
| PE-C-003 | deleteContact | PICO-010 |
| PE-C-004..005 | createContact (validaciones) | PICO-001 |
| PE-L-001 | createLead | PILE-001, PILE-002 |
| PE-L-002 | updateLead | PILE-008 |
| PE-L-003 | deleteLead | PILE-010 |
| PE-L-004..007 | createLead (validaciones) | PILE-001 |
| PE-O-001 | createOpportunity | PIOP-001, PIOP-002 |
| PE-O-002 | updateOpportunity | PIOP-008 |
| PE-O-003 | deleteOpportunity | PIOP-010 |
| PE-O-004..005 | createOpportunity (validaciones) | PIOP-001 |
| PE-CT-001 | createNewContract | PICT-001 |
| PE-CT-002 | updateContract | PICT-006 |
| PE-CT-003 | deleteContract | PICT-011 |
| PE-CT-004..007 | createContract (validaciones) | PICT-001 |
| PE-P-001 | createProduct | — |
| PE-P-002 | deleteProduct | — |
| PE-P-003..005 | createProduct (validaciones) | — |
| PE-TG-001 | createTarget | — |
| PE-TG-002 | updateTarget | — |
| PE-TG-003 | deleteTarget | — |
| PE-TG-004 | createTarget (validaciones) | — |
| PE-TL-001 | createTargetList | — |
| PE-TL-002 | deleteTargetList | — |
| PE-T-001 | createTask | — |
| PE-T-002 | createTask (validaciones) | — |
| PE-AC-001 | createActivity | PIACT-001, PIACT-002 |
| PE-AC-002 | createActivity (validaciones) | PIACT-001 |
| PE-AU-001 | deleteAccount → AuditLog | PIAL-001 |
| PE-AU-002 | createAccount → AuditLog | PIAL-001 |
| PE-R-001..006 | Permisos por rol | PIAC-013, PIAC-016 |
| E2E-FULL-001..015 | Flujos entre módulos | PILE-013..016 |

## 6.2 Trazabilidad E2E → Requisito funcional

| ID E2E | Requisito funcional |
|---|---|
| PE-A-001 | RF-ACC-01 |
| PE-A-002 | RF-ACC-02 |
| PE-A-003 | RF-ACC-03 |
| PE-C-001 | RF-CON-01 |
| PE-C-002 | RF-CON-02 |
| PE-C-003 | RF-CON-03 |
| PE-L-001 | RF-LEA-01 |
| PE-L-002 | RF-LEA-02 |
| PE-L-003 | RF-LEA-03 |
| PE-O-001 | RF-OPP-01 |
| PE-O-002 | RF-OPP-02 |
| PE-CT-001 | RF-CTR-01 |
| PE-CT-002 | RF-CTR-02 |
| PE-P-001 | RF-PRO-01 |
| PE-TG-001 | RF-TGT-01 |
| PE-T-001 | RF-TAS-01 |
| PE-AC-001 | RF-ACT-01 |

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
| R-07 | Cobertura reducida en módulos menores: Tasks (2 tests), Activities (2 tests), Target Lists (2 tests) | 3 | 3 | 9 | Considerar tests adicionales en iteraciones futuras para estas entidades. |
| R-08 | Curva de aprendizaje del equipo en Playwright | 2 | 3 | 6 | Suite implementada y funcionando; patrones compartidos documentados. |
| R-09 | Expansión de alcance hacia módulos no CRM | 2 | 3 | 6 | Mantener alcance estricto en CRM básico. |

---

# 8. Criterios de finalización

La suite se considera completa cuando se cumplen las siguientes condiciones:

- Cobertura: los 64 casos implementados están escritos y se ejecutan al menos una vez.
- Tasa de éxito mínima: igual o superior al 90% de casos en estado Pasa en la primera ejecución.
- Casos críticos sin fallas: PE-A-001, PE-L-001, PE-O-001, E2E-FULL-001 y E2E-FULL-015 deben pasar siempre.
- Cero defectos críticos abiertos: cualquier defecto que rompa una operación CRUD (error 500, pérdida de datos) debe estar corregido antes de cerrar la suite.
- CI verde: el comando de pruebas E2E se ejecuta en GitHub Actions en cada PR con la aplicación desplegada.
- Tasa de tests flaky inferior al 5%.
- Reporte de defectos generado si la tasa de éxito es inferior al 100%.
