# Puntos de Integración Críticos — NextCRM (Módulo CRM)

> **Equipo:** Pseudoxyops perpulchra
> **Proyecto:** NextCRM · CRM open-source sobre Next.js 16 / React 19 / TypeScript / Prisma 7 / PostgreSQL
> **Actividad:** A1 del Plan de Pruebas de Integración — *Definir puntos de integración críticos (basado en unitarias y arquitectura)*.
> **Alcance de este documento:** identificar y justificar los **puntos de integración** del **CRM básico** que deben verificarse en la fase de integración, partir de la arquitectura del fork y de la cobertura unitaria ya ejecutada, y clasificarlos por criticidad. No se diseñan aquí los casos de prueba (eso corresponde a la actividad A2); este documento define **qué costuras** hay que probar y **por qué**.

---

## Tabla de contenidos

- [1. Introducción](#1-introducción)
  - [1.1. Propósito](#11-propósito)
  - [1.2. Relación con otros entregables](#12-relación-con-otros-entregables)
  - [1.3. Convención de identificadores](#13-convención-de-identificadores)
  - [1.4. Referencias](#14-referencias)
- [2. Metodología de identificación](#2-metodología-de-identificación)
  - [2.1. Desde la arquitectura: descomposición en capas y costuras](#21-desde-la-arquitectura-descomposición-en-capas-y-costuras)
  - [2.2. Desde las pruebas unitarias: cada mock es una costura no verificada](#22-desde-las-pruebas-unitarias-cada-mock-es-una-costura-no-verificada)
  - [2.3. Criterios de criticidad](#23-criterios-de-criticidad)
- [3. Arquitectura del CRM y sus costuras](#3-arquitectura-del-crm-y-sus-costuras)
- [4. Catálogo de puntos de integración críticos](#4-catálogo-de-puntos-de-integración-críticos)
- [5. Clasificación por criticidad](#5-clasificación-por-criticidad)
- [6. Trazabilidad](#6-trazabilidad)
- [7. Puntos seleccionados para la fase de integración](#7-puntos-seleccionados-para-la-fase-de-integración)

---

## 1. Introducción

### 1.1. Propósito

Las pruebas unitarias del CRM se ejecutaron sobre unidades aisladas, sustituyendo por dobles de prueba todas las dependencias externas a la función bajo prueba: el cliente de Prisma, la sesión de Better Auth, la revalidación de caché, el envío de correo y los eventos de Inngest. Ese aislamiento es deseable en unitarias, pero deja sin verificar precisamente el lugar donde la mayoría de los defectos reales aparecen: la **frontera entre dos unidades** que en producción sí se ejecutan juntas.

El objetivo de esta actividad es **enumerar esas fronteras**, justificar cuáles son críticas y dejar establecido el insumo sobre el que A2 diseñará los flujos de integración. La selección no es arbitraria: se deriva de dos fuentes complementarias. La primera es la **arquitectura** del fork (App Router de Next.js, Server Actions, capa de Prisma sobre PostgreSQL, auditoría y borrado lógico transversales). La segunda es el **mapa de mocks** de las unitarias: donde hubo un `vi.mock`, hay una interacción que las unitarias no probaron y que la integración debe cubrir.

### 1.2. Relación con otros entregables

Este documento es el primer paso de la cadena de la fase de integración descrita en el [[Plan de Pruebas de integracion]] (actividades A1 a A8). Su salida alimenta directamente al [[Diseño de Pruebas de Integración]], donde cada punto identificado aquí se traduce en uno o varios casos `PI<módulo>-NNN`. Se apoya además en el **Diseño de Casos de Prueba Unitarios** (códigos `U-XXX-NN`) y en el **Informe de Ejecución de Pruebas Unitarias** (495 casos, 100 % de éxito), que confirman qué unidades llegan ya verificadas a integración.

Conviene aclarar la diferencia de granularidad: un **punto de integración** (`PIC-NN`) es una costura arquitectónica —dos o más unidades que colaboran—, mientras que un **caso de integración** (`PIAC-001`, `PILE-005`, etc.) es la prueba concreta que ejercita esa costura con datos y aserciones. Un mismo punto suele requerir varios casos.

### 1.3. Convención de identificadores

Cada punto de integración crítico se identifica con el código `PIC-NN`, numerado de forma correlativa. El prefijo `PIC` (Punto de Integración Crítico) se eligió deliberadamente distinto de los prefijos `PI<módulo>` del documento de diseño para no confundir **punto** (costura) con **caso** (prueba). La numeración no codifica prioridad; la criticidad se documenta de forma explícita en la [sección 5](#5-clasificación-por-criticidad).

### 1.4. Referencias

- ISO/IEC/IEEE 29119 — Software Testing.
- [[Plan de Pruebas de integracion]] — marco de gestión de la fase (actividades A1–A8, registro de riesgos R-01..R-11).
- [[Diseño de Pruebas de Integración]] — catálogo de casos `PI<módulo>` y matriz de trazabilidad.
- Diseño de Casos de Prueba Unitarios — unidades `U-XXX-NN` y estrategia de mocking.
- Repositorio bajo prueba: `https://github.com/ynoacamino/nextcrm-app`.
- Esquema de datos: `prisma/schema.prisma`.

---

## 2. Metodología de identificación

La identificación de los puntos críticos combina un análisis descendente de la arquitectura con un análisis ascendente de lo que las unitarias dejaron fuera. Ambos enfoques convergen en el mismo conjunto de costuras, lo que da confianza en que la lista está completa para el alcance del CRM básico.

### 2.1. Desde la arquitectura: descomposición en capas y costuras

El CRM de NextCRM no expone su lógica mediante una API REST clásica. La inmensa mayoría de las operaciones (CRUD de cuentas, contactos, leads, oportunidades, contratos y actividades) vive en **Server Actions** marcadas con `"use server"`, que se invocan desde componentes cliente y retornan `{ data }` o `{ error }`. Cada Server Action atraviesa, en mayor o menor medida, las mismas capas:

1. **Validación de entrada** (esquema Zod a través de `createSafeAction`, o validación manual en las acciones más antiguas).
2. **Resolución de sesión** (`getSession()` → Better Auth → cabeceras de la petición).
3. **Persistencia** (cliente Prisma → PostgreSQL).
4. **Efectos transversales**: escritura de auditoría, marcado de borrado lógico, revalidación de caché y emisión de eventos a Inngest.

Cada flecha entre dos de estas capas es una costura. Las costuras que cruzan más de una entidad (por ejemplo, una actividad vinculada a una cuenta y a un contacto a la vez) o que se repiten en todas las entidades (auditoría, borrado lógico) concentran el riesgo y son las candidatas naturales a punto crítico.

### 2.2. Desde las pruebas unitarias: cada mock es una costura no verificada

La estrategia de mocking del diseño unitario sustituyó, entre otros, `@/lib/prisma`, `@/lib/auth-server`, `next/cache`, `@/lib/sendmail`, `@/inngest/client` y `@/lib/audit-log`. Cada una de esas sustituciones es, por definición, una interacción que **no** se probó de forma real. El listado de mocks funciona entonces como un inventario de costuras pendientes:

| Dependencia mockeada en unitarias | Costura real que queda sin verificar |
|---|---|
| `@/lib/prisma` (`prismadb`) | Persistencia real, restricciones de unicidad y claves foráneas, transacciones. |
| `@/lib/auth-server` (`getSession`) | Resolución real de sesión desde cabeceras y aplicación del *scope* por rol. |
| `@/lib/audit-log` (`writeAuditLog`, `diffObjects`) | Escritura efectiva en `crm_AuditLog` y cálculo del diff sobre datos persistidos. |
| `next/cache` (`revalidatePath`) | Refresco real de la vista tras una mutación. |
| `@/inngest/client` (`inngest.send`) | Frontera con el procesamiento asíncrono (fuera del alcance, se mantiene mockeada). |

La conclusión es directa: lo que en unitarias fue un mock, en integración debe convertirse en un punto a verificar con la dependencia real.

### 2.3. Criterios de criticidad

Un punto se considera crítico cuando cumple uno o más de los siguientes criterios. La cantidad de criterios que satisface orienta su clasificación posterior.

- **C1 — Transversalidad.** El punto se repite en muchas entidades del CRM (auditoría, borrado lógico). Un defecto se multiplica por cada entidad.
- **C2 — Atomicidad.** El punto involucra una operación que debe ser todo-o-nada (transacción Prisma). Un fallo parcial deja datos inconsistentes.
- **C3 — Integridad referencial.** El punto enlaza entidades distintas mediante claves foráneas o tablas de unión, donde la base de datos puede rechazar la operación.
- **C4 — Fallo silencioso.** El punto puede fallar sin propagar el error, de modo que una unitaria con mock nunca lo detectaría.
- **C5 — Frontera de serialización o de contexto.** El punto cruza el límite servidor/cliente o depende del contexto de ejecución de Next.js (cabeceras, caché), difícil de reproducir con mocks.
- **C6 — Puerta de autorización.** El punto controla el acceso; un defecto compromete la seguridad de todas las operaciones que protege.

---

## 3. Arquitectura del CRM y sus costuras

El siguiente esquema resume el recorrido de una mutación típica y señala, entre corchetes, el punto de integración que cubre cada costura.

```
Componente cliente (formulario / tabla)
        │  invocación de Server Action
        ▼
[PIC-11] Validación Zod (createSafeAction)
        │
        ▼
[PIC-01] getSession() ──► Better Auth ──► headers()
        │  (scope por rol: user / manager / admin)
        ▼
[PIC-02] Server Action ──► prismadb ──► PostgreSQL
        │        │
        │        ├─ [PIC-03] $transaction: Actividad + ActivityLinks (vínculo polimórfico)
        │        ├─ [PIC-06] claves foráneas Account ↔ Contact ↔ Opportunity ↔ Contract
        │        └─ [PIC-07] conversión de Lead (multi-entidad, transaccional)
        ▼
[PIC-04] writeAuditLog + diffObjects ──► crm_AuditLog
[PIC-05] deletedAt / deletedBy ──► getters con filtro de borrado lógico
        │
        ▼
[PIC-08] serializeDecimals (Decimal ──► number) en la frontera servidor → cliente
[PIC-09] revalidatePath ──► caché de App Router
[PIC-10] inngest.send / sendmail ──► sistemas externos (mockeados)
```

La lectura del esquema deja en evidencia que las costuras transversales (PIC-04 y PIC-05) atraviesan **todas** las entidades, y que la capa de persistencia (PIC-02) es el cuello por el que pasa cualquier operación. Por eso ambas dominan la clasificación de criticidad.

---

## 4. Catálogo de puntos de integración críticos

A continuación se describe cada punto con su costura, las unidades que ya lo tocaron en unitarias, la evidencia en código que lo sustenta, el motivo de su criticidad y el riesgo asociado del Plan de Integración.

### PIC-01 · Server Action ↔ Sesión (Better Auth)

**Costura.** Toda Server Action de mutación comienza con `const session = await getSession(); if (!session) return { error: "Unauthorized" };`. `getSession()` (`lib/auth-server.ts`) delega en `auth.api.getSession({ headers: await headers() })`, de modo que depende del contexto de cabeceras de Next.js. En las lecturas, además, la sesión determina el *scope* por rol (un `user` ve solo lo suyo mediante filtros `OR`; `manager`/`admin` no tienen restricción).

**Unidades relacionadas.** `U-TRA-02` (`getSession`), y de forma indirecta toda acción que la invoca: `U-ACC-01`, `U-LEA-01`, `U-OPP-01`, etc. Las unitarias mockearon la sesión; aquí se ejercita con una cookie real capturada vía `testUtils({ captureOTP: true })`.

**Por qué es crítico.** Satisface C6 (puerta de autorización) y C5 (depende del contexto de Next). Un defecto deja operaciones sin proteger o, al revés, bloquea a usuarios legítimos. Es además precondición de cualquier otro punto: sin sesión válida no se puede probar nada más.

**Riesgo asociado.** R-01 (expiración de cookie entre suites), R-05 (`next/headers` fuera del contexto de Next), R-08 (plugin de captura de OTP desactivado en producción).

### PIC-02 · Server Action ↔ Prisma ↔ PostgreSQL

**Costura.** El núcleo de toda operación: `prismadb.crm_<entidad>.create/update/findUnique/...` contra una base PostgreSQL real. Incluye el campo `v` de **concurrencia optimista** (las cuentas se crean con `v: 0` y se incrementa en cada `update`), las restricciones de unicidad y los tipos `@db.Uuid`.

**Unidades relacionadas.** Prácticamente todas las acciones CRUD: `U-ACC-01..04`, `U-CON-01..04`, `U-LEA-01..04`, `U-OPP-01..04`, `U-CTR-01..04`. En unitarias `prismadb` estuvo mockeado; aquí no.

**Por qué es crítico.** Satisface C3 (integridad) y C4 (errores de base que el mock nunca devolvió). Es el punto por el que pasa el 100 % de las operaciones, lo que lo vuelve el de mayor cobertura natural.

**Riesgo asociado.** R-02 (deriva de migraciones), R-03 (colisión de datos entre *workers*), R-06 (rendimiento/locks no visibles con mocks).

### PIC-03 · Actividad ↔ ActivityLinks (vínculo polimórfico, transaccional)

**Costura.** En `actions/crm/activities/create-activity.ts`, la creación de una actividad ocurre dentro de `prismadb.$transaction`: primero inserta en `crm_Activities` y, si hay vínculos, ejecuta `crm_ActivityLinks.createMany` con los pares `{ entityType, entityId }`. La tabla `crm_ActivityLinks` es **polimórfica**: guarda `entityType` y `entityId` como columnas sueltas, con `onDelete: Cascade` solo del lado de la actividad y **sin clave foránea hacia la entidad destino**. Es decir, la integridad del `entityId` no la garantiza la base de datos.

**Unidades relacionadas.** `U-ACT-02` (`createActivity`, ensamblado de vínculos a múltiples entidades) y `U-ACT-01` (feed por entidad).

**Por qué es crítico.** Satisface C2 (atomicidad de la transacción) y C3 con un matiz importante: al no existir FK sobre `entityId`, una actividad puede quedar “colgada” apuntando a una entidad inexistente o eliminada, algo que solo se descubre con base real. Es además el **módulo foco** del trabajo de testing del equipo, por lo que recibe atención prioritaria.

**Riesgo asociado.** R-04 (revalidación poco observable, pues `create-activity` revalida una ruta por cada vínculo usando el mapa `ENTITY_SLUGS`).

### PIC-04 · Auditoría transversal (writeAuditLog + diffObjects)

**Costura.** Tras cada mutación, las acciones llaman a `writeAuditLog(...)` (`lib/audit-log.ts`), que inserta en `crm_AuditLog` el `action`, el `entityId` y, en los updates, el resultado de `diffObjects(before, after)`. `diffObjects` ignora un conjunto de `INTERNAL_FIELDS` (`updatedAt`, `v`, `deletedAt`, etc.) y compara por `JSON.stringify`.

**Unidades relacionadas.** `U-AUD-01` (`diffObjects`, función pura) y `U-AUD-02` (`writeAuditLog`).

**Por qué es crítico.** Satisface C1 (transversal a todas las entidades) y, sobre todo, C4. El código de `writeAuditLog` está envuelto en un `try/catch` que registra el error pero **nunca lo relanza** (“*Never rethrow — audit failures must not block CRM mutations*”). En consecuencia, una falla de auditoría es completamente silenciosa: la mutación principal pasa, pero el rastro no se escribe. Solo una prueba de integración con base real puede confirmar que la entrada efectivamente quedó persistida.

**Riesgo asociado.** Vinculado al criterio de finalización del diseño, que marca `PIAL-002` como caso crítico de verificación obligatoria.

### PIC-05 · Borrado lógico transversal (deletedAt / deletedBy ↔ getters)

**Costura.** Todas las entidades CRM tienen `deletedAt` (y `deletedBy`) con índice propio en el esquema. El borrado no elimina filas: marca `deletedAt`. La contraparte es que **todos** los getters deben filtrar `deletedAt: null`; la corrección del patrón depende de que el lado de la escritura y el lado de la lectura estén de acuerdo.

**Unidades relacionadas.** `U-ACC-03`, `U-CON-03`, `U-LEA-03`, `U-OPP-03`, `U-CTR-03` (deletes) y `U-ACC-05`, `U-CON-04`, etc. (restores). Transversal por naturaleza.

**Por qué es crítico.** Satisface C1. Un getter que olvide el filtro expone registros borrados; un join que no lo propague los arrastra de vuelta. Este desacople escritura/lectura es invisible en unitarias, donde cada lado se prueba por separado con su propio mock.

**Riesgo asociado.** R-07 del Plan de Integración (el borrado lógico no se respeta en todas las consultas) y los casos transversales `PISD-001..003`.

### PIC-06 · Integridad referencial entre módulos

**Costura.** Las relaciones reales entre entidades: una oportunidad o un contrato apuntan a una cuenta; un contacto se asocia a cuentas y oportunidades mediante tablas de unión; los observadores se modelan en la junction `AccountWatchers`. Estas claves foráneas solo se ejercen contra base real.

**Unidades relacionadas.** `U-ACC-09/10` (watch/unwatch vía junction), `U-CON-05` (`unlinkOpportunity`), `U-OPP-07/08` y `U-CON-07/08` (getters por relación).

**Por qué es crítico.** Satisface C3. Crear una oportunidad con un `accountId` inexistente, o eliminar una cuenta con hijos, debe provocar un rechazo de la base que las unitarias —con `prismadb` mockeado— jamás vieron.

**Riesgo asociado.** R-05 del Plan de Integración (fallos de FK no visibles en unitarias).

### PIC-07 · Conversión de Lead (multi-entidad, transaccional)

**Costura.** El flujo de conversión de un lead descrito en los entregables previos (`U-LEA-05`, caso `PILE-005`) crea varias entidades relacionadas en una sola operación que debe ser atómica: o se crean todas, o ninguna. Es el flujo de negocio más complejo del módulo de leads.

**Unidades relacionadas.** `U-LEA-05` (conversión y detección de duplicados).

**Por qué es crítico.** Satisface C2 y C3 simultáneamente. Una conversión a medias —lead marcado como convertido pero sin la oportunidad creada— deja el CRM en un estado inconsistente difícil de revertir. Es el caso donde forzar un fallo a mitad de la transacción y verificar el *rollback* aporta más valor.

**Riesgo asociado.** Punto 8 del registro de riesgos del Plan de Integración (la conversión no es atómica).

### PIC-08 · Serialización de Decimals (frontera servidor → cliente)

**Costura.** Oportunidades y contratos manejan campos `Decimal`: `budget` y `expected_revenue` como `Decimal(18,2)`, `snapshot_rate` como `Decimal(18,8)`, `value` de contrato como `Decimal(18,2)`. Un objeto `Decimal` de Prisma **no es serializable** a través del límite servidor/cliente, por lo que `lib/serialize-decimals.ts` lo convierte a `number` antes de devolverlo al componente.

**Unidades relacionadas.** `U-OPP-01` (parsing de budget/revenue) y los getters de oportunidades y contratos con includes.

**Por qué es crítico.** Satisface C5. Si una acción retorna un objeto que contiene un `Decimal` sin pasar por `serializeDecimals`, el componente cliente revienta o pierde precisión. Es una costura puramente de integración: el tipo solo se manifiesta cuando el dato real proviene de Prisma, no de un mock que devuelve `number`.

**Riesgo asociado.** Observación de severidad media; no rompe la persistencia, pero sí el contrato de respuesta hacia la UI.

### PIC-09 · Revalidación de caché (revalidatePath ↔ App Router)

**Costura.** Tras una mutación, las acciones llaman a `revalidatePath(...)`. En `create-activity` la revalidación es dinámica: itera sobre los vínculos y reconstruye la ruta con el mapa `ENTITY_SLUGS`. El efecto real (que la vista muestre el dato nuevo) solo es observable con servidor de Next en ejecución.

**Unidades relacionadas.** Indirecta a casi todas las acciones de escritura.

**Por qué es crítico.** Satisface C5, aunque con impacto acotado. Se incluye porque una ruta mal construida (un `entityType` no mapeado en `ENTITY_SLUGS`) revalida una página equivocada y deja la UI desactualizada sin error visible.

**Riesgo asociado.** R-04 y R-11 del Plan de Integración (efecto de `revalidatePath` poco observable, rutas *hardcodeadas*).

### PIC-10 · Frontera con sistemas externos (Inngest / correo)

**Costura.** Algunas acciones emiten eventos a Inngest en modo *fire-and-forget* (`void inngest.send({ name: "crm/account.saved", ... })`) o disparan correos vía `sendmail`. Son dependencias **no controlables** en el entorno de pruebas.

**Unidades relacionadas.** `U-ACC-01`, `U-LEA-01` (ambas con `inngest`/email mockeados).

**Por qué es crítico (acotado).** Se documenta por completitud, pero **se mantiene mockeado** también en integración: el alcance excluye el procesamiento asíncrono y el envío real de correo. El interés se limita a verificar que la acción **invoca** la frontera, no su efecto remoto.

**Riesgo asociado.** R-07 del Plan de Integración (los jobs de Inngest disparan *embeddings* que podrían contaminar la base durante el test); se mitiga con *stub*.

### PIC-11 · Validación de entrada (createSafeAction / Zod ↔ handler)

**Costura.** Varias acciones (contratos, productos, *line items*) envuelven su handler con `createSafeAction` (`lib/create-safe-action.ts`), que primero hace `schema.safeParse` y, si falla, devuelve `fieldErrors` sin llegar a tocar la base. Otras acciones más antiguas, como `createAccount`, validan a mano (`if (!name) return { error: "name is required" }`).

**Unidades relacionadas.** `U-TRA-01` (`createSafeAction`).

**Por qué es crítico (acotado).** Satisface parcialmente C5 (frontera de validación). En unitarias se probó el wrapper aislado; en integración interesa confirmar que un payload inválido **no** alcanza la persistencia y que uno válido sí completa el flujo hasta la base real.

**Riesgo asociado.** Bajo; la validación es determinista y ya quedó cubierta en unitarias.

---

## 5. Clasificación por criticidad

La criticidad se asigna según la cantidad y el peso de los criterios C1–C6 que cada punto satisface, y según su efecto en caso de defecto.

| Punto | Costura | Criterios | Criticidad |
|---|---|---|---|
| PIC-01 | Server Action ↔ Sesión | C6, C5 | **Crítica** |
| PIC-02 | Server Action ↔ Prisma ↔ PostgreSQL | C3, C4 | **Crítica** |
| PIC-03 | Actividad ↔ ActivityLinks (polimórfico) | C2, C3 | **Crítica** |
| PIC-04 | Auditoría transversal | C1, C4 | **Crítica** |
| PIC-05 | Borrado lógico transversal | C1 | **Crítica** |
| PIC-07 | Conversión de Lead | C2, C3 | **Crítica** |
| PIC-06 | Integridad referencial entre módulos | C3 | Alta |
| PIC-08 | Serialización de Decimals | C5 | Alta |
| PIC-11 | Validación de entrada (Zod) | C5 (parcial) | Alta |
| PIC-09 | Revalidación de caché | C5 (acotado) | Media |
| PIC-10 | Frontera con sistemas externos | — (fuera de alcance) | Media |

Los seis puntos de criticidad **Crítica** constituyen el conjunto obligatorio: ningún criterio de finalización de la fase de integración debería darse por cumplido si alguno de ellos queda sin verificar. Coincide, además, con los casos que el [[Diseño de Pruebas de Integración]] marcó como críticos (`PIA-002`, `PIAC-001`, `PILE-005`, `PIACT-002`, `PIAL-002`).

---

## 6. Trazabilidad

La siguiente matriz conecta cada punto crítico con las unidades que lo originaron (unitarias), los casos de integración que lo cubrirán (diseño A2) y el riesgo del Plan de Integración que mitiga.

| Punto | Unidades (unitarias) | Casos de integración | Riesgo del Plan |
|---|---|---|---|
| PIC-01 | U-TRA-02 | PIA-001..004 | R-01, R-05, R-08 |
| PIC-02 | U-ACC-01..04, U-LEA-01..04, U-OPP-01..04, U-CTR-01..04 | PIAC-001..003, PILE-001..003, PIOP-001..003, PICT-001..003 | R-02, R-03, R-06 |
| PIC-03 | U-ACT-01, U-ACT-02 | PIACT-001, PIACT-002 | R-04 |
| PIC-04 | U-AUD-01, U-AUD-02 | PIAL-001..003 | — |
| PIC-05 | U-ACC-03/05, U-CON-03/04, U-LEA-03, U-OPP-03, U-CTR-03 | PISD-001..003 | R-07 |
| PIC-06 | U-ACC-09/10, U-CON-05/07/08, U-OPP-07/08 | PIAC-006, PICO-005, PIOP-001 | R-05 |
| PIC-07 | U-LEA-05 | PILE-005 | Riesgo 8 (atomicidad) |
| PIC-08 | U-OPP-01, getters de opp./contratos | PIOP-005/006, PICT-004 | — |
| PIC-09 | (transversal a escrituras) | verificación con *spy* | R-04, R-11 |
| PIC-10 | U-ACC-01, U-LEA-01 | (mockeado) | R-07 |
| PIC-11 | U-TRA-01 | PIAC-001 (negativo), PICT (negativos) | — |

---

## 7. Puntos seleccionados para la fase de integración

Del análisis se desprende que la fase de integración del CRM básico debe construirse alrededor de seis costuras obligatorias —PIC-01, PIC-02, PIC-03, PIC-04, PIC-05 y PIC-07— y tres de prioridad alta —PIC-06, PIC-08 y PIC-11—. Las dos restantes (PIC-09 y PIC-10) se atienden de forma acotada: la revalidación se verifica con *spy* en lugar de efecto observable, y la frontera externa se mantiene *stubeada* por estar fuera del alcance.

Esta selección respeta el principio que guió toda la actividad: **lo que las unitarias mockearon, la integración lo prueba con la dependencia real**, priorizando las costuras transversales (auditoría y borrado lógico) y las transaccionales (actividades y conversión de lead), que son donde un defecto se propaga o deja datos inconsistentes. Con ello queda definido el insumo para la actividad A2, que diseñará los flujos y casos concretos sobre cada uno de estos puntos.

---

**Fin del documento — A1. Definición de puntos de integración críticos.**
