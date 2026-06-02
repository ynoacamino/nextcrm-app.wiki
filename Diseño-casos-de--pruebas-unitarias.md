> **Equipo:** Pseudoxyops perpulchra
> **Proyecto:** NextCRM · CRM open-source sobre Next.js 16 / React 19 / TypeScript / Prisma 7 / PostgreSQL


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


## 1. Introducción
### 1.1. Propósito
El propósito de este documento es definir y estructurar el **diseño de casos de prueba unitarios** para el núcleo del sistema **NextCRM**, con el fin de asegurar la calidad técnica y la corrección de la lógica de negocio mediante la aplicación de técnicas de prueba de caja negra y caja blanca. A diferencia de las pruebas funcionales, este diseño busca validar que cada unidad de código (Server Actions, funciones puras y esquemas de validación) opere de forma **aislada** y responda correctamente ante datos válidos, valores límite y escenarios de error, utilizando **dobles de prueba** (mocks, stubs) para sustituir dependencias como la base de datos Prisma o servicios de Next.js.

### 1.2. Alcance
El alcance de este documento se limita exclusivamente a las pruebas unitarias de las piezas que componen el **CRM Básico** y las **Capas Transversales** de NextCRM:

*   **Entidades CRM Core:** Gestión de Cuentas (Accounts), Contactos (Contacts), Leads (Prospectos), Oportunidades (Opportunities) y Contratos (Contracts), incluyendo sus Server Actions y validaciones.
*   **Lógica Transversal:** Motor de auditoría (`diffObjects`), lógica de borrado lógico (*soft delete*) y el ensamblado de vínculos de actividades.
*   **Exclusiones:** Se excluyen explícitamente las pruebas de integración, sistema, E2E, y funciones avanzadas como la IA (agente E2B), búsqueda semántica (pgvector), procesos de Inngest y el servidor MCP.

