# Plan de Pruebas de Integración — NextCRM (Módulo CRM)

> **Equipo:** Pseudoxyops perpulchra  
> **Proyecto:** NextCRM · CRM open-source sobre Next.js 16 / React 19 / TypeScript / Prisma 7 / PostgreSQL  
> **Alcance de este documento:** exclusivamente **pruebas de integración** del **CRM básico** del fork. Se verifica la **interacción real entre unidades** (sin mocks o con mocks reducidos a sistemas externos no controlados), incluyendo base de datos real, Server Actions + UI, y flujos entre módulos. Quedan fuera las pruebas unitarias, de sistema, E2E completas, funcionales manuales y de aceptación (UAT), así como los demás módulos del producto y funciones avanzadas del CRM.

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

Este plan proporciona el marco para planificar, gestionar y ejecutar las **pruebas de integración** del **CRM básico de NextCRM** (fork `ynoacamino/nextcrm-app`). El objetivo es verificar que las unidades que ya superaron las pruebas unitarias **funcionan correctamente al interactuar entre sí** y con sistemas reales controlados.

A diferencia de las pruebas unitarias, **aquí no se mockean** las dependencias internas:
- **Base de datos real** (PostgreSQL con Prisma) en entorno de pruebas.
- **Server Actions reales** invocadas desde UI o desde tests.
- **Sesión/autenticación real** (flujo de Email OTP simplificado pero real).
- **Caché de Next.js** real (`revalidatePath`, `unstable_cache`).
- **Sistema de archivos** (para logs o auditoría si aplica).

Sí se **mockean o stubean** solo los sistemas **externos no controlables** (ej: proveedor de email real, APIs externas de enriquecimiento, MCP, Inngest). El resto es real.

El CRM básico considerado es el mismo que en unitarias: **Cuentas, Contactos, Leads, Oportunidades, Contratos, Actividades, Historial/Auditoría, borrado lógico, tablas de datos y control de acceso**.

### 1.2. Referencias

- ISO/IEC/IEEE 29119 — Software Testing.
- **Plan de Pruebas Unitarias** del mismo equipo (documento base para identificar unidades a integrar).
- Repositorio bajo prueba: `https://github.com/ynoacamino/nextcrm-app`.
- Esquema de datos Prisma: `prisma/schema.prisma`.
- Configuración de pruebas de integración: `tests/integration/`, `docker-compose.test.yml`, `vitest.config.integration.ts` (o Jest con entorno diferente).
- Documentación de Prisma, Next.js, PostgreSQL, `@testing-library/react` (para integración UI + Server Action).

### 1.3. Glosario

- **Prueba de integración:** verifica que dos o más unidades (ej: Server Action + Base de datos) interactúan correctamente **sin mocks internos**.
- **Entorno real controlado:** base de datos PostgreSQL en contenedor Docker, sistema de archivos temporal, sesión autenticada real (pero con usuario de prueba).
- **Integración UI ↔ Server Action:** componente React que dispara una Server Action real y actualiza la UI (probado con RTL + navegador simulado pero con backend real).
- **Base de datos efímera:** instancia de PostgreSQL que se crea y destruye por cada ejecución de pruebas.
- **Revalidación real:** verificar que `revalidatePath` efectivamente refresca los datos en la UI.
- **Transacción:** operaciones que deben ocurrir juntas (ej: crear lead + actividades asociadas).
- **Fixture de integración:** datos preinsertados en la base de datos real antes de cada prueba.

---

## 2. Contexto de las pruebas

### 2.1. Proyecto y subprocesos de prueba

El CRM básico se prueba a nivel de integración en los siguientes **puntos de interacción**:

**Integraciones dentro del backend** (Server Action ↔ Prisma ↔ BD real):
- Server Action de crear cuenta → inserta en `Account` → retorna el registro.
- Server Action de crear lead → inserta en `Lead` → opcionalmente crea actividades de seguimiento.
- Conversión de lead → crea `Contact`, `Opportunity`, `Account` en una transacción real.
- Borrado lógico → marca `deletedAt` y las consultas subsiguientes lo excluyen.
- Auditoría: actualizar un registro → `diffObjects` + inserción real en tabla de auditoría.

**Integraciones UI ↔ Server Action** (componente → Server Action real → BD → actualización de UI):
- Formulario de nueva cuenta → envía Server Action → redirige o actualiza lista.
- Tabla de contactos → carga datos reales de BD.
- ActivitiesSection → crea actividad real vinculada a una cuenta/oportunidad real.

**Integraciones entre módulos del CRM**:
- Oportunidad vinculada a una cuenta real (foreign key real).
- Contrato vinculado a cuenta y oportunidad reales.
- Actividad vinculada a 2+ entidades reales (ej: nota relacionada con cuenta y contacto).

