# Plan de Pruebas de Sistema
> **Equipo:** Pseudoxyops perpulchra
> **Proyecto:** NextCRM · CRM open-source sobre Next.js 16 / React 19 / TypeScript / Prisma 7 / PostgreSQL
> **Alcance:** pruebas de sistema (E2E) del CRM básico del fork. Verificación del comportamiento completo del sistema desde la perspectiva del usuario, ejecutando flujos de principio a fin en navegador real contra la aplicación desplegada. Quedan fuera las pruebas unitarias, de integración, funcionales manuales y de aceptación, así como los demás módulos del producto y funciones avanzadas del CRM.

---

## Tabla de contenidos

- [1. Introducción](#1-introducción)
  - [1.1. Alcance](#11-alcance)
  - [1.2. Referencias](#12-referencias)
  - [1.3. Glosario](#13-glosario)
- [2. Contexto de las pruebas](#2-contexto-de-las-pruebas)
  - [2.1. Proyecto y subprocesos de prueba](#21-proyecto-y-subprocesos-de-prueba)
  - [2.2. Elementos de prueba](#22-elementos-de-prueba)
  - [2.3. Alcance de la prueba](#23-alcance-de-la-prueba)
  - [2.4. Suposiciones y restricciones](#24-suposiciones-y-restricciones)
  - [2.5. Partes interesadas](#25-partes-interesadas)
- [3. Comunicación de las pruebas](#3-comunicación-de-las-pruebas)
- [4. Registro de riesgos](#4-registro-de-riesgos)
- [5. Estrategia de prueba](#5-estrategia-de-prueba)
  - [5.1. Subprocesos de prueba](#51-subprocesos-de-prueba)
  - [5.2. Entregables de prueba](#52-entregables-de-prueba)
  - [5.3. Técnicas de diseño de prueba](#53-técnicas-de-diseño-de-prueba)
  - [5.4. Criterios de finalización](#54-criterios-de-finalización)
  - [5.5. Métricas](#55-métricas)
  - [5.6. Requisitos del entorno de pruebas](#56-requisitos-del-entorno-de-pruebas)
    - [5.6.1. Ambiente de pruebas](#561-ambiente-de-pruebas)
    - [5.6.2. Herramientas de pruebas](#562-herramientas-de-pruebas)
  - [5.7. Re-testing y regresión](#57-re-testing-y-regresión)
  - [5.8. Criterios de suspensión y reanudación](#58-criterios-de-suspensión-y-reanudación)
- [6. Actividades y estimaciones de prueba](#6-actividades-y-estimaciones-de-prueba)
- [7. Personal](#7-personal)
  - [7.1. Roles y responsabilidades RACI](#71-roles-y-responsabilidades-raci)
  - [7.2. Necesidades de contratación](#72-necesidades-de-contratación)
  - [7.3. Necesidades de entrenamiento](#73-necesidades-de-entrenamiento)
- [8. Cronograma](#8-cronograma)

---

## 1. Introducción

### 1.1. Alcance

Este plan proporciona el marco para planificar, gestionar y ejecutar las pruebas de sistema del CRM básico de NextCRM. El objetivo es verificar que el sistema funciona correctamente de extremo a extremo tal como lo experimenta un usuario real: navegando por la interfaz, interactuando con formularios, tablas y menús, y validando que las operaciones CRUD, la validación de datos, el borrado lógico, la auditoría y el control de acceso se comportan como se espera en la aplicación desplegada.

A diferencia de las pruebas unitarias y de integración, las pruebas de sistema:
- Se ejecutan en un navegador real controlado por Playwright.
- Ejecutan flujos completos de usuario desde la autenticación hasta la verificación del resultado.
- No mockean ninguna capa de la aplicación.
- Únicamente se stubean los sistemas externos no controlables, como el proveedor de email OTP.

El CRM básico considerado es el mismo que en los planes anteriores: Cuentas, Contactos, Leads, Oportunidades, Contratos, Productos, Targets, Target Lists, Tareas, Actividades, Auditoría, borrado lógico, tablas de datos y control de acceso.

### 1.2. Referencias

- ISO/IEC/IEEE 29119 — Software Testing.
- Plan de Pruebas Unitarias del mismo equipo.
- Plan de Pruebas de Integración del mismo equipo.
- Repositorio bajo prueba: `https://github.com/ynoacamino/nextcrm-app`.
- Repositorio original: `https://github.com/pdovhomilja/nextcrm-app`.
- `README.md`, `CHANGELOG.md` y `AGENTS.md` del fork.
- Código fuente del CRM: `actions/`, `app/`, `components/`, `hooks/`, `store/`, `lib/`.
- Esquema de datos Prisma: `prisma/schema.prisma`.
- Configuración de Playwright: `playwright.config.ts`, `tests/e2e/`.
- Documentación de Playwright: `https://playwright.dev`.

### 1.3. Glosario

- **Page Object Model (POM):** patrón que encapsula la estructura y comportamiento de cada página en clases reutilizables.
- **Flujo (flow):** secuencia de pasos reutilizable que completa una operación compleja.
- **Fixture:** datos o configuración predefinida que se inyecta en los tests.
- **Storage state:** archivo JSON con cookies y tokens de sesión que Playwright restaura en cada test.
- **Trace:** grabación detallada de la ejecución de un test que se activa al reintentar un fallo.
- **Flaky test:** test que alterna entre pasar y fallar sin cambios en el código.
- **Soft delete:** marcar un registro con `deletedAt` en lugar de eliminarlo; a nivel E2E se verifica que desaparece de la lista activa.
- **Server Action:** función del lado servidor de Next.js que muta datos; en E2E se invoca indirectamente a través de la UI.

---

## 2. Contexto de las pruebas

### 2.1. Proyecto y subprocesos de prueba

Entidades CRM con CRUD completo:

- Cuentas, Contactos, Leads, Oportunidades, Contratos, Targets.

Alcance reducido (create, delete y validaciones):

- Products, Tasks, Target Lists.

Capas transversales:

- Actividades, auditoría, borrado lógico, control de acceso por rol.

Flujos entre módulos:

- 15 tests de ciclo de venta completo (e2e-full-001 a e2e-full-015).

### 2.2. Elementos de prueba

- Flujos de usuario completos en Chromium.
- Formularios de alta y edición.
- Tablas de datos con búsqueda, filtrado y menú de acciones.
- Detalle de entidades con pestañas e información relacionada.
- Modales de confirmación.
- Autenticación real con Email OTP.
- Control de acceso con sesiones de distintos roles.

### 2.3. Alcance de la prueba

Incluido:

- CRUD completo de las entidades CRM.
- Validaciones de formulario.
- Borrado lógico y verificación de exclusión de listas.
- Auditoría, actividades, ciclo de venta completo, control de acceso, autenticación.
- Arquitectura POM con Flows, Factories y Fixtures.

Excluido:

- Pruebas unitarias, de integración, de rendimiento, de accesibilidad.
- Compatibilidad multi-navegador, responsive, i18n, seguridad profunda.
- Entidades CRM avanzadas y módulos no CRM.
- Enriquecimiento con IA, MCP, búsqueda semántica, Inngest.

### 2.4. Suposiciones y restricciones

Suposiciones:

- La aplicación está desplegada y accesible en `http://localhost:3001`.
- Las pruebas unitarias y de integración ya se ejecutaron y las unidades individuales son correctas.
- Se dispone de Playwright instalado y configurado.
- El esquema de Prisma está sincronizado con la base de datos de pruebas.
- Existe un usuario de prueba válido para el flujo de autenticación OTP.
- La estructura de Page Objects, Flows y Factories del directorio `tests/e2e/` está implementada y es funcional.

Restricciones:

- Las pruebas de sistema son las más lentas de todas las capas.
- Dependen de la disponibilidad de la aplicación desplegada; si el servidor no responde, todas las pruebas fallan.
- Los tests pueden ser flaky por timing, animaciones de UI o cambios en el DOM.
- Requieren Chromium instalado.
- La ejecución en CI requiere configuración específica.
- No se pueden ejecutar tests en paralelo si comparten el mismo usuario de autenticación y la BD no aísla transacciones.
- Los cambios en la UI pueden romper múltiples tests simultáneamente.

### 2.5. Partes interesadas

| Rol | Responsabilidades |
| --- | --- |
| Test Lead | Liderazgo y coordinación, planificación y supervisión de las pruebas E2E, gestión de riesgos, aprobación de entregables e informe final. |
| Test Analyst | Diseño de journeys de usuario y escenarios E2E, identificación de flujos críticos, reporte y seguimiento de defectos. |
| Test Architect | Definición de la estrategia E2E, arquitectura de Page Objects, estándares de selección de elementos, configuración de Playwright. |
| Test Design / Automation | Implementación de pruebas E2E en Playwright, creación de Page Objects, Flows, Factories y Fixtures. |

---

## 3. Comunicación de las pruebas

Objetivo: asegurar que todo el equipo esté informado del avance de las pruebas E2E, defectos encontrados y evolución de la cobertura de journeys.

Protocolo de comunicación:

- Comunicación interna: mensajería instantánea para coordinación rápida, reuniones sincrónicas por videollamada y documentos colaborativos para registro de acuerdos.
- Gestión de defectos: se registran como issues en el repositorio del fork, etiquetados por entidad o flujo afectado y por severidad.
- Resolución de conflictos: la gestiona en primera instancia el Test Lead; si no se resuelve, se eleva al responsable del proyecto.

| Punto de comunicación | Propósito | Frecuencia | Medios | Responsable | Audiencia |
| --- | --- | --- | --- | --- | --- |
| Reunión de inicio | Establecer objetivos, journeys críticos y plan | Una vez | Videollamada | Test Lead | Todo el equipo |
| Stand-up de estado | Avance de implementación, cobertura de journeys, bloqueos | Diario | Chat / videollamada | Test Analyst / Automation | Test Lead |
| Reporte de defectos | Defectos detectados por pruebas E2E | Diario | GitHub Issues + chat | Test Analyst | Test Lead |
| Revisión de avances | Cobertura de journeys, casos pendientes, flaky tests | Semanal | Videollamada + repositorio | Test Lead | Todo el equipo |
| Revisión de consistencia | Patrones de Page Objects, selectores, estándares | Periódica | Repositorio + videollamada | Test Architect | Todo el equipo |
| Retrospectiva | Mejoras del proceso E2E | Fin de ciclo | Videollamada | Test Lead | Todo el equipo |

Comentarios: todos los acuerdos relevantes se documentan en el repositorio compartido.

---

## 4. Registro de riesgos

Se identifican los riesgos del proyecto y se determina la severidad como probabilidad multiplicada por impacto, en una escala del 1 al 5.

| N° | Riesgo | Prob. (1-5) | Impacto (1-5) | Severidad | Plan de mitigación |
| --- | --- | --- | --- | --- | --- |
| 1 | Flaky tests: tests que fallan intermitentemente por timing, animaciones o cargas lentas | 4 | 4 | 16 | Usar `waitFor` explícitos en lugar de timeouts fijos; añadir reintentos en CI (`retries: 2`); estabilizar selectores con `getByRole` y `getByText`. |
| 2 | Fragilidad ante cambios de UI: cambios en selectores, rutas o estructura de páginas rompen múltiples tests | 4 | 4 | 16 | Mantener Page Objects centralizados; usar selectores semánticos (`getByRole`, `getByLabel`); actualizar Page Objects antes que los tests. |
| 3 | Lentitud de ejecución: las pruebas E2E son lentas y desincentivan su ejecución frecuente | 4 | 3 | 12 | Ejecutar en CI con Chromium; paralelizar donde sea posible (`fullyParallel: true`); separar suite rápida de suite completa. |
| 4 | Dependencia de la aplicación desplegada: si el servidor no responde, todas las pruebas fallan | 3 | 5 | 15 | Verificar salud del servidor antes de ejecutar; configurar `webServer` en `playwright.config.ts` para entorno local; usar `retries` en CI. |
| 5 | Autenticación OTP como cuello de botella: el flujo de OTP puede fallar por rate limiting o latencia del proveedor de email | 3 | 4 | 12 | Usar storage state reutilizado (`tests/e2e/.auth/user.json`); minimizar re-autenticaciones; tener fallback manual. |
| 6 | Datos de prueba contaminan la BD: tests que crean registros pueden afectar otros tests si no hay limpieza adecuada | 3 | 4 | 12 | Usar datos únicos por test (`unique()`); implementar limpieza post-test o BD efímera; aislar por usuario de prueba. |
| 7 | Cobertura reducida en módulos menores: Tasks (2 tests), Activities (2 tests), Target Lists (2 tests) podrían beneficiarse de tests adicionales | 3 | 3 | 9 | Considerar tests adicionales en iteraciones futuras para estas entidades. |
| 8 | Roles y permisos no cubiertos: el control de acceso no se prueba con todos los roles relevantes | 3 | 3 | 9 | Implementar fixtures de roles (`fixtures/roles.ts`); crear tests para permisos por entidad y operación. |
| 9 | Ausencia de tests en entidades con tests pendientes: el módulo Account-Products fue removido del alcance | 2 | 2 | 4 | Account-Products eliminado del suite. No aplica. |
| 10 | Curva de aprendizaje del equipo en Playwright y Page Object Model | 2 | 2 | 4 | Suite implementada y funcionando. Patrones documentados en la sección 7.3. |
| 11 | Expansión de alcance hacia módulos no CRM | 2 | 3 | 6 | Mantener el alcance estrictamente en el CRM básico. |

---

## 5. Estrategia de prueba

### 5.1. Subprocesos de prueba

Enfoque ascendente: CRUD individual, validaciones, borrado lógico, flujos entre módulos, control de acceso.

Entidades CRM con CRUD completo, validaciones y borrado lógico: Cuentas, Contactos, Leads, Oportunidades, Contratos y Targets. Products y Tasks tienen alcance reducido (create, delete y validaciones). Target Lists tiene alcance reducido (create y delete).

Capas transversales: actividades (creación desde entidad y verificación en feed, 2 tests), auditoría (registro al crear entidades, 2 tests), borrado lógico (exclusión de listas) y control de acceso por rol (admin, manager, user, 6 tests).

Flujos entre módulos: 15 tests de ciclo de venta completo que cubren conversión de leads, pipelines, permisos multi-rol, borrado en cascada, reportes de ventas y lifecycle de entidades (e2e-full-001 a e2e-full-015).

### 5.2. Entregables de prueba

Este documento, la suite E2E en `tests/e2e/` (Page Objects, Flows, Factories, Fixtures), casos de prueba E2E, reporte de cobertura de journeys, matriz de trazabilidad, registro de defectos en GitHub, reportes de estado e informe final.

### 5.3. Técnicas de diseño de prueba

- Journeys de usuario y happy paths por entidad.
- Edge cases en UI: campos vacíos, valores máximos, formatos inválidos, longitudes excedidas.
- Transición de estados y regresión completa tras cada cambio.
- Datos únicos por test con `unique()` y factories.
- Autenticación reutilizada con storage state.

### 5.4. Criterios de finalización

Las pruebas de sistema del CRM básico se consideran finalizadas cuando:

- Se ejecutó el 100% de los journeys de usuario críticos.
- Se alcanzó al menos el 85% de cobertura de journeys totales del CRM básico.
- Los defectos de prioridad alta y crítica detectados por las pruebas E2E fueron corregidos y verificados.
- La tasa de tests flaky es inferior al 5% de la suite total.
- La suite E2E pasa en verde en CI con al menos 2 reintentos configurados.
- Se generó y revisó el informe final de pruebas.
- El Test Lead aprobó el informe final.

### 5.5. Métricas

- Número de pruebas E2E totales, por entidad y por tipo.
- Número de pruebas aprobadas y fallidas, y tasa de éxito.
- Cobertura de journeys: journeys cubiertos sobre journeys totales del CRM básico.
- Tasa de tests flaky: tests flaky sobre tests totales.
- Tiempo total de ejecución de la suite E2E.
- Tiempo promedio por test.
- Tasa de detección de defectos: defectos detectados sobre pruebas ejecutadas.
- Número de entidades CRM con CRUD completo cubierto.

### 5.6. Requisitos del entorno de pruebas

#### 5.6.1. Ambiente de pruebas

| Componente | Detalle |
| --- | --- |
| Navegador | Chromium, instalado vía `npx playwright install chromium` |
| Runtime | Node.js (versión definida en `package.json`) y gestor `pnpm` |
| Test runner | Playwright (`playwright.config.ts`, `@playwright/test`) |
| Aplicación bajo prueba | Next.js desplegada en `http://localhost:3001` |
| Base de datos | PostgreSQL real |
| Autenticación | Flujo real de Email OTP; storage state reutilizado |
| CI | GitHub Actions |

Las pruebas de sistema se ejecutan contra la aplicación completa desplegada con navegador real, BD real y autenticación real. No se mockea ninguna capa interna.

#### 5.6.2. Herramientas de pruebas

| Herramienta | Función |
| --- | --- |
| Playwright (`@playwright/test`) | Framework de pruebas E2E |
| Page Object Model | Clases base y por entidad |
| Flows | Funciones reutilizables para operaciones complejas |
| Factories | Generadores de datos únicos |
| Fixtures | Inyección de dependencias |
| Storage State | Reutilización de sesión autenticada |
| TypeScript | Tipado estático |
| Faker / helpers | Generación de datos aleatorios |
| GitHub Actions | CI |
| HTML Reporter | Reporte visual de resultados |

### 5.7. Re-testing y regresión

Se realizan pruebas de confirmación re-ejecutando los casos E2E que fallaron, una vez corregido el defecto.

Estrategia de regresión:

- Ejecutar la suite E2E completa en CI tras cada push o integración.
- Usar `retries: 2` en CI para mitigar tests flaky.
- Atención especial a los flujos entre módulos, porque dependen de múltiples entidades.
- Mínimo de 3 iteraciones de ejecución con cobertura creciente.
- Monitorear la tasa de tests flaky y estabilizar los más inestables.

### 5.8. Criterios de suspensión y reanudación

#### 5.8.1. Criterios de suspensión

Las pruebas se suspenden temporalmente si:

- La aplicación bajo prueba no responde.
- La autenticación OTP falla de forma consistente.
- Más del 30% de los tests fallan por problemas de entorno.
- Hay un cambio mayor en la UI que rompe múltiples Page Objects simultáneamente.
- La base de datos de pruebas está en un estado inconsistente.

Durante la suspensión, el equipo documenta la situación y notifica al Test Lead para coordinar la corrección.

#### 5.8.2. Criterios de reanudación

Las pruebas se reanudan cuando:

- La aplicación bajo prueba está accesible y funcional.
- El flujo de autenticación OTP funciona correctamente.
- Los Page Objects afectados por cambios de UI fueron actualizados.
- La base de datos de pruebas está en un estado válido.
- El Test Lead aprueba la reanudación.

---

## 6. Actividades y estimaciones de prueba

- A1. Definición de la estrategia E2E. Establecer objetivos, journeys críticos, arquitectura de Page Objects, patrones de selectores y criterios de finalización. Priorizar entidades CRUD y flujos transversales.
- A2. Implementación de Page Objects base. Crear o refinar `BaseListPage`, `BaseFormPage`, `BaseDetailPage` y Page Objects por entidad.
- A3. Implementación de Flows y Factories. Crear funciones reutilizables y factories para generación de datos únicos.
- A4. Implementación de Fixtures y Setup. Configurar fixtures de autenticación, fixtures CRM y setup de storage state.
- A5. Primer ciclo de ejecución: CRUD básico. Implementar y ejecutar tests E2E de CRUD para cada entidad CRM. Reportar defectos y estabilizar tests.
- A6. Segundo ciclo de ejecución: validaciones y borrado lógico. Implementar tests de validaciones de formulario y borrado lógico. Ampliar cobertura de edge cases.
- A7. Tercer ciclo de ejecución: flujos transversales y control de acceso. Implementar tests de auditoría, actividades, ciclos de venta y control de acceso por roles. Verificar journeys entre módulos.
- A8. Estabilización y reducción de flaky tests. Identificar y corregir tests inestables. Optimizar tiempos de espera y selectores.
- A9. Reporte de estados y finalización. Generar reportes e informe final con hallazgos y recomendaciones.

> Estimación: completa la duración de cada actividad según la capacidad del equipo.

---

## 7. Personal

### 7.1. Roles y responsabilidades (RACI)

Integrantes del equipo Pseudoxyops perpulchra y su rol en las pruebas:

| Integrante | Rol en las pruebas |
| --- | --- |
| @S-kkipie | Test Lead |
| @ynoacamino | Test Architect |
| @Larcem | Test Analyst |
| @SebasZ03 | Test Analyst |
| @UJKMjuandi | Test Design / Automation |
| @YoelLeon | Test Design / Automation |

Matriz RACI sobre las actividades A1–A9 de la sección 6. R = Responsable, A = Aprobador, C = Consulte, I = Informado.

| Rol / Actividad | A1 | A2 | A3 | A4 | A5 | A6 | A7 | A8 | A9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Test Lead (@S-kkipie) | A | I | I | I | A | A | A | A | R |
| Test Architect (@ynoacamino) | C | C | C | R | C | C | C | C | C |
| Test Analyst (@Larcem, @SebasZ03) | C | C | C | C | R | R | R | C | C |
| Test Design / Automation (@UJKMjuandi, @YoelLeon) | R | R | R | C | C | C | C | R | C |

### 7.2. Necesidades de contratación

El equipo cuenta con los integrantes necesarios para ejecutar el plan de pruebas de sistema del CRM básico.

### 7.3. Necesidades de entrenamiento

Se requiere una sesión de inducción a la estrategia E2E del proyecto: uso de Playwright, patrón Page Object Model, creación de Flows y Factories, configuración de fixtures y storage state, y manejo de retries y traces. La capacitación es obligatoria para Test Analyst y Test Design/Automation, con una duración aproximada de 2 a 3 horas, y puede impartirla un miembro del equipo con dominio del repositorio.

---

## 8. Cronograma

El cronograma con las actividades detalladas se documentará en la herramienta de gestión del equipo, donde se podrá hacer seguimiento del progreso, la asignación de tareas y el cumplimiento de plazos.

> Fechas por definir.

| Fase | Actividad | Inicio | Fin | Responsable |
| --- | --- | --- | --- | --- |
| 1 | A1. Estrategia E2E | Por definir | Por definir | Test Design / Automation |
| 2 | A2. Page Objects base | Por definir | Por definir | Test Design / Automation |
| 3 | A3. Flows y Factories | Por definir | Por definir | Test Design / Automation |
| 4 | A4. Fixtures y Setup | Por definir | Por definir | Test Architect |
| 5 | A5. Primer ciclo: CRUD básico | Por definir | Por definir | Test Analyst |
| 6 | A6. Segundo ciclo: Validaciones | Por definir | Por definir | Test Analyst |
| 7 | A7. Tercer ciclo: Transversales | Por definir | Por definir | Test Analyst |
| 8 | A8. Estabilización | Por definir | Por definir | Test Design / Automation |
| 9 | A9. Informe final | Por definir | Por definir | Test Lead |
