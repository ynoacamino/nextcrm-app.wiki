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
  - [5.11 Catálogo de Products](#511-catálogo-de-products-pipr)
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
- Products: validación de asignación de productos a cuentas (restricciones de estado y unicidad).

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

| Prefijo | Módulo | Casos implementados |
|---|---|---|
| PIA-NNN | Auth | 19 |
| PIAC-NNN | Accounts | 25 |
| PICO-NNN | Contacts | 17 |
| PILE-NNN | Leads | 21 |
| PIOP-NNN | Opportunities | 15 |
| PICT-NNN | Contracts | 17 |
| PIACT-NNN | Activities | 16 |
| PIAL-NNN | Audit Log | 4 |
| PISD-NNN | Soft Delete transversal | 4 |
| PIPR-NNN | Products | 2 |
| Total | | 130 |

Cada identificador se numera correlativamente de 001 a NNN dentro de su prefijo. El sufijo numérico no codifica prioridad ni tipo de caso; esa información se documenta explícitamente en la sección 6. Nota: algunos prefijos presentan saltos en la numeración (por ejemplo, PIA-016 a PIA-019 o PIAC-026 a PIAC-030) porque esos casos se agregaron después del diseño inicial para cubrir validaciones de borde descubiertas durante la implementación.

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

| Módulo | Prefijo | Casos implementados | Casos unitarios relacionados |
|---|---|---|---|
| Auth | PIA | 19 | Cobertura E2E sin unit dedicado |
| Accounts | PIAC | 25 | U-ACC-01..11 |
| Contacts | PICO | 17 | U-CON-01..08 |
| Leads | PILE | 21 | U-LEA-01..07 |
| Opportunities | PIOP | 15 | U-OPP-01..08 |
| Contracts | PICT | 17 | U-CON-01..06 |
| Activities | PIACT | 16 | U-ACT-01..02 |
| Audit Log | PIAL | 4 | U-AUD-01..04 |
| Soft Delete | PISD | 4 | Transversal |
| Products | PIPR | 2 | — |
| Total | | 130 | |

---

# 5. Catálogo de pruebas

## 5.1 Resumen general

El presente diseño contempla 130 casos de prueba de integración distribuidos en diez módulos. Los módulos transversales de Audit Log y Soft Delete verifican el comportamiento correcto en todas las entidades.

- Auth PIA: 19 casos
- Accounts PIAC: 25 casos
- Contacts PICO: 17 casos
- Leads PILE: 21 casos
- Opportunities PIOP: 15 casos
- Contracts PICT: 17 casos
- Activities PIACT: 16 casos
- Audit Log PIAL: 4 casos
- Soft Delete PISD: 4 casos
- Products PIPR: 2 casos

## 5.2 Catálogo de Auth (PIA)

El flujo de autenticación cubre Better Auth basado en correo electrónico y clave de un solo uso. Los casos validan tanto la obtención exitosa de sesión como los rechazos por clave inválida para asegurar que las pruebas puedan autenticarse de manera confiable.

- PIA-001 Solicitar código de verificación para correo electrónico registrado con tipo de inicio de sesión.
- PIA-002 Capturar el código de verificación generado mediante el mecanismo de pruebas.
- PIA-003 Confirmar la persistencia del registro de verificación en la base de datos con su fecha de expiración.
- PIA-004 Rechazar la solicitud de código de verificación cuando la dirección de correo electrónico no posee un formato válido.
- PIA-005 Rechazar la solicitud de código de verificación cuando no se proporciona el tipo de operación requerido.
- PIA-006 Verificar el código de verificación válido y obtener la información del usuario correspondiente a la cookie de sesión.
- PIA-007 Validar la reutilización de la cookie de sesión activa en múltiples llamadas consecutivas.
- PIA-008 Confirmar el almacenamiento del registro de sesión activa en la base de datos para el usuario autenticado.
- PIA-009 Rechazar el inicio de sesión cuando el código de verificación provisto es incorrecto.
- PIA-010 Rechazar la solicitud de inicio de sesión cuando el código de verificación contiene caracteres no numéricos.
- PIA-011 Rechazar la solicitud de inicio de sesión cuando el código de verificación se envía vacío.
- PIA-012 Retornar la información de sesión correcta al presentar una cookie de sesión válida en un endpoint protegido.
- PIA-013 Retornar sesión nula al presentar una cookie de sesión inválida en un endpoint protegido.
- PIA-014 Confirmar que la página de inicio de sesión sea accesible con una cookie de sesión activa sin provocar bucles de redirección.
- PIA-015 Validar en la base de datos que el usuario autenticado posea el estado activo según el contrato establecido.
- PIA-016 Rechazar la solicitud de código de verificación cuando se proporciona un tipo de operación inválido como "admin".
- PIA-017 Rechazar el inicio de sesión cuando el código de verificación se envía para un correo electrónico no registrado.
- PIA-018 Rechazar el inicio de sesión cuando el código de verificación ha expirado.
- PIA-019 Validar que una cookie de sesión previamente activa deje de ser válida tras realizar el cierre de sesión (sign-out).

## 5.3 Catálogo de Accounts (PIAC)

Cubre el ciclo de vida completo de una cuenta, incluyendo la creación, consulta, actualización, eliminación lógica, restauración por administrador, gestión de observadores y listados ordenados de cuentas.

- PIAC-001 Retornar el identificador de la nueva cuenta al crearla con datos válidos.
- PIAC-002 Persistir la cuenta en la tabla correspondiente de la base de datos.
- PIAC-003 Registrar una entrada de auditoría al crear una cuenta.
- PIAC-004 Enviar el evento de cuenta guardada al motor de eventos.
- PIAC-005 Retornar la cuenta correspondiente si existe y está activa.
- PIAC-006 Retornar nulo al buscar una cuenta por un identificador inexistente.
- PIAC-007 Retornar nulo al buscar una cuenta eliminada lógicamente.
- PIAC-008 Persistir los nuevos valores modificados de la cuenta en la base de datos.
- PIAC-009 Registrar una entrada de auditoría detallando los cambios de campos tras actualizar una cuenta.
- PIAC-010 Establecer los campos de eliminación lógica al borrar una cuenta.
- PIAC-011 Registrar una entrada de auditoría al eliminar lógicamente una cuenta.
- PIAC-012 Omitir la cuenta eliminada lógicamente de las consultas directas.
- PIAC-013 Retornar éxito y limpiar los campos de eliminación lógica al restaurar una cuenta.
- PIAC-014 Registrar una entrada de auditoría al restaurar una cuenta.
- PIAC-015 Permitir consultar una cuenta activa tras su restauración.
- PIAC-016 Rechazar la restauración de una cuenta si el usuario no es administrador.
- PIAC-017 Registrar la observación de una cuenta en la base de datos.
- PIAC-018 Eliminar el registro de observación de una cuenta en la base de datos.
- PIAC-019 Retornar el listado de cuentas ordenadas alfabéticamente por su nombre.
- PIAC-020 Incluir la cuenta de pruebas en el listado de cuentas activas.
- PIAC-021 Excluir las cuentas eliminadas lógicamente del listado de cuentas activas.
- PIAC-026 Rechazar la creación de una cuenta cuando el correo corporativo ya existe en otra cuenta.
- PIAC-028 Rechazar la eliminación de una cuenta que ya ha sido eliminada lógicamente.
- PIAC-029 Rechazar la restauración de una cuenta que no se encuentra en estado eliminado.
- PIAC-030 Rechazar el registro de observación duplicada cuando el usuario ya está observando la cuenta.

## 5.4 Catálogo de Contacts (PICO)

Cubre la gestión de contactos asociados a cuentas, la actualización de campos permitidos y el listado de contactos asociados a una cuenta específica.

- PICO-001 Retornar el identificador del nuevo contacto al crearlo con datos válidos.
- PICO-002 Persistir el contacto en la tabla correspondiente de la base de datos.
- PICO-003 Registrar una entrada de auditoría al crear un contacto.
- PICO-004 Enviar el evento de contacto guardado al motor de eventos.
- PICO-005 Retornar el contacto correspondiente si existe y está activo.
- PICO-006 Retornar nulo al buscar un contacto por un identificador inexistente.
- PICO-007 Retornar nulo al buscar un contacto eliminado lógicamente.
- PICO-008 Persistir los nuevos valores modificados del contacto en la base de datos.
- PICO-009 Registrar una entrada de auditoría detallando los cambios de campos tras actualizar un contacto.
- PICO-010 Establecer los campos de eliminación lógica al borrar un contacto.
- PICO-011 Registrar una entrada de auditoría al eliminar lógicamente un contacto.
- PICO-012 Omitir el contacto eliminado lógicamente de las consultas directas.
- PICO-013 Retornar los contactos activos asociados a una cuenta específica.
- PICO-014 Excluir los contactos eliminados lógicamente del listado de contactos de la cuenta.
- PICO-015 Convertir un campo assigned_account vacío a nulo en lugar de causar un error en PostgreSQL.
- PICO-017 Rechazar la creación de un contacto cuando la cuenta asociada no existe en la base de datos.
- PICO-018 Rechazar la restauración de un contacto si su cuenta asociada está eliminada lógicamente.

## 5.5 Catálogo de Leads (PILE)

Cubre la gestión de leads, incluyendo su creación, consulta, actualización, eliminación lógica y la conversión de un lead en una cuenta y un contacto.

- PILE-001 Retornar el identificador del nuevo lead al crearlo con datos válidos.
- PILE-002 Persistir the lead en la tabla correspondiente de la base de datos.
- PILE-003 Registrar una entrada de auditoría al crear un lead.
- PILE-004 Enviar el evento de lead guardado al motor de eventos.
- PILE-005 Retornar el lead correspondiente si existe y está activo.
- PILE-006 Retornar nulo al buscar un lead por un identificador inexistente.
- PILE-007 Retornar nulo al buscar un lead eliminado lógicamente.
- PILE-008 Persistir los nuevos valores modificados del lead en la base de datos.
- PILE-009 Registrar una entrada de auditoría detallando los cambios de campos tras actualizar un lead.
- PILE-010 Establecer los campos de eliminación lógica al borrar un lead.
- PILE-011 Registrar una entrada de auditoría al eliminar lógicamente un lead.
- PILE-012 Omitir el lead eliminado lógicamente de las consultas directas.
- PILE-013 Retornar los identificadores generados de cuenta y contacto al realizar la conversión.
- PILE-014 Crear la cuenta correspondiente con los datos de compañía tras la conversión.
- PILE-015 Crear el contacto correspondiente enlazado a la cuenta tras la conversión.
- PILE-016 Actualizar el estado del target convertido para trazabilidad.
- PILE-017 Retornar los leads activos incluyendo el lead de pruebas.
- PILE-018 Excluir los leads eliminados lógicamente del listado de leads.
- PILE-020 Rechazar la vinculación de un lead a una cuenta que ha sido eliminada lógicamente.
- PILE-021 Rechazar la conversión de un target que ya fue marcado como convertido previamente.
- PILE-022 Rechazar la conversión de un target que no existe o que ha sido eliminado lógicamente.

## 5.6 Catálogo de Opportunities (PIOP)

Cubre la gestión de oportunidades comerciales, incluyendo la actualización del pipeline de ventas, el cambio de etapa y el cierre de oportunidades comerciales.

- PIOP-001 Retornar el identificador de la nueva oportunidad al crearla con datos válidos.
- PIOP-002 Persistir la oportunidad en la tabla correspondiente de la base de datos.
- PIOP-003 Registrar una entrada de auditoría al crear una oportunidad.
- PIOP-004 Enviar el evento de oportunidad guardada al motor de eventos.
- PIOP-005 Retornar la oportunidad correspondiente si existe y está activa.
- PIOP-006 Retornar nulo al buscar una oportunidad por un identificador inexistente.
- PIOP-007 Retornar nulo al buscar una oportunidad eliminada lógicamente.
- PIOP-008 Persistir los nuevos valores modificados de la oportunidad en la base de datos.
- PIOP-009 Registrar una entrada de auditoría detallando los cambios de campos tras actualizar una oportunidad.
- PIOP-010 Actualizar la etapa de ventas de la oportunidad comercial.
- PIOP-011 Registrar una entrada de auditoría al cambiar la etapa de ventas.
- PIOP-012 Establecer la etapa de ventas en Closed Won al cerrar la oportunidad como ganada.
- PIOP-013 Registrar una entrada de auditoría al cerrar la oportunidad como ganada.
- PIOP-014 Establecer la etapa de ventas en Closed Lost al cerrar la oportunidad como perdida.
- PIOP-015 Registrar una entrada de auditoría al cerrar la oportunidad como perdida.

## 5.7 Catálogo de Contracts (PICT)

Cubre la gestión de contratos, la adición de partidas detalladas de contrato y la actualización automática de montos totales acumulados.

- PICT-001 Persistir el contrato correctamente en la tabla correspondiente de la base de datos.
- PICT-002 Registrar una entrada de auditoría al crear un contrato.
- PICT-003 Retornar el contrato correspondiente si existe y está activo.
- PICT-004 Retornar nulo al buscar un contrato por un identificador inexistente.
- PICT-005 Retornar nulo al buscar un contrato eliminado lógicamente.
- PICT-006 Persistir los nuevos valores modificados del contrato en la base de datos.
- PICT-007 Registrar una entrada de auditoría detallando los cambios de campos tras actualizar un contrato.
- PICT-008 Registrar una partida de contrato con los cálculos de totales correspondientes.
- PICT-009 Actualizar el valor total del contrato padre tras añadir la partida.
- PICT-010 Registrar una entrada de auditoría tras crear la partida de contrato.
- PICT-011 Establecer los campos de eliminación lógica al borrar un contrato.
- PICT-012 Omitir el contrato eliminado lógicamente de las consultas directas.
- PICT-013 Registrar una entrada de auditoría al eliminar lógicamente un contrato.
- PICT-014 Rechazar la creación de un contrato cuando el valor proporcionado no es numérico (inyección de NaN).
- PICT-015 Rechazar la creación de un contrato cuando el código de moneda no tiene exactamente 3 caracteres.
- PICT-016 Rechazar la creación de un contrato cuando la fecha de fin es anterior a la fecha de inicio.
- PICT-017 Rechazar la creación de un contrato cuando el valor proporcionado es negativo.

## 5.8 Catálogo de Activities (PIACT)

Cubre la gestión de actividades, la vinculación a entidades simples o múltiples de forma simultánea, el listado por entidad y la eliminación lógica.

- PIACT-001 Persistir la actividad vinculada a una única entidad en la base de datos.
- PIACT-002 Registrar la relación de la actividad en la tabla de enlaces.
- PIACT-003 Persistir la actividad vinculada a múltiples entidades en la base de datos.
- PIACT-004 Registrar las relaciones de la actividad con múltiples entidades en la tabla de enlaces.
- PIACT-005 Retornar las actividades activas asociadas a una entidad específica.
- PIACT-006 Omitir las actividades eliminadas lógicamente de los listados de la entidad.
- PIACT-007 Retornar un listado vacío al solicitar actividades para una entidad inexistente.
- PIACT-008 Persistir los nuevos valores modificados de la actividad en la base de datos.
- PIACT-009 Actualizar los enlaces de la actividad eliminando anteriores e insertando nuevos.
- PIACT-010 Actualizar el estado de la actividad a completado.
- PIACT-011 Actualizar el estado de la actividad a cancelado.
- PIACT-012 Retornar el listado de actividades ordenado en sentido descendente por fecha.
- PIACT-013 Omitir del listado las actividades asociadas a otras entidades diferentes.
- PIACT-014 Registrar la fecha y el usuario al eliminar lógicamente una actividad.
- PIACT-015 Omitir la actividad eliminada lógicamente de los listados de la entidad.
- PIACT-019 Rechazar la vinculación de una actividad a una entidad que no existe o que ha sido eliminada lógicamente.

## 5.9 Catálogo de Audit Log (PIAL)

Verifica el registro detallado de eventos de auditoría para creación, modificación y las búsquedas históricas.

- PIAL-001 Registrar una entrada de auditoría al crear una cuenta.
- PIAL-002 Registrar las diferencias de campos modificados tras actualizar una cuenta.
- PIAL-003 Filtrar el registro de auditoría por tipo e identificador de entidad.
- PIAL-004 Filtrar el registro de auditoría administrativamente por tipo de entidad y usuario.

## 5.10 Catálogo de Soft Delete (PISD)

Verifica que el patrón transversal de borrado lógico y restauración opere correctamente en todas las entidades del CRM.

- PISD-001 Establecer la fecha y el usuario al eliminar lógicamente una entidad.
- PISD-002 Excluir las entidades eliminadas lógicamente de las consultas generales.
- PISD-003 Limpiar los campos de eliminación lógica tras restaurar una entidad.
- PISD-004 Incluir la entidad restaurada en las consultas generales de entidades activas.

## 5.11 Catálogo de Products (PIPR)

Verifica la validación de asignación de productos a cuentas, incluyendo restricciones de estado y unicidad.

- PIPR-004 Rechazar la asignación de un producto que no se encuentra en estado ACTIVE.
- PIPR-005 Rechazar la asignación duplicada de un producto que ya tiene una asignación activa en la cuenta.

---

# 6. Matriz de trazabilidad

## 6.1 Trazabilidad INT → Server Action / API Route → Caso unitario relacionado

| ID INT | Server Action / API Route | Caso unitario relacionado |
|---|---|---|
| PIA-001 | POST api/auth/email-otp/send-verification-otp | — |
| PIA-002 | POST api/auth/email-otp/send-verification-otp | — |
| PIA-003 | POST api/auth/email-otp/send-verification-otp | — |
| PIA-004 | POST api/auth/email-otp/send-verification-otp | — |
| PIA-005 | POST api/auth/email-otp/send-verification-otp | — |
| PIA-006 | GET api/auth/get-session | — |
| PIA-007 | GET api/auth/get-session | — |
| PIA-008 | GET api/auth/get-session | — |
| PIA-009 | POST api/auth/sign-in/email-otp | — |
| PIA-010 | POST api/auth/sign-in/email-otp | — |
| PIA-011 | POST api/auth/sign-in/email-otp | — |
| PIA-012 | GET api/auth/get-session | — |
| PIA-013 | GET api/auth/get-session | — |
| PIA-014 | GET /sign-in | — |
| PIA-015 | GET api/auth/get-session | — |
| PIA-016 | POST api/auth/email-otp/send-verification-otp | — |
| PIA-017 | POST api/auth/sign-in/email-otp | — |
| PIA-018 | POST api/auth/sign-in/email-otp | — |
| PIA-019 | POST api/auth/sign-out | — |
| PIAC-001 | createAccount | U-ACC-01 |
| PIAC-002 | createAccount | U-ACC-01 |
| PIAC-003 | createAccount | U-ACC-01 |
| PIAC-004 | createAccount | U-ACC-01 |
| PIAC-005 | getAccountById | U-ACC-02 |
| PIAC-006 | getAccountById | U-ACC-02 |
| PIAC-007 | getAccountById | U-ACC-02 |
| PIAC-008 | updateAccount | U-ACC-03 |
| PIAC-009 | updateAccount | U-ACC-03 |
| PIAC-010 | deleteAccount | U-ACC-04 |
| PIAC-011 | deleteAccount | U-ACC-04 |
| PIAC-012 | deleteAccount | U-ACC-04 |
| PIAC-013 | restoreAccount | U-ACC-05 |
| PIAC-014 | restoreAccount | U-ACC-05 |
| PIAC-015 | restoreAccount | U-ACC-05 |
| PIAC-016 | restoreAccount | U-ACC-05 |
| PIAC-017 | watchAccount | U-ACC-06 |
| PIAC-018 | unwatchAccount | U-ACC-06 |
| PIAC-019 | getAccounts | U-ACC-07 |
| PIAC-020 | getAccounts | U-ACC-07 |
| PIAC-021 | getAccounts | U-ACC-07 |
| PIAC-026 | createAccount | U-ACC-01 |
| PIAC-028 | deleteAccount | U-ACC-04 |
| PIAC-029 | restoreAccount | U-ACC-05 |
| PIAC-030 | watchAccount | U-ACC-06 |
| PICO-001 | createContact | U-CON-01 |
| PICO-002 | createContact | U-CON-01 |
| PICO-003 | createContact | U-CON-01 |
| PICO-004 | createContact | U-CON-01 |
| PICO-005 | getContact | U-CON-02 |
| PICO-006 | getContact | U-CON-02 |
| PICO-007 | getContact | U-CON-02 |
| PICO-008 | updateContact | U-CON-03 |
| PICO-009 | updateContact | U-CON-03 |
| PICO-010 | deleteContact | U-CON-04 |
| PICO-011 | deleteContact | U-CON-04 |
| PICO-012 | deleteContact | U-CON-04 |
| PICO-013 | getContactsByAccountId | U-CON-05 |
| PICO-014 | getContactsByAccountId | U-CON-05 |
| PICO-015 | createContact | U-CON-01 |
| PICO-017 | createContact | U-CON-01 |
| PICO-018 | restoreContact | U-CON-04 |
| PILE-001 | createLead | U-LEA-01 |
| PILE-002 | createLead | U-LEA-01 |
| PILE-003 | createLead | U-LEA-01 |
| PILE-004 | createLead | U-LEA-01 |
| PILE-005 | getLead | U-LEA-02 |
| PILE-006 | getLead | U-LEA-02 |
| PILE-007 | getLead | U-LEA-02 |
| PILE-008 | updateLead | U-LEA-03 |
| PILE-009 | updateLead | U-LEA-03 |
| PILE-010 | deleteLead | U-LEA-04 |
| PILE-011 | deleteLead | U-LEA-04 |
| PILE-012 | deleteLead | U-LEA-04 |
| PILE-013 | convertTarget | U-LEA-05 |
| PILE-014 | convertTarget | U-LEA-05 |
| PILE-015 | convertTarget | U-LEA-05 |
| PILE-016 | convertTarget | U-LEA-05 |
| PILE-017 | getLeads | U-LEA-06 |
| PILE-018 | getLeads | U-LEA-06 |
| PILE-020 | createLead | U-LEA-01 |
| PILE-021 | convertTarget | U-LEA-05 |
| PILE-022 | convertTarget | U-LEA-05 |
| PIOP-001 | createOpportunity | U-OPP-01 |
| PIOP-002 | createOpportunity | U-OPP-01 |
| PIOP-003 | createOpportunity | U-OPP-01 |
| PIOP-004 | createOpportunity | U-OPP-01 |
| PIOP-005 | getOpportunity | U-OPP-02 |
| PIOP-006 | getOpportunity | U-OPP-02 |
| PIOP-007 | getOpportunity | U-OPP-02 |
| PIOP-008 | updateOpportunity | U-OPP-03 |
| PIOP-009 | updateOpportunity | U-OPP-03 |
| PIOP-010 | updateOpportunity | U-OPP-04 |
| PIOP-011 | updateOpportunity | U-OPP-04 |
| PIOP-012 | updateOpportunity | U-OPP-05 |
| PIOP-013 | updateOpportunity | U-OPP-05 |
| PIOP-014 | updateOpportunity | U-OPP-06 |
| PIOP-015 | updateOpportunity | U-OPP-06 |
| PICT-001 | createNewContract | U-CON-01 |
| PICT-002 | createNewContract | U-CON-01 |
| PICT-003 | getContract | U-CON-02 |
| PICT-004 | getContract | U-CON-02 |
| PICT-005 | getContract | U-CON-02 |
| PICT-006 | updateContract | U-CON-03 |
| PICT-007 | updateContract | U-CON-03 |
| PICT-008 | addContractLineItem | U-CLI-01 |
| PICT-009 | addContractLineItem | U-CLI-01 |
| PICT-010 | addContractLineItem | U-CLI-01 |
| PICT-011 | deleteContract | U-CON-04 |
| PICT-012 | deleteContract | U-CON-04 |
| PICT-013 | deleteContract | U-CON-04 |
| PICT-014 | createNewContract | U-CON-01 |
| PICT-015 | createNewContract | U-CON-01 |
| PICT-016 | createNewContract | U-CON-01 |
| PICT-017 | createNewContract | U-CON-01 |
| PIACT-001 | createActivity | U-ACT-01 |
| PIACT-002 | createActivity | U-ACT-01 |
| PIACT-003 | createActivity | U-ACT-01 |
| PIACT-004 | createActivity | U-ACT-01 |
| PIACT-005 | getActivitiesByEntity | U-ACT-02 |
| PIACT-006 | getActivitiesByEntity | U-ACT-02 |
| PIACT-007 | getActivitiesByEntity | U-ACT-02 |
| PIACT-008 | updateActivity | U-ACT-02 |
| PIACT-009 | updateActivity | U-ACT-02 |
| PIACT-010 | updateActivity | U-ACT-02 |
| PIACT-011 | updateActivity | U-ACT-02 |
| PIACT-012 | getActivitiesByEntity | U-ACT-02 |
| PIACT-013 | getActivitiesByEntity | U-ACT-02 |
| PIACT-014 | deleteActivity | U-ACT-02 |
| PIACT-015 | deleteActivity | U-ACT-02 |
| PIACT-019 | createActivity | U-ACT-01 |
| PIAL-001 | writeAuditLog | U-AUD-01 |
| PIAL-002 | writeAuditLog | U-AUD-02 |
| PIAL-003 | getAuditLogByEntity | U-AUD-03 |
| PIAL-004 | getAuditLogAdmin | U-AUD-03 |
| PISD-001 | deleteAccount | transversal |
| PISD-002 | getAccounts | transversal |
| PISD-003 | restoreAccount | transversal |
| PISD-004 | getAccounts | transversal |
| PIPR-004 | assignProduct | — |
| PIPR-005 | assignProduct | — |

## 6.2 Trazabilidad inversa (cobertura de Server Actions)

| Server Action | Casos de integración que la cubren |
|---|---|
| createAccount | PIAC-001, PIAC-002, PIAC-003, PIAC-004, PIAC-026 |
| getAccountById | PIAC-005, PIAC-006, PIAC-007 |
| updateAccount | PIAC-008, PIAC-009 |
| deleteAccount | PIAC-010, PIAC-011, PIAC-012, PIAC-028, PISD-001 |
| restoreAccount | PIAC-013, PIAC-014, PIAC-015, PIAC-016, PIAC-029, PISD-003 |
| watchAccount, unwatchAccount | PIAC-017, PIAC-018, PIAC-030 |
| getAccounts | PIAC-019, PIAC-020, PIAC-021, PISD-002, PISD-004 |
| createContact | PICO-001, PICO-002, PICO-003, PICO-004, PICO-015, PICO-017 |
| getContact | PICO-005, PICO-006, PICO-007 |
| updateContact | PICO-008, PICO-009 |
| deleteContact | PICO-010, PICO-011, PICO-012 |
| restoreContact | PICO-018 |
| getContactsByAccountId | PICO-013, PICO-014 |
| createLead | PILE-001, PILE-002, PILE-003, PILE-004, PILE-020 |
| getLead | PILE-005, PILE-006, PILE-007 |
| updateLead | PILE-008, PILE-009 |
| deleteLead | PILE-010, PILE-011, PILE-012 |
| convertTarget | PILE-013, PILE-014, PILE-015, PILE-016, PILE-021, PILE-022 |
| getLeads | PILE-017, PILE-018 |
| createOpportunity | PIOP-001, PIOP-002, PIOP-003, PIOP-004 |
| getOpportunity | PIOP-005, PIOP-006, PIOP-007 |
| updateOpportunity | PIOP-008, PIOP-009, PIOP-010, PIOP-011, PIOP-012, PIOP-013, PIOP-014, PIOP-015 |
| createNewContract | PICT-001, PICT-002, PICT-014, PICT-015, PICT-016, PICT-017 |
| getContract | PICT-003, PICT-004, PICT-005 |
| updateContract | PICT-006, PICT-007 |
| addContractLineItem | PICT-008, PICT-009, PICT-010 |
| deleteContract | PICT-011, PICT-012, PICT-013 |
| createActivity | PIACT-001, PIACT-002, PIACT-003, PIACT-004, PIACT-019 |
| getActivitiesByEntity | PIACT-005, PIACT-006, PIACT-007, PIACT-012, PIACT-013 |
| updateActivity | PIACT-008, PIACT-009, PIACT-010, PIACT-011 |
| deleteActivity | PIACT-014, PIACT-015 |
| assignProduct | PIPR-004, PIPR-005 |
| writeAuditLog | PIAL-001, PIAL-002 y todos los updates y deletes |
| diffObjects | PIAL-002 |
| getAuditLogByEntity | PIAL-003 |
| getAuditLogAdmin | PIAL-004 |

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

- Cobertura: los 130 casos implementados están escritos y se ejecutan al menos una vez.
- Tasa de éxito mínima: igual o superior al 90% de casos en estado Pasa en la primera ejecución.
- Casos críticos sin fallas: los cinco casos marcados como críticos, que son PIA-006, PIAC-001, PILE-013, PIACT-003 y PIAL-002, deben pasar siempre.
- Cero defectos críticos abiertos: cualquier defecto que rompa una Server Action (HTTP 500, fallo de transacción o pérdida de datos) debe estar corregido antes de cerrar la suite.
- CI verde: el comando pnpm test:integration se ejecuta en GitHub Actions en cada PR con la base de datos real levantada mediante Docker Compose.
- Reporte de defectos generado: si la tasa de éxito es inferior al 100%, se genera un Informe-de-Ejecución-de-Pruebas-de-Integración.md y, si hay defectos, un Informe-de-Errores-de-Integración.md siguiendo el mismo formato de los informes de unitarias y funcionales.
