# Informe de Pruebas de Sistema — NextCRM

> **Equipo:** Pseudoxyops perpulchra
> **Proyecto:** NextCRM · CRM open-source sobre Next.js 16 / React 19 / TypeScript / Prisma 7 / PostgreSQL
> **Herramienta:** Playwright (`@playwright/test`) · Chromium y Firefox
> **Diseño de pruebas:** [Diseño de Pruebas de Sistema](https://github.com/ynoacamino/nextcrm-app/wiki/Dise%C3%B1o-de-Pruebas-de-Sistema)

---

## Tabla de contenidos

- [1. Introducción](#1-introducción)
  - [1.1 Propósito del documento](#11-propósito-del-documento)
  - [1.2 Objetivos](#12-objetivos)
  - [1.3 Alcance](#13-alcance)
  - [1.4 Limitaciones](#14-limitaciones)
- [2. Referencias](#2-referencias)
- [3. Configuración del entorno](#3-configuración-del-entorno)
  - [3.1 Entorno técnico](#31-entorno-técnico)
  - [3.2 Stack de pruebas](#32-stack-de-pruebas)
  - [3.3 Autenticación](#33-autenticación)
- [4. Estrategia de pruebas](#4-estrategia-de-pruebas)
  - [4.1 Enfoque](#41-enfoque)
  - [4.2 Criterios de aprobación](#42-criterios-de-aprobación)
  - [4.3 Multi-navegador](#43-multi-navegador)
- [5. Ejecución y resultados](#5-ejecución-y-resultados)
  - [5.1 Resumen general](#51-resumen-general)
  - [5.2 Accounts (PE-A)](#52-accounts-pe-a)
  - [5.3 Contacts (PE-C)](#53-contacts-pe-c)
  - [5.4 Leads (PE-L)](#54-leads-pe-l)
  - [5.5 Opportunities (PE-O)](#55-opportunities-pe-o)
  - [5.6 Contracts (PE-CT)](#56-contracts-pe-ct)
  - [5.7 Products (PE-P)](#57-products-pe-p)
  - [5.8 Targets (PE-TG)](#58-targets-pe-tg)
  - [5.9 Target Lists (PE-TL)](#59-target-lists-pe-tl)
  - [5.10 Tasks (PE-T)](#510-tasks-pe-t)
  - [5.11 Activities (PE-AC)](#511-activities-pe-ac)
  - [5.12 Audit Log (PE-AU)](#512-audit-log-pe-au)
  - [5.13 Control de acceso (PE-R)](#513-control-de-acceso-pe-r)
  - [5.14 Ciclo de venta completo (E2E-FULL)](#514-ciclo-de-venta-completo-e2e-full)
- [6. Análisis de resultados](#6-análisis-de-resultados)
  - [6.1 Análisis por navegador](#61-análisis-por-navegador)
  - [6.2 Tests flaky](#62-tests-flaky)
  - [6.3 Análisis general](#63-análisis-general)
- [7. Conclusiones y recomendaciones](#7-conclusiones-y-recomendaciones)

---

## 1. Introducción

### 1.1 Propósito del documento

Nota aclaratoria sobre el código base: Las pruebas de sistema documentadas en este informe se ejecutan sobre una versión modificada del sistema que incorpora soluciones a fallos identificados en el código base original. El detalle técnico de estas correcciones y su impacto en la automatización se detalla en el [Informe de Bugs Críticos Corregidos](Informe-de-Bugs-Cr%C3%ADticos-Corregidos.md).

NextCRM es un sistema de gestión de relaciones con el cliente (CRM) desarrollado sobre Next.js 16, React 19, TypeScript, Prisma ORM 7 y PostgreSQL 17. El sistema permite gestionar cuentas, contactos, leads, oportunidades comerciales, contratos, productos, targets, target lists, tareas y actividades de seguimiento, con autenticación basada en Better Auth y motor de auditoría integrado.

El presente informe documenta los resultados de las pruebas de sistema (E2E) ejecutadas sobre los módulos principales del CRM. Estas pruebas validan el comportamiento completo del sistema desde la perspectiva del usuario, ejecutando flujos de principio a fin en Chromium y Firefox contra la aplicación desplegada.

### 1.2 Objetivos

- Validar los flujos CRUD completos de cada entidad CRM a través de la interfaz de usuario.
- Verificar las validaciones de formulario en cada módulo.
- Comprobar el borrado lógico y la exclusión de registros de listados activos.
- Verificar el registro de auditoría al crear entidades.
- Validar el control de acceso por roles.
- Ejecutar flujos end-to-end entre múltiples entidades.
- Confirmar el funcionamiento en Chromium y Firefox.

### 1.3 Alcance

| Módulo | Prefijo | Pruebas | Operaciones evaluadas |
| --- | --- | :---: | --- |
| Accounts | PE-A | 9 | Crear, editar, eliminar, validaciones de formulario |
| Contacts | PE-C | 5 | Crear (vinculado a cuenta), editar, eliminar, validaciones |
| Leads | PE-L | 7 | Crear, editar, eliminar, validaciones |
| Opportunities | PE-O | 5 | Crear, editar, eliminar, validaciones |
| Contracts | PE-CT | 7 | Crear, editar, eliminar, validaciones |
| Products | PE-P | 5 | Crear, eliminar, validaciones |
| Targets | PE-TG | 4 | Crear, editar, eliminar, validaciones |
| Target Lists | PE-TL | 2 | Crear, eliminar |
| Tasks | PE-T | 2 | Crear (vinculada a cuenta), validaciones |
| Activities | PE-AC | 2 | Crear (desde detalle de entidad), verificar en feed, validaciones |
| Audit Log | PE-AU | 2 | Ciclo crear-eliminar, verificación de registro de auditoría |
| Control de acceso | PE-R | 6 | Permisos por rol: user no puede restaurar ni eliminar |
| Ciclo de venta completo | E2E-FULL | 15 | Flujos end-to-end entre múltiples entidades |
| **Total** | | **64** | |

### 1.4 Limitaciones

Quedan fuera del alcance de este informe:

- Pruebas unitarias y de integración, cubiertas en documentos separados.
- Pruebas de carga, estrés o rendimiento.
- Pruebas de accesibilidad o responsive.
- Pruebas de seguridad ofensiva.
- Módulos no CRM: Invoices, Projects, Documents, Email, Campaigns, Reports, MCP server, Inngest.

---

## 2. Referencias

| Fuente | Descripción |
| --- | --- |
| ISO/IEC/IEEE 29119 | Estándar internacional para pruebas de software. |
| Diseño de Pruebas de Sistema de NextCRM | Catálogo de 64 casos, estrategia bottom-up y matriz de trazabilidad. |
| Plan de Pruebas de Sistema de NextCRM | Gestión de la fase de sistema con estrategia E2E. |
| Playwright | Framework de pruebas E2E con navegador real. |
| Better Auth | Framework de autenticación con email OTP. |
| Prisma ORM | Cliente y migraciones para PostgreSQL. |

---

## 3. Configuración del entorno

### 3.1 Entorno técnico

| Componente | Versión | Propósito |
| --- | --- | --- |
| Playwright | `@playwright/test` | Framework de pruebas E2E |
| Chromium | Última estable | Navegador principal |
| Firefox | Última estable | Navegador secundario |
| Node.js | ≥ 22.12.0 | Runtime |
| pnpm | Última estable | Gestor de paquetes |
| Next.js | 16.2.6 | Framework de la aplicación |
| PostgreSQL | 17 | Base de datos |
| Better Auth | 1.6.2 | Autenticación |
| TypeScript | 5.9.3 | Tipado estático |

### 3.2 Stack de pruebas

- Playwright con ejecución en Chromium y Firefox.
- Page Object Model (POM) para encapsular estructura y comportamiento de cada página.
- Flows para operaciones complejas reutilizables.
- Factories con `unique()` para generación de datos únicos por test.
- Fixtures para inyección de dependencias y autenticación.
- Storage state para reutilización de sesión autenticada.

### 3.3 Autenticación

- `auth.setup.ts`: login vía API OTP, storage state en `tests/e2e/.auth/user.json`.
- `auth-roles.setup.ts`: autenticación de usuarios con roles admin, manager y user.

---

## 4. Estrategia de pruebas

### 4.1 Enfoque

1. Nivel 1: CRUD básico de cada entidad en navegador.
2. Nivel 2: Validaciones de formulario.
3. Nivel 3: Capas transversales (auditoría, actividades, permisos).
4. Nivel 4: Flujos entre módulos (ciclo de venta completo).

### 4.2 Criterios de aprobación

- **Aprobado**: la operación se completa exitosamente en la UI y los datos se persisten correctamente.
- **Observación**: la operación se completa con comportamiento ambiguo.
- **Fallo**: la UI muestra un error no controlado o la validación no rechaza entradas inválidas.

### 4.3 Multi-navegador

La suite se ejecuta en Chromium y Firefox con 4 workers por navegador.

---

## 5. Ejecución y resultados

### 5.1 Resumen general

| Módulo | Pruebas | Chromium | Firefox | Tasa de éxito |
| --- | :---: | :---: | :---: | :---: |
| Accounts (PE-A) | 9 | 9 | 9 | 100.0% |
| Contacts (PE-C) | 5 | 5 | 5 | 100.0% |
| Leads (PE-L) | 7 | 7 | 7 | 100.0% |
| Opportunities (PE-O) | 5 | 5 | 5 | 100.0% |
| Contracts (PE-CT) | 7 | 7 | 7 | 100.0% |
| Products (PE-P) | 5 | 5 | 5 | 100.0% |
| Targets (PE-TG) | 4 | 4 | 4 | 100.0% |
| Target Lists (PE-TL) | 2 | 2 | 2 | 100.0% |
| Tasks (PE-T) | 2 | 2 | 2 | 100.0% |
| Activities (PE-AC) | 2 | 2 | 1 | 93.8% |
| Audit Log (PE-AU) | 2 | 2 | 2 | 100.0% |
| Control de acceso (PE-R) | 6 | 6 | 6 | 100.0% |
| Ciclo de venta (E2E-FULL) | 15 | 15 | 15 | 100.0% |
| **Total** | **64** | **64** | **63** | **99.2%** |

| Métrica | Valor |
| --- | --- |
| Total de ejecuciones (2 navegadores) | 128 |
| Ejecuciones exitosas | 127 |
| Tests flaky | 1 |
| Tiempo total (~6.1 min) | Chromium: ~3.0 s/test · Firefox: ~4.4 s/test |

---

### 5.2 Accounts (PE-A)

El módulo de cuentas cubre creación, edición, eliminación y validaciones de formulario.

#### Crear cuenta con todos los campos y verificar status Active

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-A-001 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | AccountListPage, AccountFormPage, AccountDetailPage |
| **Precondiciones** | Sesión de admin autenticada |
| **Pasos** | Navegar a lista de cuentas, click en "Add new account", llenar name, email, website, phone, description, annual_revenue, billing_street, billing_city, billing_country. Guardar. |
| **Resultado esperado** | Cuenta creada, visible en listado, status "Active" en detalle |
| **Resultado obtenido** | Cuenta creada, visible en listado, status "Active" en detalle |
| **Estado** | Aprobado |

#### Editar cuenta existente y verificar cambio

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-A-002 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | AccountListPage, AccountDetailPage, AccountFormPage |
| **Precondiciones** | Cuenta creada previamente |
| **Pasos** | Abrir detalle de la cuenta, click en editar, modificar name, guardar. |
| **Resultado esperado** | Nombre actualizado visible en detalle |
| **Resultado obtenido** | Nombre actualizado visible en detalle |
| **Estado** | Aprobado |

#### Eliminar cuenta y verificar que desaparece de la lista

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-A-003 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | AccountListPage |
| **Precondiciones** | Cuenta creada previamente |
| **Pasos** | En listado, abrir menú de la cuenta, click en Delete, confirmar. |
| **Resultado esperado** | Cuenta ya no visible en listado |
| **Resultado obtenido** | Cuenta ya no visible en listado |
| **Estado** | Aprobado |

#### Rechazar name vacío

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-A-004 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | AccountListPage, AccountFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario de nueva cuenta, dejar name vacío, intentar guardar. |
| **Resultado esperado** | Mensaje de error indicando name requerido |
| **Resultado obtenido** | Mensaje de error indicando name requerido |
| **Estado** | Aprobado |

#### Rechazar email inválido

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-A-005 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | AccountFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar name válido y email "invalido", guardar. |
| **Resultado esperado** | Mensaje de error indicando email inválido |
| **Resultado obtenido** | Mensaje de error indicando email inválido |
| **Estado** | Aprobado |

#### Rechazar website inválido

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-A-006 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | AccountFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar name válido y website "no-es-url", guardar. |
| **Resultado esperado** | Mensaje de error indicando URL inválida |
| **Resultado obtenido** | Mensaje de error indicando URL inválida |
| **Estado** | Aprobado |

#### Rechazar name mayor a 100 caracteres

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-A-007 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | AccountFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar name de 101 caracteres, guardar. |
| **Resultado esperado** | Mensaje de error indicando límite de 100 caracteres |
| **Resultado obtenido** | Mensaje de error indicando límite de 100 caracteres |
| **Estado** | Aprobado |

#### Rechazar office_phone mayor a 50 caracteres

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-A-008 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | AccountFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar name válido y phone de 51 caracteres, guardar. |
| **Resultado esperado** | Mensaje de error indicando límite de 50 caracteres |
| **Resultado obtenido** | Mensaje de error indicando límite de 50 caracteres |
| **Estado** | Aprobado |

#### Rechazar description mayor a 1000 caracteres

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-A-009 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | AccountFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar name válido y description de 1001 caracteres, guardar. |
| **Resultado esperado** | Mensaje de error indicando límite de 1000 caracteres |
| **Resultado obtenido** | Mensaje de error indicando límite de 1000 caracteres |
| **Estado** | Aprobado |

---

### 5.3 Contacts (PE-C)

El módulo de contactos valida creación vinculada a cuenta, edición, eliminación y validaciones.

#### Crear contacto vinculado a cuenta y verificar vínculo

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-C-001 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ContactListPage, ContactFormPage, ContactDetailPage |
| **Precondiciones** | Cuenta existente |
| **Pasos** | Crear contacto con assigned_account apuntando a la cuenta existente. |
| **Resultado esperado** | Contacto creado, en detalle se muestra el vínculo con la cuenta |
| **Resultado obtenido** | Contacto creado, en detalle se muestra el vínculo con la cuenta |
| **Estado** | Aprobado |

#### Editar contacto existente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-C-002 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ContactListPage, ContactDetailPage, ContactFormPage |
| **Precondiciones** | Contacto creado |
| **Pasos** | Abrir detalle, editar, modificar last_name, guardar. |
| **Resultado esperado** | last_name actualizado visible |
| **Resultado obtenido** | last_name actualizado visible |
| **Estado** | Aprobado |

#### Eliminar contacto y verificar que desaparece de la lista

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-C-003 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ContactListPage |
| **Precondiciones** | Contacto creado |
| **Pasos** | En listado, abrir menú, Delete, confirmar. |
| **Resultado esperado** | Contacto no visible en listado |
| **Resultado obtenido** | Contacto no visible en listado |
| **Estado** | Aprobado |

#### Rechazar last_name vacío

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-C-004 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ContactFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario de contacto, ingresar last_name vacío, guardar. |
| **Resultado esperado** | Mensaje de error indicando last_name requerido |
| **Resultado obtenido** | Mensaje de error indicando last_name requerido |
| **Estado** | Aprobado |

#### Rechazar email inválido

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-C-005 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ContactFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar last_name válido y email "invalido", guardar. |
| **Resultado esperado** | Mensaje de error indicando email inválido |
| **Resultado obtenido** | Mensaje de error indicando email inválido |
| **Estado** | Aprobado |

---

### 5.4 Leads (PE-L)

El módulo de leads cubre creación, edición, eliminación y validaciones.

#### Crear lead

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-L-001 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | LeadListPage, LeadFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Navegar a leads, crear lead con last_name, email y company. |
| **Resultado esperado** | Lead creado y visible en listado |
| **Resultado obtenido** | Lead creado y visible en listado |
| **Estado** | Aprobado |

#### Editar lead

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-L-002 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | LeadListPage, LeadDetailPage, LeadFormPage |
| **Precondiciones** | Lead creado |
| **Pasos** | Abrir detalle, editar, modificar last_name, guardar. |
| **Resultado esperado** | last_name actualizado visible |
| **Resultado obtenido** | last_name actualizado visible |
| **Estado** | Aprobado |

#### Eliminar lead y verificar que desaparece de la lista

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-L-003 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | LeadListPage |
| **Precondiciones** | Lead creado |
| **Pasos** | En listado, menú, Delete, confirmar. |
| **Resultado esperado** | Lead no visible en listado |
| **Resultado obtenido** | Lead no visible en listado |
| **Estado** | Aprobado |

#### Rechazar last_name vacío

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-L-004 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | LeadFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario de lead, ingresar last_name vacío, guardar. |
| **Resultado esperado** | Mensaje de error indicando last_name requerido |
| **Resultado obtenido** | Mensaje de error indicando last_name requerido |
| **Estado** | Aprobado |

#### Rechazar last_name mayor a 30 caracteres

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-L-005 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | LeadFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar last_name de 31 caracteres, guardar. |
| **Resultado esperado** | Mensaje de error indicando límite de 30 caracteres |
| **Resultado obtenido** | Mensaje de error indicando límite de 30 caracteres |
| **Estado** | Aprobado |

#### Rechazar email inválido

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-L-006 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | LeadFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar last_name válido y email "invalido", guardar. |
| **Resultado esperado** | Mensaje de error indicando email inválido |
| **Resultado obtenido** | Mensaje de error indicando email inválido |
| **Estado** | Aprobado |

#### Rechazar phone mayor a 15 caracteres

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-L-007 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | LeadFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar last_name válido y phone de 16 caracteres, guardar. |
| **Resultado esperado** | Mensaje de error indicando límite de 15 caracteres |
| **Resultado obtenido** | Mensaje de error indicando límite de 15 caracteres |
| **Estado** | Aprobado |

---

### 5.5 Opportunities (PE-O)

El módulo de oportunidades cubre creación, edición, eliminación y validaciones.

#### Crear oportunidad

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-O-001 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | OpportunityListPage, OpportunityFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Navegar a oportunidades, crear con name, budget, currency y close_date. |
| **Resultado esperado** | Oportunidad creada y visible en listado |
| **Resultado obtenido** | Oportunidad creada y visible en listado |
| **Estado** | Aprobado |

#### Editar oportunidad

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-O-002 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | OpportunityListPage, OpportunityDetailPage, OpportunityFormPage |
| **Precondiciones** | Oportunidad creada |
| **Pasos** | Abrir detalle, editar, modificar name, guardar. |
| **Resultado esperado** | Name actualizado visible |
| **Resultado obtenido** | Name actualizado visible |
| **Estado** | Aprobado |

#### Eliminar oportunidad

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-O-003 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | OpportunityListPage |
| **Precondiciones** | Oportunidad creada |
| **Pasos** | En listado, menú, Delete, confirmar. |
| **Resultado esperado** | Oportunidad no visible en listado |
| **Resultado obtenido** | Oportunidad no visible en listado |
| **Estado** | Aprobado |

#### Rechazar name vacío

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-O-004 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | OpportunityFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, dejar name vacío, guardar. |
| **Resultado esperado** | Mensaje de error indicando name requerido |
| **Resultado obtenido** | Mensaje de error indicando name requerido |
| **Estado** | Aprobado |

#### Rechazar close_date vacío

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-O-005 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | OpportunityFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar name válido y close_date vacío, guardar. |
| **Resultado esperado** | Mensaje de error indicando close_date requerido |
| **Resultado obtenido** | Mensaje de error indicando close_date requerido |
| **Estado** | Aprobado |

---

### 5.6 Contracts (PE-CT)

El módulo de contratos cubre creación, edición, eliminación y validaciones.

#### Crear contrato

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-CT-001 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ContractListPage, ContractFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Navegar a contratos, crear con title, value y currency. |
| **Resultado esperado** | Contrato creado y visible en listado |
| **Resultado obtenido** | Contrato creado y visible en listado |
| **Estado** | Aprobado |

#### Editar contrato

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-CT-002 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ContractListPage, ContractFormPage |
| **Precondiciones** | Contrato creado |
| **Pasos** | Abrir menú desde listado, Update, modificar title, guardar. |
| **Resultado esperado** | Title actualizado visible |
| **Resultado obtenido** | Title actualizado visible |
| **Estado** | Aprobado |

#### Eliminar contrato y verificar que desaparece de la lista

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-CT-003 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ContractListPage |
| **Precondiciones** | Contrato creado |
| **Pasos** | En listado, menú, Delete, confirmar. |
| **Resultado esperado** | Contrato no visible en listado |
| **Resultado obtenido** | Contrato no visible en listado |
| **Estado** | Aprobado |

#### Rechazar title con menos de 3 caracteres

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-CT-004 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ContractFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar title de 2 caracteres y currency, guardar. |
| **Resultado esperado** | Mensaje de error indicando mínimo 3 caracteres |
| **Resultado obtenido** | Mensaje de error indicando mínimo 3 caracteres |
| **Estado** | Aprobado |

#### Rechazar title mayor a 255 caracteres

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-CT-005 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ContractFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar title de 256 caracteres y currency, guardar. |
| **Resultado esperado** | Mensaje de error indicando límite de 255 caracteres |
| **Resultado obtenido** | Mensaje de error indicando límite de 255 caracteres |
| **Estado** | Aprobado |

#### Rechazar value vacío

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-CT-006 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ContractFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar title válido, value vacío y currency, guardar. |
| **Resultado esperado** | Mensaje de error indicando value requerido |
| **Resultado obtenido** | Mensaje de error indicando value requerido |
| **Estado** | Aprobado |

#### Rechazar description mayor a 255 caracteres

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-CT-007 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ContractFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar title válido, currency y description de 256 caracteres, guardar. |
| **Resultado esperado** | Mensaje de error indicando límite de 255 caracteres |
| **Resultado obtenido** | Mensaje de error indicando límite de 255 caracteres |
| **Estado** | Aprobado |

---

### 5.7 Products (PE-P)

El módulo de productos cubre creación, eliminación y validaciones.

#### Crear producto

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-P-001 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ProductListPage, ProductFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Navegar a productos, crear con name, sku, unit_price, currency y type. |
| **Resultado esperado** | Producto creado y visible en listado |
| **Resultado obtenido** | Producto creado y visible en listado |
| **Estado** | Aprobado |

#### Eliminar producto y verificar que desaparece de la lista

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-P-002 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ProductListPage |
| **Precondiciones** | Producto creado |
| **Pasos** | En listado, menú, Delete, confirmar. |
| **Resultado esperado** | Producto no visible en listado |
| **Resultado obtenido** | Producto no visible en listado |
| **Estado** | Aprobado |

#### Rechazar name vacío

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-P-003 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ProductFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, dejar name vacío, guardar. |
| **Resultado esperado** | Mensaje de error indicando name requerido |
| **Resultado obtenido** | Mensaje de error indicando name requerido |
| **Estado** | Aprobado |

#### Rechazar SKU mayor a 100 caracteres

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-P-004 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ProductFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar name válido, sku de 101 caracteres y unit_price, guardar. |
| **Resultado esperado** | Mensaje de error indicando límite de 100 caracteres |
| **Resultado obtenido** | Mensaje de error indicando límite de 100 caracteres |
| **Estado** | Aprobado |

#### Rechazar name mayor a 255 caracteres

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-P-005 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ProductFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, ingresar name de 256 caracteres y unit_price, guardar. |
| **Resultado esperado** | Mensaje de error indicando límite de 255 caracteres |
| **Resultado obtenido** | Mensaje de error indicando límite de 255 caracteres |
| **Estado** | Aprobado |

---

### 5.8 Targets (PE-TG)

El módulo de targets cubre creación, edición, eliminación y validaciones.

#### Crear target

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-TG-001 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | TargetListPage, TargetFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Navegar a targets, crear con last_name y company. |
| **Resultado esperado** | Target creado y visible en listado |
| **Resultado obtenido** | Target creado y visible en listado |
| **Estado** | Aprobado |

#### Editar target

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-TG-002 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | TargetListPage, TargetFormPage |
| **Precondiciones** | Target creado |
| **Pasos** | Abrir menú, Update, modificar last_name, guardar. |
| **Resultado esperado** | last_name actualizado visible |
| **Resultado obtenido** | last_name actualizado visible |
| **Estado** | Aprobado |

#### Eliminar target y verificar que desaparece de la lista

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-TG-003 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | TargetListPage |
| **Precondiciones** | Target creado |
| **Pasos** | En listado, buscar, menú, Delete, confirmar. |
| **Resultado esperado** | Target no visible en listado |
| **Resultado obtenido** | Target no visible en listado |
| **Estado** | Aprobado |

#### Rechazar target sin last_name ni company

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-TG-004 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | TargetFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Abrir formulario, dejar last_name y company vacíos, guardar. |
| **Resultado esperado** | Mensaje de error indicando last_name o company requerido |
| **Resultado obtenido** | Mensaje de error indicando last_name o company requerido |
| **Estado** | Aprobado |

---

### 5.9 Target Lists (PE-TL)

El módulo de target lists cubre creación y eliminación.

#### Crear lista de targets

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-TL-001 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | TargetListListPage, TargetListFormPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Navegar a target lists, crear con name. |
| **Resultado esperado** | Lista creada y visible en listado |
| **Resultado obtenido** | Lista creada y visible en listado |
| **Estado** | Aprobado |

#### Eliminar lista de targets y verificar que desaparece

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-TL-002 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | TargetListListPage |
| **Precondiciones** | Lista creada |
| **Pasos** | En listado, menú, Delete, confirmar. |
| **Resultado esperado** | Lista no visible en listado |
| **Resultado obtenido** | Lista no visible en listado |
| **Estado** | Aprobado |

---

### 5.10 Tasks (PE-T)

El módulo de tareas cubre creación vinculada a cuenta y validaciones.

#### Crear tarea vinculada a cuenta

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-T-001 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | TaskFormPage |
| **Precondiciones** | Cuenta existente, sesión de admin |
| **Pasos** | Abrir detalle de cuenta, click en "+" de Tasks, llenar title, content, priority y assignedTo, guardar. |
| **Resultado esperado** | Tarea creada |
| **Resultado obtenido** | Tarea creada |
| **Estado** | Aprobado |

#### Rechazar title con menos de 3 caracteres

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-T-002 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | TaskFormPage |
| **Precondiciones** | Cuenta existente, sesión de admin |
| **Pasos** | Abrir formulario de tarea, ingresar title de 2 caracteres, guardar. |
| **Resultado esperado** | Mensaje de error indicando mínimo 3 caracteres |
| **Resultado obtenido** | Mensaje de error indicando mínimo 3 caracteres |
| **Estado** | Aprobado |

---

### 5.11 Activities (PE-AC)

El módulo de actividades cubre creación desde detalle de entidad, verificación en feed y validaciones.

#### Crear actividad y verificar en feed

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-AC-001 |
| **Navegador** | Chromium (Aprobado) · Firefox (Flaky) |
| **Page Object** | ActivityFeedPage, ActivityFormPage |
| **Precondiciones** | Cuenta existente, sesión de admin |
| **Pasos** | Abrir detalle de cuenta, click en pestaña Activities, click en Log Activity, seleccionar type "call", ingresar title y date, guardar. Verificar en feed. |
| **Resultado esperado** | Actividad creada y visible en el feed de Activities |
| **Resultado obtenido** | Chromium: actividad visible. Firefox: intermitente — elemento no encontrado en el feed tras creación |
| **Estado** | Aprobado (Chromium) · Flaky (Firefox) |

#### Rechazar title vacío en actividad

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-AC-002 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | ActivityFeedPage, ActivityFormPage |
| **Precondiciones** | Cuenta existente, sesión de admin |
| **Pasos** | Abrir formulario de actividad, dejar title vacío, guardar. |
| **Resultado esperado** | Mensaje de error indicando title requerido |
| **Resultado obtenido** | Mensaje de error indicando title requerido |
| **Estado** | Aprobado |

---

### 5.12 Audit Log (PE-AU)

El módulo de auditoría verifica el registro de acciones al crear y eliminar entidades.

#### Ciclo completo crear — eliminar cuenta

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-AU-001 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | AccountListPage, AuditLogPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Crear cuenta, eliminarla, verificar que desaparece del listado. |
| **Resultado esperado** | Cuenta eliminada del listado activo |
| **Resultado obtenido** | Cuenta eliminada del listado activo |
| **Estado** | Aprobado |

#### Verificar registro de auditoría al crear cuenta

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-AU-002 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | AuditLogPage |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Crear cuenta con nombre único, navegar a Audit Log. |
| **Resultado esperado** | Entrada visible con acción "created" y el nombre de la cuenta |
| **Resultado obtenido** | Entrada visible con acción "created" y el nombre de la cuenta |
| **Estado** | Aprobado |

---

### 5.13 Control de acceso (PE-R)

El módulo de permisos verifica que los roles restrinjan operaciones críticas.

#### User no puede restaurar cuenta

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-R-001 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | PermissionsPage |
| **Precondiciones** | Sesión de user |
| **Pasos** | Navegar al listado de cuentas. |
| **Resultado esperado** | Botón de Restore no visible |
| **Resultado obtenido** | Botón de Restore no visible |
| **Estado** | Aprobado |

#### User no puede restaurar contacto

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-R-002 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | PermissionsPage |
| **Precondiciones** | Sesión de user |
| **Pasos** | Navegar al listado de contactos. |
| **Resultado esperado** | Botón de Restore no visible |
| **Resultado obtenido** | Botón de Restore no visible |
| **Estado** | Aprobado |

#### User no puede restaurar lead

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-R-003 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | PermissionsPage |
| **Precondiciones** | Sesión de user |
| **Pasos** | Navegar al listado de leads. |
| **Resultado esperado** | Botón de Restore no visible |
| **Resultado obtenido** | Botón de Restore no visible |
| **Estado** | Aprobado |

#### User no puede restaurar contrato

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-R-004 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | PermissionsPage |
| **Precondiciones** | Sesión de user |
| **Pasos** | Navegar al listado de contratos. |
| **Resultado esperado** | Botón de Restore no visible |
| **Resultado obtenido** | Botón de Restore no visible |
| **Estado** | Aprobado |

#### User no puede eliminar productos

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-R-005 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | PermissionsPage |
| **Precondiciones** | Sesión de user |
| **Pasos** | Navegar a productos. |
| **Resultado esperado** | Botón de "New Product" no visible |
| **Resultado obtenido** | Botón de "New Product" no visible |
| **Estado** | Aprobado |

#### User no puede eliminar target list

| Campo | Detalle |
| :--- | :--- |
| **ID** | PE-R-006 |
| **Navegador** | Chromium / Firefox |
| **Page Object** | PermissionsPage |
| **Precondiciones** | Sesión de user |
| **Pasos** | Navegar a target lists, abrir menú de una lista. |
| **Resultado esperado** | Opción de Delete no visible |
| **Resultado obtenido** | Opción de Delete no visible |
| **Estado** | Aprobado |

---

### 5.14 Ciclo de venta completo (E2E-FULL)

Los tests de ciclo completo validan flujos end-to-end entre múltiples entidades. Cada test se ejecuta con `test.setTimeout(60_000)`.

#### E2E-FULL-001: Ciclo de venta completo (Admin)

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-001 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Crear cuenta, contacto, producto, oportunidad, contrato. Verificar en reporte de ventas. |
| **Resultado esperado** | Todas las entidades creadas, visibles y relacionadas correctamente |
| **Resultado obtenido** | Todas las entidades creadas, visibles y relacionadas correctamente |
| **Estado** | Aprobado |

#### E2E-FULL-002: Conversión de Lead (Admin)

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-002 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Crear lead, simular conversión creando account + contact, agregar actividad. |
| **Resultado esperado** | Lead convertido, cuenta y contacto creados, actividad registrada |
| **Resultado obtenido** | Lead convertido, cuenta y contacto creados, actividad registrada |
| **Estado** | Aprobado |

#### E2E-FULL-003: Pipeline de ventas con producto (Manager)

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-003 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesión de manager |
| **Pasos** | Manager crea producto, oportunidad, contrato. Admin verifica visibilidad. |
| **Resultado esperado** | Entidades creadas por manager visibles para admin |
| **Resultado obtenido** | Entidades creadas por manager visibles para admin |
| **Estado** | Aprobado |

#### E2E-FULL-004: Target List como campaña (Admin)

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-004 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Crear targets, target list, verificar ambos y simular conversión a account. |
| **Resultado esperado** | Targets y lista creados, conversión exitosa |
| **Resultado obtenido** | Targets y lista creados, conversión exitosa |
| **Estado** | Aprobado |

#### E2E-FULL-005: Actividades y tareas en Account

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-005 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Crear account, agregar actividad y tarea, verificar en el feed. |
| **Resultado esperado** | Actividad y tarea visibles en el feed de la cuenta |
| **Resultado obtenido** | Actividad y tarea visibles en el feed de la cuenta |
| **Estado** | Aprobado |

#### E2E-FULL-006: Borrado lógico y restauración (Admin)

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-006 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Crear account, eliminar, verificar en audit log y restaurar. |
| **Resultado esperado** | Cuenta eliminada, entrada en auditoría, cuenta restaurada visible |
| **Resultado obtenido** | Cuenta eliminada, entrada en auditoría, cuenta restaurada visible |
| **Estado** | Aprobado |

#### E2E-FULL-007: Control de permisos multi-rol (Admin vs User)

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-007 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesiones de admin y user |
| **Pasos** | User no puede restaurar ni eliminar, admin sí puede. |
| **Resultado esperado** | Permisos respetados según rol |
| **Resultado obtenido** | Permisos respetados según rol |
| **Estado** | Aprobado |

#### E2E-FULL-008: Auditoría completa (Admin)

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-008 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Crear, editar, eliminar account y verificar acciones en audit log. |
| **Resultado esperado** | Entradas de auditoría para crear, editar y eliminar |
| **Resultado obtenido** | Entradas de auditoría para crear, editar y eliminar |
| **Estado** | Aprobado |

#### E2E-FULL-009: Contrato con lifecycle completo (Manager)

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-009 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesión de manager |
| **Pasos** | Manager crea, edita, elimina contrato y valida errores. |
| **Resultado esperado** | Ciclo de vida completo del contrato ejecutado por manager |
| **Resultado obtenido** | Ciclo de vida completo del contrato ejecutado por manager |
| **Estado** | Aprobado |

#### E2E-FULL-010: Oportunidad con lifecycle de estados (Admin)

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-010 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Crear oportunidad, editar, crear contrato y verificar en reportes. |
| **Resultado esperado** | Oportunidad editada, contrato creado, ambos visibles en reportes |
| **Resultado obtenido** | Oportunidad editada, contrato creado, ambos visibles en reportes |
| **Estado** | Aprobado |

#### E2E-FULL-011: Asignación de producto a cuenta (Admin)

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-011 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Crear producto y cuenta, verificar ambos en sus listados. |
| **Resultado esperado** | Producto y cuenta creados y visibles |
| **Resultado obtenido** | Producto y cuenta creados y visibles |
| **Estado** | Aprobado |

#### E2E-FULL-012: Lead con verificación de detalle

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-012 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Crear lead y verificar en listado y detalle. |
| **Resultado esperado** | Lead visible en listado con datos correctos en detalle |
| **Resultado obtenido** | Lead visible en listado con datos correctos en detalle |
| **Estado** | Aprobado |

#### E2E-FULL-013: Colaboración multi-rol (Manager + User)

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-013 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesiones de manager y admin |
| **Pasos** | Manager crea account, admin crea contrato y ambos verifican. |
| **Resultado esperado** | Entidades creadas por distintos roles visibles para ambos |
| **Resultado obtenido** | Entidades creadas por distintos roles visibles para ambos |
| **Estado** | Aprobado |

#### E2E-FULL-014: Borrado en cascada lógico (Admin)

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-014 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Crear account, contact y activity, eliminar account y verificar en audit. |
| **Resultado esperado** | Account eliminada, entradas de auditoría registradas |
| **Resultado obtenido** | Account eliminada, entradas de auditoría registradas |
| **Estado** | Aprobado |

#### E2E-FULL-015: Reporte de ventas con datos completos (Admin)

| Campo | Detalle |
| :--- | :--- |
| **ID** | E2E-FULL-015 |
| **Navegador** | Chromium / Firefox |
| **Precondiciones** | Sesión de admin |
| **Pasos** | Crear datos completos del ciclo de venta y verificar en reporte de ventas. |
| **Resultado esperado** | Reporte muestra datos correctos del ciclo completo |
| **Resultado obtenido** | Reporte muestra datos correctos del ciclo completo |
| **Estado** | Aprobado |

---

## 6. Análisis de resultados

### 6.1 Análisis por navegador

| Navegador | Tests | Aprobados | Flaky | Observaciones |
| --- | :---: | :---: | :---: | --- |
| Chromium | 64 | 64 | 0 | Sin incidencias. Tiempo promedio: ~3.0 s/test. |
| Firefox | 64 | 63 | 1 | 1 flaky en PE-AC-001. Tiempo promedio: ~4.4 s/test. |

### 6.2 Tests flaky

| ID | Test | Navegador | Error | Causa probable |
| --- | --- | --- | --- | --- |
| PE-AC-001 | Crear actividad y verificar en feed | Firefox | `expect(locator).toBeVisible()` — elemento no encontrado | Timing en la carga asíncrona del feed de actividades |

### 6.3 Análisis general

**Fortalezas:**

- CRUD completo funcional en todas las entidades principales.
- Validaciones de formulario correctas en todos los módulos.
- Borrado lógico operativo en todas las entidades evaluadas.
- Control de acceso por rol funcionando correctamente.
- 15 flujos end-to-end del ciclo de venta completo ejecutados exitosamente en ambos navegadores.

**Observaciones:**

- Products, Tasks y Target Lists tienen alcance reducido según el alcance del frontend.
- La suite completa se ejecuta en ~6 minutos con ambos navegadores.

---

## 7. Conclusiones y recomendaciones

### Conclusiones

1. La suite E2E comprende **64 casos de prueba** en **13 módulos**, ejecutados en Chromium y Firefox.
2. Tasa de éxito del **99.2%** (127 de 128 ejecuciones exitosas).
3. Chromium logró 100% de éxito; Firefox 98.6% con 1 test flaky.
4. No se detectaron defectos críticos en las operaciones CRUD del CRM.
5. Los 15 flujos end-to-end pasaron en ambos navegadores.
6. El control de acceso por roles funciona correctamente en todos los escenarios.

### Recomendaciones

1. Estabilizar PE-AC-001 en Firefox: agregar `waitFor` explícito en `ActivityFeedPage.expectActivityVisible()`.
2. Monitorear tests flaky en ejecuciones sucesivas de CI.
3. ConsiderarWebKit como tercer navegador para mayor cobertura cross-browser.
