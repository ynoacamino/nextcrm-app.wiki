# Plan de Pruebas de Rendimiento — NextCRM (Módulo CRM)

**Equipo:** Pseudoxyops perpulchra  
**Proyecto:** NextCRM · CRM open-source sobre Next.js 16 / React 19 / TypeScript / Prisma 7 / PostgreSQL  
**Alcance de este documento:** exclusivamente pruebas de rendimiento del CRM básico del fork. Se evalúa el comportamiento del sistema bajo carga, la capacidad de respuesta, la estabilidad y la escalabilidad de los componentes críticos. Quedan fuera las pruebas unitarias, de integración, funcionales manuales y de aceptación (UAT), así como los demás módulos del producto y las funciones avanzadas del CRM.

---

## Tabla de contenidos

- [1. Introducción](#1-introducción)
  - [1.1. Alcance](#11-alcance)
  - [1.2. Referencias](#12-referencias)
  - [1.3. Glosario](#13-glosario)
  - [1.4. Herramientas de pruebas de rendimiento](#14-herramientas-de-pruebas-de-rendimiento)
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
  - [5.5. Métricas de rendimiento](#55-métricas-de-rendimiento)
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
- [9. Anexos](#9-anexos)
  - [Anexo A: Configuración de infraestructura recomendada](#anexo-a-configuración-de-infraestructura-recomendada)
  - [Anexo B: Ejemplo de script k6](#anexo-b-ejemplo-de-script-k6)
  - [Anexo C: Umbrales de aceptación (SLA)](#anexo-c-umbrales-de-aceptación-sla)
  - [Anexo D: Herramientas de monitoreo recomendadas](#anexo-d-herramientas-de-monitoreo-recomendadas)
---

## 1. Introducción

### 1.1. Alcance

Este plan proporciona el marco para planificar, gestionar y ejecutar las pruebas de rendimiento del CRM básico de NextCRM (fork ynoacamino/nextcrm-app). El objetivo es evaluar el comportamiento del sistema bajo diferentes condiciones de carga, identificando cuellos de botella, tiempos de respuesta, uso de recursos y límites de escalabilidad.

Las pruebas se centran en los puntos críticos del CRM básico:

- **Server Actions** (operaciones CRUD de las entidades)
- **Consultas a base de datos** (Prisma + PostgreSQL)
- **Renderizado de componentes** (React Server Components y Client Components)
- **API Routes** (endpoints internos del CRM)
- **Operaciones de búsqueda y filtrado** (tablas de datos)

**Objetivos específicos:**

- Verificar que los tiempos de respuesta cumplan con los SLAs definidos
- Identificar el punto de saturación del sistema
- Evaluar la estabilidad bajo carga sostenida
- Detectar fugas de memoria o recursos
- Validar la escalabilidad horizontal y vertical

### 1.2. Referencias

- ISO/IEC 25010 — Quality in Use / Product Quality
- ISO/IEC 25023 — Measurement of system and software product quality
- Repositorio bajo prueba: https://github.com/ynoacamino/nextcrm-app
- README.md y documentación del fork
- Plan de pruebas unitarias (documento base)
- Configuración de despliegue: Docker, Kubernetes (si aplica)
- Esquema de datos Prisma: prisma/schema.prisma
- Archivos de configuración de entorno: .env.example

### 1.3. Glosario

| Término | Definición |
|---------|------------|
| **Prueba de rendimiento** | Evaluación del sistema para determinar tiempos de respuesta, throughput y utilización de recursos bajo condiciones específicas de carga. |
| **Carga** | Número de usuarios concurrentes o transacciones por segundo que el sistema debe manejar. |
| **Tiempo de respuesta** | Tiempo transcurrido entre el envío de una petición y la recepción de la respuesta. |
| **Throughput** | Número de transacciones procesadas por unidad de tiempo (ej: requests/segundo). |
| **Prueba de carga** | Evaluación del sistema bajo condiciones normales de uso esperadas. |
| **Prueba de estrés** | Evaluación del sistema más allá de los límites normales para identificar el punto de ruptura. |
| **Prueba de pico (Spike)** | Evaluación ante aumentos repentinos y sostenidos de carga. |
| **Prueba de resistencia (Soak)** | Evaluación prolongada para detectar problemas de memoria, fugas y degradación progresiva. |
| **Escalabilidad** | Capacidad del sistema para mantener el rendimiento al aumentar los recursos. |
| **Métricas de rendimiento** | KPIs como tiempo de respuesta, CPU, memoria, I/O, errores, etc. |
| **SLA** | Service Level Agreement: tiempo de respuesta máximo aceptable (ej: p95 < 500ms). |
| **VU** | Virtual User: usuario simulado en pruebas de rendimiento. |
| **RPS** | Requests Per Second: peticiones por segundo. |
| **K6** | Herramienta open-source para pruebas de rendimiento y carga. |
| **Autenticación** | Proceso de identificación de usuarios; en este contexto se mockea para las pruebas. |
| **PostgreSQL** | Base de datos relacional utilizada en el proyecto. |
| **Prisma** | ORM utilizado para la interacción con la base de datos. |

### 1.4. Herramientas de pruebas de rendimiento

| Herramienta | Función | Justificación |
|-------------|---------|---------------|
| **k6** | Pruebas de carga, estrés y pico | Open-source, integración con CI/CD, scripting en JS, ligera y eficiente. |
| **Artillery** | Pruebas de carga y resistencia | Alternativa para validar resultados. |
| **Lighthouse / PageSpeed Insights** | Rendimiento frontend y Core Web Vitals | Evaluación de la experiencia de usuario en el navegador. |
| **New Relic / DataDog** | Monitoreo de rendimiento en producción (opcional) | Observabilidad avanzada durante pruebas. |
| **pg_stat_statements** | Análisis de consultas PostgreSQL | Identificación de queries lentas. |
| **Prisma Studio / Explain** | Análisis de consultas generadas por Prisma | Optimización de acceso a datos. |

---

## 2. Contexto de las pruebas

### 2.1. Proyecto y subprocesos de prueba

El CRM básico del fork se compone de las siguientes áreas críticas para el rendimiento:

#### Entidades CRM (operaciones CRUD)

| Entidad | Operaciones críticas | Impacto en rendimiento |
|---------|---------------------|----------------------|
| **Cuentas (Accounts)** | Listado, creación, edición, búsqueda | Alto (listados con filtros) |
| **Contactos (Contacts)** | Listado, creación, edición, búsqueda | Alto (listados con filtros) |
| **Leads** | Listado, creación, conversión | Alto (conversión con múltiples operaciones) |
| **Oportunidades (Opportunities)** | Listado, creación, edición, cambio de etapa | Medio-Alto |
| **Contratos (Contracts)** | Listado, creación, validación de fechas | Medio |

#### Capas transversales

| Componente | Operaciones críticas | Impacto en rendimiento |
|------------|---------------------|----------------------|
| **Actividades** | Creación con vínculos múltiples, listado | Alto (múltiples inserciones) |
| **Auditoría (diffObjects)** | Registro de cambios en cada operación | Medio (overhead por operación) |
| **Tablas de datos** | Ordenación, filtrado, paginación | Alto (consultas complejas) |
| **Control de acceso** | Validación de permisos por operación | Medio (chequeos por request) |

### 2.2. Elementos de prueba

Las pruebas de rendimiento se ejecutarán sobre:

1. **Server Actions (operaciones críticas):**
   - `createAccount`, `updateAccount`, `deleteAccount`
   - `createContact`, `updateContact`, `deleteContact`
   - `createLead`, `updateLead`, `convertLead`
   - `createOpportunity`, `updateOpportunity`
   - `createContract`, `updateContract`
   - `createActivity` (con vínculos)

2. **API Routes internas:**
   - `/api/accounts` (GET, POST, PUT, DELETE)
   - `/api/contacts` (GET, POST, PUT, DELETE)
   - `/api/leads` (GET, POST, PUT, DELETE)
   - `/api/opportunities` (GET, POST, PUT, DELETE)
   - `/api/contracts` (GET, POST, PUT, DELETE)
   - `/api/activities` (GET, POST)

3. **Consultas de listado/paginación:**
   - Listado de cuentas con filtros
   - Listado de contactos con filtros y ordenación
   - Listado de oportunidades con filtros por etapa
   - Búsqueda de leads por nombre/email

4. **Renderizado de páginas:**
   - Página de dashboard con resúmenes
   - Página de listado de cuentas
   - Página de detalle de entidad

### 2.3. Alcance de la prueba

**Incluido en el alcance:**

-  Pruebas de carga de las Server Actions del CRM
-  Pruebas de estrés de las API Routes principales
-  Pruebas de pico (spike) sobre operaciones de listado
-  Pruebas de resistencia (soak) sobre operaciones CRUD
-  Análisis de tiempos de respuesta (p50, p95, p99)
-  Análisis de throughput (RPS máximo)
-  Monitoreo de recursos (CPU, memoria, conexiones DB)
-  Identificación de consultas lentas en PostgreSQL
-  Evaluación de paginación y filtros en tablas de datos
-  Pruebas de escalabilidad (aumento de recursos)

**Excluido del alcance:**

-  Pruebas unitarias (cubiertas en plan específico)
-  Pruebas de integración con servicios externos (email, OTP)
-  Pruebas de seguridad (pentesting)
-  Pruebas de usabilidad y accesibilidad
-  Funciones avanzadas: pgvector/embeddings, búsqueda semántica, IA (E2B)
-  Módulos fuera del CRM: Proyectos, Facturación, Documentos
-  Pruebas en entornos de producción (se realizan en entorno de staging/QA)
-  Pruebas de red/banda ancha (se simula en entorno controlado)

### 2.4. Suposiciones y restricciones

**Suposiciones:**

- Se dispone de un entorno de staging/QA replicado del entorno de producción
- La base de datos PostgreSQL tiene datos de prueba representativos (volumen similar a producción)
- El sistema está desplegado con configuración similar a producción
- Las pruebas se ejecutan en horario sin interferencia de otros equipos
- Los mocks de autenticación permiten simular diferentes tipos de usuarios

**Restricciones:**

- Las pruebas se ejecutan en entorno de staging, no en producción
- El volumen de datos de prueba debe ser representativo (mínimo 10,000 registros por tabla)
- Los resultados pueden variar según la infraestructura disponible
- Se requiere acceso a herramientas de monitoreo (Prometheus/Grafana o similar)
- Las pruebas de resistencia (soak) requieren tiempo continuo de ejecución (mínimo 4-8 horas)
- La red interna puede afectar los tiempos de respuesta (se debe considerar latencia de red)

### 2.5. Partes interesadas

| Rol | Responsabilidades |
|-----|-------------------|
| **Test Lead** | Liderazgo y coordinación, planificación y supervisión de las pruebas, gestión de riesgos, aprobación de entregables e informe final. |
| **Test Analyst** | Diseño y ejecución de casos de rendimiento, identificación de escenarios críticos, reporte y seguimiento de defectos de rendimiento. |
| **Performance Architect** | Definición de la estrategia de pruebas de rendimiento, umbrales de aceptación, arquitectura de las pruebas y análisis de resultados. |
| **DevOps Engineer** | Configuración del entorno, monitoreo, gestión de infraestructura y análisis de recursos. |
| **Database Administrator (DBA)** | Análisis de consultas, optimización de índices y configuración de PostgreSQL. |

---

## 3. Comunicación de las pruebas

**Objetivo:** asegurar que todo el equipo esté informado del avance de las pruebas de rendimiento, hallazgos críticos y acciones correctivas.

### Protocolo de comunicación

| Punto de comunicación | Propósito | Frecuencia | Medios | Responsable | Audiencia |
|----------------------|-----------|------------|--------|-------------|-----------|
| Reunión de inicio | Establecer objetivos y plan de pruebas | Una vez (inicio) | Videollamada | Test Lead | Todo el equipo |
| Revisión de métricas | Análisis de resultados preliminares | Diario | Dashboard + chat | Performance Architect | Test Lead + DevOps |
| Reporte de hallazgos | Detección de cuellos de botella | A demanda | GitHub Issues + chat | Test Analyst | Test Lead + Equipo dev |
| Revisión de avances | Estado de pruebas y bloqueos | Semanal | Videollamada + repositorio | Test Lead | Todo el equipo |
| Revisión de umbrales | Ajuste de SLAs y objetivos | Periódica | Repositorio + videollamada | Performance Architect | Todo el equipo |
| Informe final | Resultados y recomendaciones | Fin de ciclo | Documento + presentación | Test Lead | Stakeholders |

### Gestión de hallazgos

- Los problemas de rendimiento se registran como issues en GitHub, etiquetados como `performance`, con severidad y prioridad
- Se utiliza un dashboard (Grafana/Kibana) para visualización en tiempo real de métricas
- Se establece un canal de comunicación dedicado para alertas críticas (ej: Slack/Discord)

---

## 4. Registro de riesgos

Se identifican los riesgos del proyecto de pruebas de rendimiento:

| N° | Riesgo | Prob. (1-5) | Impacto (1-5) | Severidad | Plan de mitigación |
|----|--------|-------------|---------------|-----------|-------------------|
| 1 | Entorno de pruebas no replicado a producción | 3 | 5 | 15 | Validar configuración de infraestructura antes de empezar; documentar diferencias |
| 2 | Volumen de datos insuficiente para pruebas realistas | 3 | 5 | 15 | Generar datos sintéticos masivos con fábricas; mínimo 10k registros por tabla |
| 3 | Interferencia con otros equipos en el entorno compartido | 3 | 4 | 12 | Programar pruebas en horarios de baja actividad; reservar entorno exclusivo |
| 4 | Inconsistencia en resultados por variabilidad de red | 3 | 3 | 9 | Ejecutar múltiples iteraciones; usar estadísticas (p95, p99) para reducir ruido |
| 5 | Cuellos de botella no detectados por falta de monitoreo | 2 | 5 | 10 | Configurar monitoreo completo antes de las pruebas; incluir métricas de DB |
| 6 | Pruebas de estrés que afectan disponibilidad del entorno | 3 | 4 | 12 | Ejecutar en entorno aislado; establecer límites de carga gradual |
| 7 | Mocks de autenticación que no reflejan comportamiento real | 3 | 3 | 9 | Simular diferentes roles y permisos; validar overhead de autenticación |
| 8 | Limitaciones de herramientas (k6 no soporta pruebas de UI) | 2 | 3 | 6 | Complementar con Lighthouse para métricas frontend |
| 9 | Fugas de memoria no detectadas en pruebas cortas | 3 | 4 | 12 | Incluir pruebas de resistencia (soak) de mínimo 4 horas |
| 10 | Resultados no accionables por falta de trazabilidad | 3 | 4 | 12 | Implementar tracing (OpenTelemetry) para correlacionar métricas |
| 11 | Costo de infraestructura para pruebas a gran escala | 3 | 3 | 9 | Optimizar recursos: usar instancias spot, escalado automático |
| 12 | Cambios en código durante ejecución de pruebas largas | 4 | 3 | 12 | Congelar código en rama estable durante ejecución de soak tests |

---

## 5. Estrategia de prueba

### 5.1. Subprocesos de prueba

#### 5.1.1. Pruebas de Carga (Load Testing)

**Objetivo:** verificar que el sistema funciona correctamente bajo condiciones normales de uso.

**Escenarios:**

| ID | Escenario | Usuarios Concurrentes | Duración | Métricas Objetivo |
|----|-----------|----------------------|----------|-------------------|
| LOAD-01 | Listado de cuentas con paginación | 50 VU | 10 min | p95 < 500ms |
| LOAD-02 | Creación de contacto | 20 VU | 10 min | p95 < 800ms |
| LOAD-03 | Conversión de lead | 10 VU | 10 min | p95 < 1.5s |
| LOAD-04 | Dashboard con resúmenes | 30 VU | 10 min | p95 < 1s |
| LOAD-05 | Actividad mixta (CRUD mezclado) | 40 VU | 15 min | p95 < 1s |

#### 5.1.2. Pruebas de Estrés (Stress Testing)

**Objetivo:** identificar el punto de saturación y el comportamiento bajo carga extrema.

**Escenarios:**

| ID | Escenario | Carga Inicial | Carga Máxima | Duración | Métricas Objetivo |
|----|-----------|---------------|--------------|----------|-------------------|
| STRESS-01 | Aumento progresivo de usuarios | 10 VU | 200+ VU | 20 min | Identificar punto de quiebre |
| STRESS-02 | Listado con filtros pesados | 10 VU | 100 VU | 15 min | p95 < 2s hasta saturación |
| STRESS-03 | Creación masiva de actividades | 10 VU | 50 VU | 15 min | Tasa de error < 1% |

#### 5.1.3. Pruebas de Pico (Spike Testing)

**Objetivo:** evaluar la respuesta ante aumentos repentinos de tráfico.

**Escenarios:**

| ID | Escenario | Pico de VU | Duración | Métricas Objetivo |
|----|-----------|------------|----------|-------------------|
| SPIKE-01 | Aumento repentino de 10 → 100 VU en 1 min | 100 VU | 5 min | No debería haber errores 5xx |
| SPIKE-02 | Pico de listados + creaciones | 150 VU | 3 min | Recuperación < 1 min |

#### 5.1.4. Pruebas de Resistencia (Soak Testing)

**Objetivo:** detectar problemas de memoria, fugas y degradación progresiva.

**Escenarios:**

| ID | Escenario | VU | Duración | Métricas Objetivo |
|----|-----------|----|----------|-------------------|
| SOAK-01 | Carga sostenida de 30 VU | 30 VU | 4 horas | Sin degradación > 10% en tiempo respuesta |
| SOAK-02 | Operaciones CRUD constantes | 20 VU | 8 horas | Memoria estable, sin fugas |

#### 5.1.5. Pruebas de Escalabilidad (Scalability Testing)

**Objetivo:** verificar que el sistema escala adecuadamente al aumentar recursos.

**Escenarios:**

| ID | Escenario | Configuración | Métricas Objetivo |
|----|-----------|---------------|-------------------|
| SCALE-01 | Escalado vertical (más CPU/RAM) | 2x, 4x recursos | Rendimiento lineal o mejor |
| SCALE-02 | Escalado horizontal (más réplicas) | 2, 4 réplicas | Distribución de carga equilibrada |

#### 5.1.6. Pruebas de Rendimiento Frontend

**Objetivo:** evaluar la experiencia de usuario desde el navegador.

**Escenarios:**

| ID | Escenario | Herramienta | Métricas Objetivo |
|----|-----------|-------------|-------------------|
| FE-01 | Carga de página de listado | Lighthouse | LCP < 2.5s, FID < 100ms, CLS < 0.1 |
| FE-02 | Interacción con tabla de datos | Lighthouse | TTI < 3s |
| FE-03 | Navegación entre páginas | Performance API | Tiempo de navegación < 200ms |
| FE-04 | Rendimiento con 1000+ filas | RUM (Real User Monitoring) | Scroll suave, sin bloqueos |

### 5.2. Entregables de prueba

| Entregable | Descripción |
|------------|-------------|
| **Plan de pruebas de rendimiento** | Este documento. |
| **Scripts de pruebas (k6/Artillery)** | Código ejecutable para cada escenario de prueba. |
| **Informe de resultados** | Dashboard con métricas, gráficos y análisis. |
| **Informe de cuellos de botella** | Identificación de componentes limitantes. |
| **Recomendaciones de optimización** | Sugerencias de mejora de rendimiento. |
| **Métricas baseline** | Valores de referencia para futuras comparativas. |
| **Matriz de trazabilidad** | Relación entre escenarios y requisitos de rendimiento. |
| **Informe final** | Resumen ejecutivo, hallazgos y conclusiones. |

### 5.3. Técnicas de diseño de prueba

| Técnica | Aplicación |
|---------|------------|
| **Modelado de carga basado en perfiles** | Definir usuarios (VU) y su comportamiento (ratio de operaciones). |
| **Análisis de throughput** | Medir capacidad máxima de operaciones por segundo. |
| **Análisis de colas** | Identificar cuellos de botella en conexiones de DB. |
| **Pruebas incrementales** | Aumentar carga gradualmente para identificar umbrales. |
| **Pruebas A/B de configuración** | Comparar rendimiento con diferentes configuraciones. |
| **Análisis de consultas (EXPLAIN)** | Evaluar eficiencia de consultas SQL generadas por Prisma. |
| **Monitoreo distribuido** | Correlacionar métricas de diferentes capas. |
| **Pruebas de fault injection** | Evaluar comportamiento ante fallos de componentes. |

### 5.4. Criterios de finalización

Las pruebas de rendimiento se consideran finalizadas cuando:

1. Se ejecutaron todos los escenarios de prueba definidos (LOAD, STRESS, SPIKE, SOAK)
2. Se alcanzaron los umbrales de rendimiento definidos:
   - Tiempo de respuesta p95 < 1s para operaciones de lectura
   - Tiempo de respuesta p95 < 1.5s para operaciones de escritura
   - Tasa de éxito > 99.5%
   - Error rate < 0.5% bajo carga normal
   - No hay errores de timeout en peticiones
3. Se identificaron y documentaron todos los cuellos de botella
4. Se generaron recomendaciones de optimización para cada hallazgo
5. El sistema soporta al menos 50 usuarios concurrentes con degradación aceptable
6. No hay fugas de memoria significativas en pruebas de resistencia
7. El informe final fue aprobado por el Test Lead y el Performance Architect

### 5.5. Métricas de rendimiento

#### Métricas de aplicación

| Métrica | Descripción | Umbral Mínimo | Umbral Deseable |
|---------|-------------|---------------|-----------------|
| Tiempo de respuesta (p50) | Mediana de tiempo de respuesta | < 300ms | < 200ms |
| Tiempo de respuesta (p95) | Percentil 95 | < 1.5s | < 1s |
| Tiempo de respuesta (p99) | Percentil 99 | < 2.5s | < 1.5s |
| Throughput | Requests por segundo | > 50 RPS | > 100 RPS |
| Tasa de error | % de peticiones con error | < 1% | < 0.5% |
| Tiempo de carga (TTFB) | Time to First Byte | < 300ms | < 200ms |

#### Métricas de infraestructura

| Métrica | Descripción | Umbral | Herramienta |
|---------|-------------|--------|-------------|
| CPU Usage | Uso de CPU por instancia | < 70% | Prometheus/Node exporter |
| Memory Usage | Uso de memoria RAM | < 80% | Prometheus/Node exporter |
| DB Connections | Conexiones activas a PostgreSQL | < 80% del límite | pg_stat_activity |
| DB Query Time | Tiempo de ejecución de queries | < 100ms | pg_stat_statements |
| Network I/O | Ancho de banda utilizado | < 70% del límite | Grafana/Netdata |

#### Métricas de experiencia de usuario (Frontend)

| Métrica | Descripción | Umbral | Herramienta |
|---------|-------------|--------|-------------|
| LCP | Largest Contentful Paint | < 2.5s | Lighthouse |
| FID | First Input Delay | < 100ms | Lighthouse |
| CLS | Cumulative Layout Shift | < 0.1 | Lighthouse |
| TTI | Time to Interactive | < 3s | Lighthouse |
| FCP | First Contentful Paint | < 1.8s | Lighthouse |

### 5.6. Requisitos del entorno de pruebas

#### 5.6.1. Ambiente de pruebas

| Componente | Especificación |
|------------|----------------|
| **Servidor Web (Next.js)** | 2-4 vCPUs, 4-8GB RAM (replicado a producción) |
| **Base de Datos (PostgreSQL)** | 2-4 vCPUs, 8-16GB RAM, SSD storage |
| **Red** | Red interna con latencia < 1ms (mínimo 100 Mbps) |
| **Volumen de datos** | Mínimo 10,000 registros por tabla (Accounts, Contacts, Leads, Opportunities, Contracts) |
| **Datos relacionados** | Actividades: 50,000+; Auditoría: 100,000+ |
| **Sistema operativo** | Linux (Ubuntu 20.04 o superior) |
| **Node.js** | Versión definida en package.json (LTS) |
| **PostgreSQL** | Versión 14 o superior |
| **Entorno de ejecución de pruebas** | Máquina independiente o pods de k6 en Kubernetes |

**Configuración especial:**
- Las pruebas de estrés pueden requerir ajustes de límites de sistema (ulimit, conexiones)
- PostgreSQL debe configurarse con max_connections adecuado (mínimo 200)
- Se debe habilitar logging de consultas lentas (slow_query_log)

#### 5.6.2. Herramientas de pruebas

| Herramienta | Función | Versión/Configuración |
|-------------|---------|----------------------|
| **k6** | Pruebas de carga, estrés y pico | v0.43+ (open-source) |
| **Artillery** | Pruebas de resistencia (alternativa) | v2.0+ |
| **Grafana + Prometheus** | Monitoreo y visualización de métricas | Última versión |
| **Lighthouse (CLI)** | Análisis de rendimiento frontend | v11.0+ |
| **pg_stat_statements** | Análisis de consultas PostgreSQL | Extension habilitada |
| **Prisma Studio** | Exploración de datos y análisis de queries | v5.0+ |
| **New Relic (opcional)** | Monitoreo avanzado en producción | - |
| **Apache JMeter** | Plan B para pruebas complejas | v5.6+ |
| **Docker Compose** | Orquestación del entorno de pruebas | v2.0+ |

### 5.7. Re-testing y regresión

**Estrategia de re-testing:**
- Re-ejecutar escenarios que fallaron después de aplicar optimizaciones
- Verificar que las correcciones no degradan otras métricas

**Estrategia de regresión de rendimiento:**
- Mantener un **baseline de rendimiento** actualizado
- Ejecutar pruebas de humo de rendimiento en cada release candidate
- Comparar métricas con baseline para detectar degradaciones
- Establecer umbrales de alerta para regresiones (>10% de degradación)

**Frecuencia de pruebas de regresión:**
- En cada release mayor: pruebas de carga y estrés completas
- En cada release menor: pruebas de carga rápidas (10 min)
- En hotfixes críticos: pruebas de humo de rendimiento

### 5.8. Criterios de suspensión y reanudación

#### 5.8.1. Criterios de suspensión

Las pruebas se suspenden temporalmente si:

1. **Fallas críticas de infraestructura**: caída del entorno de pruebas, base de datos inaccesible
2. **Fugas de memoria en el sistema bajo prueba**: si la memoria no se estabiliza, se suspende para evitar daños
3. **Problemas de seguridad**: si se detectan vulnerabilidades que ponen en riesgo el entorno
4. **Cambios no planificados en el código**: si se actualiza la aplicación durante la prueba de resistencia
5. **Errores en las herramientas**: si k6 o las herramientas de monitoreo fallan
6. **Condiciones externas**: si la red u otros servicios externos afectan los resultados

**Procedimiento:** el Test Lead documenta la suspensión, notifica al equipo y coordina la resolución.

#### 5.8.2. Criterios de reanudación

Las pruebas se reanudan cuando:

1. La infraestructura ha sido restaurada y validada
2. Los problemas de memoria han sido corregidos
3. El código ha sido estabilizado (se congela la rama de pruebas)
4. Las herramientas están operativas y verificadas
5. El Performance Architect aprueba la reanudación

---

## 6. Actividades y estimaciones de prueba

| ID | Actividad | Descripción | Duración Estimada (días) | Responsable |
|----|-----------|-------------|--------------------------|-------------|
| **P1** | Planificación y diseño | Definición de escenarios, métricas y objetivos | 2 | Test Lead + Performance Architect |
| **P2** | Configuración del entorno | Despliegue de entorno de staging, monitoreo, herramientas | 2 | DevOps + DBA |
| **P3** | Generación de datos de prueba | Creación de datos sintéticos masivos (10k+ registros) | 1 | Test Analyst |
| **P4** | Desarrollo de scripts | Implementación de scripts en k6 para cada escenario | 3 | Test Analyst |
| **P5** | Pruebas de carga (LOAD) | Ejecución de escenarios de carga y validación | 1 | Test Analyst + DevOps |
| **P6** | Pruebas de estrés (STRESS) | Ejecución de escenarios de estrés y análisis | 1.5 | Test Analyst + Performance Architect |
| **P7** | Pruebas de pico (SPIKE) | Ejecución de escenarios de pico | 0.5 | Test Analyst |
| **P8** | Pruebas de resistencia (SOAK) | Ejecución prolongada (4-8 horas) | 2 | Test Analyst + DevOps |
| **P9** | Pruebas frontend | Lighthouse y análisis de experiencia de usuario | 1 | Test Analyst |
| **P10** | Análisis de resultados | Identificación de cuellos de botella, análisis de DB | 2 | Performance Architect + DBA |
| **P11** | Optimización iterativa | Aplicar optimizaciones y re-testing | 3 | Equipo de desarrollo |
| **P12** | Informe final | Documentación de hallazgos y recomendaciones | 1.5 | Test Lead |
| **P13** | Presentación de resultados | Revisión con stakeholders | 0.5 | Test Lead |

**Estimación total:** 21 días hábiles (aproximadamente 4 semanas)

---

## 7. Personal

### 7.1. Roles y responsabilidades (RACI)

| Integrante | Rol en las pruebas de rendimiento |
|------------|-----------------------------------|
| @S-kkipie | Test Lead |
| @ynoacamino | Performance Architect |
| @Larcem | Test Analyst (scripts y ejecución) |
| @SebasZ03 | Test Analyst (scripts y ejecución) |
| @UJKMjuandi | Test Design / Automation (frontend) |
| @YoelLeon | DevOps / Infraestructura |

### Matriz RACI

| Rol / Actividad | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | P9 | P10 | P11 | P12 | P13 |
|-----------------|----|----|----|----|----|----|----|----|----|-----|-----|-----|-----|
| **Test Lead** (@S-kkipie) | A | A | I | I | A | A | A | A | A | A | A | R | R |
| **Performance Architect** (@ynoacamino) | R | C | C | C | C | R | R | R | C | R | C | C | C |
| **Test Analyst** (@Larcem, @SebasZ03) | C | C | R | R | R | R | R | R | C | C | C | C | I |
| **Test Design/Automation** (@UJKMjuandi) | C | C | C | C | C | C | C | C | R | C | C | C | C |
| **DevOps/Infra** (@YoelLeon) | C | R | C | C | C | C | C | R | C | C | C | C | C |

**R = Responsable, A = Aprobador, C = Consultado, I = Informado**

### 7.2. Necesidades de contratación

El equipo actual cuenta con los perfiles necesarios para ejecutar el plan de pruebas de rendimiento. No se requiere contratación adicional.

### 7.3. Necesidades de entrenamiento

| Tema | Duración | Audiencia | Proveedor |
|------|----------|-----------|-----------|
| **k6 avanzado** (scripts, métricas, integración CI) | 3 horas | Test Analysts | Performance Architect |
| **Monitoreo con Prometheus/Grafana** | 2 horas | DevOps + Test Analysts | DevOps Lead |
| **Análisis de consultas PostgreSQL** (EXPLAIN, pg_stat_statements) | 2 horas | Test Analysts + Devs | DBA |
| **Pruebas de rendimiento con Lighthouse** | 1 hora | Test Design/Automation | Test Lead |

---

## 8. Cronograma

| Fase | Actividad | Inicio | Fin | Responsable |
|------|-----------|--------|-----|-------------|
| **Fase 1: Preparación** | P1. Planificación y diseño | 04/06/26 | 05/06/26 | Test Lead |
| | P2. Configuración del entorno | 05/06/26 | 06/06/26 | DevOps |
| | P3. Generación de datos | 06/06/26 | 06/06/26 | Test Analyst |
| | P4. Desarrollo de scripts | 06/06/26 | 08/06/26 | Test Analyst |
| **Fase 2: Ejecución** | P5. Pruebas de carga | 08/06/26 | 09/06/26 | Test Analyst |
| | P6. Pruebas de estrés | 09/06/26 | 10/06/26 | Performance Architect |
| | P7. Pruebas de pico | 10/06/26 | 10/06/26 | Test Analyst |
| | P8. Pruebas de resistencia | 10/06/26 | 11/06/26 | Test Analyst + DevOps |
| | P9. Pruebas frontend | 11/06/26 | 11/06/26 | Test Design/Automation |
| **Fase 3: Análisis** | P10. Análisis de resultados | 11/06/26 | 12/06/26 | Performance Architect + DBA |
| **Fase 4: Optimización** | P11. Optimización iterativa | 12/06/26 | 14/06/26 | Equipo de desarrollo |
| **Fase 5: Cierre** | P12. Informe final | 14/06/26 | 15/06/26 | Test Lead |
| | P13. Presentación de resultados | 15/06/26 | 15/06/26 | Test Lead |

**Nota:** Las fechas son estimadas y pueden ajustarse según la disponibilidad del equipo y la complejidad de los hallazgos.

---

## 9. Anexos

### Anexo A: Configuración de infraestructura recomendada

**Para pruebas de carga (50-100 VU):**
- 2 instancias de Next.js (2 vCPU, 4GB RAM cada una)
- 1 instancia de PostgreSQL (4 vCPU, 8GB RAM)
- Load balancer (NGINX o equivalente)

**Para pruebas de estrés (100-200+ VU):**
- 4 instancias de Next.js (4 vCPU, 8GB RAM cada una)
- 2 instancias de PostgreSQL en réplica (4 vCPU, 16GB RAM cada una)
- Load balancer con health checks

### Anexo B: Ejemplo de script k6

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

// Configuración de la prueba
export const options = {
  stages: [
    { duration: '2m', target: 20 },  // Ramp-up
    { duration: '5m', target: 20 },  // Carga estable
    { duration: '2m', target: 50 },  // Ramp-up a pico
    { duration: '5m', target: 50 },  // Pico
    { duration: '2m', target: 0 },   // Ramp-down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95% de peticiones < 500ms
    http_req_failed: ['rate<0.01'],   // < 1% de errores
  },
};

// Datos de prueba
const authToken = 'mock-token';
const baseUrl = 'http://nextcrm-staging.local';

export default function () {
  // Listar cuentas
  const res = http.get(`${baseUrl}/api/accounts?page=1&limit=20`, {
    headers: { Authorization: `Bearer ${authToken}` },
  });

  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });

  // Crear contacto
  const payload = JSON.stringify({
    name: `Test Contact ${Date.now()}`,
    email: `test${Date.now()}@example.com`,
    accountId: 'mock-account-id',
  });

  const createRes = http.post(`${baseUrl}/api/contacts`, payload, {
    headers: {
      Authorization: `Bearer ${authToken}`,
      'Content-Type': 'application/json',
    },
  });

  check(createRes, {
    'create status is 201': (r) => r.status === 201,
  });

  sleep(1);
}

javascript```

## Anexo C: Umbrales de aceptación (SLA)

| Operación | Tiempo de respuesta (p95) | Tasa de éxito | Throughput mínimo |
|-----------|---------------------------|---------------|-------------------|
| Listado de entidades | < 1s | 99.5% | 50 RPS |
| Creación/Edición | < 1.5s | 99.5% | 20 RPS |
| Eliminación (soft delete) | < 1s | 99.9% | 30 RPS |
| Conversión de Lead | < 2s | 99% | 10 RPS |
| Dashboard | < 1s | 99% | 15 RPS |
| Búsqueda/Filtrado | < 1.5s | 99% | 25 RPS |

---

## Anexo D: Herramientas de monitoreo recomendadas

| Herramienta | Componente monitoreado | Dashboard recomendado |
|-------------|----------------------|----------------------|
| Prometheus | Métricas del sistema (CPU, memoria, red) | Node Exporter |
| Grafana | Visualización de métricas | Kubernetes/Node/Monitoring |
| pg_stat_statements | Consultas PostgreSQL | Query performance |
| Next.js Built-in Metrics | Tiempos de renderizado | /api/metrics |
| New Relic APM | Tracing distribuido | APM Dashboard |
| Lighthouse CI | Métricas frontend | CI/CD report |

---

## Aprobación

| Rol | Nombre | Firma | Fecha |
|-----|--------|-------|-------|
| Test Lead | @S-kkipie | | |
| Performance Architect | @ynoacamino | | |
| Project Manager | | | |

---

**Versión:** 1.0  
**Fecha de última actualización:** 03/06/2026  
**Próxima revisión:** Según avance del proyecto