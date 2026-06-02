<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Plan de Pruebas Unitarias — CRM Core: Activities</h1><h2>Control de versiones</h2>
Versión | Autor(es) | Descripción | Fecha
-- | -- | -- | --
1.0 | Equipo de pruebas CRM Core | Versión inicial del plan de pruebas unitarias para CRM Activities | 28/05/2026

<hr><h2>10. Conclusiones</h2><p>El presente plan organiza las pruebas unitarias del módulo <strong>CRM Activities</strong> dentro de <strong>CRM Core</strong>. El enfoque se limita a los elementos identificados: Server Actions, componentes UI, wrappers por entidad, modelo de datos relacionado y autorización.</p><p>La ejecución de este plan permitirá validar el comportamiento aislado del módulo, detectar defectos tempranos, mantener una cobertura mínima del 80% y preparar el módulo para fases posteriores de validación.</p></body></html><!--EndFragment-->
</body>
</html># Plan de Pruebas Unitarias — CRM Core: Activities

## Control de versiones

| Versión | Autor(es)                  | Descripción                                                       | Fecha      |
| ------- | -------------------------- | ----------------------------------------------------------------- | ---------- |
| 1.0     | Equipo de pruebas CRM Core | Versión inicial del plan de pruebas unitarias para CRM Activities | 28/05/2026 |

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
   5.4. [[Criterios de finalización de prueba](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#54-criterios-de-finalizaci%C3%B3n-de-prueba)](#54-criterios-de-finalización-de-prueba)
   5.5. [[Métricas](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#55-m%C3%A9tricas)](#55-métricas)
   5.6. [[Requisitos del entorno de pruebas](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#56-requisitos-del-entorno-de-pruebas)](#56-requisitos-del-entorno-de-pruebas)
   5.7. [[Re-testing y regresión](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#57-re-testing-y-regresi%C3%B3n)](#57-re-testing-y-regresión)
   5.8. [[Criterios de suspensión y reanudación](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#58-criterios-de-suspensi%C3%B3n-y-reanudaci%C3%B3n)](#58-criterios-de-suspensión-y-reanudación)
6. [[Actividades y estimados de prueba](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#6-actividades-y-estimados-de-prueba)](#6-actividades-y-estimados-de-prueba)
7. [[Personal](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#7-personal)](#7-personal)
   7.1. [[Roles, actividades y responsabilidades](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#71-roles-actividades-y-responsabilidades)](#71-roles-actividades-y-responsabilidades)
   7.2. [[Necesidades de contratación](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#72-necesidades-de-contrataci%C3%B3n)](#72-necesidades-de-contratación)
   7.3. [[Necesidades de entrenamiento](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#73-necesidades-de-entrenamiento)](#73-necesidades-de-entrenamiento)
8. [[Cronograma](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#8-cronograma)](#8-cronograma)
9. [[Casos de prueba propuestos](https://chatgpt.com/c/6a1edd23-1450-832f-8018-87c629badedb#9-casos-de-prueba-propuestos)](#9-casos-de-prueba-propuestos)

---

## 1. Introducción

El presente documento define el plan de pruebas unitarias para el módulo **CRM Activities**, perteneciente al **CRM Core** de la aplicación **NextCRM**.

El módulo **CRM Activities** proporciona seguimiento de actividades como notas, llamadas, correos, reuniones y tareas vinculadas a entidades principales del CRM: **Accounts**, **Contacts**, **Leads**, **Opportunities** y **Contracts**.

El objetivo de este plan es establecer el marco necesario para planificar, gestionar y ejecutar pruebas unitarias sobre el módulo, validando que cada unidad funcione de manera independiente antes de avanzar a pruebas de mayor nivel.

### 1.1. Alcance

Este plan cubre exclusivamente las pruebas unitarias del módulo **CRM Activities** dentro de **CRM Core**.

Se consideran dentro del alcance:

* Pruebas unitarias de Server Actions relacionadas con actividades.
* Pruebas unitarias de componentes UI del módulo.
* Smoke tests de wrappers de entidad relacionados con `ActivitiesSection`.
* Validación de paginación con cursor compuesto.
* Validación de creación y gestión de `crm_ActivityLinks`.
* Validación de revalidación de paths del CRM.
* Validación de comportamiento de componentes mediante renderizado, eventos y estado.

No se incluyen funcionalidades externas a **CRM Core**.

### 1.2. Referencias

* Repositorio `pdovhomilja/nextcrm-app`.
* Código fuente del módulo `CRM Activities`.
* Archivos bajo `actions/crm/activities/`.
* Archivos bajo `components/crm/activities/`.
* Wrappers `ActivitiesSection.tsx` ubicados en rutas CRM.
* Esquema Prisma: `prisma/schema.prisma`.
* Configuración de pruebas del proyecto.
* Documentación de Jest.
* Documentación de React Testing Library.
* Documentación de TypeScript.

### 1.3. Glosario

| Término           | Definición                                                                               |
| ----------------- | ---------------------------------------------------------------------------------------- |
| CRM               | Customer Relationship Management. Sistema para gestionar relaciones con clientes.        |
| CRM Core          | Parte central del CRM enfocada en entidades principales y sus operaciones asociadas.     |
| Activity          | Registro de una actividad como nota, llamada, correo, reunión o tarea.                   |
| Server Action     | Función ejecutada en la capa server para procesar lógica de negocio.                     |
| UI                | User Interface. Interfaz de usuario.                                                     |
| CRUD              | Create, Read, Update, Delete. Operaciones básicas de gestión de datos.                   |
| Cursor pagination | Paginación basada en un cursor compuesto para obtener resultados de forma estable.       |
| Soft-delete       | Eliminación lógica mediante `deletedAt`, sin borrar físicamente el registro.             |
| N:M links         | Relación de muchos a muchos entre actividades y entidades CRM.                           |
| Metadata JSONB    | Campo usado para almacenar información específica del tipo de actividad.                 |
| Mock              | Simulación de una dependencia durante las pruebas.                                       |
| Re-testing        | Reejecución de pruebas fallidas luego de corregir defectos.                              |
| Regresión         | Ejecución de pruebas para verificar que un cambio no haya afectado funciones existentes. |

---

## 2. Contexto de las pruebas

### 2.1. Proyecto / Subprocesos de prueba

El módulo **CRM Activities** permite gestionar actividades asociadas a entidades del **CRM Core**.

Los subprocesos principales a probar son:

* Consulta de actividades por entidad.
* Creación de actividades.
* Actualización de actividades.
* Eliminación lógica de actividades.
* Gestión de enlaces entre actividades y entidades CRM.
* Paginación con cursor compuesto.
* Revalidación de paths del CRM.
* Renderizado y comportamiento de componentes UI.
* Renderizado de secciones de actividades por entidad.

### 2.2. Elementos de prueba

Se realizarán pruebas sobre los siguientes elementos.

#### Server Actions

| Archivo                                              | Descripción                                                             |
| ---------------------------------------------------- | ----------------------------------------------------------------------- |
| `actions/crm/activities/get-activities-by-entity.ts` | Obtiene el feed de actividades con paginación por cursor.               |
| `actions/crm/activities/create-activity.ts`          | Crea actividades, genera links y ejecuta `revalidatePath`.              |
| `actions/crm/activities/update-activity.ts`          | Actualiza actividades, reemplaza links y ejecuta revalidación múltiple. |
| `actions/crm/activities/delete-activity.ts`          | Realiza soft-delete y revalida paths por link.                          |

#### Componentes UI

| Archivo                                        | Descripción                                                             |
| ---------------------------------------------- | ----------------------------------------------------------------------- |
| `components/crm/activities/ActivitiesView.tsx` | Feed con estado local, paginación “Load more” y callbacks optimistas.   |
| `components/crm/activities/ActivityForm.tsx`   | Formulario tipo Sheet para crear y editar actividades.                  |
| `components/crm/activities/ActivityEntry.tsx`  | Fila de actividad con icono, tipo, estado, timestamp y acciones inline. |

#### Wrappers por entidad

| Archivo                                                                                    |
| ------------------------------------------------------------------------------------------ |
| `app/[locale]/(routes)/crm/accounts/[accountId]/components/ActivitiesSection.tsx`          |
| `app/[locale]/(routes)/crm/contacts/[contactId]/components/ActivitiesSection.tsx`          |
| `app/[locale]/(routes)/crm/leads/[leadId]/components/ActivitiesSection.tsx`                |
| `app/[locale]/(routes)/crm/opportunities/[opportunityId]/components/ActivitiesSection.tsx` |
| `app/[locale]/(routes)/crm/contracts/[contractId]/components/ActivitiesSection.tsx`        |

#### Otros elementos relacionados

| Elemento               | Descripción                                                    |
| ---------------------- | -------------------------------------------------------------- |
| `prisma/schema.prisma` | Esquema de datos relacionado con actividades.                  |
| `lib/authz/`           | Validación de permisos de lectura y escritura.                 |
| `@/lib/prisma`         | Cliente Prisma a simular durante pruebas.                      |
| `@/lib/auth-server`    | Sesión de autenticación a simular durante pruebas.             |
| `next/cache`           | Módulo usado para simular `revalidatePath`.                    |
| `date-fns`             | Módulo usado para estabilizar resultados de fechas en pruebas. |

### 2.3. Alcance de la prueba

#### Incluido en el alcance

* Pruebas unitarias de los 4 Server Actions.
* Pruebas unitarias de los 3 componentes UI.
* Smoke tests de los 5 wrappers `ActivitiesSection`.
* Validación de permisos de lectura y escritura mediante mocks.
* Validación de paginación con cursor compuesto `{ date: ISO string, id: uuid }`.
* Validación de creación, actualización y reemplazo de links en `crm_ActivityLinks`.
* Validación de soft-delete mediante `deletedAt`.
* Validación de revalidación de paths afectados.
* Validación de tipos de actividad: `call`, `meeting`, `note`, `email`.
* Validación de estados de actividad: `scheduled`, `completed`, `cancelled`.
* Validación de metadata JSONB.

#### Fuera del alcance

* Pruebas de integración con base de datos real.
* Pruebas de rendimiento.
* Pruebas E2E.
* Pruebas de regresión visual.
* Pruebas de API HTTP.
* Pruebas sobre funcionalidades externas a **CRM Core**.

### 2.4. Suposiciones y restricciones

#### Suposiciones

* Los archivos del módulo están implementados antes de iniciar las pruebas.
* El código compila sin errores.
* Existe configuración de pruebas en el proyecto.
* El framework principal de pruebas será Jest.
* Vitest queda como alternativa solo si el proyecto lo utiliza.
* Las dependencias externas serán simuladas mediante mocks.
* No se requiere base de datos real para ejecutar las pruebas unitarias.
* Los componentes UI serán probados con React Testing Library.

#### Restricciones

* Las pruebas se limitan al comportamiento unitario de cada archivo o componente.
* No se validará persistencia real en base de datos.
* No se validará comportamiento HTTP real.
* No se evaluará visualmente la interfaz mediante herramientas de comparación gráfica.
* La cobertura dependerá de que los archivos listados se mantengan disponibles y estables.
* Si cambia la configuración de testing, será necesario actualizar este plan.

### 2.5. Partes interesadas

| Rol                           | Responsabilidades                                                                    |
| ----------------------------- | ------------------------------------------------------------------------------------ |
| Responsable de Server Actions | Diseñar y ejecutar pruebas de lógica server, CRUD, paginación, links y revalidación. |
| Responsable de Componentes UI | Diseñar y ejecutar pruebas de renderizado, eventos, formularios y estado.            |
| Responsable de Wrappers       | Ejecutar smoke tests de los wrappers `ActivitiesSection`.                            |
| Revisor técnico               | Revisar consistencia, cobertura y calidad de las pruebas.                            |
| Equipo del proyecto           | Dar seguimiento a defectos, revisar resultados y validar entregables.                |

---

## 3. Comunicación de las pruebas

Esta sección define cómo se comunicará el avance de las pruebas, los defectos encontrados, las prioridades y los acuerdos del equipo.

### Objetivo

Asegurar que los miembros del equipo estén informados sobre el avance de las pruebas unitarias, defectos detectados, bloqueos técnicos, responsables asignados y resultados finales.

### Protocolo de comunicación

* La comunicación interna se realizará por el canal definido por el equipo.
* Los avances se reportarán según la distribución de trabajo.
* Los defectos encontrados se registrarán con descripción, archivo afectado, severidad y responsable.
* Las dudas técnicas se resolverán primero con el responsable del archivo o componente.
* Los acuerdos relevantes se documentarán junto con el plan o en la herramienta de gestión utilizada por el equipo.

### Matriz de comunicación

| Punto de comunicación | Propósito                                         | Frecuencia               | Medio                                  | Responsable          | Audiencia               |
| --------------------- | ------------------------------------------------- | ------------------------ | -------------------------------------- | -------------------- | ----------------------- |
| Reunión de inicio     | Establecer alcance, objetivos y responsables      | Una vez al inicio        | Reunión del equipo                     | Responsable del plan | Todo el equipo          |
| Reporte de avance     | Informar progreso de implementación de pruebas    | Diario o según avance    | Canal interno / herramienta de gestión | Cada responsable     | Equipo del proyecto     |
| Reporte de defectos   | Comunicar errores encontrados durante las pruebas | Cuando ocurra            | Issue tracker / canal interno          | Responsable del test | Equipo técnico          |
| Revisión de pruebas   | Validar cobertura, consistencia y calidad         | Al finalizar cada bloque | Pull Request / revisión técnica        | Revisor técnico      | Responsables de pruebas |
| Cierre de pruebas     | Presentar resultados y pendientes                 | Al finalizar             | Documento final                        | Responsable del plan | Todo el equipo          |

---

## 4. Registro de riesgos

La siguiente tabla identifica los principales riesgos del proceso de pruebas unitarias. La severidad se calcula multiplicando la probabilidad por el impacto, usando una escala del 1 al 5.

| N.º | Riesgo                                             | Probabilidad | Impacto | Severidad | Plan de mitigación                                                 |
| --- | -------------------------------------------------- | -----------: | ------: | --------: | ------------------------------------------------------------------ |
| 1   | Configuración incompleta del entorno de testing    |            3 |       4 |        12 | Verificar existencia y configuración de Jest antes de iniciar.     |
| 2   | El proyecto usa Vitest en lugar de Jest            |            2 |       3 |         6 | Confirmar `package.json` y adaptar sintaxis si corresponde.        |
| 3   | Mocks incorrectos de Prisma                        |            3 |       4 |        12 | Definir mocks reutilizables para `@/lib/prisma`.                   |
| 4   | Mocks incorrectos de sesión/autorización           |            3 |       4 |        12 | Simular escenarios de sesión válida e inválida.                    |
| 5   | Errores al simular `revalidatePath`                |            2 |       3 |         6 | Mockear `next/cache` y validar llamadas esperadas.                 |
| 6   | Pruebas inestables por fechas o timestamps         |            3 |       3 |         9 | Mockear `date-fns` para obtener resultados consistentes.           |
| 7   | Cambios en archivos del módulo durante las pruebas |            2 |       4 |         8 | Actualizar casos de prueba y responsables según cambios.           |
| 8   | Cobertura insuficiente de componentes UI           |            3 |       3 |         9 | Cubrir renderizado, eventos, estado y callbacks.                   |
| 9   | Retraso en implementación de pruebas               |            3 |       3 |         9 | Mantener distribución de trabajo por archivo y seguimiento diario. |

---

## 5. Estrategia de prueba

### 5.1. Subprocesos de prueba

#### Server Actions

Se validará la lógica server del módulo, incluyendo:

* Consulta de actividades por entidad.
* Creación de actividades.
* Actualización de actividades.
* Eliminación lógica.
* Gestión de links N:M.
* Revalidación de paths.
* Validación de permisos mediante mocks.
* Manejo de errores esperados.

#### Componentes UI

Se validará el comportamiento de los componentes React, incluyendo:

* Renderizado inicial.
* Estados del feed.
* Eventos de usuario.
* Cambios de estado.
* Formulario de creación y edición.
* Callbacks optimistas.
* Paginación mediante “Load more”.
* Visualización de tipo, estado y timestamp.

#### Wrappers de entidad

Se realizarán smoke tests sobre los wrappers `ActivitiesSection.tsx` para confirmar que:

* Renderizan correctamente la sección de actividades.
* Invocan el flujo correspondiente de obtención de actividades.
* Envían la entidad correcta al componente principal.
* No agregan lógica adicional innecesaria.

### 5.2. Entregables de prueba

| Entregable                | Descripción                                                        |
| ------------------------- | ------------------------------------------------------------------ |
| Plan de pruebas unitarias | Documento actual con alcance, estrategia, riesgos y cronograma.    |
| Casos de prueba           | Lista de escenarios unitarios por archivo o componente.            |
| Tests unitarios           | Archivos de prueba para Server Actions, componentes UI y wrappers. |
| Mocks                     | Simulación de Prisma, sesión, autorización, cache y fechas.        |
| Reporte de ejecución      | Resultado de pruebas ejecutadas.                                   |
| Reporte de cobertura      | Cobertura del módulo probado.                                      |
| Registro de defectos      | Lista de errores encontrados durante la ejecución.                 |
| Informe final             | Resumen de resultados, cobertura y conclusiones.                   |

### 5.3. Técnicas de diseño de prueba

| Técnica                         | Aplicación                                                               |
| ------------------------------- | ------------------------------------------------------------------------ |
| Partición de equivalencia       | Validar entradas válidas e inválidas en creación y actualización.        |
| Análisis de valores límite      | Validar límites de paginación y uso de cursor.                           |
| Pruebas negativas               | Validar errores por permisos, datos incompletos o actividad inexistente. |
| Pruebas de estado               | Validar cambios internos en componentes UI.                              |
| Pruebas basadas en casos de uso | Simular flujos reales de creación, edición, eliminación y listado.       |
| Pruebas con mocks               | Aislar dependencias como Prisma, sesión, cache y fechas.                 |
| Smoke testing                   | Validar renderizado mínimo de wrappers por entidad.                      |

### 5.4. Criterios de finalización de prueba

Las pruebas se considerarán finalizadas cuando:

* Todas las pruebas unitarias definidas hayan sido ejecutadas.
* La tasa de pruebas exitosas sea del 100%.
* No existan errores críticos abiertos.
* La cobertura mínima alcance el 80% para el módulo.
* Los resultados estén documentados.
* Los entregables estén completos.
* La revisión técnica haya sido realizada.

### 5.5. Métricas

| Métrica                              | Descripción                                               |
| ------------------------------------ | --------------------------------------------------------- |
| Número de casos de prueba definidos  | Total de casos planificados.                              |
| Número de casos de prueba ejecutados | Total de casos ejecutados.                                |
| Número de casos de prueba exitosos   | Total de pruebas que pasaron correctamente.               |
| Número de casos de prueba fallidos   | Total de pruebas con errores.                             |
| Tasa de éxito                        | `(Casos exitosos / Casos ejecutados) * 100`               |
| Cobertura mínima                     | Porcentaje mínimo esperado de cobertura del módulo.       |
| Defectos detectados                  | Cantidad de defectos encontrados durante las pruebas.     |
| Tiempo de resolución                 | Tiempo promedio entre detección y corrección de defectos. |
| Esfuerzo por sección                 | Horas dedicadas por archivo, componente o responsable.    |

### 5.6. Requisitos del entorno de pruebas

#### Ambiente de pruebas

| Recurso               | Configuración                                                                |
| --------------------- | ---------------------------------------------------------------------------- |
| Directorio de tests   | `actions/crm/activities/__tests__/` y `components/crm/activities/__tests__/` |
| Framework             | Jest, previa verificación en `package.json`                                  |
| Alternativa           | Vitest, solo si el proyecto lo utiliza                                       |
| Lenguaje              | TypeScript                                                                   |
| Base de datos         | No requerida para pruebas unitarias                                          |
| Variables de entorno  | No se requieren credenciales reales                                          |
| Estrategia de mocking | Mock por archivo con `jest.mock()` a nivel de módulo                         |

#### Herramientas de pruebas

| Herramienta           | Función                            |
| --------------------- | ---------------------------------- |
| Jest                  | Ejecución de tests unitarios.      |
| React Testing Library | Pruebas de componentes React.      |
| jest-mock             | Simulación de módulos y funciones. |
| TypeScript            | Lenguaje del proyecto.             |
| Vitest                | Alternativa si el proyecto lo usa. |

#### Dependencias simuladas

| Dependencia         | Simulación                                          |
| ------------------- | --------------------------------------------------- |
| `@/lib/prisma`      | `prismadb` mockeado.                                |
| `@/lib/auth-server` | `getSession` mockeado.                              |
| `next/cache`        | `revalidatePath` mockeado.                          |
| `date-fns`          | `formatDistanceToNow` mockeado para tiempo estable. |

### 5.7. Re-testing y regresión

Se realizarán pruebas de confirmación cuando un defecto haya sido corregido. Estas pruebas se enfocarán en los casos que fallaron inicialmente y se ejecutarán bajo las mismas condiciones del reporte original.

También se realizará regresión parcial cuando se modifique alguno de los siguientes elementos:

* Server Actions de `actions/crm/activities/`.
* Componentes de `components/crm/activities/`.
* Wrappers `ActivitiesSection.tsx`.
* Esquema Prisma relacionado con actividades.
* Lógica de permisos en `lib/authz/`.
* Mocks de sesión, Prisma, fechas o cache.

### 5.8. Criterios de suspensión y reanudación

#### Criterios de suspensión

Las pruebas podrán suspenderse temporalmente si ocurre alguna de las siguientes condiciones:

* El código no compila.
* La configuración de testing no permite ejecutar la suite.
* Los archivos principales del módulo no están disponibles.
* Los mocks necesarios no pueden configurarse correctamente.
* Existen cambios estructurales que invalidan los casos definidos.
* No se cuenta con información suficiente sobre permisos, paths o modelo de datos.

#### Criterios de reanudación

Las pruebas se reanudarán cuando:

* El código compile correctamente.
* La configuración de testing esté corregida.
* Los mocks necesarios estén disponibles.
* Los casos hayan sido actualizados según los cambios.
* Los defectos bloqueantes hayan sido corregidos.
* El responsable del plan autorice continuar la ejecución.

---

## 6. Actividades y estimados de prueba

| N.º | Actividad                                        | Descripción                                                       | Responsable            | Duración estimada         |
| --- | ------------------------------------------------ | ----------------------------------------------------------------- | ---------------------- | ------------------------- |
| 1   | Análisis y planificación                         | Revisar alcance, archivos y responsables.                         | @Larcem                | 2 h                       |
| 2   | Diseño de casos Server Actions                   | Definir escenarios para CRUD, paginación, links y revalidación.   | @Larcem                | Incluido en 6 h           |
| 3   | Implementación de tests Server Actions           | Crear tests para los 4 archivos de `actions/crm/activities/`.     | @Larcem                | 6 h                       |
| 4   | Diseño de casos UI                               | Definir escenarios de renderizado, eventos y estado.              | @S-kkipie, @SebasZ03   | Incluido en estimación UI |
| 5   | Implementación `ActivitiesView` y `ActivityForm` | Crear tests para feed, formulario, estado y callbacks.            | @S-kkipie              | 5 h                       |
| 6   | Implementación `ActivityEntry`                   | Crear tests para fila, tipo, estado, timestamp y acciones inline. | @SebasZ03              | 3 h                       |
| 7   | Smoke tests wrappers                             | Crear smoke tests para los 5 `ActivitiesSection`.                 | @UJKMjuandi, @YoelLeon | 2 h c/u                   |
| 8   | Revisión y merge                                 | Revisar consistencia, cobertura y resultados.                     | @Larcem, @S-kkipie     | 2 h                       |
| 9   | Ejecución completa                               | Ejecutar toda la suite y corregir fallos.                         | Todos                  | Según resultados          |
| 10  | Documentación final                              | Consolidar resultados y conclusiones.                             | @Larcem                | Según cronograma          |

### Historial de horas por sección

| Sección                                  | Responsables           | Horas estimadas |
| ---------------------------------------- | ---------------------- | --------------: |
| Server Actions, 4 archivos               | @Larcem                |             6 h |
| `ActivitiesView` + `ActivityForm`        | @S-kkipie              |             5 h |
| `ActivityEntry`                          | @SebasZ03              |             3 h |
| `ActivitiesSection` wrappers, 5 archivos | @UJKMjuandi, @YoelLeon |         2 h c/u |
| Revisión y merge                         | @Larcem, @S-kkipie     |             2 h |
| **Total estimado**                       |                        |       **~20 h** |

---

## 7. Personal

### 7.1. Roles, actividades y responsabilidades

| Colaborador | Rol en el proyecto                           | Responsabilidad principal                                         |
| ----------- | -------------------------------------------- | ----------------------------------------------------------------- |
| @Larcem     | Desarrollador — Server Actions               | Pruebas de lógica server, CRUD, paginación, links y revalidación. |
| @S-kkipie   | Desarrollador — Componentes UI               | Pruebas de `ActivitiesView` y `ActivityForm`.                     |
| @SebasZ03   | Desarrollador — Componentes UI               | Pruebas de `ActivityEntry`.                                       |
| @UJKMjuandi | Desarrollador — Wrappers `ActivitiesSection` | Smoke tests de wrappers por entidad.                              |
| @YoelLeon   | Desarrollador — Wrappers `ActivitiesSection` | Smoke tests de wrappers por entidad.                              |
| @ynoacamino | Revisión y consistencia                      | Revisión de cobertura, consistencia y calidad de pruebas.         |

#### Matriz RACI

Leyenda:

* **R**: Responsable de ejecutar la actividad.
* **A**: Aprobador o responsable final.
* **C**: Consultado.
* **I**: Informado.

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
| Documentación final                              | A/R     | R         | C         | I           | I         | C           |

### 7.2. Necesidades de contratación

No se requiere contratación adicional. El equipo cuenta con responsables asignados para Server Actions, componentes UI, wrappers y revisión de consistencia.

### 7.3. Necesidades de entrenamiento

Se recomienda una sesión breve de alineación técnica sobre:

* Estructura del módulo `CRM Activities`.
* Uso de Jest en el proyecto.
* Uso de React Testing Library.
* Estrategia de mocks con `jest.mock()`.
* Simulación de Prisma, sesión, cache y fechas.
* Criterios de cobertura mínima.
* Organización de archivos de prueba.

La sesión puede tener una duración aproximada de una hora.

---

## 8. Cronograma

| Actividad                                        | Fecha      | Responsable            | Entregable                                      |
| ------------------------------------------------ | ---------- | ---------------------- | ----------------------------------------------- |
| Análisis y planificación                         | 28/05/2026 | @Larcem                | Plan de pruebas unitarias                       |
| Implementación Server Actions tests              | 29/05/2026 | @Larcem                | `__tests__/*.test.ts` para los 4 Server Actions |
| Implementación `ActivitiesView` + `ActivityForm` | 30/05/2026 | @S-kkipie              | Tests para ambos componentes UI                 |
| Implementación `ActivityEntry`                   | 30/05/2026 | @SebasZ03              | Tests para `ActivityEntry`                      |
| Implementación `ActivitiesSection` wrappers      | 30/05/2026 | @UJKMjuandi, @YoelLeon | Smoke tests para los 5 wrappers                 |
| Ejecución y ajuste                               | 31/05/2026 | Todos                  | Reporte de cobertura                            |
| Documentación final                              | 01/06/2026 | @Larcem                | Documento de resultados                         |

---

## 9. Casos de prueba propuestos

### 9.1. Server Actions

| ID    | Archivo / Unidad              | Caso de prueba                            | Resultado esperado                                |
| ----- | ----------------------------- | ----------------------------------------- | ------------------------------------------------- |
| CT-01 | `get-activities-by-entity.ts` | Obtener actividades de una entidad válida | Retorna lista de actividades.                     |
| CT-02 | `get-activities-by-entity.ts` | Obtener actividades sin cursor            | Retorna primera página de resultados.             |
| CT-03 | `get-activities-by-entity.ts` | Obtener actividades con cursor compuesto  | Retorna siguiente página de resultados.           |
| CT-04 | `get-activities-by-entity.ts` | Entidad sin actividades                   | Retorna lista vacía.                              |
| CT-05 | `get-activities-by-entity.ts` | Sesión o permisos inválidos               | Retorna error o respuesta no autorizada.          |
| CT-06 | `create-activity.ts`          | Crear actividad válida                    | Crea actividad correctamente.                     |
| CT-07 | `create-activity.ts`          | Crear actividad con links                 | Crea registros en `crm_ActivityLinks`.            |
| CT-08 | `create-activity.ts`          | Crear actividad y revalidar path          | Ejecuta `revalidatePath` con el path esperado.    |
| CT-09 | `create-activity.ts`          | Crear actividad con datos inválidos       | Retorna error controlado.                         |
| CT-10 | `update-activity.ts`          | Actualizar actividad válida               | Actualiza datos principales.                      |
| CT-11 | `update-activity.ts`          | Reemplazar links existentes               | Elimina links anteriores y registra nuevos links. |
| CT-12 | `update-activity.ts`          | Revalidar múltiples paths                 | Ejecuta revalidación para paths afectados.        |
| CT-13 | `update-activity.ts`          | Actualizar actividad inexistente          | Retorna error controlado.                         |
| CT-14 | `delete-activity.ts`          | Eliminar actividad válida                 | Asigna `deletedAt`.                               |
| CT-15 | `delete-activity.ts`          | Eliminar actividad con links              | Revalida paths asociados.                         |
| CT-16 | `delete-activity.ts`          | Eliminar actividad inexistente            | Retorna error controlado.                         |

### 9.2. Componentes UI

| ID    | Componente           | Caso de prueba                       | Resultado esperado                             |
| ----- | -------------------- | ------------------------------------ | ---------------------------------------------- |
| CT-17 | `ActivitiesView.tsx` | Renderizar lista de actividades      | Muestra actividades recibidas.                 |
| CT-18 | `ActivitiesView.tsx` | Renderizar estado vacío              | Muestra estado vacío correspondiente.          |
| CT-19 | `ActivitiesView.tsx` | Click en “Load more”                 | Ejecuta paginación y actualiza estado.         |
| CT-20 | `ActivitiesView.tsx` | Crear actividad mediante callback    | Actualiza el feed o ejecuta callback esperado. |
| CT-21 | `ActivitiesView.tsx` | Editar actividad mediante callback   | Actualiza la actividad correspondiente.        |
| CT-22 | `ActivitiesView.tsx` | Eliminar actividad mediante callback | Remueve u oculta la actividad correspondiente. |
| CT-23 | `ActivityForm.tsx`   | Renderizar formulario de creación    | Muestra campos iniciales.                      |
| CT-24 | `ActivityForm.tsx`   | Renderizar formulario de edición     | Muestra valores existentes.                    |
| CT-25 | `ActivityForm.tsx`   | Validar campos requeridos            | Evita envío inválido.                          |
| CT-26 | `ActivityForm.tsx`   | Cambiar tipo de actividad            | Actualiza datos relacionados al tipo.          |
| CT-27 | `ActivityForm.tsx`   | Enviar formulario válido             | Ejecuta acción o callback esperado.            |
| CT-28 | `ActivityEntry.tsx`  | Renderizar tipo de actividad         | Muestra icono o etiqueta correspondiente.      |
| CT-29 | `ActivityEntry.tsx`  | Renderizar estado de actividad       | Muestra badge o estado correcto.               |
| CT-30 | `ActivityEntry.tsx`  | Mostrar timestamp                    | Muestra tiempo formateado de manera estable.   |
| CT-31 | `ActivityEntry.tsx`  | Click en editar                      | Ejecuta callback de edición.                   |
| CT-32 | `ActivityEntry.tsx`  | Click en eliminar                    | Ejecuta callback de eliminación.               |

### 9.3. Wrappers por entidad

| ID    | Wrapper                               | Caso de prueba                    | Resultado esperado                                   |
| ----- | ------------------------------------- | --------------------------------- | ---------------------------------------------------- |
| CT-33 | Accounts `ActivitiesSection.tsx`      | Renderizar sección de actividades | Renderiza correctamente la sección para Account.     |
| CT-34 | Contacts `ActivitiesSection.tsx`      | Renderizar sección de actividades | Renderiza correctamente la sección para Contact.     |
| CT-35 | Leads `ActivitiesSection.tsx`         | Renderizar sección de actividades | Renderiza correctamente la sección para Lead.        |
| CT-36 | Opportunities `ActivitiesSection.tsx` | Renderizar sección de actividades | Renderiza correctamente la sección para Opportunity. |
| CT-37 | Contracts `ActivitiesSection.tsx`     | Renderizar sección de actividades | Renderiza correctamente la sección para Contract.    |

---

## 10. Conclusiones

El presente plan organiza las pruebas unitarias del módulo **CRM Activities** dentro de **CRM Core**. El enfoque se limita a los elementos identificados: Server Actions, componentes UI, wrappers por entidad, modelo de datos relacionado y autorización.

La ejecución de este plan permitirá validar el comportamiento aislado del módulo, detectar defectos tempranos, mantener una cobertura mínima del 80% y preparar el módulo para fases posteriores de validación.