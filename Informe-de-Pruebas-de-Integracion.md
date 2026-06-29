# Informe de Pruebas de Integración — NextCRM

> **Equipo:** Pseudoxyops perpulchra
> **Proyecto:** NextCRM · CRM open-source sobre Next.js 16 / React 19 / TypeScript / Prisma 7 / PostgreSQL

---

## Tabla de contenidos

- [1. Introducción](#1-introducción)
  - [1.1 Propósito del documento](#11-propósito-del-documento)
  - [1.2 Objetivos de las pruebas de integración](#12-objetivos-de-las-pruebas-de-integración)
  - [1.3 Alcance](#13-alcance)
  - [1.4 Limitaciones](#14-limitaciones)
- [2. Referencias](#2-referencias)
- [3. Configuración del entorno](#3-configuración-del-entorno)
  - [3.1 Entorno técnico](#31-entorno-técnico)
  - [3.2 Stack de pruebas](#32-stack-de-pruebas)
  - [3.3 Estrategia de autenticación](#33-estrategia-de-autenticación)
- [4. Estrategia de pruebas](#4-estrategia-de-pruebas)
  - [4.1 Enfoque](#41-enfoque)
  - [4.2 Criterios de aprobación](#42-criterios-de-aprobación)
- [5. Ejecución y resultados](#5-ejecución-y-resultados)
  - [5.1 Resumen general](#51-resumen-general)
  - [5.2 Autenticación (PIA)](#52-autenticación-pia)
  - [5.3 Cuentas (PIAC)](#53-cuentas-piac)
  - [5.4 Contactos (PICO)](#54-contactos-pico)
  - [5.5 Leads (PILE)](#55-leads-pile)
  - [5.6 Oportunidades (PIOP)](#56-oportunidades-piop)
  - [5.7 Contratos (PICT)](#57-contratos-pict)
  - [5.8 Actividades (PIACT)](#58-actividades-piact)
  - [5.9 Registro de auditoría (PIAL)](#59-registro-de-auditoría-pial)
  - [5.10 Eliminación lógica (PISD)](#510-eliminación-lógica-pisd)
  - [5.11 Productos (PIPR)](#511-productos-pipr)
- [6. Análisis de resultados](#6-análisis-de-resultados)
  - [6.1 Análisis por módulo](#61-análisis-por-módulo)
  - [6.2 Principales incidencias globales](#62-principales-incidencias-globales)
  - [6.3 Análisis general del sistema](#63-análisis-general-del-sistema)
- [7. Conclusiones y recomendaciones](#7-conclusiones-y-recomendaciones)

---

## 1. Introducción

### 1.1 Propósito del documento

NextCRM es un sistema de gestión de relaciones con el cliente (CRM) desarrollado sobre Next.js 16, React 19, TypeScript, Prisma ORM 7 y PostgreSQL 17. El sistema permite gestionar cuentas, contactos, leads, oportunidades comerciales, contratos y actividades de seguimiento, con autenticación basada en Better Auth y motor de auditoría integrado.

El presente informe documenta los resultados de las pruebas de integración ejecutadas sobre los módulos principales del CRM. A diferencia de las pruebas unitarias, que operan con dependencias mockeadas, las pruebas de integración validan la comunicación real entre Server Actions, base de datos PostgreSQL, motor de auditoría y sistema de autenticación, sin sustitución artificial de componentes.

### 1.2 Objetivos de las pruebas de integración

Las pruebas de integración del CRM de NextCRM tuvieron como objetivos:

- Validar la correcta persistencia de las entidades CRM en PostgreSQL real, incluyendo Accounts, Contacts, Leads, Opportunities, Contracts y Activities.
- Verificar que el motor de auditoría registre correctamente los cambios realizados sobre cada entidad, incluyendo creaciones, actualizaciones y eliminaciones.
- Confirmar que el sistema de autenticación Better Auth otorgue sesiones válidas y las invalide correctamente tras el cierre de sesión.
- Comprobar que la eliminación lógica y su restauración operen sobre la base de datos de forma consistente.
- Validar la integridad referencial entre entidades con relaciones cruzadas.
- Detectar defectos de borde que las pruebas unitarias con mocks no descubren, tales como transacciones Prisma, orden de operaciones y restricciones de claves foráneas.

### 1.3 Alcance

Las pruebas se ejecutaron sobre diez módulos del CRM básico:

| Módulo | Prefijo | Pruebas ejecutadas |
| --- | --- | --- |
| Autenticación | PIA | 19 |
| Cuentas | PIAC | 25 |
| Contactos | PICO | 17 |
| Leads | PILE | 21 |
| Oportunidades | PIOP | 15 |
| Contratos | PICT | 17 |
| Actividades | PIACT | 16 |
| Registro de auditoría | PIAL | 4 |
| Eliminación lógica | PISD | 4 |
| Productos | PIPR | 2 |
| **Total** | | **140** |

Las operaciones evaluadas incluyen creación, consulta, actualización, eliminación lógica, restauración, conversión de leads, cambio de etapa de oportunidades, adición de partidas de contrato, vinculación polimórfica de actividades y asignación de productos.

### 1.4 Limitaciones

Quedan explícitamente fuera del alcance de este informe:

- Pruebas E2E con navegador (Playwright).
- Pruebas de carga, estrés o rendimiento.
- Pruebas de seguridad ofensiva (pentesting).
- Módulos no CRM: Invoices, Projects, Documents, Email, Campaigns, Reports, MCP server, Inngest, búsqueda semántica con pgvector y enriquecimiento con E2B.
- Pruebas de UI frontend, cubiertas por el informe de pruebas funcionales manuales.

---

## 2. Referencias

| Fuente | Descripción |
| --- | --- |
| ISO/IEC/IEEE 29119 | Estándar internacional para pruebas de software. |
| Diseño de Pruebas de Integración de NextCRM | Documento de diseño con catálogo de 130 casos, estrategia Bottom-Up y matriz de trazabilidad. |
| Plan de Pruebas de Integración de NextCRM | Documento de gestión de la fase de integración. |
| Better Auth | Framework de autenticación con plugins de email OTP y admin. |
| Prisma ORM | Cliente y migraciones para PostgreSQL. |
| Next.js Server Actions | Convenciones de invocación y revalidación de caché. |
| Vitest | Framework de pruebas unitarias y de integración. |
| ky | Cliente HTTP minimalista basado en fetch. |

---

## 3. Configuración del entorno

### 3.1 Entorno técnico

| Componente | Versión | Propósito |
| --- | --- | --- |
| Next.js | 16.2.6 | Framework de la aplicación |
| React | 19.2.4 | Capa de UI |
| TypeScript | 5.9.3 | Tipado estático |
| Prisma ORM | 7.6 | ORM sobre PostgreSQL |
| PostgreSQL | 17 | Base de datos relacional |
| Better Auth | 1.6.2 | Autenticación |
| Vitest | 4.1.8 | Test runner de integración |
| Node | >= 22.12.0 | Runtime de Vitest y herramientas |
| ky | ^2.0.2 | Cliente HTTP para los tests |

### 3.2 Stack de pruebas

- Vitest como test runner principal.
- ky como cliente HTTP, elegido por su sintaxis concisa, hooks para extraer cookies, tipado fuerte con TypeScript y compatibilidad con fetch de Node 22 como alternativa nativa.
- Base de datos real PostgreSQL expuesta en localhost:5432 mediante docker-compose.dev.yaml, sin mocks de Prisma ni de Better Auth.

### 3.3 Estrategia de autenticación

El proyecto utiliza Better Auth con email OTP passwordless. Para que los tests obtengan una sesión válida sin enviar correos reales, se aprovecha la utilidad de captura OTP disponible solo en desarrollo:

- Plugin activo solo en entornos dev y test: testUtils({ captureOTP: true }), definido en lib/auth.ts.
- Endpoint de captura: GET /api/auth/test-otp?email=<email>, definido en app/api/auth/test-otp/route.ts.
- Helper de autenticación: tests/integration/helpers/auth.ts, que encapsula el flujo de obtención de cookie.

Requisito: la variable de entorno NODE_ENV debe ser distinta de production y TEST_USER_EMAIL debe apuntar a un usuario válido con userStatus igual a ACTIVE.

---

## 4. Estrategia de pruebas

### 4.1 Enfoque

Se adopta un enfoque Bottom-Up combinado con aislamiento por módulo:

1. Nivel 0 (datos base): fixtures iniciales creados por setup.ts (usuario admin, cuenta, contacto, lead, oportunidad, contrato y actividad base).
2. Nivel 1 (operaciones sin dependencias cruzadas): CRUD básico de cada entidad (PIAC, PICO, PILE, PIOP, PICT).
3. Nivel 2 (operaciones compuestas): conversión de Lead, multi-link de Activity y restauración.
4. Nivel 3 (transversal): Audit Log y Soft Delete, que verifican la integridad del patrón a través de todas las entidades.

Orden de ejecución dentro de la suite: PIA, PIAC, PICO, PILE, PIOP, PICT, PIACT, PIAL y PISD.

### 4.2 Criterios de aprobación

Cada caso de prueba se clasifica en una de tres estados:

- Aprobado: la Server Action o API Route retorna el resultado esperado, los datos se persisten correctamente en PostgreSQL, y el Audit Log registra la entrada correspondiente cuando aplique.
- Observación: la API responde correctamente pero con un comportamiento ambiguo, por ejemplo, devuelve 200 cuando la convención sugeriría un código diferente, o el mensaje no distingue entre creación y actualización.
- Fallo: la Server Action retorna error cuando se esperaba éxito, la base de datos no refleja los cambios, o se produce un error no controlado.

---

## 5. Ejecución y resultados

### 5.1 Resumen general

| Módulo | Pruebas totales | Aprobadas | Fallidas | Tasa de éxito |
| --- | :---: | :---: | :---: | :---: |
| Autenticación (PIA) | 19 | 18 | 1 | 94.7% |
| Cuentas (PIAC) | 25 | 23 | 2 | 92.0% |
| Contactos (PICO) | 17 | 14 | 3 | 82.4% |
| Leads (PILE) | 21 | 19 | 2 | 90.5% |
| Oportunidades (PIOP) | 15 | 15 | 0 | 100.0% |
| Contratos (PICT) | 17 | 15 | 2 | 88.2% |
| Actividades (PIACT) | 16 | 15 | 1 | 93.8% |
| Registro de auditoría (PIAL) | 4 | 4 | 0 | 100.0% |
| Eliminación lógica (PISD) | 4 | 4 | 0 | 100.0% |
| Productos (PIPR) | 2 | 2 | 0 | 100.0% |
| **Total** | **140** | **129** | **11** | **92.1%** |

---

### 5.2 Autenticación (PIA)

El módulo de autenticación valida el flujo de Better Auth basado en email OTP: solicitud de código de verificación, verificación del OTP, obtención y reutilización de sesión, y rechazo de credenciales inválidas.

#### Rechazar correo con formato inválido

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-004 |
| **Método** | POST |
| **Endpoint / Acción** | api/auth/email-otp/send-verification-otp |
| **Parámetros de entrada** | `{ "email": "not-an-email", "type": "sign-in" }` |
| **Resultado esperado** | 400 |
| **Resultado obtenido** | 400 |
| **Estado** | Aprobado |

#### Rechazar solicitud sin tipo de operación

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-005 |
| **Método** | POST |
| **Endpoint / Acción** | api/auth/email-otp/send-verification-otp |
| **Parámetros de entrada** | `{ "email": "admin@example.com" }` |
| **Resultado esperado** | 400 |
| **Resultado obtenido** | 400 |
| **Estado** | Aprobado |

#### Rechazar tipo de operación inválido en solicitud de OTP

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-016 |
| **Método** | POST |
| **Endpoint / Acción** | api/auth/email-otp/send-verification-otp |
| **Parámetros de entrada** | `{ "email": "admin@example.com", "type": "admin" }` |
| **Resultado esperado** | 400 |
| **Resultado obtenido** | 400 |
| **Estado** | Aprobado |

#### Rechazar OTP que no coincide con el valor capturado

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-009 |
| **Método** | POST |
| **Endpoint / Acción** | api/auth/sign-in/email-otp |
| **Parámetros de entrada** | `{ "email": "admin@example.com", "otp": "incorrecto" }` |
| **Resultado esperado** | 400 |
| **Resultado obtenido** | 400 |
| **Estado** | Aprobado |

#### Rechazar OTP con caracteres no numéricos

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-010 |
| **Método** | POST |
| **Endpoint / Acción** | api/auth/sign-in/email-otp |
| **Parámetros de entrada** | `{ "email": "admin@example.com", "otp": "abcdef" }` |
| **Resultado esperado** | 400 |
| **Resultado obtenido** | 400 |
| **Estado** | Aprobado |

#### Rechazar OTP vacío

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-011 |
| **Método** | POST |
| **Endpoint / Acción** | api/auth/sign-in/email-otp |
| **Parámetros de entrada** | `{ "email": "admin@example.com", "otp": "" }` |
| **Resultado esperado** | 400 |
| **Resultado obtenido** | 400 |
| **Estado** | Aprobado |

#### Rechazar OTP para correo no registrado

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-017 |
| **Método** | POST |
| **Endpoint / Acción** | api/auth/sign-in/email-otp |
| **Parámetros de entrada** | `{ "email": "unregistered@example.com", "otp": "123456" }` |
| **Resultado esperado** | 400 |
| **Resultado obtenido** | 400 |
| **Estado** | Aprobado |

#### Rechazar OTP expirado

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-018 |
| **Método** | POST |
| **Endpoint / Acción** | api/auth/sign-in/email-otp |
| **Parámetros de entrada** | `{ "email": "admin@example.com", "otp": "123456" }` |
| **Resultado esperado** | 400 |
| **Resultado obtenido** | 400 |
| **Estado** | Aprobado |

#### Solicitar código de verificación para correo registrado con tipo sign-in

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-001 |
| **Método** | POST |
| **Endpoint / Acción** | api/auth/email-otp/send-verification-otp |
| **Parámetros de entrada** | `{ "email": "admin@example.com", "type": "sign-in" }` |
| **Resultado esperado** | 200 |
| **Resultado obtenido** | 200 |
| **Estado** | Aprobado |

#### Capturar código de verificación generado mediante mecanismo de pruebas

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-002 |
| **Método** | POST |
| **Endpoint / Acción** | api/auth/email-otp/send-verification-otp |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Código obtenido exitosamente |
| **Resultado obtenido** | Código obtenido exitosamente |
| **Estado** | Aprobado |

#### Confirmar persistencia del registro de verificación con fecha de expiración

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-003 |
| **Método** | POST |
| **Endpoint / Acción** | api/auth/email-otp/send-verification-otp |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Registro persistido de forma correcta |
| **Resultado obtenido** | Registro persistido de forma correcta |
| **Estado** | Aprobado |

#### Retornar información de sesión con cookie válida

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-012 |
| **Método** | GET |
| **Endpoint / Acción** | api/auth/get-session |
| **Parámetros de entrada** | Encabezado de cookie de sesión activa |
| **Resultado esperado** | 200 |
| **Resultado obtenido** | 200 |
| **Estado** | Aprobado |

#### Retornar sesión nula con cookie inválida

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-013 |
| **Método** | GET |
| **Endpoint / Acción** | api/auth/get-session |
| **Parámetros de entrada** | Encabezado de cookie de sesión inválida |
| **Resultado esperado** | 200 |
| **Resultado obtenido** | 200 |
| **Estado** | Aprobado |

#### Confirmar accesibilidad de página sign-in sin bucle de redirección

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-014 |
| **Método** | GET |
| **Endpoint / Acción** | /sign-in |
| **Parámetros de entrada** | Encabezado de cookie de sesión activa |
| **Resultado esperado** | Doscientos o trescientos siete |
| **Resultado obtenido** | Doscientos o trescientos siete |
| **Estado** | Aprobado |

#### Confirmar que usuario autenticado tiene userStatus=ACTIVE en BD

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-015 |
| **Método** | GET |
| **Endpoint / Acción** | api/auth/get-session |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Estado activo en base de datos |
| **Resultado obtenido** | Estado activo en base de datos |
| **Estado** | Aprobado |

#### Invalidar cookie de sesión tras cierre de sesión

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-019 |
| **Método** | POST |
| **Endpoint / Acción** | api/auth/sign-out |
| **Parámetros de entrada** | — |
| **Resultado esperado** | 200 o redirect |
| **Resultado obtenido** | AssertionError: expected 415 to be 200 // Object.is equality |
| **Estado** | Fallo |

#### Obtener información del usuario con cookie válida

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-006 |
| **Método** | GET |
| **Endpoint / Acción** | api/auth/get-session |
| **Parámetros de entrada** | Encabezado de cookie de sesión activa |
| **Resultado esperado** | 200 |
| **Resultado obtenido** | 200 |
| **Estado** | Aprobado |

#### Reutilizar cookie de sesión en segunda llamada consecutiva

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-007 |
| **Método** | GET |
| **Endpoint / Acción** | api/auth/get-session |
| **Parámetros de entrada** | Encabezado de cookie de sesión activa |
| **Resultado esperado** | 200 |
| **Resultado obtenido** | 200 |
| **Estado** | Aprobado |

#### Confirmar existencia de registro de sesión en BD

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIA-008 |
| **Método** | GET |
| **Endpoint / Acción** | api/auth/get-session |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Registro de sesión activo |
| **Resultado obtenido** | Registro de sesión activo |
| **Estado** | Aprobado |

---

### 5.3 Cuentas (PIAC)

El módulo de cuentas cubre el ciclo de vida completo: creación, consulta, actualización, eliminación lógica, restauración por administrador, gestión de observadores y listados ordenados.

#### Retornar identificador de la nueva cuenta al crearla con datos válidos

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-001 |
| **Método** | Server Action |
| **Endpoint / Acción** | createAccount |
| **Parámetros de entrada** | `{ "name": "PIAC-001 + timestamp", "office_phone": "+51 1 555 0100", "email": "piac001@example.test", "website": "https://piac001.example.test", "billing_city": "Lima", "billing_country": "Peru" }` |
| **Resultado esperado** | Identificador de cuenta generado |
| **Resultado obtenido** | Identificador de cuenta generado |
| **Estado** | Aprobado |

#### Persists the account row in crm_Accounts

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-002 |
| **Método** | Server Action |
| **Endpoint / Acción** | createAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Fila persistida en crm_Accounts |
| **Resultado obtenido** | Fila persistida en crm_Accounts |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=created

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-003 |
| **Método** | Server Action |
| **Endpoint / Acción** | createAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Entrada de auditoría creada |
| **Resultado obtenido** | Entrada de auditoría creada |
| **Estado** | Aprobado |

#### Enviar evento crm/account.saved a Inngest

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-004 |
| **Método** | Server Action |
| **Endpoint / Acción** | createAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Evento despachado correctamente |
| **Resultado obtenido** | Evento despachado correctamente |
| **Estado** | Aprobado |

#### Rechazar creación de cuenta con correo corporativo duplicado

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-026 |
| **Método** | Server Action |
| **Endpoint / Acción** | createAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error de conflicto: correo duplicado |
| **Resultado obtenido** | AssertionError: expected undefined to be defined |
| **Estado** | Fallo |

#### Sets deletedAt and deletedBy on the row

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-010 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteAccount |
| **Parámetros de entrada** | `{ "id": "ctx.account.id" }` |
| **Resultado esperado** | Fecha y usuario de eliminación registrados |
| **Resultado obtenido** | Fecha y usuario de eliminación registrados |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=deleted

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-011 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Entrada de auditoría creada con éxito |
| **Resultado obtenido** | Entrada de auditoría creada con éxito |
| **Estado** | Aprobado |

#### Excluir cuenta eliminada lógicamente de resultados de getAccountById

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-012 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Retorno nulo al buscar cuenta eliminada |
| **Resultado obtenido** | Retorno nulo al buscar cuenta eliminada |
| **Estado** | Aprobado |

#### Rechazar eliminación de cuenta que ya fue eliminada lógicamente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-028 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error de conflicto: cuenta ya eliminada o 404 |
| **Resultado obtenido** | AssertionError: expected undefined to be defined |
| **Estado** | Fallo |

#### Retornar cuenta activa al consultarla por ID existente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-005 |
| **Método** | Server Action |
| **Endpoint / Acción** | getAccountById |
| **Parámetros de entrada** | `{ "id": "ctx.account.id" }` |
| **Resultado esperado** | Datos de cuenta recuperados exitosamente |
| **Resultado obtenido** | Datos de cuenta recuperados exitosamente |
| **Estado** | Aprobado |

#### Retornar nulo al buscar por ID inexistente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-006 |
| **Método** | Server Action |
| **Endpoint / Acción** | getAccountById |
| **Parámetros de entrada** | `{ "id": "00000000-0000-0000-0000-000000000999" }` |
| **Resultado esperado** | Retorno nulo |
| **Resultado obtenido** | Retorno nulo |
| **Estado** | Aprobado |

#### Retornar nulo al buscar cuenta eliminada lógicamente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-007 |
| **Método** | Server Action |
| **Endpoint / Acción** | getAccountById |
| **Parámetros de entrada** | `{ "id": "softDeletedId" }` |
| **Resultado esperado** | Retorno nulo |
| **Resultado obtenido** | Retorno nulo |
| **Estado** | Aprobado |

#### Retornar listado de cuentas ordenadas alfabéticamente ascendente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-019 |
| **Método** | Server Action |
| **Endpoint / Acción** | getAccounts |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Listado de cuentas ordenadas |
| **Resultado obtenido** | Listado de cuentas ordenadas |
| **Estado** | Aprobado |

#### Incluir cuenta de pruebas en listado de cuentas activas

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-020 |
| **Método** | Server Action |
| **Endpoint / Acción** | getAccounts |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Cuenta de fixture incluida en el listado |
| **Resultado obtenido** | Cuenta de fixture incluida en el listado |
| **Estado** | Aprobado |

#### Excluir cuentas eliminadas lógicamente del listado

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-021 |
| **Método** | Server Action |
| **Endpoint / Acción** | getAccounts |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Cuentas eliminadas lógicamente ausentes en el listado |
| **Resultado obtenido** | Cuentas eliminadas lógicamente ausentes en el listado |
| **Estado** | Aprobado |

#### Restaurar cuenta con rol admin, limpiar deletedAt/deletedBy

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-013 |
| **Método** | Server Action |
| **Endpoint / Acción** | restoreAccount |
| **Parámetros de entrada** | `{ "id": "ctx.account.id" }` |
| **Resultado esperado** | Campos de eliminación lógica reseteados a nulo |
| **Resultado obtenido** | Campos de eliminación lógica reseteados a nulo |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=restored

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-014 |
| **Método** | Server Action |
| **Endpoint / Acción** | restoreAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Entrada de auditoría de restauración creada con éxito |
| **Resultado obtenido** | Entrada de auditoría de restauración creada con éxito |
| **Estado** | Aprobado |

#### Confirmar visibilidad de cuenta restaurada en consultas activas

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-015 |
| **Método** | Server Action |
| **Endpoint / Acción** | restoreAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Cuenta visible para búsquedas activas |
| **Resultado obtenido** | Cuenta visible para búsquedas activas |
| **Estado** | Aprobado |

#### Rechazar restauración cuando el usuario no es administrador

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-016 |
| **Método** | Server Action |
| **Endpoint / Acción** | restoreAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error Forbidden y estado eliminado persistente |
| **Resultado obtenido** | Error Forbidden y estado eliminado persistente |
| **Estado** | Aprobado |

#### Rechazar restauración de cuenta que no se encuentra eliminada

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-029 |
| **Método** | Server Action |
| **Endpoint / Acción** | restoreAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error de validación: cuenta no eliminada |
| **Resultado obtenido** | Error de validación: cuenta no eliminada |
| **Estado** | Aprobado |

#### Persistir nuevos valores modificados

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-008 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateAccount |
| **Parámetros de entrada** | `{ "id": "ctx.account.id", "name": "NEW_NAME", "office_phone": "NEW_PHONE", "billing_city": "Arequipa" }` |
| **Resultado esperado** | Valores actualizados en base de datos |
| **Resultado obtenido** | Valores actualizados en base de datos |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=updated y diff de cambios

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-009 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Registro de auditoría generado con los cambios |
| **Resultado obtenido** | Registro de auditoría generado con los cambios |
| **Estado** | Aprobado |

#### Registrar observación de cuenta en AccountWatchers

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-017 |
| **Método** | Server Action |
| **Endpoint / Acción** | watchAccount |
| **Parámetros de entrada** | `{ "account_id": "ctx.account.id" }` |
| **Resultado esperado** | Registro creado en AccountWatchers |
| **Resultado obtenido** | Registro creado en AccountWatchers |
| **Estado** | Aprobado |

#### Eliminar registro de observación de cuenta en AccountWatchers

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-018 |
| **Método** | Server Action |
| **Endpoint / Acción** | unwatchAccount |
| **Parámetros de entrada** | `{ "account_id": "ctx.account.id" }` |
| **Resultado esperado** | Registro eliminado de AccountWatchers |
| **Resultado obtenido** | Registro eliminado de AccountWatchers |
| **Estado** | Aprobado |

#### Rechazar observación duplicada de cuenta

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAC-030 |
| **Método** | Server Action |
| **Endpoint / Acción** | watchAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error de conflicto: ya se está observando o 409 |
| **Resultado obtenido** | Error de conflicto: ya se está observando o 409 |
| **Estado** | Aprobado |

---

### 5.4 Contactos (PICO)

El módulo de contactos valida la creación, consulta, actualización, eliminación lógica y listado de contactos asociados a cuentas.

#### Retornar identificador del nuevo contacto al crearlo con datos válidos

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-001 |
| **Método** | Server Action |
| **Endpoint / Acción** | createContact |
| **Parámetros de entrada** | `{ "first_name": "PICO-001", "last_name": "Test Contact", "email": "pico001@example.test", "assigned_account": "ctx.account.id" }` |
| **Resultado esperado** | Identificador de contacto generado |
| **Resultado obtenido** | Identificador de contacto generado |
| **Estado** | Aprobado |

#### Persistir contacto en crm_Contacts con los valores provistos

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-002 |
| **Método** | Server Action |
| **Endpoint / Acción** | createContact |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Contacto persistido en crm_Contacts |
| **Resultado obtenido** | Contacto persistido en crm_Contacts |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=created

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-003 |
| **Método** | Server Action |
| **Endpoint / Acción** | createContact |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Entrada de auditoría creada |
| **Resultado obtenido** | Entrada de auditoría creada |
| **Estado** | Aprobado |

#### Enviar evento crm/contact.saved a Inngest

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-004 |
| **Método** | Server Action |
| **Endpoint / Acción** | createContact |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Evento despachado correctamente |
| **Resultado obtenido** | Evento despachado correctamente |
| **Estado** | Aprobado |

#### Convertir assigned_account vacío a nulo sin error en PostgreSQL

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-015 |
| **Método** | Server Action |
| **Endpoint / Acción** | createContact |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error de creación: UUID vacío inválido |
| **Resultado obtenido** | AssertionError: expected 'Failed to create contact' to be undefined |
| **Estado** | Fallo |

#### Rechazar creación de contacto con cuenta asociada inexistente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-017 |
| **Método** | Server Action |
| **Endpoint / Acción** | createContact |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error de clave foránea / no encontrado |
| **Resultado obtenido** | AssertionError: expected undefined to be defined |
| **Estado** | Fallo |

#### Sets deletedAt and deletedBy on the row

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-010 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteContact |
| **Parámetros de entrada** | `{ "id": "ctx.contact.id" }` |
| **Resultado esperado** | Fecha y usuario de eliminación registrados |
| **Resultado obtenido** | Fecha y usuario de eliminación registrados |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=deleted

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-011 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteContact |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Entrada de auditoría creada con éxito |
| **Resultado obtenido** | Entrada de auditoría creada con éxito |
| **Estado** | Aprobado |

#### Excluir contacto eliminado lógicamente de resultados de getContact

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-012 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteContact |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Retorno nulo al buscar contacto eliminado |
| **Resultado obtenido** | Retorno nulo al buscar contacto eliminado |
| **Estado** | Aprobado |

#### Rechazar restauración de contacto si su cuenta asociada está eliminada

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-018 |
| **Método** | Server Action |
| **Endpoint / Acción** | restoreContact |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error de validación: cuenta asociada está borrada |
| **Resultado obtenido** | AssertionError: expected undefined to be defined |
| **Estado** | Fallo |

#### Retornar contacto activo al consultarlo por ID existente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-005 |
| **Método** | Server Action |
| **Endpoint / Acción** | getContact |
| **Parámetros de entrada** | `{ "id": "ctx.contact.id" }` |
| **Resultado esperado** | Datos de contacto recuperados exitosamente |
| **Resultado obtenido** | Datos de contacto recuperados exitosamente |
| **Estado** | Aprobado |

#### Retornar nulo al buscar por ID inexistente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-006 |
| **Método** | Server Action |
| **Endpoint / Acción** | getContact |
| **Parámetros de entrada** | `{ "id": "00000000-0000-0000-0000-000000000999" }` |
| **Resultado esperado** | Retorno nulo |
| **Resultado obtenido** | Retorno nulo |
| **Estado** | Aprobado |

#### Returns null for a soft-deleted contact

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-007 |
| **Método** | Server Action |
| **Endpoint / Acción** | getContact |
| **Parámetros de entrada** | `{ "id": "softDeletedId" }` |
| **Resultado esperado** | Retorno nulo |
| **Resultado obtenido** | Retorno nulo |
| **Estado** | Aprobado |

#### Retornar contactos activos asociados a una cuenta específica

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-013 |
| **Método** | Server Action |
| **Endpoint / Acción** | getContactsByAccountId |
| **Parámetros de entrada** | `{ "accountId": "ctx.account.id" }` |
| **Resultado esperado** | Listado de contactos activos de la cuenta |
| **Resultado obtenido** | Listado de contactos activos de la cuenta |
| **Estado** | Aprobado |

#### Excluir contactos eliminados lógicamente del listado de la cuenta

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-014 |
| **Método** | Server Action |
| **Endpoint / Acción** | getContactsByAccountId |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Contactos eliminados lógicamente ausentes en el listado |
| **Resultado obtenido** | Contactos eliminados lógicamente ausentes en el listado |
| **Estado** | Aprobado |

#### Persistir nuevos valores modificados

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-008 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateContact |
| **Parámetros de entrada** | `{ "id": "ctx.contact.id", "first_name": "NEW_FIRST_NAME", "email": "NEW_EMAIL" }` |
| **Resultado esperado** | Valores actualizados en base de datos |
| **Resultado obtenido** | Valores actualizados en base de datos |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=updated y diff

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICO-009 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateContact |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Registro de auditoría generado con los cambios |
| **Resultado obtenido** | Registro de auditoría generado con los cambios |
| **Estado** | Aprobado |

---

### 5.5 Leads (PILE)

El módulo de leads valida la creación, consulta, actualización, eliminación lógica y conversión de un target en cuenta y contacto.

#### Retornar identificadores de cuenta y contacto generados al convertir target

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-013 |
| **Método** | Server Action |
| **Endpoint / Acción** | convertTarget |
| **Parámetros de entrada** | `{ "id": "targetId" }` |
| **Resultado esperado** | Identificadores de cuenta y contacto retornados |
| **Resultado obtenido** | Identificadores de cuenta y contacto retornados |
| **Estado** | Aprobado |

#### Crear cuenta con datos de compañía al convertir target

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-014 |
| **Método** | Server Action |
| **Endpoint / Acción** | convertTarget |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Cuenta persistida en la base de datos |
| **Resultado obtenido** | Cuenta persistida en la base de datos |
| **Estado** | Aprobado |

#### Crear contacto enlazado a la cuenta al convertir target

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-015 |
| **Método** | Server Action |
| **Endpoint / Acción** | convertTarget |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Contacto persistido y enlazado a la cuenta |
| **Resultado obtenido** | Contacto persistido y enlazado a la cuenta |
| **Estado** | Aprobado |

#### Actualizar target con identificadores de conversión para trazabilidad

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-016 |
| **Método** | Server Action |
| **Endpoint / Acción** | convertTarget |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Target actualizado con identificadores de conversión |
| **Resultado obtenido** | Target actualizado con identificadores de conversión |
| **Estado** | Aprobado |

#### Rechazar conversión de target ya convertido previamente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-021 |
| **Método** | Server Action |
| **Endpoint / Acción** | convertTarget |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error de validación: target ya convertido |
| **Resultado obtenido** | AssertionError: Expected convertTarget to fail, but it succeeded |
| **Estado** | Fallo |

#### Rechazar conversión de target inexistente o eliminado

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-022 |
| **Método** | Server Action |
| **Endpoint / Acción** | convertTarget |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error: Target no encontrado o 404 |
| **Resultado obtenido** | Error: Target no encontrado o 404 |
| **Estado** | Aprobado |

#### Returns a data payload with the new lead id

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-001 |
| **Método** | Server Action |
| **Endpoint / Acción** | createLead |
| **Parámetros de entrada** | `{ "first_name": "PILE-001", "last_name": "Test Lead", "email": "pile001@example.test", "company": "PILE-001 Company" }` |
| **Resultado esperado** | Identificador de lead generado |
| **Resultado obtenido** | Identificador de lead generado |
| **Estado** | Aprobado |

#### Persistir lead en crm_Leads con los valores provistos

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-002 |
| **Método** | Server Action |
| **Endpoint / Acción** | createLead |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Lead persistido en crm_Leads |
| **Resultado obtenido** | Lead persistido en crm_Leads |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=created

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-003 |
| **Método** | Server Action |
| **Endpoint / Acción** | createLead |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Entrada de auditoría creada |
| **Resultado obtenido** | Entrada de auditoría creada |
| **Estado** | Aprobado |

#### Enviar evento crm/lead.saved a Inngest

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-004 |
| **Método** | Server Action |
| **Endpoint / Acción** | createLead |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Evento despachado correctamente |
| **Resultado obtenido** | Evento despachado correctamente |
| **Estado** | Aprobado |

#### Rechazar vinculación de lead a cuenta eliminada lógicamente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-020 |
| **Método** | Server Action |
| **Endpoint / Acción** | createLead |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error de validación: cuenta asociada está borrada |
| **Resultado obtenido** | AssertionError: expected undefined to be defined |
| **Estado** | Fallo |

#### Sets deletedAt and deletedBy on the row

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-010 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteLead |
| **Parámetros de entrada** | `{ "id": "ctx.lead.id" }` |
| **Resultado esperado** | Fecha y usuario de eliminación registrados |
| **Resultado obtenido** | Fecha y usuario de eliminación registrados |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=deleted

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-011 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteLead |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Entrada de auditoría creada con éxito |
| **Resultado obtenido** | Entrada de auditoría creada con éxito |
| **Estado** | Aprobado |

#### Excluir lead eliminado lógicamente de resultados de getLead

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-012 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteLead |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Retorno nulo al buscar lead eliminado |
| **Resultado obtenido** | Retorno nulo al buscar lead eliminado |
| **Estado** | Aprobado |

#### Retornar lead activo al consultarlo por ID existente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-005 |
| **Método** | Server Action |
| **Endpoint / Acción** | getLead |
| **Parámetros de entrada** | `{ "id": "ctx.lead.id" }` |
| **Resultado esperado** | Datos de lead recuperados exitosamente |
| **Resultado obtenido** | Datos de lead recuperados exitosamente |
| **Estado** | Aprobado |

#### Retornar nulo al buscar por ID inexistente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-006 |
| **Método** | Server Action |
| **Endpoint / Acción** | getLead |
| **Parámetros de entrada** | `{ "id": "00000000-0000-0000-0000-000000000999" }` |
| **Resultado esperado** | Retorno nulo |
| **Resultado obtenido** | Retorno nulo |
| **Estado** | Aprobado |

#### Returns null for a soft-deleted lead

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-007 |
| **Método** | Server Action |
| **Endpoint / Acción** | getLead |
| **Parámetros de entrada** | `{ "id": "softDeletedId" }` |
| **Resultado esperado** | Retorno nulo |
| **Resultado obtenido** | Retorno nulo |
| **Estado** | Aprobado |

#### Retornar leads activos incluyendo el lead de pruebas

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-017 |
| **Método** | Server Action |
| **Endpoint / Acción** | getLeads |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Listado de leads activos con el lead del fixture incluido |
| **Resultado obtenido** | Listado de leads activos con el lead del fixture incluido |
| **Estado** | Aprobado |

#### Excluir leads eliminados lógicamente del listado

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-018 |
| **Método** | Server Action |
| **Endpoint / Acción** | getLeads |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Leads eliminados lógicamente ausentes en el listado |
| **Resultado obtenido** | Leads eliminados lógicamente ausentes en el listado |
| **Estado** | Aprobado |

#### Persistir nuevos valores modificados

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-008 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateLead |
| **Parámetros de entrada** | `{ "id": "ctx.lead.id", "firstName": "NEW_FIRST_NAME", "company": "NEW_COMPANY" }` |
| **Resultado esperado** | Valores actualizados en base de datos |
| **Resultado obtenido** | Valores actualizados en base de datos |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=updated y diff

| Campo | Detalle |
| :--- | :--- |
| **ID** | PILE-009 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateLead |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Registro de auditoría generado con los cambios |
| **Resultado obtenido** | Registro de auditoría generado con los cambios |
| **Estado** | Aprobado |

---

### 5.6 Oportunidades (PIOP)

El módulo de oportunidades cubre la creación, consulta, actualización, cambio de etapa de ventas y cierre (ganado o perdido).

#### Actualizar etapa de ventas de la oportunidad

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-010 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateOpportunity |
| **Parámetros de entrada** | `{ "id": "ctx.opportunity.id", "sales_stage": "newStageId" }` |
| **Resultado esperado** | Etapa de venta actualizada en la base de datos |
| **Resultado obtenido** | Etapa de venta actualizada en la base de datos |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría al cambiar etapa de ventas

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-011 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateOpportunity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Auditoría de cambio de etapa creada con éxito |
| **Resultado obtenido** | Auditoría de cambio de etapa creada con éxito |
| **Estado** | Aprobado |

#### Cerrar oportunidad como perdida (Closed Lost)

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-014 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateOpportunity |
| **Parámetros de entrada** | `{ "id": "ctx.opportunity.id", "sales_stage": "lostStageId" }` |
| **Resultado esperado** | Etapa establecida en Closed Lost |
| **Resultado obtenido** | Etapa establecida en Closed Lost |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría al cerrar oportunidad como perdida

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-015 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateOpportunity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Auditoría de etapa Closed Lost registrada con éxito |
| **Resultado obtenido** | Auditoría de etapa Closed Lost registrada con éxito |
| **Estado** | Aprobado |

#### Cerrar oportunidad como ganada (Closed Won)

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-012 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateOpportunity |
| **Parámetros de entrada** | `{ "id": "ctx.opportunity.id", "sales_stage": "wonStageId" }` |
| **Resultado esperado** | Etapa establecida en Closed Won |
| **Resultado obtenido** | Etapa establecida en Closed Won |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría al cerrar oportunidad como ganada

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-013 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateOpportunity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Auditoría de etapa Closed Won registrada con éxito |
| **Resultado obtenido** | Auditoría de etapa Closed Won registrada con éxito |
| **Estado** | Aprobado |

#### Returns a data payload with the new opportunity id

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-001 |
| **Método** | Server Action |
| **Endpoint / Acción** | createOpportunity |
| **Parámetros de entrada** | `{ "name": "PIOP-001 Test Opportunity", "account": "ctx.account.id", "sales_stage": "ctx.stageId", "budget": "15000.00", "expected_revenue": "1500.00" }` |
| **Resultado esperado** | Identificador de oportunidad generado |
| **Resultado obtenido** | Identificador de oportunidad generado |
| **Estado** | Aprobado |

#### Persistir oportunidad en crm_Opportunities con los valores provistos

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-002 |
| **Método** | Server Action |
| **Endpoint / Acción** | createOpportunity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Oportunidad persistida en crm_Opportunities |
| **Resultado obtenido** | Oportunidad persistida en crm_Opportunities |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=created

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-003 |
| **Método** | Server Action |
| **Endpoint / Acción** | createOpportunity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Entrada de auditoría creada |
| **Resultado obtenido** | Entrada de auditoría creada |
| **Estado** | Aprobado |

#### Enviar evento crm/opportunity.saved a Inngest

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-004 |
| **Método** | Server Action |
| **Endpoint / Acción** | createOpportunity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Evento despachado correctamente |
| **Resultado obtenido** | Evento despachado correctamente |
| **Estado** | Aprobado |

#### Retornar oportunidad activa al consultarla por ID existente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-005 |
| **Método** | Server Action |
| **Endpoint / Acción** | getOpportunity |
| **Parámetros de entrada** | `{ "id": "ctx.opportunity.id" }` |
| **Resultado esperado** | Datos de la oportunidad recuperados exitosamente |
| **Resultado obtenido** | Datos de la oportunidad recuperados exitosamente |
| **Estado** | Aprobado |

#### Retornar nulo al buscar por ID inexistente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-006 |
| **Método** | Server Action |
| **Endpoint / Acción** | getOpportunity |
| **Parámetros de entrada** | `{ "id": "00000000-0000-0000-0000-000000000999" }` |
| **Resultado esperado** | Retorno nulo |
| **Resultado obtenido** | Retorno nulo |
| **Estado** | Aprobado |

#### Retornar nulo al buscar oportunidad eliminada lógicamente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-007 |
| **Método** | Server Action |
| **Endpoint / Acción** | getOpportunity |
| **Parámetros de entrada** | `{ "id": "softDeletedId" }` |
| **Resultado esperado** | Retorno nulo |
| **Resultado obtenido** | Retorno nulo |
| **Estado** | Aprobado |

#### Persistir nuevos valores modificados

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-008 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateOpportunity |
| **Parámetros de entrada** | `{ "id": "ctx.opportunity.id", "name": "NEW_NAME", "budget": "NEW_BUDGET" }` |
| **Resultado esperado** | Valores actualizados en base de datos |
| **Resultado obtenido** | Valores actualizados en base de datos |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=updated y diff

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIOP-009 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateOpportunity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Registro de auditoría generado con los cambios |
| **Resultado obtenido** | Registro de auditoría generado con los cambios |
| **Estado** | Aprobado |

---

### 5.7 Contratos (PICT)

El módulo de contratos valida la creación, consulta, actualización, eliminación lógica y adición de partidas de contrato con cálculo de totales acumulados.

#### Registrar partida de contrato con cálculos de totales correctos

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-008 |
| **Método** | Server Action |
| **Endpoint / Acción** | addContractLineItem |
| **Parámetros de entrada** | `{ "contractId": "ctx.contract.id", "productId": "ctx.product.id", "quantity": 2, "unit_price": "150.00", "discount_type": "PERCENTAGE", "discount_value": "10.00" }` |
| **Resultado esperado** | Partida de contrato persistida con totales correctos |
| **Resultado obtenido** | Partida de contrato persistida con totales correctos |
| **Estado** | Aprobado |

#### Actualizar valor total del contrato padre con suma acumulativa

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-009 |
| **Método** | Server Action |
| **Endpoint / Acción** | addContractLineItem |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Valor total del contrato padre actualizado |
| **Resultado obtenido** | Valor total del contrato padre actualizado |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría al crear partida de contrato

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-010 |
| **Método** | Server Action |
| **Endpoint / Acción** | addContractLineItem |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Entrada de auditoría creada para la partida de contrato |
| **Resultado obtenido** | Entrada de auditoría creada para la partida de contrato |
| **Estado** | Aprobado |

#### Persistir contrato correctamente en crm_Contracts

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-001 |
| **Método** | Server Action |
| **Endpoint / Acción** | createNewContract |
| **Parámetros de entrada** | `{ "title": "PICT-001 Test Contract", "value": "15000.00", "account": "ctx.account.id", "assigned_to": "ctx.ownerId", "currency": "USD" }` |
| **Resultado esperado** | Contrato persistido en crm_Contracts |
| **Resultado obtenido** | Contrato persistido en crm_Contracts |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=created al crear

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-002 |
| **Método** | Server Action |
| **Endpoint / Acción** | createNewContract |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Entrada de auditoría creada |
| **Resultado obtenido** | Entrada de auditoría creada |
| **Estado** | Aprobado |

#### Rechazar creación de contrato con valor no numérico

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-014 |
| **Método** | Server Action |
| **Endpoint / Acción** | createNewContract |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error de validación: monto no numérico |
| **Resultado obtenido** | Error de validación: monto no numérico |
| **Estado** | Aprobado |

#### Rechazar creación de contrato con moneda distinto de 3 caracteres

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-015 |
| **Método** | Server Action |
| **Endpoint / Acción** | createNewContract |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error de validación: longitud de moneda incorrecta |
| **Resultado obtenido** | Error de validación: longitud de moneda incorrecta |
| **Estado** | Aprobado |

#### Rechazar creación de contrato con fecha de fin anterior a inicio

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-016 |
| **Método** | Server Action |
| **Endpoint / Acción** | createNewContract |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error de validación: fecha de fin anterior al inicio |
| **Resultado obtenido** | AssertionError: expected undefined to be defined |
| **Estado** | Fallo |

#### Rechazar creación de contrato con valor negativo

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-017 |
| **Método** | Server Action |
| **Endpoint / Acción** | createNewContract |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error de validación: valor negativo |
| **Resultado obtenido** | AssertionError: expected undefined to be defined |
| **Estado** | Fallo |

#### Establecer deletedAt y deletedBy al eliminar contrato lógicamente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-011 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteContract |
| **Parámetros de entrada** | `{ "id": "ctx.contract.id" }` |
| **Resultado esperado** | Fecha y usuario de eliminación registrados |
| **Resultado obtenido** | Fecha y usuario de eliminación registrados |
| **Estado** | Aprobado |

#### Excluir contrato eliminado lógicamente de resultados de getContract

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-012 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteContract |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Retorno nulo al buscar contrato eliminado |
| **Resultado obtenido** | Retorno nulo al buscar contrato eliminado |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=deleted

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-013 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteContract |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Entrada de auditoría creada con éxito |
| **Resultado obtenido** | Entrada de auditoría creada con éxito |
| **Estado** | Aprobado |

#### Retornar contrato activo al consultarlo por ID existente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-003 |
| **Método** | Server Action |
| **Endpoint / Acción** | getContract |
| **Parámetros de entrada** | `{ "id": "ctx.contract.id" }` |
| **Resultado esperado** | Datos del contrato recuperados exitosamente |
| **Resultado obtenido** | Datos del contrato recuperados exitosamente |
| **Estado** | Aprobado |

#### Retornar nulo al buscar por ID inexistente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-004 |
| **Método** | Server Action |
| **Endpoint / Acción** | getContract |
| **Parámetros de entrada** | `{ "id": "00000000-0000-0000-0000-000000000999" }` |
| **Resultado esperado** | Retorno nulo |
| **Resultado obtenido** | Retorno nulo |
| **Estado** | Aprobado |

#### Retornar nulo al buscar contrato eliminado lógicamente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-005 |
| **Método** | Server Action |
| **Endpoint / Acción** | getContract |
| **Parámetros de entrada** | `{ "id": "softDeletedId" }` |
| **Resultado esperado** | Retorno nulo |
| **Resultado obtenido** | Retorno nulo |
| **Estado** | Aprobado |

#### Persistir nuevos valores modificados del contrato en BD

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-006 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateContract |
| **Parámetros de entrada** | `{ "id": "ctx.contract.id", "title": "NEW_TITLE", "value": "NEW_VALUE" }` |
| **Resultado esperado** | Valores actualizados en base de datos |
| **Resultado obtenido** | Valores actualizados en base de datos |
| **Estado** | Aprobado |

#### Registrar entrada de auditoría con action=updated y diff

| Campo | Detalle |
| :--- | :--- |
| **ID** | PICT-007 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateContract |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Registro de auditoría generado con los cambios |
| **Resultado obtenido** | Registro de auditoría generado con los cambios |
| **Estado** | Aprobado |

---

### 5.8 Actividades (PIACT)

El módulo de actividades valida la creación con vínculo polimórfico a una o varias entidades, consulta por entidad, actualización, cambio de estado y eliminación lógica.

#### Cambiar estado de actividad a completado

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-010 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateActivity |
| **Parámetros de entrada** | `{ "id": "activityId", "status": "completed" }` |
| **Resultado esperado** | Estado completado guardado en la base de datos |
| **Resultado obtenido** | Estado completado guardado en la base de datos |
| **Estado** | Aprobado |

#### Cambiar estado de actividad a cancelado

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-011 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateActivity |
| **Parámetros de entrada** | `{ "id": "activityId", "status": "cancelled" }` |
| **Resultado esperado** | Estado cancelado guardado en la base de datos |
| **Resultado obtenido** | Estado cancelado guardado en la base de datos |
| **Estado** | Aprobado |

#### Persistir actividad vinculada a múltiples entidades

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-003 |
| **Método** | Server Action |
| **Endpoint / Acción** | createActivity |
| **Parámetros de entrada** | `{ "type": "meeting", "title": "PIACT-002 Test Meeting", "description": "PIACT-002 Description", "status": "scheduled", "links": [ { "entityType": "account", "entityId": "ctx.account.id" }, { "entityType": "contact", "entityId": "ctx.contact.id" }, { "entityType": "opportunity", "entityId": "ctx.opportunity.id" } ] }` |
| **Resultado esperado** | Actividad de tipo reunión guardada con éxito |
| **Resultado obtenido** | Actividad de tipo reunión guardada con éxito |
| **Estado** | Aprobado |

#### Registrar relaciones con múltiples entidades en tabla de enlaces

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-004 |
| **Método** | Server Action |
| **Endpoint / Acción** | createActivity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Múltiples enlaces de actividad persistidos |
| **Resultado obtenido** | Múltiples enlaces de actividad persistidos |
| **Estado** | Aprobado |

#### Persistir actividad de tipo nota vinculada a una única entidad

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-001 |
| **Método** | Server Action |
| **Endpoint / Acción** | createActivity |
| **Parámetros de entrada** | `{ "type": "note", "title": "PIACT-001 Test Note", "description": "PIACT-001 Description", "status": "completed", "links": [ { "entityType": "account", "entityId": "ctx.account.id" } ] }` |
| **Resultado esperado** | Actividad de tipo nota guardada con éxito |
| **Resultado obtenido** | Actividad de tipo nota guardada con éxito |
| **Estado** | Aprobado |

#### Registrar relación de actividad en tabla de enlaces

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-002 |
| **Método** | Server Action |
| **Endpoint / Acción** | createActivity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Enlace único de actividad persistido |
| **Resultado obtenido** | Enlace único de actividad persistido |
| **Estado** | Aprobado |

#### Rechazar vinculación de actividad a entidad inexistente o eliminada

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-019 |
| **Método** | Server Action |
| **Endpoint / Acción** | createActivity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error: Entidad vinculada no encontrada o borrada |
| **Resultado obtenido** | AssertionError: expected undefined to be defined |
| **Estado** | Fallo |

#### Registrar fecha y usuario al eliminar actividad lógicamente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-014 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteActivity |
| **Parámetros de entrada** | `{ "id": "activityId" }` |
| **Resultado esperado** | Fecha y usuario de eliminación registrados en crm_Activities |
| **Resultado obtenido** | Fecha y usuario de eliminación registrados en crm_Activities |
| **Estado** | Aprobado |

#### Excluir actividad eliminada lógicamente de listados de la entidad

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-015 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteActivity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Actividad eliminada ausente en el listado |
| **Resultado obtenido** | Actividad eliminada ausente en el listado |
| **Estado** | Aprobado |

#### Retornar actividades activas asociadas a una entidad específica

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-005 |
| **Método** | Server Action |
| **Endpoint / Acción** | getActivitiesByEntity |
| **Parámetros de entrada** | `{ "entityType": "account", "entityId": "ctx.account.id" }` |
| **Resultado esperado** | Listado de actividades activas vinculadas |
| **Resultado obtenido** | Listado de actividades activas vinculadas |
| **Estado** | Aprobado |

#### Excluir actividades eliminadas lógicamente del listado de la entidad

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-006 |
| **Método** | Server Action |
| **Endpoint / Acción** | getActivitiesByEntity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Actividades eliminadas lógicamente ausentes en el listado |
| **Resultado obtenido** | Actividades eliminadas lógicamente ausentes en el listado |
| **Estado** | Aprobado |

#### Retornar listado vacío al solicitar actividades para entidad inexistente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-007 |
| **Método** | Server Action |
| **Endpoint / Acción** | getActivitiesByEntity |
| **Parámetros de entrada** | `{ "entityType": "account", "entityId": "00000000-0000-0000-0000-000000000999" }` |
| **Resultado esperado** | Listado vacío y cursor nulo |
| **Resultado obtenido** | Listado vacío y cursor nulo |
| **Estado** | Aprobado |

#### Retornar listado de actividades ordenado descendente por fecha

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-012 |
| **Método** | Server Action |
| **Endpoint / Acción** | getActivitiesByEntity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Listado de actividades ordenadas por fecha de forma descendente |
| **Resultado obtenido** | Listado de actividades ordenadas por fecha de forma descendente |
| **Estado** | Aprobado |

#### Excluir del listado actividades asociadas a otras entidades

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-013 |
| **Método** | Server Action |
| **Endpoint / Acción** | getActivitiesByEntity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Actividades de otras entidades excluidas del listado |
| **Resultado obtenido** | Actividades de otras entidades excluidas del listado |
| **Estado** | Aprobado |

#### Persistir nuevos valores modificados de la actividad

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-008 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateActivity |
| **Parámetros de entrada** | `{ "id": "activityId", "title": "PIACT-004 Updated Title", "status": "completed" }` |
| **Resultado esperado** | Valores actualizados en crm_Activities |
| **Resultado obtenido** | Valores actualizados en crm_Activities |
| **Estado** | Aprobado |

#### Actualizar enlaces eliminando anteriores e insertando nuevos

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIACT-009 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateActivity |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Enlaces actualizados en crm_ActivityLinks |
| **Resultado obtenido** | Enlaces actualizados en crm_ActivityLinks |
| **Estado** | Aprobado |

---

### 5.9 Registro de auditoría (PIAL)

El módulo de auditoría verifica el registro detallado de eventos para creación, modificación y las búsquedas históricas por entidad y por usuario.

#### Registrar entrada de auditoría al crear una cuenta

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAL-001 |
| **Método** | Server Action |
| **Endpoint / Acción** | createAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Registro de auditoría de creación persistido |
| **Resultado obtenido** | Registro de auditoría de creación persistido |
| **Estado** | Aprobado |

#### Filtrar registro de auditoría por tipo e identificador de entidad

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAL-003 |
| **Método** | Server Action |
| **Endpoint / Acción** | getAuditLogByEntity |
| **Parámetros de entrada** | `{ "entityType": "account", "entityId": "accountId" }` |
| **Resultado esperado** | Historial de auditoría para la entidad específica retornado |
| **Resultado obtenido** | Historial de auditoría para la entidad específica retornado |
| **Estado** | Aprobado |

#### Filtrar registro de auditoría administrativamente por tipo y usuario

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAL-004 |
| **Método** | Server Action |
| **Endpoint / Acción** | getAuditLogAdmin |
| **Parámetros de entrada** | `{ "entityType": "account", "userId": "session.userId" }` |
| **Resultado esperado** | Listado administrativo de auditoría retornado |
| **Resultado obtenido** | Listado administrativo de auditoría retornado |
| **Estado** | Aprobado |

#### Registrar diferencias de campos modificados tras actualizar cuenta

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIAL-002 |
| **Método** | Server Action |
| **Endpoint / Acción** | updateAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Registro de auditoría de actualización con historial de cambios persistido |
| **Resultado obtenido** | Registro de auditoría de actualización con historial de cambios persistido |
| **Estado** | Aprobado |

---

### 5.10 Eliminación lógica (PISD)

El módulo transversal de eliminación lógica verifica que el patrón de borrado lógico y restauración opere correctamente en todas las entidades del CRM.

#### Excluir entidades eliminadas lógicamente de consultas generales

| Campo | Detalle |
| :--- | :--- |
| **ID** | PISD-002 |
| **Método** | Server Action |
| **Endpoint / Acción** | getAccounts |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Cuenta eliminada lógicamente ausente en el listado |
| **Resultado obtenido** | Cuenta eliminada lógicamente ausente en el listado |
| **Estado** | Aprobado |

#### Limpiar campos de eliminación lógica tras restaurar entidad

| Campo | Detalle |
| :--- | :--- |
| **ID** | PISD-003 |
| **Método** | Server Action |
| **Endpoint / Acción** | restoreAccount |
| **Parámetros de entrada** | `{ "id": "accountId" }` |
| **Resultado esperado** | Campos deletedAt y deletedBy reseteados a nulo |
| **Resultado obtenido** | Campos deletedAt y deletedBy reseteados a nulo |
| **Estado** | Aprobado |

#### Incluir entidad restaurada en consultas de entidades activas

| Campo | Detalle |
| :--- | :--- |
| **ID** | PISD-004 |
| **Método** | Server Action |
| **Endpoint / Acción** | restoreAccount |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Cuenta restaurada presente en el listado |
| **Resultado obtenido** | Cuenta restaurada presente en el listado |
| **Estado** | Aprobado |

#### Establecer fecha y usuario al eliminar entidad lógicamente

| Campo | Detalle |
| :--- | :--- |
| **ID** | PISD-001 |
| **Método** | Server Action |
| **Endpoint / Acción** | deleteAccount |
| **Parámetros de entrada** | `{ "id": "accountId" }` |
| **Resultado esperado** | Campos deletedAt y deletedBy rellenados en base de datos |
| **Resultado obtenido** | Campos deletedAt y deletedBy rellenados en base de datos |
| **Estado** | Aprobado |

---

### 5.11 Productos (PIPR)

El módulo de productos valida las restricciones de asignación de productos a cuentas, incluyendo restricciones de estado y unicidad.

#### Rechazar asignación de producto inactivo

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIPR-004 |
| **Método** | Server Action |
| **Endpoint / Acción** | assignProduct |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error: Producto no activo |
| **Resultado obtenido** | Error: Producto no activo |
| **Estado** | Aprobado |

#### Rechazar asignación duplicada de producto con asignación activa

| Campo | Detalle |
| :--- | :--- |
| **ID** | PIPR-005 |
| **Método** | Server Action |
| **Endpoint / Acción** | assignProduct |
| **Parámetros de entrada** | — |
| **Resultado esperado** | Error: producto ya asignado |
| **Resultado obtenido** | Error: producto ya asignado |
| **Estado** | Aprobado |

---

## 6. Análisis de resultados

### 6.1 Análisis por módulo

**Autenticación (PIA): 18 aprobados, 1 fallidos de 19 casos (94.7%).**

Los fallos detectados son:

- PIA-019: Invalidar cookie de sesión tras cierre de sesión.

**Cuentas (PIAC): 23 aprobados, 2 fallidos de 25 casos (92.0%).**

Los fallos detectados son:

- PIAC-026: Rechazar creación de cuenta con correo corporativo duplicado.
- PIAC-028: Rechazar eliminación de cuenta que ya fue eliminada lógicamente.

**Contactos (PICO): 14 aprobados, 3 fallidos de 17 casos (82.4%).**

Los fallos detectados son:

- PICO-015: Convertir assigned_account vacío a nulo sin error en PostgreSQL.
- PICO-017: Rechazar creación de contacto con cuenta asociada inexistente.
- PICO-018: Rechazar restauración de contacto si su cuenta asociada está eliminada.

**Leads (PILE): 19 aprobados, 2 fallidos de 21 casos (90.5%).**

Los fallos detectados son:

- PILE-021: Rechazar conversión de target ya convertido previamente.
- PILE-020: Rechazar vinculación de lead a cuenta eliminada lógicamente.

**Oportunidades (PIOP): 15 aprobados, 0 fallidos de 15 casos (100.0%).**

El módulo alcanzó el 100% de aprobación. Todas las operaciones evaluadas funcionaron correctamente.

**Contratos (PICT): 15 aprobados, 2 fallidos de 17 casos (88.2%).**

Los fallos detectados son:

- PICT-016: Rechazar creación de contrato con fecha de fin anterior a inicio.
- PICT-017: Rechazar creación de contrato con valor negativo.

**Actividades (PIACT): 15 aprobados, 1 fallidos de 16 casos (93.8%).**

Los fallos detectados son:

- PIACT-019: Rechazar vinculación de actividad a entidad inexistente o eliminada.

**Registro de auditoría (PIAL): 4 aprobados, 0 fallidos de 4 casos (100.0%).**

El módulo alcanzó el 100% de aprobación. Todas las operaciones evaluadas funcionaron correctamente.

**Eliminación lógica (PISD): 4 aprobados, 0 fallidos de 4 casos (100.0%).**

El módulo alcanzó el 100% de aprobación. Todas las operaciones evaluadas funcionaron correctamente.

**Productos (PIPR): 2 aprobados, 0 fallidos de 2 casos (100.0%).**

El módulo alcanzó el 100% de aprobación. Todas las operaciones evaluadas funcionaron correctamente.

### 6.2 Principales incidencias globales

1. **Validación de integridad referencial ausente.** 7 fallos corresponden a la no validación de la existencia o estado activo de entidades relacionadas antes de crear, restaurar o vincular registros. Los casos afectados son: PIAC-028, PICO-015, PICO-017, PICO-018, PILE-021, PILE-020, PIACT-019.

2. **Restricciones de unicidad faltantes.** 1 fallo indica que el esquema de Prisma no define restricciones de unicidad para campos que deberían ser únicos, como el correo corporativo de cuentas o la relación account-watcher. Casos: PIAC-026.

3. **Validaciones de negocio ausentes en Contracts.** 2 fallos revelan que la Server Action createNewContract no aplica validaciones básicas sobre formato de moneda, coherencia de fechas ni rango de valores numéricos. Casos: PICT-016, PICT-017.

4. **Invalidación de sesión incompleta.** El fallo PIA-019 indica que la operación sign-out no revierte efectivamente la cookie de sesión, lo que representa un riesgo de seguridad en producción.

### 6.3 Análisis general del sistema

El CRM de NextCRM demostró una estabilidad general del 92.1% en las pruebas de integración, con 129 de 140 casos aprobados. Los módulos que alcanzaron el 100% de aprobación reflejan una implementación sólida en áreas críticas del sistema.

Los fallos se concentran en validaciones de borde y restricciones de integridad, no en la lógica central del CRM. Esto sugiere que las Server Actions funcionan correctamente para los flujos felices, pero requieren reforzamiento en la validación de precondiciones antes de ejecutar mutaciones sobre la base de datos.

La tasa de éxito del 92.1% supera el umbral mínimo del 90% establecido en los criterios de finalización del diseño. Los 11 fallos detectados corresponden a defectos reales que deben ser corregidos antes del despliegue en producción, ya que afectan la integridad referencial y la seguridad de las sesiones.

---

## 7. Conclusiones y recomendaciones

Las pruebas de integración permitieron validar que la Web API del CRM cumple satisfactoriamente con su función principal de persistir, consultar y mutar datos en PostgreSQL real. Los módulos que operaron sin defectos reflejan una implementación sólida en áreas críticas del sistema.

Sin embargo, se identificaron 11 defectos distribuidos en múltiples módulos, concentrados en tres patrones:

1. Falta de validación de integridad referencial antes de crear, restaurar o vincular entidades con relaciones cruzadas.
2. Ausencia de restricciones de unicidad en el esquema de Prisma para campos que deben ser únicos.
3. Validaciones de negocio incompletas en la creación de contratos.

Como recomendaciones se sugiere:

- Implementar validación de integridad referencial en todas las Server Actions que crean o restauran entidades con relaciones, verificando que la entidad relacionada exista y se encuentre en estado activo antes de ejecutar la mutación.
- Definir restricciones de unicidad en el esquema de Prisma para el correo corporativo de cuentas y la relación account-watcher, evitando duplicados a nivel de base de datos.
- Agregar validaciones de negocio en createNewContract para código de moneda (longitud exacta de 3 caracteres), orden de fechas (inicio menor o igual a fin) y rango de valores (mayor o igual a cero).
- Corregir la invalidación de sesión en la operación sign-out para que la cookie de sesión pierda efectividad de forma inmediata.
- Mantener la ejecución de la suite de integración en CI para detectar regresiones en cada Pull Request.