### 1.3. Referencias
Para la elaboración de este diseño se han tomado como base los siguientes estándares y documentos técnicos:
*   **ISO/IEC/IEEE 29119:** Estándar internacional para pruebas de software.
*   **Plan de Pruebas Unitarias — NextCRM (v1.0):** Documento de gestión que define la estrategia de mocking y herramientas (Jest/RTL).
*   **INFO_DISENO.md:** Especificaciones técnicas sobre la ausencia de esquemas Zod en ciertos módulos, restricciones de base de datos y lógica algorítmica extraída del repositorio.
*   **Repositorio NextCRM (Fork):** [https://github.com/ynoacamino/nextcrm-app](https://github.com/ynoacamino/nextcrm-app).
*   **Documentación de Jest y React Testing Library:** Referencias para la implementación de aserciones y mocks de entorno.

## 2. Unidades y Requisitos Técnicos a Cubrir
A continuación, se detallan las unidades de código del core de **NextCRM** y los requisitos técnicos de lógica o validación que serán cubiertos por el conjunto de pruebas unitarias elaborado:


| Módulo        | Cód. Unidad | Ubicación                      | Nombre de la Unidad  | Descripción resumida                           | Prioridad |
| ------------- | ----------- | ------------------------------ | -------------------- | ---------------------------------------------- | --------- |
| Cuentas       | U-ACC-01    | `actions/accounts.ts`          | `createAccount`      | Creación de cuentas y validación de duplicados | Alta      |
| Cuentas       | U-ACC-02    | `actions/accounts.ts`          | `updateAccount`      | Actualización y control de concurrencia        | Alta      |
| Cuentas       | U-ACC-03    | `actions/accounts.ts`          | `deleteAccount`      | Borrado lógico de cuentas                      | Media     |
| Contactos     | U-CON-01    | `actions/contacts.ts`          | `createContact`      | Creación y validación de contactos             | Alta      |
| Contactos     | U-CON-02    | `actions/contacts.ts`          | `updateContact`      | Actualización de contactos                     | Media     |
| Contactos     | U-CON-03    | `actions/contacts.ts`          | `deleteContact`      | Borrado lógico de contactos                    | Media     |
| Leads         | U-LEA-01    | `actions/leads/create-lead.ts` | `createLead`         | Creación de prospectos y validación de campos  | Alta      |
| Leads         | U-LEA-02    | `actions/leads/update-lead.ts` | `updateLead`         | Actualización de prospectos                    | Alta      |
| Leads         | U-LEA-03    | `actions/reports/leads.ts`     | `getConversionRate`  | Cálculo de métricas de conversión              | Media     |
| Oportunidades | U-OPP-01    | `actions/opportunities.ts`     | `createOpportunity`  | Creación y validación de montos                | Alta      |
| Oportunidades | U-OPP-02    | `actions/opportunities.ts`     | `updateOpportunity`  | Gestión de etapas de venta                     | Alta      |
| Contratos     | U-CTR-01    | `lib/validations/contracts.ts` | Validaciones Zod     | Validación de contratos y moneda               | Alta      |
| Contratos     | U-CTR-02    | `actions/contracts.ts`         | `updateContract`     | Gestión de fechas y renovaciones               | Alta      |
| Auditoría     | U-AUD-01    | `lib/utils.ts`                 | `diffObjects`        | Detección y registro de cambios                | Alta      |
| Auditoría     | U-AUD-02    | `lib/audit-log.ts`             | `audit-log`          | Construcción del payload de auditoría          | Media     |
| Transversal   | U-TRA-01    | `lib/create-safe-action.ts`    | `create-safe-action` | Manejo centralizado de errores                 | Alta      |
| Transversal   | U-TRA-02    | `lib/auth-server.ts`           | `auth-server`        | Validación de autorización y sesión            | Alta      |
| Transversal   | U-TRA-03    | `lib/activity-linker.ts`       | `activity-linker`    | Asociación de actividades con entidades        | Media     |


## 3. Metodología de Diseño
Para garantizar una cobertura técnica superior al 90% de las unidades core de NextCRM, y siguiendo las directrices del Plan de Pruebas Unitarias, se emplean las siguientes técnicas de diseño:

### 3.1. Técnicas de Caja Negra
Estas técnicas se enfocan en la validación de los datos de entrada que reciben las Server Actions y los esquemas Zod, tratándolos como una interfaz de entrada y salida aislada.

*   3.1.1. Partición de Equivalencia:
    *   **Justificación:** Se utiliza para clasificar las entradas en grupos válidos e inválidos, reduciendo el número de casos sin perder eficacia. En NextCRM, es vital para el módulo de **Contratos**, donde se dividen las entradas en clases como "Moneda ISO válida (3 chars)" e "Inválida", o en **Oportunidades**, para diferenciar entre "Cadenas numéricas procesables" y "No numéricas (NaN)" que podrían romper el `parseFloat` del handler.
*   3.1.2. Análisis de Valores Límite:
    *   **Justificación:** El sistema cuenta con restricciones críticas en la base de datos y esquemas Zod (ej. `title` de 3 a 255 caracteres o `currency` de longitud fija 3). Se aplica esta técnica para validar los bordes mínimos, máximos y el comportamiento del sistema justo fuera de esos límites para evitar errores de truncamiento en PostgreSQL.
*   3.1.3. Tablas de Decisión:
    *   **Justificación:** Se aplica para modelar reglas de negocio complejas donde el resultado depende de varias condiciones combinadas. Es la técnica principal para probar la lógica de Control de Acceso (`auth-server`), donde la respuesta varía según si la sesión es `null`, si el usuario es `propietario` o si tiene el rol `admin`.
### 3.2. Técnicas de Caja Blanca
A diferencia de las funcionales, las unitarias requieren examinar la estructura interna del código para asegurar que cada línea de lógica sea ejecutada.

*   3.2.1. Cobertura de Caminos (Branch Coverage):
    *   **Justificación:** El motor de auditoría `diffObjects` posee un algoritmo de 4 pasos con filtrado de campos internos (`INTERNAL_FIELDS`) y manejo de objetos anidados. Esta técnica asegura que se prueben todas las ramas lógicas: cuando hay cambios, cuando no los hay, cuando el campo es protegido y cuando el valor es `null` o `undefined`.
*   3.2.2. Prueba de Flujos de Error (Error Handling):
    *   **Justificación:** Basado en el flujo detectado en el wrapper `createSafeAction`, se diseñan casos para verificar cómo la unidad responde ante excepciones del handler o fallos en la validación Zod. El objetivo es confirmar que, ante un fallo del mock de Prisma (ej. registro no encontrado), la unidad capture el error y devuelva un objeto estructurado `{ error: "..." }` en lugar de una excepción no controlada.
*   3.2.3. Transición de Estados:
    *   **Justificación:** Se implementa para verificar la integridad de las entidades que cambian de estado, como las Oportunidades o el flujo de **Contratos**. Se valida que las unidades permitan transiciones lógicas (ej. de `NOTSTARTED` a `INPROGRESS`) y bloqueen estados inconsistentes mediante lógica pura mockeada.

### 3.3. Estrategia de Mocking y Aislamiento

## 4. Catálogo de Casos de Prueba Unitarios
### 4.1. Estructura de los Casos de Prueba
### 4.2. Capa Transversal: Auditoría y Utilidades (`diffObjects`)
### 4.3. Módulo de Leads (Prospectos y Conversión)
### 4.4. Módulo de Accounts (Cuentas)
### 4.5. Módulo de Contacts (Contactos)
### 4.6. Módulo de Opportunities (Oportunidades)
### 4.7. Módulo de Contracts (Contratos y Fechas)