**Integración con sistemas externos (mockeados solo si no controlables)**:
- Envío de email al crear lead → se mockea el proveedor SMTP real.
- Enriquecimiento con IA → mockeado.
- MCP → mockeado.

### 2.2. Elementos de prueba

Los **elementos bajo prueba en integración** son:

- **Server Actions reales** invocadas desde tests o desde UI simulada, verificando que persisten correctamente en BD real y manejan errores de integridad referencial.
- **Flujos completos de UI + Server Action** (ej: rellenar formulario → submit → verificar BD y respuesta).
- **Consultas complejas** (filtros, orden, paginación, soft delete) ejecutadas contra BD real.
- **Transacciones** (creación de lead + actividad + historial) que deben ser atómicas.
- **Auditoría real**: al modificar un registro, se inserta un registro en la tabla de auditoría.
- **Conversión de lead** (creación múltiple de registros en una sola operación).
- **Políticas de acceso** con sesión real autenticada (usuarios con distintos roles).

### 2.3. Alcance de la prueba

**Incluido en el alcance (solo pruebas de integración)**:

- Integración entre **Server Action y Prisma + PostgreSQL real** (sin mock de BD).
- Integración entre **componente UI y Server Action real** (sin mock de la acción).
- Integración entre **módulos CRM** (Account ↔ Contact ↔ Opportunity) con claves foráneas reales.
- **Flujos de usuario** de principio a fin dentro del CRM (pero sin navegador real — se usa RTL + jsdom con backend real).
- **Auditoría** completa: modificación → diff → inserción real.
- **Borrado lógico** y su efecto en consultas.
- **Control de acceso** con base de datos real y sesión real (usuario de prueba).
- **Revalidación real**: verificar que `revalidatePath` hace que la UI muestre datos actualizados.

**Excluido del alcance**:

- **Pruebas unitarias** (ya cubiertas en plan anterior).
- **Pruebas de sistema completo** (todos los módulos juntos, rendimiento, seguridad profunda).
- **Pruebas E2E con navegador real** (Playwright/Cypress) — se harán en otro plan.
- **Pruebas de carga o estrés**.
- **Pruebas de enriquecimiento con IA** (externo, mockeado).
- **Pruebas de MCP** (externo, mockeado).
- **Módulos avanzados** (Targets, Productos, Facturación, Proyectos).

### 2.4. Suposiciones y restricciones

**Suposiciones**:

- Las pruebas unitarias ya se ejecutaron y las unidades individuales son correctas.
- Se dispone de Docker para levantar PostgreSQL efímero.
- El esquema de Prisma está sincronizado con la BD.
- Las Server Actions están diseñadas para ser invocables desde tests (sin depender exclusivamente de Next.js en producción).

**Restricciones**:

- Las pruebas de integración son más lentas que las unitarias (requieren BD real, autenticación, etc.).
- Requieren un entorno de pruebas aislado (BD separada de desarrollo/producción).
- No se pueden ejecutar en paralelo todas las pruebas si comparten la misma BD (requiere transacciones o BD por suite).
- Algunos flujos dependen de Next.js en servidor real (para `revalidatePath`) — se usa `next dev` en modo test o se mockea parcialmente.

### 2.5. Partes interesadas

| Rol | Responsabilidades |
| --- | --- |
| Test Lead | Liderazgo, coordinación, gestión de riesgos, aprobación de entregables. |
| Test Analyst | Diseño de flujos de integración, identificación de puntos de integración críticos, reporte de defectos. |
| Test Architect | Definición de estrategia de integración, entorno de BD efímera, herramientas, estándares. |
| Test Design / Automation | Implementación de pruebas de integración (Jest/Vitest + BD real + RTL), fixtures, limpieza de datos. |

---

## 3. Comunicación de las pruebas

**Objetivo:** informar sobre el avance de las pruebas de integración, defectos encontrados (especialmente aquellos que no aparecían en unitarias por mocking), y regresión.

| Punto de comunicación | Propósito | Frecuencia | Medios | Responsable |
| --- | --- | --- | --- | --- |
| Reunión de inicio | Establecer estrategia de integración | Una vez | Videollamada | Test Lead |
| Stand-up de estado | Avance, bloqueos con BD real | Diario | Chat | Test Analyst |
| Reporte de defectos | Defectos de integración | Diario | GitHub Issues | Test Analyst |
| Revisión semanal | Cobertura de flujos, fallos | Semanal | Videollamada | Test Lead |
| Informe final | Resultados y recomendaciones | Fin | Repositorio | Test Lead |

---

## 4. Registro de riesgos

