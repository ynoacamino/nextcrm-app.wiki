<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Plan de Pruebas Unitarias — Módulo CRM Activities</h1><h2>Control de versiones</h2>
Versión | Autor(es) | Descripción | Fecha
-- | -- | -- | --
1.0 | Equipo NextCRM | Versión inicial del plan de pruebas unitarias del módulo CRM Activities | 28/05/2026

<hr><h2>10. Conclusiones</h2><p>El presente plan establece una guía ordenada para validar el módulo <strong>CRM Activities</strong> mediante pruebas unitarias. La estrategia propuesta permite cubrir la lógica de negocio, los componentes de interfaz y los wrappers por entidad, manteniendo el aislamiento de dependencias mediante mocks.</p><p>La ejecución adecuada de este plan permitirá detectar errores de forma temprana, mejorar la mantenibilidad del módulo y asegurar que las funcionalidades principales de actividades funcionen correctamente antes de avanzar a pruebas de integración o pruebas E2E.</p></body></html><!--EndFragment-->
</body>
</html># Plan de Pruebas Unitarias — Módulo CRM Activities

## Control de versiones

| Versión | Autor(es)      | Descripción                                                             | Fecha      |
| ------- | -------------- | ----------------------------------------------------------------------- | ---------- |
| 1.0     | Equipo NextCRM | Versión inicial del plan de pruebas unitarias del módulo CRM Activities | 28/05/2026 |

---

## Índice

