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

A continuación se listan todas las unidades de código sujetas a pruebas unitarias, organizadas por módulo funcional. La columna **Técnicas de Prueba** indica las estrategias aplicadas sobre cada unidad (ver [Sección 3](#3-metodología-de-diseño) para su definición).

### 2.1. Módulo de Cuentas (Accounts)

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-ACC-01 | `actions/crm/accounts/create-account.ts` | `createAccount` | Creación, validación, email, inngest, revalidate | Tabla de Decisión, Partición de Equivalencia, Análisis de Valores Límite, Mocking/Integración, Prueba de Error/Excepción | Alta |
| U-ACC-02 | `actions/crm/accounts/update-account.ts` | `updateAccount` | Actualización con control de concurrencia (v), diffObjects | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia, Mocking/Integración, Prueba de Error/Excepción | Alta |
| U-ACC-03 | `actions/crm/accounts/delete-account.ts` | `deleteAccount` | Soft delete (deletedAt/deletedBy) | Tabla de Decisión, Análisis de Valores Límite, Transición de Estados, Mocking/Integración, Prueba de Error/Excepción | Media |
| U-ACC-04 | `actions/crm/accounts/restore-account.ts` | `restoreAccount` | Restauración (solo admin) | Tabla de Decisión, Análisis de Valores Límite, Transición de Estados, Mocking/Integración, Prueba de Error/Excepción | Media |
| U-ACC-05 | `actions/crm/accounts/get-accounts.ts` | `getAccounts` | Scope por rol (user → OR filters, manager/admin → sin restricción) | Tabla de Decisión, Cobertura de Ramas, Partición de Equivalencia | Alta |
| U-ACC-06 | `actions/crm/accounts/get-account.ts` | `getAccount` | Fetch individual con assert de acceso | Tabla de Decisión, Partición de Equivalencia, Prueba de Error/Excepción | Media |
| U-ACC-07 | `actions/crm/accounts/get-account-by-id.ts` | `getAccountById` | Fetch por ID con assert de lectura | Tabla de Decisión, Partición de Equivalencia, Prueba de Error/Excepción | Media |
| U-ACC-08 | `actions/crm/accounts/search-accounts.ts` | `searchAccounts` | Búsqueda paginada con scope y filtros | Tabla de Decisión, Cobertura de Ramas, Análisis de Valores Límite, Partición de Equivalencia, Prueba de Error/Excepción | Media |
| U-ACC-09 | `actions/crm/accounts/watch-account.ts` | `watchAccount` | Agregar watcher vía junction table | Tabla de Decisión, Análisis de Valores Límite, Mocking/Integración, Prueba de Error/Excepción | Media |
| U-ACC-10 | `actions/crm/accounts/unwatch-account.ts` | `unwatchAccount` | Eliminar watcher vía junction table | Tabla de Decisión, Análisis de Valores Límite, Mocking/Integración, Prueba de Error/Excepción | Media |
| U-ACC-11 | `actions/crm/accounts/create-task.ts` | `createTask` | Crear tarea asociada a cuenta con notificaciones | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia, Cobertura de Ramas, Mocking/Integración, Prueba de Error/Excepción | Media |

### 2.2. Módulo de Contactos (Contacts)

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-CON-01 | `actions/crm/contacts/create-contact.ts` | `createContact` | Creación, mapeo birthday_day/month/year → birthday, email | Tabla de Decisión, Partición de Equivalencia, Cobertura de Ramas, Mocking/Integración, Prueba de Error/Excepción | Alta |
| U-CON-02 | `actions/crm/contacts/update-contact.ts` | `updateContact` | Actualización, diffObjects, mapeo de birthday | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia, Cobertura de Ramas, Mocking/Integración, Prueba de Error/Excepción | Alta |
| U-CON-03 | `actions/crm/contacts/delete-contact.ts` | `deleteContact` | Soft delete | Tabla de Decisión, Análisis de Valores Límite, Transición de Estados, Mocking/Integración, Prueba de Error/Excepción | Media |
| U-CON-04 | `actions/crm/contacts/restore-contact.ts` | `restoreContact` | Restauración (solo admin) | Tabla de Decisión, Análisis de Valores Límite, Transición de Estados, Mocking/Integración, Prueba de Error/Excepción | Media |
| U-CON-05 | `actions/crm/contacts/unlink-opportunity.ts` | `unlinkOpportunity` | Eliminar vínculo con oportunidad (junction table) | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia, Mocking/Integración, Prueba de Error/Excepción | Media |
| U-CON-06 | `actions/crm/get-contacts.ts` | `getContacts` | Scope por rol | Tabla de Decisión, Partición de Equivalencia | Alta |
| U-CON-07 | `actions/crm/get-contacts-by-accountId.ts` | `getContactsByAccountId` | Scope por account + junction | Tabla de Decisión, Partición de Equivalencia | Media |
| U-CON-08 | `actions/crm/get-contacts-by-opportunityId.ts` | `getContactsByOpportunityId` | Scope por oportunidad + junction | Tabla de Decisión, Partición de Equivalencia | Media |

### 2.3. Módulo de Leads (Prospectos)

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-LEA-01 | `actions/crm/leads/create-lead.ts` | `createLead` | Creación, email, inngest, revalidate | Tabla de Decisión, Partición de Equivalencia, Cobertura de Ramas, Mocking/Integración, Prueba de Error/Excepción | Alta |
| U-LEA-02 | `actions/crm/leads/update-lead.ts` | `updateLead` | Actualización con diffObjects e inngest | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia, Mocking/Integración, Prueba de Error/Excepción | Alta |
| U-LEA-03 | `actions/crm/leads/delete-lead.ts` | `deleteLead` | Soft delete | Tabla de Decisión, Análisis de Valores Límite, Transición de Estados, Mocking/Integración, Prueba de Error/Excepción | Media |
| U-LEA-04 | `actions/crm/leads/restore-lead.ts` | `restoreLead` | Restauración (solo admin) | Tabla de Decisión, Análisis de Valores Límite, Transición de Estados, Mocking/Integración, Prueba de Error/Excepción | Media |
| U-LEA-05 | `actions/crm/leads/convert-lead.ts` | `convertLead` | Conversión a contacto/cuenta/oportunidad, detección de duplicados | Tabla de Decisión, Partición de Equivalencia, Mocking/Integración, Prueba de Error/Excepción | Alta |
| U-LEA-06 | `actions/crm/get-leads.ts` | `getLeads` | Scope por rol | Tabla de Decisión, Partición de Equivalencia | Alta |
| U-LEA-07 | `actions/crm/get-leads-by-accountId.ts` | `getLeadsByAccountId` | Scope por account | Tabla de Decisión, Partición de Equivalencia | Media |

### 2.4. Módulo de Oportunidades (Opportunities)

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-OPP-01 | `actions/crm/opportunities/create-opportunity.ts` | `createOpportunity` | Creación, parsing de budget/revenue como floats, email | Tabla de Decisión, Partición de Equivalencia, Cobertura de Ramas, Mocking/Integración, Prueba de Error/Excepción | Alta |
| U-OPP-02 | `actions/crm/opportunities/update-opportunity.ts` | `updateOpportunity` | Actualización, forzado de status: ACTIVE, diffObjects | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia, Cobertura de Ramas, Mocking/Integración, Prueba de Error/Excepción | Alta |
| U-OPP-03 | `actions/crm/opportunities/delete-opportunity.ts` | `deleteOpportunity` | Soft delete | Tabla de Decisión, Análisis de Valores Límite, Transición de Estados, Mocking/Integración, Prueba de Error/Excepción | Media |
| U-OPP-04 | `actions/crm/opportunities/restore-opportunity.ts` | `restoreOpportunity` | Restauración (solo admin) | Tabla de Decisión, Análisis de Valores Límite, Transición de Estados, Mocking/Integración, Prueba de Error/Excepción | Media |
| U-OPP-05 | `actions/crm/get-opportunities.ts` | `getOpportunities` | Scope por rol | Tabla de Decisión, Partición de Equivalencia | Alta |
| U-OPP-06 | `actions/crm/get-opportunities-with-includes.ts` | `getOpportunitiesFull` | Lista con includes, scope por rol | Tabla de Decisión, Partición de Equivalencia | Media |
| U-OPP-07 | `actions/crm/get-opportunities-with-includes-by-accountId.ts` | `getOpportunitiesFullByAccountId` | Por account + includes + scope | Tabla de Decisión, Partición de Equivalencia | Media |
| U-OPP-08 | `actions/crm/get-opportunities-with-includes-by-contactId.ts` | `getOpportunitiesFullByContactId` | Por contact junction + includes + scope | Tabla de Decisión, Partición de Equivalencia | Media |

### 2.5. Módulo de Contratos (Contracts)

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-CTR-01 | `actions/crm/contracts/create-new-contract.ts` | `createNewContract` | Creación con validación de campos requeridos, v:0 | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia, Mocking/Integración, Prueba de Error/Excepción | Alta |
| U-CTR-02 | `actions/crm/contracts/update-contract.ts` | `updateContract` | Actualización con incremento de v, diffObjects | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia, Mocking/Integración, Prueba de Error/Excepción | Alta |
| U-CTR-03 | `actions/crm/contracts/delete-contract.ts` | `deleteContract` | Soft delete | Tabla de Decisión, Análisis de Valores Límite, Transición de Estados, Mocking/Integración, Prueba de Error/Excepción | Media |
| U-CTR-04 | `actions/crm/contracts/restore-contract.ts` | `restoreContract` | Restauración (solo admin), revalidatePath doble | Tabla de Decisión, Análisis de Valores Límite, Transición de Estados, Mocking/Integración, Prueba de Error/Excepción | Media |
| U-CTR-05 | `actions/crm/get-contracts.ts` | `getContractsWithIncludes` | Lista con includes, scope por rol | Tabla de Decisión, Partición de Equivalencia | Media |
| U-CTR-06 | `actions/crm/get-contracts.ts` | `getContractsByAccountId` | Por account + includes + scope | Tabla de Decisión, Partición de Equivalencia | Media |

### 2.6. Módulo de Actividades (Activities)

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-ACT-01 | `actions/crm/activities/get-activities-by-entity.ts` | `getActivitiesByEntity` | Feed de actividades por entidad | Tabla de Decisión, Partición de Equivalencia | Media |
| U-ACT-02 | `actions/crm/activities/create-activity.ts` | `createActivity` | Creación con ensamblado de vínculos a múltiples entidades | Tabla de Decisión, Partición de Equivalencia, Cobertura de Ramas, Mocking/Integración, Prueba de Error/Excepción | Media |

### 2.7. Capa Transversal

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-AUD-01 | `lib/audit-log.ts` | `diffObjects` | Función pura de diff entre dos objetos | Partición de Equivalencia, Cobertura de Ramas | Alta |
| U-AUD-02 | `lib/audit-log.ts` | `writeAuditLog` | Escritura del payload de auditoría | Mocking/Integración | Media |
| U-TRA-01 | `lib/create-safe-action.ts` | `createSafeAction` | Wrapper de Server Actions (validación Zod + manejo de errores) | Partición de Equivalencia, Prueba de Error/Excepción, Mocking/Integración | Alta |
| U-TRA-02 | `lib/auth-server.ts` | `getSession` | Obtención de sesión de usuario (Better Auth) | Tabla de Decisión, Partición de Equivalencia | Alta |

### 2.8. Módulo de Productos (Products)

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-PRO-01 | `actions/crm/products/create-product.ts` | `createProduct` | Creación con validación SKU único y recurrencia | Tabla de Decisión, Partición de Equivalencia, Cobertura de Ramas, Prueba de Error/Excepción | Alta |
| U-PRO-02 | `actions/crm/products/delete-product.ts` | `deleteProduct` | Soft delete de producto | Tabla de Decisión, Transición de Estados | Alta |
| U-PRO-03 | `actions/crm/products/update-product.ts` | `updateProduct` | Actualización con validación SKU y recurrencia | Tabla de Decisión, Partición de Equivalencia, Cobertura de Ramas, Prueba de Error/Excepción | Alta |
| U-PRO-04 | `actions/crm/products/import-products.ts` | `importProducts` | Importación masiva desde archivo | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia | Alta |
| U-PRO-05 | `actions/crm/products/get-products.ts` | `getProductsFull` | Lista con includes y categorías | Tabla de Decisión, Partición de Equivalencia | Media |
| U-PRO-06 | `actions/crm/products/get-product.ts` | `getProduct` | Producto individual por ID | Tabla de Decisión, Partición de Equivalencia | Media |
| U-PRO-07 | `actions/crm/products/get-product-categories.ts` | `getProductCategories` | Categorías activas ordenadas | Partición de Equivalencia | Media |

### 2.9. Módulo de Tareas (Tasks)

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-TSK-01 | `actions/crm/tasks/add-comment.ts` | `addComment` | Agregar comentario a tarea CRM | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia | Media |
| U-TSK-02 | `actions/crm/tasks/assign-document.ts` | `assignDocumentToCrmTask` | Asignar documento a tarea | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia | Media |
| U-TSK-03 | `actions/crm/tasks/disconnect-document.ts` | `disconnectDocumentFromCrmTask` | Desvincular documento de tarea | Partición de Equivalencia | Media |
| U-TSK-04 | `actions/crm/tasks/delete-task.ts` | `deleteTask` | Eliminación de tarea con comentarios y documentos | Tabla de Decisión, Análisis de Valores Límite, Transición de Estados | Media |
| U-TSK-05 | `actions/crm/tasks/get-user-tasks.ts` | `getUserCRMTasks` | Obtener tareas asignadas a usuario | Partición de Equivalencia | Media |

### 2.10. Módulo de Productos por Cuenta (Account-Products)

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-ACP-01 | `actions/crm/account-products/assign-product.ts` | `assignProduct` | Asignar producto a cuenta con validación de fechas | Tabla de Decisión, Partición de Equivalencia, Análisis de Valores Límite, Cobertura de Ramas, Transición de Estados, Prueba de Error/Excepción | Media |
| U-ACP-02 | `actions/crm/account-products/update-assignment.ts` | `updateAssignment` | Actualizar asignación con validación de fechas | Tabla de Decisión, Partición de Equivalencia, Análisis de Valores Límite, Prueba de Error/Excepción | Media |
| U-ACP-03 | `actions/crm/account-products/remove-assignment.ts` | `removeAssignment` | Cancelar asignación de producto | Tabla de Decisión, Partición de Equivalencia, Transición de Estados | Media |

### 2.11. Módulo de Objetivos (Targets)

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-TGT-01 | `actions/crm/targets/create-target.ts` | `createTarget` | Creación con validación last_name o company | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia | Alta |
| U-TGT-02 | `actions/crm/targets/delete-target.ts` | `deleteTarget` | Soft delete de objetivo | Tabla de Decisión, Análisis de Valores Límite, Transición de Estados | Alta |
| U-TGT-03 | `actions/crm/targets/update-target.ts` | `updateTarget` | Actualización de datos de objetivo | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia | Alta |
| U-TGT-04 | `actions/crm/targets/convert-target.ts` | `convertTarget` | Conversión a lead con detección de duplicados | Tabla de Decisión, Partición de Equivalencia, Cobertura de Ramas, Transición de Estados | Alta |
| U-TGT-05 | `actions/crm/targets/import-targets.ts` | `importTargets` | Importación masiva de objetivos | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia | Alta |
| U-TGT-06 | `actions/crm/targets/suggest-mapping.ts` | `suggestMapping` | Sugerencia de mapeo de columnas importadas | Tabla de Decisión, Partición de Equivalencia | Media |

### 2.12. Módulo de Listas de Objetivos (Target-Lists)

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-TGL-01 | `actions/crm/target-lists/create-target-list.ts` | `createTargetList` | Crear lista con targets asociados | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia | Alta |
| U-TGL-02 | `actions/crm/target-lists/delete-target-list.ts` | `deleteTargetList` | Soft delete de lista | Tabla de Decisión, Análisis de Valores Límite, Transición de Estados | Alta |
| U-TGL-03 | `actions/crm/target-lists/update-target-list.ts` | `updateTargetList` | Actualizar lista y sus targets | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia | Alta |
| U-TGL-04 | `actions/crm/target-lists/add-targets.ts` | `addTargetsToList` | Agregar targets a lista existente | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia | Alta |
| U-TGL-05 | `actions/crm/target-lists/remove-target.ts` | `removeTargetFromList` | Quitar target de lista | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia | Alta |

### 2.13. Módulo de Similaridad (Similarity)

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-SIM-01 | `actions/crm/similarity/get-similar-accounts.ts` | `getSimilarAccounts` | Cuentas similares por embedding | Tabla de Decisión, Partición de Equivalencia | Media |
| U-SIM-02 | `actions/crm/similarity/get-similar-contacts.ts` | `getSimilarContacts` | Contactos similares por embedding | Partición de Equivalencia | Media |
| U-SIM-03 | `actions/crm/similarity/get-similar-leads.ts` | `getSimilarLeads` | Leads similares por embedding | Partición de Equivalencia | Media |
| U-SIM-04 | `actions/crm/similarity/get-similar-opportunities.ts` | `getSimilarOpportunities` | Oportunidades similares por embedding | Partición de Equivalencia | Media |

### 2.14. Módulo de Consultas (Getters)

| Cód. | Ubicación | Nombre | Descripción | Técnicas de Prueba | Prioridad |
|------|-----------|--------|-------------|-------------------|-----------|
| U-GTR-01 | `actions/crm/get-accounts-by-contactId.ts` | `getAccountsByContactId` | Cuentas vinculadas a contacto | Partición de Equivalencia | Media |
| U-GTR-02 | `actions/crm/get-accounts-by-opportunityId.ts` | `getAccountsByOpportunityId` | Cuentas vinculadas a oportunidad | Partición de Equivalencia | Media |
| U-GTR-03 | `actions/crm/account-products/get-account-products.ts` | `getAccountProducts` | Productos asignados a cuenta | Tabla de Decisión, Partición de Equivalencia | Media |
| U-GTR-04 | `actions/crm/account/get-task.ts` | `getCrMTask` | Tarea CRM individual | Partición de Equivalencia | Media |
| U-GTR-05 | `actions/crm/account/get-tasks.ts` | `getAccountsTasks` | Tareas por cuenta | Partición de Equivalencia | Media |
| U-GTR-06 | `actions/crm/get-crm-data.ts` | `getAllCrmData` | Datos consolidados del CRM | Partición de Equivalencia, Cobertura de Ramas | Media |
| U-GTR-07 | `actions/crm/get-target.ts` | `getTarget` | Objetivo individual por UUID | Tabla de Decisión, Análisis de Valores Límite, Partición de Equivalencia | Media |
| U-GTR-08 | `actions/crm/get-targets.ts` | `getTargets` | Lista de objetivos con scope | Tabla de Decisión, Partición de Equivalencia | Media |
| U-GTR-09 | `actions/crm/get-target-list.ts` | `getTargetList` | Lista de objetivos individual | Tabla de Decisión, Partición de Equivalencia | Media |
| U-GTR-10 | `actions/crm/get-target-lists.ts` | `getTargetLists` | Listas de objetivos con scope | Tabla de Decisión, Partición de Equivalencia | Media |
| U-GTR-11 | `actions/crm/get-user-opportunities.ts` | `getUserOpportunities` | Oportunidades asignadas a usuario | Tabla de Decisión, Partición de Equivalencia | Alta |
| U-GTR-12 | `actions/crm/get-sales-stage.ts` | `getSaleStages` | Etapas de venta ordenadas | Partición de Equivalencia | Media |
| U-GTR-13 | `actions/crm/get-sales-type.ts` | `getSalesType` | Tipos de venta | Partición de Equivalencia | Media |
| U-GTR-14 | `actions/crm/get-opportunities.ts` | `getOpportunitiesByMonth` | Oportunidades agrupadas por mes | Cobertura de Ramas, Partición de Equivalencia | Media |
| U-GTR-15 | `actions/crm/get-opportunities.ts` | `getOpportunitiesByStage` | Oportunidades agrupadas por etapa | Cobertura de Ramas, Partición de Equivalencia | Media |
| U-GTR-16 | `actions/crm/get-user-leads.ts` | `getUserLeads` | Leads asignados a usuario | Partición de Equivalencia | Media |
| U-GTR-17 | `actions/crm/get-contact.ts` | `getContact` | Contacto individual con assert | Tabla de Decisión, Partición de Equivalencia, Prueba de Error/Excepción | Media |
| U-GTR-18 | `actions/crm/get-industries.ts` | `getIndustries` | Industrias disponibles | Partición de Equivalencia | Media |
| U-GTR-19 | `actions/crm/get-campaigns.ts` | `getCampaigns` | Campañas disponibles | Partición de Equivalencia | Media |
| U-GTR-20 | `actions/crm/get-contract.ts` | `getContract` | Contrato individual con assert | Tabla de Decisión, Partición de Equivalencia, Prueba de Error/Excepción | Media |
| U-GTR-21 | `actions/crm/get-currencies.ts` | `getCurrencies` | Monedas habilitadas | Partición de Equivalencia, Prueba de Error/Excepción | Media |
| U-GTR-22 | `actions/crm/get-account.ts` | `getAccount` | Cuenta individual | Partición de Equivalencia | Media |
| U-GTR-23 | `actions/crm/opportunity/get-expected-revenue.ts` | `getExpectedRevenue` | Cálculo de ingresos esperados | Partición de Equivalencia, Cobertura de Ramas | Media |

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