| N° | Riesgo | Prob. | Impacto | Severidad | Plan de mitigación |
| --- | --- | --- | --- | --- | --- |
| 1 | La BD real revela problemas de rendimiento o concurrencia que no salían con mocks | 4 | 5 | 20 | Usar BD efímera por test; medir tiempo de respuesta; optimizar consultas. |
| 2 | Las pruebas de integración son lentas y desincentivan su ejecución frecuente | 4 | 3 | 12 | Ejecutar en CI pero permitir suite rápida en local; usar transacciones para limpieza. |
| 3 | Las Server Actions funcionan aisladas pero fallan al integrarse con la UI real (revalidación, redirección) | 3 | 5 | 15 | Incluir pruebas de integración UI + Server Action con RTL y backend real. |
| 4 | Los datos de prueba contaminan la BD si no se limpian correctamente | 4 | 4 | 16 | Usar `prisma.$transaction` con rollback automático o BD temporal por suite. |
| 5 | Fallos en claves foráneas o restricciones de BD no visibles en unitarias | 3 | 5 | 15 | Diseñar casos que violen integridad referencial a propósito. |
| 6 | La auditoría falla en casos reales de edición simultánea (concurrencia) | 2 | 5 | 10 | Pruebas con actualizaciones concurrentes controladas. |
| 7 | El borrado lógico no se respeta en todas las consultas reales | 3 | 4 | 12 | Consultas de integración que verifican exclusión de `deletedAt` en joins. |
| 8 | La conversión de lead no es atómica (falla a medias) | 3 | 5 | 15 | Prueba de transacción: forzar error y verificar rollback. |

---

## 5. Estrategia de prueba

### 5.1. Subprocesos de prueba

**Integración Server Action + Base de datos real**:
- Crear cuenta → verificar en BD.
- Crear lead con email duplicado → manejo de error de unicidad.
- Actualizar oportunidad → verificar auditoría (tabla `AuditLog`).
- Borrar contacto (soft) → verificar `deletedAt` no nulo.

**Integración UI + Server Action** (RTL + backend real):
- Formulario de nueva oportunidad → submit → redirección a lista → verificar BD.
- Tabla de cuentas con paginación → carga real desde BD.
- ActivitiesSection → crear actividad real → verificar que aparece en el feed.

**Integración entre módulos CRM**:
- Crear oportunidad vinculada a cuenta existente → validar FK.
- Convertir lead → verificar que se crean Contact, Opportunity, Account y se relacionan.
- Contrato con fechas inválidas (inicio > fin) → rechazo por BD.

**Integración de auditoría completa**:
- Modificar cuenta → verificar `AuditLog` con before/after reales.
- Borrado lógico → verificar que no aparece en listado pero sí en auditoría.

**Integración de control de acceso real**:
- Usuario A intenta editar cuenta de usuario B → denegado (sesión real).
- Admin edita cualquier cuenta → permitido.

### 5.2. Entregables de prueba

- **Plan de pruebas de integración** (este documento).
- **Casos de integración**: paso a paso con precondiciones de BD, entrada, aserciones sobre BD y respuestas.
- **Suite de integración** (carpeta `tests/integration/`) ejecutable con BD real.
- **Reporte de defectos de integración** (issues en GitHub, etiqueta `integration`).
- **Reporte de cobertura de integración** (qué flujos se cubren, no confundir con cobertura de código unitaria).
- **Matriz de trazabilidad** unitarias → integración.
- **Informe final** con hallazgos y brechas.

### 5.3. Técnicas de diseño de prueba

- **Integración ascendente (bottom-up):** desde Server Action + BD hasta UI + Server Action.
- **Pruebas de transacciones:** forzar fallos para verificar atomicidad.
- **Pruebas de integridad referencial:** eliminar padre con hijos → violación de FK.
- **Pruebas de límites reales de BD** (tamaño de campos, unicidad, check constraints).
- **Tablas de decisión** para reglas de negocio que involucran múltiples tablas.
- **Análisis de flujo de datos** entre módulos.

### 5.4. Criterios de finalización

Las pruebas de integración se consideran finalizadas cuando:

- Se ejecutó el **100 % de los flujos de integración críticos** (CRUD completo de cada entidad, conversión de lead, auditoría, soft delete).
- **Cobertura de integraciones** ≥ 90 % de las interacciones entre módulos del CRM básico.
- Los defectos de **prioridad alta y crítica** están corregidos y verificados.
- La suite de integración pasa en **CI con BD real en contenedor**.
- El Test Lead aprueba el informe final.

### 5.5. Métricas

- **N.º de flujos de integración** cubiertos / total identificados.
- **Tasa de éxito** de las pruebas de integración.
- **Defectos de integración** encontrados (distintos a los unitarios).
- **Tiempo de ejecución** de la suite de integración.
- **N.º de fallos por violación de FK, unicidad, o restricciones**.
- **Cobertura de integraciones** (no líneas de código, sino rutas de integración).