1. [[Introducción](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#1-introducci%C3%B3n)](#1-introducción)
   1.1. [[Alcance](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#11-alcance)](#11-alcance)
   1.2. [[Referencias](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#12-referencias)](#12-referencias)
   1.3. [[Glosario](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#13-glosario)](#13-glosario)
2. [[Contexto de las pruebas](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#2-contexto-de-las-pruebas)](#2-contexto-de-las-pruebas)
   2.1. [[Proyecto / Subprocesos de prueba](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#21-proyecto--subprocesos-de-prueba)](#21-proyecto--subprocesos-de-prueba)
   2.2. [[Elementos de prueba](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#22-elementos-de-prueba)](#22-elementos-de-prueba)
   2.3. [[Alcance de la prueba](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#23-alcance-de-la-prueba)](#23-alcance-de-la-prueba)
   2.4. [[Suposiciones y restricciones](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#24-suposiciones-y-restricciones)](#24-suposiciones-y-restricciones)
   2.5. [[Partes interesadas](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#25-partes-interesadas)](#25-partes-interesadas)
3. [[Comunicación de las pruebas](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#3-comunicaci%C3%B3n-de-las-pruebas)](#3-comunicación-de-las-pruebas)
4. [[Registro de riesgos](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#4-registro-de-riesgos)](#4-registro-de-riesgos)
5. [[Estrategia de prueba](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#5-estrategia-de-prueba)](#5-estrategia-de-prueba)
   5.1. [[Subprocesos de prueba](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#51-subprocesos-de-prueba)](#51-subprocesos-de-prueba)
   5.2. [[Entregables de prueba](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#52-entregables-de-prueba)](#52-entregables-de-prueba)
   5.3. [[Técnicas de diseño de prueba](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#53-t%C3%A9cnicas-de-dise%C3%B1o-de-prueba)](#53-técnicas-de-diseño-de-prueba)
   5.4. [[Criterios de inicio](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#54-criterios-de-inicio)](#54-criterios-de-inicio)
   5.5. [[Criterios de finalización](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#55-criterios-de-finalizaci%C3%B3n)](#55-criterios-de-finalización)
   5.6. [[Métricas](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#56-m%C3%A9tricas)](#56-métricas)
   5.7. [[Requisitos del entorno de pruebas](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#57-requisitos-del-entorno-de-pruebas)](#57-requisitos-del-entorno-de-pruebas)
   5.8. [[Re-testing y regresión](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#58-re-testing-y-regresi%C3%B3n)](#58-re-testing-y-regresión)
   5.9. [[Criterios de suspensión y reanudación](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#59-criterios-de-suspensi%C3%B3n-y-reanudaci%C3%B3n)](#59-criterios-de-suspensión-y-reanudación)
6. [[Actividades y estimados de prueba](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#6-actividades-y-estimados-de-prueba)](#6-actividades-y-estimados-de-prueba)
7. [[Personal](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#7-personal)](#7-personal)
8. [[Cronograma](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#8-cronograma)](#8-cronograma)

---

## 1. Introducción

El presente documento define el plan de pruebas unitarias para el módulo **CRM Activities** de la aplicación **NextCRM**.

El módulo permite registrar, visualizar, actualizar y eliminar actividades asociadas a entidades principales del CRM, tales como **Accounts**, **Contacts**, **Leads**, **Opportunities** y **Contracts**. Las actividades pueden representar notas, llamadas, correos, reuniones o tareas vinculadas a una o varias entidades.

El objetivo de este plan es establecer el enfoque, alcance, recursos, responsabilidades, riesgos, criterios y cronograma necesarios para validar el correcto funcionamiento del módulo mediante pruebas unitarias.

### 1.1. Alcance

Este plan cubre las pruebas unitarias de los siguientes elementos del módulo **CRM Activities**:

* Server Actions relacionadas con la gestión de actividades.
* Componentes de interfaz de usuario del módulo.
* Wrappers de entidad que renderizan la sección de actividades.
* Validaciones de paginación, enlaces entre entidades, revalidación de rutas y manejo de estado.
* Pruebas de renderizado, eventos y comportamiento de componentes React.

El plan no contempla pruebas con base de datos real, pruebas E2E, pruebas de rendimiento ni pruebas visuales automatizadas.

### 1.2. Referencias

* Código fuente del módulo `CRM Activities`.
* Esquema de base de datos Prisma: `prisma/schema.prisma`.
* Documentación de Next.js Server Actions.
* Documentación de React Testing Library.
* Documentación de Jest.
* Documentación de Prisma ORM.
* Estándares internos de desarrollo y pruebas del proyecto NextCRM.

### 1.3. Glosario

| Término           | Definición                                                                            |
| ----------------- | ------------------------------------------------------------------------------------- |
| CRM               | Customer Relationship Management. Sistema de gestión de relaciones con clientes.      |
| Activity          | Registro de una interacción, tarea o evento relacionado con una entidad del CRM.      |
| Server Action     | Función ejecutada en el servidor para realizar operaciones de negocio.                |
| UI                | User Interface. Interfaz de usuario.                                                  |
| CRUD              | Create, Read, Update, Delete. Operaciones básicas de gestión de datos.                |
| Soft-delete       | Eliminación lógica mediante un campo `deletedAt`, sin borrar físicamente el registro. |
| Cursor pagination | Técnica de paginación basada en un cursor para obtener resultados de forma estable.   |
| JSONB             | Tipo de dato usado para almacenar información estructurada en formato JSON.           |
| Mock              | Simulación de una dependencia externa durante la prueba.                              |
| RevalidatePath    | Función de Next.js usada para invalidar y actualizar rutas cacheadas.                 |
| RTL               | React Testing Library. Librería para pruebas de componentes React.                    |

---

## 2. Contexto de las pruebas

### 2.1. Proyecto / Subprocesos de prueba

El módulo **CRM Activities** forma parte de la aplicación **NextCRM** y permite gestionar actividades asociadas a las entidades principales del sistema.

Los subprocesos principales a validar son:

* Consulta de actividades por entidad.
* Creación de actividades.
* Actualización de actividades.
* Eliminación lógica de actividades.
* Asociación de actividades con múltiples entidades.
* Revalidación de rutas afectadas.
* Renderizado y comportamiento de componentes UI.
* Paginación incremental mediante cursor compuesto.

### 2.2. Elementos de prueba

Se realizarán pruebas sobre los siguientes elementos:

#### Server Actions

| Archivo                                              | Descripción                                                                  |
| ---------------------------------------------------- | ---------------------------------------------------------------------------- |
| `actions/crm/activities/get-activities-by-entity.ts` | Obtiene actividades asociadas a una entidad con paginación por cursor.       |
| `actions/crm/activities/create-activity.ts`          | Crea una actividad, registra sus enlaces y revalida la ruta correspondiente. |
| `actions/crm/activities/update-activity.ts`          | Actualiza una actividad, reemplaza enlaces y revalida múltiples rutas.       |
| `actions/crm/activities/delete-activity.ts`          | Realiza soft-delete de una actividad y revalida las rutas asociadas.         |

#### Componentes UI

| Archivo                                        | Descripción                                                         |
| ---------------------------------------------- | ------------------------------------------------------------------- |
| `components/crm/activities/ActivitiesView.tsx` | Muestra el feed de actividades, controla estado local y paginación. |
| `components/crm/activities/ActivityForm.tsx`   | Formulario de creación y edición de actividades.                    |
| `components/crm/activities/ActivityEntry.tsx`  | Representa una actividad individual con acciones inline.            |

#### Wrappers por entidad

| Archivo                                                                                    | Descripción                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------ |
| `app/[locale]/(routes)/crm/accounts/[accountId]/components/ActivitiesSection.tsx`          | Sección de actividades para Accounts.      |
| `app/[locale]/(routes)/crm/contacts/[contactId]/components/ActivitiesSection.tsx`          | Sección de actividades para Contacts.      |
| `app/[locale]/(routes)/crm/leads/[leadId]/components/ActivitiesSection.tsx`                | Sección de actividades para Leads.         |
| `app/[locale]/(routes)/crm/opportunities/[opportunityId]/components/ActivitiesSection.tsx` | Sección de actividades para Opportunities. |
| `app/[locale]/(routes)/crm/contracts/[contractId]/components/ActivitiesSection.tsx`        | Sección de actividades para Contracts.     |

#### Otros elementos relacionados

| Elemento               | Descripción                                      |
| ---------------------- | ------------------------------------------------ |
| `prisma/schema.prisma` | Modelo de datos usado por actividades y enlaces. |
| `lib/authz/`           | Validaciones de autorización y permisos.         |
| `@/lib/prisma`         | Cliente Prisma utilizado por las Server Actions. |
| `next/cache`           | Revalidación de rutas mediante `revalidatePath`. |

### 2.3. Alcance de la prueba

#### Incluido en el alcance

* Pruebas unitarias de las cuatro Server Actions.
* Pruebas unitarias de los tres componentes UI principales.
* Smoke tests de los wrappers `ActivitiesSection`.
* Validación de paginación con cursor compuesto `(date, id)`.
* Validación de creación y actualización de enlaces en `crm_ActivityLinks`.
* Validación de soft-delete mediante `deletedAt`.
* Validación de llamadas a `revalidatePath`.
* Validación de permisos simulando sesión y autorización.
* Validación de estados, eventos y callbacks en componentes React.

#### Fuera del alcance

* Pruebas de integración con base de datos real.
* Pruebas E2E.
* Pruebas de rendimiento o carga.
* Pruebas de regresión visual.
* Pruebas de API HTTP reales.
* Pruebas manuales de interfaz gráfica.
* Pruebas de despliegue o infraestructura.
* Pruebas con servicios externos reales.

### 2.4. Suposiciones y restricciones

#### Suposiciones

* El módulo `CRM Activities` se encuentra implementado antes del inicio de pruebas.
* El proyecto cuenta con configuración de pruebas mediante Jest o una alternativa equivalente.
* Las dependencias externas pueden ser simuladas mediante mocks.
* No se requiere conexión a una base de datos real para ejecutar las pruebas unitarias.
* Los componentes React pueden ser probados mediante React Testing Library.
* Los modelos de Prisma ya representan correctamente las relaciones entre actividades y entidades.

#### Restricciones

* Las pruebas estarán limitadas al comportamiento aislado de cada unidad.
* No se validará el comportamiento real de Prisma contra una base de datos.
* La cobertura dependerá de la disponibilidad y estabilidad del código fuente.
* Si el proyecto utiliza Vitest en lugar de Jest, se deberá ajustar la configuración y sintaxis de mocks.
* Los resultados visuales finales no serán evaluados mediante herramientas de visual regression.
* La ejecución de pruebas puede verse afectada por cambios en rutas, aliases o estructura del proyecto.

### 2.5. Partes interesadas

| Rol                           | Responsabilidades                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------------- |
| Desarrolladores del módulo    | Implementar pruebas unitarias, corregir errores y mantener la calidad del código.       |
| Revisor técnico               | Revisar consistencia, cobertura y calidad de los casos de prueba.                       |
| Responsable de Server Actions | Validar pruebas de lógica de negocio, paginación, enlaces y revalidación.               |
| Responsable de Componentes UI | Validar pruebas de renderizado, estado, formularios y eventos.                          |
| Responsable de Wrappers       | Validar que las secciones por entidad rendericen correctamente.                         |
| Equipo del proyecto           | Dar seguimiento a defectos, aprobar entregables y asegurar cumplimiento del cronograma. |

---

## 3. Comunicación de las pruebas

La comunicación durante el proceso de pruebas permitirá coordinar tareas, reportar avances, resolver bloqueos y registrar defectos encontrados.

### Objetivo

Asegurar que todos los integrantes estén informados sobre el avance de las pruebas unitarias, los errores detectados, las responsabilidades asignadas y los entregables pendientes.

### Protocolo de comunicación

* La comunicación rápida del equipo se realizará mediante el canal interno definido por el proyecto.
* Los avances y acuerdos importantes deberán registrarse en la herramienta de gestión utilizada por el equipo.
* Los defectos encontrados deberán documentarse con descripción, evidencia, severidad y responsable asignado.
* Los bloqueos técnicos deberán comunicarse al responsable correspondiente lo antes posible.
* La revisión final del plan y de los resultados será coordinada por los responsables principales del módulo.

### Matriz de comunicación

| Punto de comunicación | Propósito                                                | Frecuencia               | Medio                                  | Responsable                    | Audiencia           |
| --------------------- | -------------------------------------------------------- | ------------------------ | -------------------------------------- | ------------------------------ | ------------------- |
| Reunión de inicio     | Alinear alcance, responsabilidades y criterios de prueba | Una vez, al inicio       | Reunión virtual o presencial           | Responsable del módulo         | Todo el equipo      |
| Reporte de avance     | Informar progreso de implementación de pruebas           | Diario o según avance    | Canal interno / herramienta de gestión | Cada responsable               | Equipo del proyecto |
| Reporte de defectos   | Registrar errores encontrados durante las pruebas        | Cuando ocurra            | Issue tracker / herramienta de gestión | Responsable del caso de prueba | Equipo técnico      |
| Revisión técnica      | Validar calidad, cobertura y consistencia                | Al finalizar cada bloque | Pull Request / revisión de código      | Revisor técnico                | Desarrolladores     |
| Cierre de pruebas     | Presentar resultados, cobertura y pendientes             | Al finalizar             | Documento final / reunión              | Responsable del módulo         | Todo el equipo      |

---

## 4. Registro de riesgos

La siguiente tabla identifica los principales riesgos asociados al proceso de pruebas unitarias del módulo **CRM Activities**.

La severidad se calcula multiplicando la probabilidad por el impacto, usando una escala del 1 al 5.

| N.º | Riesgo                                                           | Probabilidad | Impacto | Severidad | Plan de mitigación                                                             |
| --- | ---------------------------------------------------------------- | -----------: | ------: | --------: | ------------------------------------------------------------------------------ |
| 1   | Configuración incompleta de Jest o Vitest                        |            3 |       4 |        12 | Verificar `package.json`, configuración de testing y aliases antes de iniciar. |
| 2   | Mocks incorrectos de Prisma o Server Actions                     |            3 |       4 |        12 | Definir mocks reutilizables y validar su comportamiento esperado.              |
| 3   | Cambios en el esquema Prisma durante la implementación           |            2 |       4 |         8 | Sincronizar pruebas con el modelo actualizado y revisar migraciones.           |
| 4   | Dificultad para simular `revalidatePath`                         |            2 |       3 |         6 | Mockear `next/cache` y verificar llamadas con parámetros esperados.            |
| 5   | Ambigüedad en la lógica de permisos                              |            3 |       4 |        12 | Documentar escenarios de autorización y simular sesiones válidas e inválidas.  |
| 6   | Baja cobertura en componentes UI por falta de casos              |            3 |       3 |         9 | Definir casos para renderizado, eventos, estados vacíos, errores y callbacks.  |
| 7   | Incompatibilidad entre Jest, Next.js y componentes server/client |            2 |       5 |        10 | Revisar configuración de entorno, transformaciones y mocks de módulos Next.js. |
| 8   | Retrasos en la implementación de pruebas                         |            3 |       3 |         9 | Distribuir casos por responsable y realizar seguimiento frecuente.             |
| 9   | Pruebas frágiles por dependencia de fechas o timestamps          |            3 |       3 |         9 | Mockear fechas y funciones como `formatDistanceToNow`.                         |
| 10  | Falta de datos de prueba representativos                         |            2 |       4 |         8 | Crear factories o fixtures para actividades, entidades, links y usuarios.      |

---

## 5. Estrategia de prueba

### 5.1. Subprocesos de prueba

#### Server Actions

Se validará la lógica de negocio de las acciones del servidor, incluyendo:

* Obtención de actividades por entidad.
* Creación de actividades.
* Actualización de actividades.
* Eliminación lógica.
* Manejo de permisos.
* Revalidación de rutas.
* Creación y reemplazo de enlaces N:M.
* Control de errores y respuestas esperadas.

#### Componentes UI

Se probará el comportamiento de los componentes React, incluyendo:

* Renderizado inicial.
* Estados vacíos.
* Eventos de usuario.
* Apertura y cierre de formularios.
* Callbacks de creación, edición y eliminación.
* Paginación mediante botón “Load more”.
* Representación visual de tipo, estado y metadatos de actividad.

#### Wrappers de entidad

Se realizarán smoke tests para verificar que cada wrapper:

* Obtenga actividades de la entidad correspondiente.
* Renderice correctamente `ActivitiesView`.
* Envíe los parámetros adecuados al componente principal.
* No contenga lógica innecesaria o comportamiento inesperado.

### 5.2. Entregables de prueba

| Entregable                        | Descripción                                                     |
| --------------------------------- | --------------------------------------------------------------- |
| Plan de pruebas unitarias         | Documento actual con alcance, estrategia, riesgos y cronograma. |
| Casos de prueba                   | Lista de escenarios unitarios por archivo o componente.         |
| Archivos `.test.ts` / `.test.tsx` | Implementación de pruebas unitarias.                            |
| Fixtures o mocks                  | Datos simulados para actividades, entidades, sesión y Prisma.   |
| Reporte de ejecución              | Resultado de ejecución de pruebas.                              |
| Reporte de cobertura              | Métricas de cobertura generadas por Jest o Vitest.              |
| Registro de defectos              | Lista de errores encontrados y estado de corrección.            |
| Informe final                     | Resumen de resultados, cobertura, defectos y conclusiones.      |

### 5.3. Técnicas de diseño de prueba

Se aplicarán las siguientes técnicas:

| Técnica                         | Aplicación                                                                         |
| ------------------------------- | ---------------------------------------------------------------------------------- |
| Partición de equivalencia       | Validar entradas válidas e inválidas para creación y actualización de actividades. |
| Análisis de valores límite      | Evaluar límites de paginación, cantidad de resultados y cursor.                    |
| Pruebas de estado               | Validar cambios de estado en formularios y componentes.                            |
| Pruebas basadas en casos de uso | Simular acciones reales del usuario dentro del módulo.                             |
| Pruebas negativas               | Validar errores por permisos, datos incompletos o entidades inválidas.             |
| Pruebas con mocks               | Aislar dependencias como Prisma, sesión, cache y utilidades externas.              |
| Smoke testing                   | Verificar que los wrappers rendericen sin fallos críticos.                         |

### 5.4. Criterios de inicio

Las pruebas unitarias iniciarán cuando se cumplan las siguientes condiciones:

* Los archivos principales del módulo estén implementados.
* El código compile correctamente.
* Exista configuración de pruebas en el proyecto.
* Los aliases de importación funcionen en el entorno de testing.
* Se hayan identificado las dependencias a mockear.
* Existan datos de prueba mínimos para actividades, entidades y usuarios.
* Los responsables tengan asignados los archivos y casos correspondientes.

### 5.5. Criterios de finalización

Las pruebas se considerarán finalizadas cuando:

* Se hayan ejecutado todos los casos de prueba definidos.
* El 100% de las pruebas implementadas pase correctamente.
* No existan defectos críticos abiertos.
* La cobertura mínima del módulo alcance el **80%**.
* Se hayan documentado los resultados de ejecución.
* Se haya generado el reporte de cobertura.
* El equipo haya revisado y aprobado los entregables finales.

### 5.6. Métricas

Durante la ejecución de pruebas se registrarán las siguientes métricas:

| Métrica                          | Descripción                                       |
| -------------------------------- | ------------------------------------------------- |
| Casos de prueba definidos        | Total de casos planificados para el módulo.       |
| Casos de prueba ejecutados       | Total de casos ejecutados.                        |
| Casos de prueba exitosos         | Total de pruebas que pasaron correctamente.       |
| Casos de prueba fallidos         | Total de pruebas con errores.                     |
| Tasa de éxito                    | `(Casos exitosos / Casos ejecutados) * 100`       |
| Cobertura de líneas              | Porcentaje de líneas cubiertas por pruebas.       |
| Cobertura de ramas               | Porcentaje de ramas condicionales cubiertas.      |
| Cobertura de funciones           | Porcentaje de funciones cubiertas.                |
| Defectos encontrados             | Número de errores detectados durante las pruebas. |
| Tiempo de resolución de defectos | Tiempo promedio entre detección y corrección.     |

### 5.7. Requisitos del entorno de pruebas

#### Ambiente de pruebas

| Recurso              | Configuración                                                                 |
| -------------------- | ----------------------------------------------------------------------------- |
| Sistema operativo    | Windows, Linux o macOS                                                        |
| Runtime              | Node.js compatible con el proyecto                                            |
| Gestor de paquetes   | npm, pnpm o yarn, según configuración del proyecto                            |
| Framework de pruebas | Jest o Vitest                                                                 |
| Librería UI testing  | React Testing Library                                                         |
| Base de datos        | No requerida para pruebas unitarias; se usarán mocks                          |
| Variables de entorno | Solo las necesarias para inicialización del proyecto; sin credenciales reales |

#### Herramientas de prueba

| Herramienta            | Función                                                                |
| ---------------------- | ---------------------------------------------------------------------- |
| Jest                   | Ejecución de pruebas unitarias y generación de cobertura.              |
| React Testing Library  | Pruebas de renderizado, eventos y comportamiento de componentes React. |
| jest-mock              | Simulación de funciones, módulos y dependencias.                       |
| TypeScript             | Tipado estático del código y de los tests.                             |
| Prisma Mock            | Simulación del cliente Prisma.                                         |
| Next.js test utilities | Soporte para mocks de funcionalidades de Next.js.                      |

#### Dependencias simuladas

```txt
@/lib/prisma          -> prismadb mockeado
@/lib/auth-server     -> getSession mockeado
next/cache            -> revalidatePath mockeado
date-fns              -> formatDistanceToNow mockeado para resultados estables
```

### 5.8. Re-testing y regresión

Cuando una prueba falle por un defecto real del código, se realizará re-testing una vez corregido el error. El caso fallido deberá ejecutarse nuevamente bajo las mismas condiciones para confirmar la solución.

También se ejecutará una regresión parcial cuando se modifiquen archivos relacionados con:

* Server Actions de actividades.
* Modelo Prisma de actividades o enlaces.
* Componentes `ActivitiesView`, `ActivityForm` o `ActivityEntry`.
* Lógica de permisos.
* Rutas o funciones de revalidación.
* Wrappers `ActivitiesSection`.

La regresión completa del módulo se ejecutará antes del cierre del plan de pruebas.

### 5.9. Criterios de suspensión y reanudación

#### Criterios de suspensión

Las pruebas podrán suspenderse temporalmente si ocurre alguna de las siguientes situaciones:

* El código no compila.
* La configuración de Jest o Vitest impide ejecutar los tests.
* Las dependencias principales no pueden ser mockeadas correctamente.
* Existen cambios estructurales en el módulo que invalidan los casos definidos.
* No se cuenta con información suficiente sobre permisos, rutas o modelo de datos.
* Los errores encontrados bloquean la ejecución de la mayoría de pruebas.

#### Criterios de reanudación

Las pruebas se reanudarán cuando:

* El código vuelva a compilar correctamente.
* La configuración de testing haya sido corregida.
* Los mocks necesarios estén disponibles.
* Los casos de prueba hayan sido actualizados según los cambios del módulo.
* Los defectos bloqueantes hayan sido corregidos o mitigados.
* El responsable del módulo autorice continuar con la ejecución.

---

## 6. Actividades y estimados de prueba

| N.º | Actividad                                | Descripción                                                               | Responsable            | Duración estimada |
| --- | ---------------------------------------- | ------------------------------------------------------------------------- | ---------------------- | ----------------- |
| 1   | Análisis del módulo                      | Revisar archivos, dependencias, flujos y responsabilidades.               | @Larcem                | 2 h               |
| 2   | Diseño de casos Server Actions           | Definir escenarios para CRUD, links, paginación, permisos y revalidación. | @Larcem                | 2 h               |
| 3   | Implementación de tests Server Actions   | Crear pruebas para los 4 archivos de acciones.                            | @Larcem                | 6 h               |
| 4   | Diseño de casos UI                       | Definir escenarios para renderizado, estado, formularios y eventos.       | @S-kkipie, @SebasZ03   | 2 h               |
| 5   | Implementación de tests `ActivitiesView` | Validar feed, estado local, paginación y callbacks.                       | @S-kkipie              | 3 h               |
| 6   | Implementación de tests `ActivityForm`   | Validar creación, edición, validaciones, metadata y auto-status.          | @S-kkipie              | 2 h               |
| 7   | Implementación de tests `ActivityEntry`  | Validar visualización, acciones inline, tooltip, badge y estados.         | @SebasZ03              | 3 h               |
| 8   | Implementación de smoke tests wrappers   | Validar renderizado básico de las secciones por entidad.                  | @UJKMjuandi, @YoelLeon | 2 h c/u           |
| 9   | Ejecución de pruebas                     | Ejecutar suite completa y registrar resultados.                           | Todos                  | 2 h               |
| 10  | Corrección y re-testing                  | Corregir fallos y volver a ejecutar pruebas afectadas.                    | Responsable asignado   | Según defectos    |
| 11  | Reporte final                            | Consolidar resultados, cobertura y conclusiones.                          | @Larcem, @S-kkipie     | 2 h               |

---

## 7. Personal

### 7.1. Roles, actividades y responsabilidades

| Colaborador | Rol en el proyecto             | Responsabilidad principal                                         |
| ----------- | ------------------------------ | ----------------------------------------------------------------- |
| @Larcem     | Desarrollador — Server Actions | Pruebas de lógica server, CRUD, paginación, links y revalidación. |
| @S-kkipie   | Desarrollador — Componentes UI | Pruebas de `ActivitiesView` y `ActivityForm`.                     |
| @SebasZ03   | Desarrollador — Componentes UI | Pruebas de `ActivityEntry`.                                       |
| @UJKMjuandi | Desarrollador — Wrappers       | Smoke tests de `ActivitiesSection`.                               |
| @YoelLeon   | Desarrollador — Wrappers       | Smoke tests de `ActivitiesSection`.                               |
| @ynoacamino | Revisión y consistencia        | Revisión de cobertura, consistencia y calidad de pruebas.         |

### 7.2. Matriz RACI

Leyenda:

* **R**: Responsable de ejecutar la actividad.
* **A**: Aprobador o responsable final.
* **C**: Consultado durante la actividad.
* **I**: Informado del avance o resultado.

| Actividad                                        | @Larcem | @S-kkipie | @SebasZ03 | @UJKMjuandi | @YoelLeon | @ynoacamino |
| ------------------------------------------------ | ------- | --------- | --------- | ----------- | --------- | ----------- |
| Planificación del plan de pruebas                | A/R     | C         | C         | I           | I         | C           |
| Diseño de casos Server Actions                   | A/R     | C         | I         | I           | I         | C           |
| Implementación Server Actions tests              | A/R     | I         | I         | I           | I         | C           |
| Diseño de casos UI                               | C       | A/R       | R         | I           | I         | C           |
| Implementación `ActivitiesView` y `ActivityForm` | I       | A/R       | C         | I           | I         | C           |
| Implementación `ActivityEntry`                   | I       | C         | A/R       | I           | I         | C           |
| Smoke tests wrappers                             | I       | I         | I         | R           | R         | C           |
| Ejecución de suite completa                      | R       | R         | R         | R           | R         | C           |
| Revisión de cobertura                            | C       | C         | C         | I           | I         | A/R         |
| Informe final                                    | A/R     | R         | C         | I           | I         | C           |

### 7.3. Necesidades de contratación

No se requiere contratación adicional para la ejecución de estas pruebas unitarias. El equipo actual cuenta con los integrantes necesarios para diseñar, implementar, ejecutar y revisar las pruebas del módulo.

### 7.4. Necesidades de entrenamiento

Se recomienda una breve sesión de alineación técnica sobre:

* Estructura del módulo `CRM Activities`.
* Uso de Jest o Vitest en el proyecto.
* Uso de React Testing Library.
* Estrategia de mocks para Prisma, sesión y `revalidatePath`.
* Convenciones de nombres para archivos de prueba.
* Criterios de cobertura mínima.

La sesión puede tener una duración aproximada de una hora y debe estar dirigida a los integrantes responsables de implementar pruebas.

---

## 8. Cronograma

| Actividad                                | Fecha      | Responsable                   | Entregable                                      |
| ---------------------------------------- | ---------- | ----------------------------- | ----------------------------------------------- |
| Análisis y planificación                 | 28/05/2026 | @Larcem                       | Plan de pruebas unitarias                       |
| Diseño de casos de prueba                | 28/05/2026 | @Larcem, @S-kkipie, @SebasZ03 | Lista de casos por archivo                      |
| Implementación de tests Server Actions   | 29/05/2026 | @Larcem                       | Tests para `get`, `create`, `update` y `delete` |
| Implementación de tests `ActivitiesView` | 30/05/2026 | @S-kkipie                     | Tests de feed, estado y paginación              |
| Implementación de tests `ActivityForm`   | 30/05/2026 | @S-kkipie                     | Tests de formulario, validación y metadata      |
| Implementación de tests `ActivityEntry`  | 30/05/2026 | @SebasZ03                     | Tests de fila, acciones y estados               |
| Implementación de smoke tests wrappers   | 30/05/2026 | @UJKMjuandi, @YoelLeon        | Tests para los 5 `ActivitiesSection`            |
| Ejecución completa y ajustes             | 31/05/2026 | Todos                         | Resultado de ejecución y defectos corregidos    |
| Reporte de cobertura                     | 31/05/2026 | @ynoacamino                   | Reporte de cobertura                            |
| Documentación final                      | 01/06/2026 | @Larcem                       | Informe final de pruebas                        |

---

## 9. Casos de prueba propuestos

### 9.1. Server Actions

| ID    | Componente              | Caso de prueba                                    | Resultado esperado                                       |
| ----- | ----------------------- | ------------------------------------------------- | -------------------------------------------------------- |
| CT-01 | `getActivitiesByEntity` | Obtener actividades de una entidad válida         | Retorna lista paginada de actividades.                   |
| CT-02 | `getActivitiesByEntity` | Obtener actividades sin cursor                    | Retorna la primera página de resultados.                 |
| CT-03 | `getActivitiesByEntity` | Obtener actividades con cursor compuesto válido   | Retorna la siguiente página de resultados.               |
| CT-04 | `getActivitiesByEntity` | Entidad sin actividades                           | Retorna lista vacía.                                     |
| CT-05 | `getActivitiesByEntity` | Usuario sin permisos                              | Retorna error o respuesta no autorizada.                 |
| CT-06 | `createActivity`        | Crear actividad válida                            | Crea registro y links asociados.                         |
| CT-07 | `createActivity`        | Crear actividad sin datos obligatorios            | Retorna error de validación.                             |
| CT-08 | `createActivity`        | Crear actividad con múltiples entidades asociadas | Registra múltiples links en `crm_ActivityLinks`.         |
| CT-09 | `createActivity`        | Crear actividad y revalidar ruta                  | Llama a `revalidatePath` con la ruta correcta.           |
| CT-10 | `updateActivity`        | Actualizar datos principales                      | Modifica la actividad correctamente.                     |
| CT-11 | `updateActivity`        | Reemplazar links existentes                       | Elimina links antiguos y crea nuevos links.              |
| CT-12 | `updateActivity`        | Revalidar rutas antiguas y nuevas                 | Llama a `revalidatePath` para todas las rutas afectadas. |
| CT-13 | `deleteActivity`        | Eliminar actividad válida                         | Asigna `deletedAt` sin borrar físicamente.               |
| CT-14 | `deleteActivity`        | Eliminar actividad vinculada a varias entidades   | Revalida todas las rutas asociadas.                      |
| CT-15 | `deleteActivity`        | Eliminar actividad inexistente                    | Retorna error controlado.                                |

### 9.2. Componentes UI

| ID    | Componente       | Caso de prueba                    | Resultado esperado                                 |
| ----- | ---------------- | --------------------------------- | -------------------------------------------------- |
| CT-16 | `ActivitiesView` | Renderizar lista de actividades   | Muestra las actividades recibidas.                 |
| CT-17 | `ActivitiesView` | Renderizar estado vacío           | Muestra mensaje o estado correspondiente.          |
| CT-18 | `ActivitiesView` | Click en “Load more”              | Solicita más actividades y actualiza el feed.      |
| CT-19 | `ActivitiesView` | Crear actividad desde callback    | Agrega o refresca actividad en estado local.       |
| CT-20 | `ActivitiesView` | Editar actividad desde callback   | Actualiza actividad en la lista.                   |
| CT-21 | `ActivitiesView` | Eliminar actividad desde callback | Remueve u oculta actividad del feed.               |
| CT-22 | `ActivityForm`   | Abrir formulario en modo creación | Renderiza campos vacíos.                           |
| CT-23 | `ActivityForm`   | Abrir formulario en modo edición  | Renderiza valores existentes.                      |
| CT-24 | `ActivityForm`   | Validar campos obligatorios       | Evita envío y muestra error.                       |
| CT-25 | `ActivityForm`   | Cambiar tipo de actividad         | Actualiza metadata y estado según tipo.            |
| CT-26 | `ActivityForm`   | Enviar formulario válido          | Ejecuta callback de creación o edición.            |
| CT-27 | `ActivityEntry`  | Renderizar tipo de actividad      | Muestra icono, etiqueta o badge correcto.          |
| CT-28 | `ActivityEntry`  | Renderizar estado de actividad    | Muestra estado programado, completado o cancelado. |
| CT-29 | `ActivityEntry`  | Click en editar                   | Ejecuta callback de edición.                       |
| CT-30 | `ActivityEntry`  | Click en eliminar                 | Ejecuta callback de eliminación.                   |

### 9.3. Wrappers de entidad

| ID    | Componente                        | Caso de prueba                    | Resultado esperado                              |
| ----- | --------------------------------- | --------------------------------- | ----------------------------------------------- |
| CT-31 | `Accounts ActivitiesSection`      | Renderizar sección de actividades | Renderiza `ActivitiesView` con `accountId`.     |
| CT-32 | `Contacts ActivitiesSection`      | Renderizar sección de actividades | Renderiza `ActivitiesView` con `contactId`.     |
| CT-33 | `Leads ActivitiesSection`         | Renderizar sección de actividades | Renderiza `ActivitiesView` con `leadId`.        |
| CT-34 | `Opportunities ActivitiesSection` | Renderizar sección de actividades | Renderiza `ActivitiesView` con `opportunityId`. |
| CT-35 | `Contracts ActivitiesSection`     | Renderizar sección de actividades | Renderiza `ActivitiesView` con `contractId`.    |

---

## 10. Conclusiones

El presente plan establece una guía ordenada para validar el módulo **CRM Activities** mediante pruebas unitarias. La estrategia propuesta permite cubrir la lógica de negocio, los componentes de interfaz y los wrappers por entidad, manteniendo el aislamiento de dependencias mediante mocks.

La ejecución adecuada de este plan permitirá detectar errores de forma temprana, mejorar la mantenibilidad del módulo y asegurar que las funcionalidades principales de actividades funcionen correctamente antes de avanzar a pruebas de integración o pruebas E2E.