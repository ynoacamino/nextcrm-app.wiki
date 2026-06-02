# Plan de Pruebas Unitarias — NextCRM (Módulo CRM)

> **Equipo:** Pseudoxyops perpulchra
> **Proyecto:** NextCRM · CRM open-source sobre Next.js 16 / React 19 / TypeScript / Prisma 7 / PostgreSQL
> **Alcance de este documento:** exclusivamente **pruebas unitarias** del **CRM básico** del fork. Cada unidad se prueba **en aislamiento, con las dependencias mockeadas**. Quedan fuera las pruebas de integración, de sistema, E2E, funcionales manuales y de aceptación (UAT), así como los demás módulos del producto y las funciones avanzadas del CRM.



## Tabla de contenidos

- [[1. Introducción](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#1-introducci%C3%B3n)](#1-introducción)
  - [[1.1. Alcance](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#11-alcance)](#11-alcance)
  - [[1.2. Referencias](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#12-referencias)](#12-referencias)
  - [[1.3. Glosario](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#13-glosario)](#13-glosario)
- [[2. Contexto de las pruebas](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#2-contexto-de-las-pruebas)](#2-contexto-de-las-pruebas)
  - [[2.1. Proyecto y subprocesos de prueba](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#21-proyecto-y-subprocesos-de-prueba)](#21-proyecto-y-subprocesos-de-prueba)
  - [[2.2. Elementos de prueba](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#22-elementos-de-prueba)](#22-elementos-de-prueba)
  - [[2.3. Alcance de la prueba](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#23-alcance-de-la-prueba)](#23-alcance-de-la-prueba)
  - [[2.4. Suposiciones y restricciones](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#24-suposiciones-y-restricciones)](#24-suposiciones-y-restricciones)
  - [[2.5. Partes interesadas](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#25-partes-interesadas)](#25-partes-interesadas)
- [[3. Comunicación de las pruebas](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#3-comunicaci%C3%B3n-de-las-pruebas)](#3-comunicación-de-las-pruebas)
- [[4. Registro de riesgos](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#4-registro-de-riesgos)](#4-registro-de-riesgos)
- [[5. Estrategia de prueba](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#5-estrategia-de-prueba)](#5-estrategia-de-prueba)
  - [[5.1. Subprocesos de prueba](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#51-subprocesos-de-prueba)](#51-subprocesos-de-prueba)
  - [[5.2. Entregables de prueba](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#52-entregables-de-prueba)](#52-entregables-de-prueba)
  - [[5.3. Técnicas de diseño de prueba](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#53-t%C3%A9cnicas-de-dise%C3%B1o-de-prueba)](#53-técnicas-de-diseño-de-prueba)
  - [[5.4. Criterios de finalización](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#54-criterios-de-finalizaci%C3%B3n)](#54-criterios-de-finalización)
  - [[5.5. Métricas](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#55-m%C3%A9tricas)](#55-métricas)
  - [[5.6. Requisitos del entorno de pruebas](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#56-requisitos-del-entorno-de-pruebas)](#56-requisitos-del-entorno-de-pruebas)
  - [[5.7. Re-testing y regresión](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#57-re-testing-y-regresi%C3%B3n)](#57-re-testing-y-regresión)
  - [[5.8. Criterios de suspensión y reanudación](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#58-criterios-de-suspensi%C3%B3n-y-reanudaci%C3%B3n)](#58-criterios-de-suspensión-y-reanudación)
- [[6. Actividades y estimaciones de prueba](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#6-actividades-y-estimaciones-de-prueba)](#6-actividades-y-estimaciones-de-prueba)
- [[7. Personal](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#7-personal)](#7-personal)
  - [[7.1. Roles y responsabilidades (RACI)](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#71-roles-y-responsabilidades-raci)](#71-roles-y-responsabilidades-raci)
  - [[7.2. Necesidades de contratación](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#72-necesidades-de-contrataci%C3%B3n)](#72-necesidades-de-contratación)
  - [[7.3. Necesidades de entrenamiento](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#73-necesidades-de-entrenamiento)](#73-necesidades-de-entrenamiento)
- [[8. Cronograma](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#8-cronograma)](#8-cronograma)

---

## 1. Introducción

### 1.1. Alcance

Este plan proporciona el marco para planificar, gestionar y ejecutar las **pruebas unitarias** del **CRM básico de NextCRM** (fork `ynoacamino/nextcrm-app`). El objetivo es verificar, **de forma aislada**, la corrección de las unidades de código del CRM: funciones puras y utilidades, esquemas de validación, Server Actions (con persistencia y efectos mockeados), componentes de UI en aislamiento, y hooks/stores.

Las pruebas se ejecutan con **Jest** (y **React Testing Library** para componentes), reemplazando las dependencias externas —base de datos (Prisma), caché/navegación de Next.js, autenticación y servicios externos— por **dobles de prueba (mocks/stubs/spies)**. No se ejercita la aplicación en ejecución ni infraestructura real.

El CRM básico considerado abarca las cinco entidades clásicas —**Cuentas, Contactos, Leads, Oportunidades y Contratos**— y las capas transversales esenciales (**Actividades, Historial/auditoría, borrado lógico, tablas de datos** y la lógica de control de acceso). Lo que queda fuera se detalla en la sección [[2.3](https://claude.ai/chat/21e939f2-7a9d-4320-b7ef-9404bf00a950#23-alcance-de-la-prueba)](#23-alcance-de-la-prueba).

### 1.2. Referencias

- ISO/IEC/IEEE 29119 — Software Testing.
- Repositorio bajo prueba (fork): `https://github.com/ynoacamino/nextcrm-app`.
- Repositorio original (upstream): `https://github.com/pdovhomilja/nextcrm-app`.
- `README.md`, `CHANGELOG.md` y `AGENTS.md` del fork.
- Código fuente del CRM: `actions/`, `app/`, `components/`, `hooks/`, `store/`, `lib/`.
- Esquema de datos Prisma: `prisma/schema.prisma`.
- Configuración de pruebas del fork: `jest.config.ts`, `jest.env.setup.ts`, carpetas `__tests__/` y `__mocks__/`.
- Documentación de Jest, React Testing Library, `@testing-library/jest-dom` y `jest-mock-extended`.

### 1.3. Glosario

En este documento se utilizan los siguientes términos abreviados:

- **CRM:** Customer Relationship Management (Gestión de la Relación con el Cliente).
- **Prueba unitaria:** prueba que verifica una unidad de código (función, módulo, componente) en **aislamiento**, sustituyendo sus dependencias por dobles de prueba.
- **Unidad:** la pieza más pequeña verificable de forma independiente (una función, un esquema de validación, un componente, un hook).
- **Doble de prueba:** sustituto de una dependencia real; incluye **mock** (verifica interacciones), **stub** (devuelve valores fijos) y **spy** (observa llamadas).
- **Aislamiento:** ejecución de la unidad sin sus dependencias reales (sin base de datos, sin red, sin navegador real).
- **CRUD:** Create, Read, Update, Delete (Crear, Leer, Actualizar, Eliminar).
- **Server Action:** función del lado servidor de Next.js que muta datos; aquí se prueba mockeando Prisma, `revalidatePath` y la sesión.
- **Zod:** librería de validación de esquemas usada por las Server Actions del fork.
- **Cobertura de código:** porcentaje de sentencias, ramas, funciones y líneas ejercitadas por las pruebas (reporte de Jest).
- **jsdom:** entorno DOM simulado en Node para probar componentes sin navegador.
- **Fixture:** datos de prueba predefinidos para alimentar una unidad.
- **Revalidación:** efecto de Next.js (`revalidatePath`/`revalidateTag`) cuya invocación se verifica con un mock.
- **Soft delete (borrado lógico):** marcar un registro con `deletedAt` en lugar de eliminarlo; a nivel unitario se prueba la lógica/filtro asociado.
- **CI/CD:** Continuous Integration / Continuous Delivery.
- **RACI:** Responsible, Accountable, Consulted, Informed (matriz de responsabilidades).

---

## 2. Contexto de las pruebas

### 2.1. Proyecto y subprocesos de prueba

El CRM básico del fork se compone de las siguientes piezas, cuya **lógica unitaria** está dentro del alcance:

**Entidades CRM** (cada una con su esquema de validación, sus Server Actions y sus componentes):

- **Cuentas (Accounts).** Datos de la empresa, industria, propietario y relaciones con contactos/oportunidades/contratos.
- **Contactos (Contacts).** Datos de contacto, vínculo con una cuenta y propietario.
- **Leads (Prospectos).** Estado del lead y lógica de **conversión** a contacto/oportunidad/cuenta.
- **Oportunidades (Opportunities).** Lógica de **etapa de venta**, valor económico y fecha de cierre.
- **Contratos (Contracts).** Vínculo con cuenta/oportunidad y validación de fechas de vigencia.

**Capas transversales** (unidades reutilizables):

- **Actividades.** Lógica de creación de actividades (notas, llamadas, correos, reuniones, tareas) y ensamblado de vínculos a varias entidades (`crm_ActivityLinks`).
- **Historial / auditoría.** Motor de diffs **`diffObjects`** (cálculo de cambios antes/después) que alimenta el registro de auditoría — blanco directo de pruebas unitarias.
- **Borrado lógico.** Lógica/filtro asociado a `deletedAt` (excluir registros borrados; marcar `deletedAt` al eliminar).
- **Tablas de datos.** Definiciones de columnas y helpers de orden/filtro; componente de tabla en aislamiento.
- **Control de acceso.** Helpers de autorización/propiedad evaluados con una sesión mockeada.

### 2.2. Elementos de prueba

Las **unidades** bajo prueba, **restringidas al CRM básico**, son:

- **Funciones puras y utilidades:** `diffObjects` (motor de diffs de auditoría), mapeo de **conversión de leads**, validación de **fechas de vigencia** de contratos (inicio ≤ fin), lógica de **etapas de venta**, helpers de **filtro de soft delete** y ensamblado de **vínculos de actividades**.
- **Esquemas de validación (Zod):** de cada entidad CRM (campos requeridos, formato de email, tipos numéricos, rangos de fecha).
- **Server Actions del CRM (con dependencias mockeadas):** creación/edición/borrado lógico de entidades; se verifica que validan la entrada, llaman al cliente Prisma con los **argumentos correctos**, manejan errores y disparan la **revalidación** (`revalidatePath`). Prisma, `next/cache`, `next/navigation` y la sesión se mockean.
- **Componentes de UI en aislamiento:** formularios de alta/edición, tablas y secciones de actividades (`ActivitiesSection`): render condicional, manejo de eventos, invocación de callbacks, estados de carga/error — con props y dependencias mockeadas (RTL + jsdom).
- **Hooks y stores:** lógica de estado de las carpetas `hooks/`, `store/` y `context/`, probada en aislamiento.

### 2.3. Alcance de la prueba

**Incluido en el alcance (solo pruebas unitarias):**

- Pruebas unitarias de los **esquemas de validación (Zod)** de las cinco entidades CRM.
- Pruebas unitarias de las **Server Actions** del CRM con Prisma y efectos mockeados (validación de entrada, argumentos de la llamada, manejo de errores, revalidación).
- Pruebas unitarias de las **funciones/utilidades**: `diffObjects`, conversión de leads, etapas de venta, validación de fechas, filtro de soft delete, vínculos de actividades.
- Pruebas unitarias de **componentes en aislamiento** (formularios, tablas, ActivitiesSection) con dependencias mockeadas.
- Pruebas unitarias de **hooks y stores**.
- Medición de **cobertura de código** sobre los módulos del CRM básico.

**Excluido del alcance:**

- **Pruebas de integración** (UI ↔ Server Action ↔ base de datos real), **de sistema**, **E2E** (Playwright), **funcionales manuales** y de **aceptación (UAT)**.
- Pruebas contra **base de datos real**, **autenticación real** (flujo de Email OTP), navegadores y compatibilidad de plataformas.
- **Entidades CRM avanzadas:** Targets, Listas de Targets y Productos.
- **Búsqueda unificada y semántica** ("Find Similar", pgvector/embeddings) y los procesos de **Inngest**.
- **Enriquecimiento con IA** (agente E2B) y **servidor MCP**.
- Otros módulos del producto: **Proyectos, Facturación, Documentos, Cliente de correo, Reportes/dashboards** y administración global.
- **i18n exhaustivo**, **rendimiento** y **pentesting**.

### 2.4. Suposiciones y restricciones

**Suposiciones:**

- El código del CRM está estructurado de forma que sus unidades pueden aislarse (lógica de negocio separable de la persistencia y de los efectos de Next.js).
- Se dispone del proyecto instalado (`pnpm install`) y de la configuración de Jest del fork (`jest.config.ts`, `jest.env.setup.ts`, `__mocks__/`).
- Se cuenta con fixtures/datos de prueba representativos para alimentar las unidades.

**Restricciones:**

- Al ser pruebas **unitarias con dependencias mockeadas**, **no se requiere** base de datos real, pgvector, Inngest, navegador ni proveedor de correo/OTP; el entorno se reduce a Node + Jest.
- La calidad de las pruebas depende de mocks fieles a las APIs reales (Prisma, Next.js); los mocks deben mantenerse al día tras actualizaciones de dependencias.
- Unidades fuertemente acopladas (p. ej. Server Actions que llaman directamente a Prisma/caché o componentes que cargan datos en el servidor) pueden requerir refactor o mocking de módulos para ser testeables.
- La corrección de defectos depende de la disponibilidad del equipo, lo que puede afectar el cronograma.

### 2.5. Partes interesadas

| Rol | Responsabilidades |
| --- | --- |
| Test Lead | Liderazgo y coordinación, planificación y supervisión de las pruebas unitarias, gestión de riesgos, aprobación de entregables e informe final. |
| Test Analyst | Diseño y ejecución de casos unitarios, identificación de unidades y condiciones de prueba, reporte y seguimiento de defectos. |
| Test Architect | Definición de la estrategia unitaria, **estrategia de mocking**, umbrales de cobertura, estándares y revisión de consistencia. |
| Test Design / Automation | Implementación de las pruebas en Jest/RTL, creación de mocks y fixtures, configuración del entorno y de la cobertura. |


---

## 3. Comunicación de las pruebas

**Objetivo:** asegurar que todo el equipo esté informado del avance de las pruebas unitarias, defectos encontrados, prioridades de resolución y evolución de la cobertura.

**Protocolo de comunicación:**

- **Comunicación interna:** mensajería instantánea para coordinación rápida, reuniones sincrónicas por videollamada y documentos colaborativos para registro de acuerdos.
- **Gestión de defectos:** se registran como *issues* en el repositorio del fork (`ynoacamino/nextcrm-app/issues`), etiquetados por unidad/entidad afectada y por severidad.
- **Resolución de conflictos:** la gestiona en primera instancia el Test Lead; si no se resuelve, se eleva al responsable del proyecto.

| Punto de comunicación | Propósito | Frecuencia | Medios | Responsable | Audiencia |
| --- | --- | --- | --- | --- | --- |
| Reunión de inicio | Establecer objetivos y plan | Una vez (inicio) | Videollamada | Test Lead | Todo el equipo |
| Stand-up de estado | Avance, cobertura y bloqueos | Diario | Chat / videollamada | Test Analyst / Automation | Test Lead |
| Reporte de defectos | Defectos detectados por unitarias | Diario | GitHub Issues + chat | Test Analyst | Test Lead |
| Revisión de avances | Cobertura y casos pendientes | Semanal | Videollamada + repositorio | Test Lead | Todo el equipo |
| Revisión de consistencia | Estrategia de mocking y estándares | Periódica | Repositorio + videollamada | Test Architect | Todo el equipo |
| Retrospectiva | Mejoras del proceso | Fin de ciclo | Videollamada | Test Lead | Todo el equipo |

**Comentarios:** todos los acuerdos relevantes se documentan en el repositorio compartido. Se fomenta la comunicación asertiva y la colaboración proactiva.

---

## 4. Registro de riesgos

Se identifican los riesgos del proyecto y se determina la **severidad = probabilidad × impacto**, en una escala del 1 al 5 (5 = más alto).

| N° | Riesgo | Prob. (1-5) | Impacto (1-5) | Severidad | Plan de mitigación |
| --- | --- | --- | --- | --- | --- |
| 1 | Sobre-mocking: las pruebas pasan pero no reflejan el comportamiento real (falsa confianza) | 4 | 4 | 16 | Mockear solo en los límites reales; afirmar sobre comportamiento, no sobre implementación; reservar integración/E2E para otro plan. |
| 2 | Mocks desincronizados de las APIs reales (Prisma/Next.js) tras actualizaciones | 3 | 4 | 12 | Usar mocks tipados (`jest-mock-extended`); revisar y actualizar mocks ante cada bump de dependencias. |
| 3 | Unidades poco testeables por acoplamiento (Server Actions atadas a Prisma/caché, componentes que cargan datos en el servidor) | 3 | 4 | 12 | Extraer la lógica pura a helpers; mockear módulos con `jest.mock`; priorizar componentes presentacionales. |
| 4 | Cobertura de ramas baja: faltan casos límite y caminos de error | 3 | 4 | 12 | Diseño por partición de equivalencia y valores límite; umbrales de cobertura en `jest.config`. |
| 5 | Esquemas Zod desalineados con el uso real (validan distinto a lo esperado) | 3 | 3 | 9 | Probar cada esquema con entradas válidas e inválidas representativas. |
| 6 | Inconsistencias en la lógica de **conversión de Lead** (mapeo incompleto o duplicado) | 3 | 4 | 12 | Casos unitarios del mapeo con verificación de campos resultantes y no-duplicación. |
| 7 | Errores en el ensamblado de **vínculos de actividades** (una actividad a 2+ entidades) | 3 | 4 | 12 | Casos unitarios del armado del payload de `crm_ActivityLinks`. |
| 8 | Pruebas frágiles por tiempo, zona horaria o aleatoriedad | 3 | 3 | 9 | Usar *fake timers*, fijar locale y *seed* de Faker; evitar dependencias no deterministas. |
| 9 | Expansión de alcance hacia integración/E2E o funciones avanzadas (Targets, IA, MCP) | 3 | 3 | 9 | Mantener el alcance estrictamente unitario y de CRM básico. |
| 10 | Curva de aprendizaje del equipo en mocking y RTL | 3 | 3 | 9 | Sesión de inducción (sección 7.3) y patrones de prueba compartidos. |
| 11 | Retrasos en la corrección de defectos por disponibilidad del equipo | 3 | 4 | 12 | Priorizar por impacto/severidad y reservar tiempo para corrección. |

---

## 5. Estrategia de prueba

### 5.1. Subprocesos de prueba

La estrategia se organiza por unidad. Para cada entidad y capa transversal se indican las condiciones de prueba unitarias representativas.

- **Cuentas.** Esquema Zod (campos requeridos, validaciones); Server Action de crear/editar/borrar con Prisma mockeado (args correctos, error handling, `revalidatePath` invocado); componente de formulario en aislamiento (render, validación en cliente, callbacks).
- **Contactos.** Esquema Zod (incl. formato de email); Server Actions con mocks; componente de formulario en aislamiento.
- **Leads.** Esquema Zod; **función de conversión** (mapeo a contacto/oportunidad/cuenta: campos resultantes, no-duplicación); Server Actions con mocks.
- **Oportunidades.** Esquema Zod (valor económico numérico, fecha de cierre); **lógica de etapa de venta** (transiciones válidas); Server Actions con mocks.
- **Contratos.** Esquema Zod; **validación de fechas de vigencia** (inicio ≤ fin, rechazo de rangos inválidos); Server Actions con mocks.
- **Actividades (transversal).** Lógica de creación de actividad y **ensamblado de vínculos** a varias entidades; componente `ActivitiesSection` en aislamiento (render del feed con datos mockeados, callbacks de alta/edición/baja).
- **Historial / auditoría (transversal).** **`diffObjects`**: cálculo correcto de diffs antes/después (campos cambiados, añadidos, sin cambios, anidados); estructura del registro de auditoría.
- **Borrado lógico (transversal).** Lógica que marca `deletedAt` al eliminar y filtro que excluye registros borrados.
- **Tablas de datos (transversal).** Helpers de orden/filtro y definiciones de columnas; componente de tabla en aislamiento (render de filas con datos mockeados, evento de orden invoca el handler).
- **Control de acceso (transversal).** Helpers de autorización/propiedad evaluados con sesión mockeada (acceso permitido/denegado según rol/propietario).

### 5.2. Entregables de prueba

- **Plan de pruebas unitarias:** este documento.
- **Casos de prueba unitarios:** unidad, precondición (mocks/fixtures), entrada, resultado/aserciones esperadas.
- **Suite unitaria:** pruebas con Jest (+ RTL para componentes) en `__tests__/`, con mocks en `__mocks__/`.
- **Reporte de cobertura:** salida de `jest --coverage` sobre los módulos del CRM básico.
- **Matriz de trazabilidad:** relación entre casos unitarios y unidades/requisitos del CRM.
- **Registro de defectos:** *issues* en GitHub con estado, severidad y unidad afectada.
- **Reportes de estado:** avance de la ejecución y evolución de la cobertura.
- **Informe final:** resultados, métricas (incl. cobertura) y conclusiones.

### 5.3. Técnicas de diseño de prueba

- **Partición de equivalencia:** clases válidas/inválidas de entrada (emails, montos, estados, fechas).
- **Análisis de valores límite:** extremos en campos numéricos y fechas (cero/negativo, fecha de cierre pasada, vigencia invertida).
- **Tablas de decisión:** combinaciones de condiciones en la lógica (p. ej. transiciones de etapa de venta, autorización).
- **Transición de estados:** lógica pura de estados de lead/contrato y etapas de oportunidad.
- **Cobertura de ramas/decisiones (caja blanca):** asegurar caminos felices y de error en cada unidad.
- **Uso de dobles de prueba:** mocks/stubs/spies para aislar la unidad y verificar interacciones (p. ej. que la Server Action llama a Prisma con los argumentos esperados).

### 5.4. Criterios de finalización

Las pruebas unitarias del CRM básico se consideran finalizadas cuando:

- Se ejecutó el **100 %** de los casos unitarios de prioridad alta, al menos **85 %** de los de prioridad media y al menos **75 %** de los de prioridad baja.
- Se alcanzaron los **umbrales de cobertura** definidos por el equipo en `jest.config` (p. ej. ramas y funciones sobre los módulos del CRM).
- Los defectos **críticos y de alta prioridad** detectados por las unitarias fueron corregidos y verificados.
- No existen defectos abiertos de prioridad alta sobre las unidades del CRM.
- La **suite unitaria pasa en verde en CI**.
- Se generó y revisó el **informe final** de pruebas.
- El Test Lead aprobó el informe final.

### 5.5. Métricas

- **N.º de pruebas unitarias** (total, por entidad y por tipo de unidad).
- **N.º de pruebas aprobadas / fallidas** y **tasa de éxito**.
- **Cobertura de código** (sentencias, ramas, funciones, líneas) sobre los módulos del CRM básico.
- **Tasa de detección de defectos:** defectos detectados / pruebas ejecutadas.
- **Tiempo promedio de resolución de defectos.**
- **N.º de unidades cubiertas / total de unidades del CRM básico.**
- **Esfuerzo por prueba:** total de horas / pruebas implementadas.

### 5.6. Requisitos del entorno de pruebas

**5.6.1. Ambiente de pruebas**

| Componente | Detalle |
| --- | --- |
| Runtime | Node.js (versión definida en `package.json`) y gestor `pnpm` |
| Test runner | **Jest** (`jest.config.ts`, `jest.env.setup.ts`) |
| Entorno DOM | **jsdom** para pruebas de componentes |
| Dobles de prueba | Mocks de **Prisma** (`jest-mock-extended`), `next/cache`, `next/navigation`, sesión/Better Auth y servicios externos (carpeta `__mocks__/`) |
| CI | GitHub Actions (ejecuta la suite y publica cobertura) |

> Las pruebas unitarias corren en **Node/jsdom con todas las dependencias externas mockeadas**: **no requieren** navegador, base de datos real, pgvector, Inngest ni proveedor de correo/OTP.

**5.6.2. Herramientas de pruebas**

| Herramienta | Función |
| --- | --- |
| Jest | Framework de pruebas unitarias (runner, aserciones, mocks, cobertura) |
| React Testing Library | Pruebas de componentes de UI del CRM en aislamiento |
| `@testing-library/jest-dom` | Matchers adicionales para aserciones sobre el DOM |
| `jest-mock-extended` | Mocks tipados del cliente Prisma |
| `__mocks__/` | Mocks manuales de módulos (Next.js, servicios externos) |
| ts-jest / babel-jest | Soporte de TypeScript en Jest |
| Faker / factories | Generación de fixtures representativos |
| GitHub Actions | Ejecución de la suite y reporte de cobertura en CI |

### 5.7. Re-testing y regresión

Se realizan pruebas de confirmación (re-testing) re-ejecutando los casos unitarios que fallaron, una vez corregido el defecto, bajo las mismas condiciones (mismos mocks/fixtures).

**Estrategia de regresión:**

- Ejecutar la **suite unitaria completa** en CI tras cada *push*/integración (es rápida: sin navegador ni base de datos).
- Uso de **modo *watch*** en local durante el desarrollo de pruebas.
- Atención especial a las unidades transversales (`diffObjects`, soft delete, vínculos de actividades), porque las reutilizan varias entidades.
- Mínimo de **3 ciclos** de prueba con cobertura creciente.

### 5.8. Criterios de suspensión y reanudación

**5.8.1. Criterios de suspensión.** Las pruebas se suspenden temporalmente si:

- La suite no compila o no ejecuta (errores de tipos/configuración de Jest que impiden correr las pruebas).
- Los mocks base (Prisma, Next.js) están rotos y bloquean la mayoría de las unidades.
- Un defecto crítico invalida un conjunto amplio de unidades, haciendo no confiables los resultados.
- No se dispone de fixtures adecuados para continuar.

Durante la suspensión, el equipo documenta la situación y notifica al Test Lead para coordinar la corrección.

**5.8.2. Criterios de reanudación.** Las pruebas se reanudan cuando:

- Los defectos críticos fueron corregidos y validados con las unitarias correspondientes.
- La configuración de Jest y los mocks base fueron restaurados y validados por el Test Architect.
- Se dispone de fixtures válidos.
- El Test Lead aprueba la reanudación.

---

## 6. Actividades y estimaciones de prueba

Este capítulo describe las actividades principales de las pruebas unitarias del CRM básico.

- **A1. Definición de la estructura general de pruebas.** Establecer objetivos, alcance unitario, **estrategia de mocking** y umbrales de cobertura. Priorizar unidades clave (esquemas, Server Actions, `diffObjects`, conversión de leads).
- **A2. Especificación detallada de casos de prueba.** Diseñar casos unitarios por unidad (entradas válidas/inválidas, caminos de error, interacciones esperadas) y preparar fixtures.
- **A3. Establecimiento del entorno de pruebas.** Configurar Jest, jsdom y los mocks (Prisma con `jest-mock-extended`, `next/cache`, `next/navigation`, sesión, servicios externos). **No** se configura base de datos, navegador ni Inngest.
- **A4. Primer ciclo de ejecución.** Implementar y ejecutar las pruebas unitarias de las unidades prioritarias. Reportar defectos y medir cobertura.
- **A5. Segundo ciclo de ejecución.** Re-ejecutar casos fallidos tras corrección; ampliar cobertura de ramas y casos límite.
- **A6. Tercer ciclo de ejecución.** Regresión completa de la suite unitaria y verificación de los umbrales de cobertura.
- **A7. Reporte de estados y finalización.** Generar reportes (defectos, cobertura, estado) e informe final con hallazgos y recomendaciones.

> **Estimación:** completa la duración de cada actividad (en días/horas) según la capacidad del equipo. Mantén la estimación junto al cronograma de la sección 8.

---

## 7. Personal

Esta sección describe los recursos humanos del esfuerzo de pruebas unitarias: roles, responsabilidades, contratación y entrenamiento.

### 7.1. Roles y responsabilidades (RACI)

Integrantes del equipo **Pseudoxyops perpulchra** y su rol en las pruebas:

| Integrante | Rol en las pruebas |
| --- | --- |
| @S-kkipie | Test Lead |
| @ynoacamino | Test Architect |
| @Larcem | Test Analyst |
| @SebasZ03 | Test Analyst |
| @UJKMjuandi | Test Design / Automation |
| @YoelLeon | Test Design / Automation |

Matriz RACI sobre las actividades A1–A7 de la sección 6. **R** = Responsable, **A** = Aprobador, **C** = Consultado, **I** = Informado.

| Rol / Actividad | A1 | A2 | A3 | A4 | A5 | A6 | A7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Test Lead (@S-kkipie) | A | A | I | A | A | A | R |
| Test Architect (@ynoacamino) | C | C | R | C | C | C | C |
| Test Analyst (@Larcem, @SebasZ03) | C | R | C | R | R | R | C |
| Test Design / Automation (@UJKMjuandi, @YoelLeon) | R | C | C | C | C | C | C |

### 7.2. Necesidades de contratación

En base a la carga de trabajo estimada y al cronograma, el equipo cuenta con los integrantes necesarios para ejecutar el plan de pruebas unitarias del CRM básico de manera efectiva.

### 7.3. Necesidades de entrenamiento

Para una ejecución adecuada se requiere una sesión de inducción a la **estrategia unitaria** del proyecto: uso de **Jest** y **React Testing Library**, **mocking** de Prisma (`jest-mock-extended`) y de módulos de Next.js (`next/cache`, `next/navigation`), creación de fixtures y medición de **cobertura**. La capacitación es obligatoria para Test Analyst y Test Design/Automation, con una duración aproximada de **1–2 horas**, y puede impartirla un miembro del equipo con dominio del repositorio.

---

## 8. Cronograma

El cronograma con las actividades detalladas (estructura, diseño de casos, configuración del entorno, ejecución en tres ciclos y finalización) se documentará en la herramienta de gestión del equipo, donde se podrá hacer seguimiento del progreso, la asignación de tareas y el cumplimiento de plazos.

> **Fechas por definir.** Completa la tabla cuando el equipo cierre el calendario.

| Fase | Actividad | Inicio | Fin | Responsable |
| --- | --- | --- | --- | --- |
| 1 | A1. Estructura general | Por definir | Por definir | Test Design / Automation |
| 2 | A2. Especificación de casos | Por definir | Por definir | Test Analyst |
| 3 | A3. Entorno de pruebas | Por definir | Por definir | Test Architect |
| 4 | A4. Primer ciclo | Por definir | Por definir | Test Analyst |
| 5 | A5. Segundo ciclo | Por definir | Por definir | Test Analyst |
| 6 | A6. Tercer ciclo (regresión) | Por definir | Por definir | Test Lead |
| 7 | A7. Reporte y finalización | Por definir | Por definir | Test Lead |