### 5.6. Requisitos del entorno de pruebas

**5.6.1. Ambiente de pruebas**

| Componente | Detalle |
| --- | --- |
| Base de datos | PostgreSQL 16 en contenedor Docker (efímero por prueba o suite) |
| Backend | Next.js en modo desarrollo (`next dev`) o test (`vitest` con `next/experimental/testing`) |
| Frontend para pruebas | RTL + jsdom, pero conectando a Server Actions reales |
| Autenticación | Usuario real en BD de pruebas (Email OTP mockeado o simplificado) |
| Almacenamiento | Sistema de archivos temporal para logs |

**5.6.2. Herramientas de pruebas**

| Herramienta | Función |
| --- | --- |
| Jest / Vitest | Framework para pruebas de integración |
| React Testing Library | UI + Server Action real |
| Prisma Client | Conexión real a BD de pruebas |
| Docker + docker-compose | Levantar PostgreSQL |
| `prisma db push` / migrations | Sincronizar esquema |
| `@prisma/client` | Consultas de verificación en tests |
| `faker` | Fixtures realistas |

### 5.7. Re-testing y regresión

- **Re-testing:** ejecutar el flujo de integración que falló tras corregir el defecto.
- **Regresión:** ejecutar **toda la suite de integración** en CI tras cada cambio.
- **Estrategia de limpieza:** usar transacciones con rollback o truncar tablas al final de cada suite.

### 5.8. Criterios de suspensión y reanudación

**Suspensión** si:
- La BD de pruebas no responde o el esquema no está sincronizado.
- Más del 30 % de las pruebas de integración fallan por problemas de entorno (no por defectos).
- Hay una pérdida de datos en la BD de pruebas que afecta múltiples tests.

**Reanudación** cuando:
- El entorno esté restaurado y validado con una prueba humo.
- El Test Lead lo apruebe.

---

## 6. Actividades y estimaciones de prueba

- **A1. Definir puntos de integración críticos** (basado en unitarias y arquitectura).
- **A2. Diseñar flujos de integración** (casos, precondiciones de BD, aserciones).
- **A3. Configurar entorno de integración** (Docker + PostgreSQL + Prisma + sesión de pruebas).
- **A4. Implementar pruebas de integración** (Server Action + BD real).
- **A5. Implementar pruebas UI + Server Action real** (RTL).
- **A6. Ejecutar primer ciclo** → reportar defectos de integración.
- **A7. Segundo ciclo** → regresión y verificación de correcciones.
- **A8. Informe final**.

> Estimación: 2–3 semanas (dependiendo de disponibilidad).

---

## 7. Personal

### 7.1. Roles y responsabilidades (RACI)

El mismo equipo **Pseudoxyops perpulchra**:

| Integrante | Rol |
| --- | --- |
| @S-kkipie | Test Lead |
| @ynoacamino | Test Architect |
| @Larcem | Test Analyst |
| @SebasZ03 | Test Analyst |
| @UJKMjuandi | Test Design / Automation |
| @YoelLeon | Test Design / Automation |

Matriz RACI (A1–A8):

| Rol / Actividad | A1 | A2 | A3 | A4 | A5 | A6 | A7 | A8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Test Lead | A | A | I | A | A | A | A | R |
| Test Architect | C | C | R | C | C | C | C | C |
| Test Analyst | C | R | C | R | R | R | R | C |
| Test Design / Automation | R | C | C | C | C | C | C | C |

### 7.2. Necesidades de contratación

No se requiere contratación adicional.

### 7.3. Necesidades de entrenamiento

- Configuración de Docker + PostgreSQL efímero.
- Pruebas de integración con BD real y transacciones.
- RTL + Server Actions reales (no mockeadas).
- Duración: 2 horas.

---

## 8. Cronograma

| Fase | Actividad | Inicio | Fin | Responsable |
| --- | --- | --- | --- | --- |
| 1 | A1. Puntos de integración | Por definir | Por definir | Test Design |
| 2 | A2. Diseño de flujos | Por definir | Por definir | Test Analyst |
| 3 | A3. Entorno integración | Por definir | Por definir | Test Architect |
| 4 | A4. Pruebas Server Action + BD | Por definir | Por definir | Test Analyst |
| 5 | A5. Pruebas UI + Server Action | Por definir | Por definir | Test Analyst |
| 6 | A6. Primer ciclo | Por definir | Por definir | Test Lead |
| 7 | A7. Segundo ciclo | Por definir | Por definir | Test Lead |
| 8 | A8. Informe final | Por definir | Por definir | Test Lead |

---

**Fin del Plan de Pruebas de Integración**