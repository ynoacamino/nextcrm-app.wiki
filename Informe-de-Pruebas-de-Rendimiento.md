# Informe de Pruebas de Rendimiento — NextCRM

> **Equipo:** Pseudoxyops perpulchra
> **Proyecto:** NextCRM · CRM open-source sobre Next.js 16 / React 19 / TypeScript / Prisma 7 / PostgreSQL
> **Herramientas:** k6 (`≥ 0.43`) · Prometheus · Grafana
> **Diseño de pruebas:** [Diseño de Casos de Prueba de Rendimiento](https://github.com/ynoacamino/nextcrm-app/wiki/Dise%C3%B1o-de-Casos-de-Prueba-de-Rendimiento)
> **Plan de pruebas:** [Plan de Pruebas de Rendimiento](https://github.com/ynoacamino/nextcrm-app/wiki/Plan-de-Pruebas-de-Rendimiento)

---

## Tabla de contenidos

- [1. Introducción](#1-introducción)
  - [1.1 Propósito del documento](#11-propósito-del-documento)
  - [1.2 Objetivos](#12-objetivos)
  - [1.3 Alcance](#13-alcance)
  - [1.4 Limitaciones](#14-limitaciones)
- [2. Referencias](#2-referencias)
- [3. Configuración del entorno](#3-configuración-del-entorno)
  - [3.1 Entorno técnico](#31-entorno-técnico)
  - [3.2 Stack de pruebas](#32-stack-de-pruebas)
  - [3.3 Volumen de datos de prueba](#33-volumen-de-datos-de-prueba)
  - [3.4 Autenticación](#34-autenticación)
  - [3.5 Invocación de Server Actions](#35-invocación-de-server-actions)
- [4. Estrategia de pruebas](#4-estrategia-de-pruebas)
  - [4.1 Enfoque incremental](#41-enfoque-incremental)
  - [4.2 Criterios de aceptación](#42-criterios-de-aceptación)
  - [4.3 Métricas recolectadas](#43-métricas-recolectadas)
- [5. Ejecución y resultados](#5-ejecución-y-resultados)
  - [5.1 Resumen general](#51-resumen-general)
  - [5.2 accounts-crud.load — Carga de operaciones CRUD](#52-accounts-crudload--carga-de-operaciones-crud)
  - [5.3 accounts-list.load — Carga de listado de cuentas](#53-accounts-listload--carga-de-listado-de-cuentas)
  - [5.4 accounts-list.stress — Estrés de listado de cuentas](#54-accounts-liststress--estrés-de-listado-de-cuentas)
  - [5.5 accounts-list.spike — Pico de tráfico en listado](#55-accounts-listspike--pico-de-tráfico-en-listado)
  - [5.6 accounts-list.soak — Resistencia de listado de cuentas](#56-accounts-listsoak--resistencia-de-listado-de-cuentas)
- [6. Análisis comparativo entre escenarios](#6-análisis-comparativo-entre-escenarios)
- [7. Uso de recursos del servidor](#7-uso-de-recursos-del-servidor)
  - [7.1 accounts-list.load](#71-accounts-listload)
  - [7.2 accounts-list.stress](#72-accounts-liststress)
  - [7.3 accounts-list.spike](#73-accounts-listspike)
  - [7.4 accounts-list.soak](#74-accounts-listsoak)
  - [7.5 Consolidado](#75-consolidado)
- [8. Cumplimiento de umbrales](#8-cumplimiento-de-umbrales)
- [9. Análisis de cuellos de botella](#9-análisis-de-cuellos-de-botella)
- [10. Conclusiones](#10-conclusiones)
- [11. Recomendaciones](#11-recomendaciones)

---

## 1. Introducción

### 1.1 Propósito del documento

NextCRM es un sistema de gestión de relaciones con el cliente (CRM) desarrollado sobre Next.js 16, React 19, TypeScript, Prisma ORM 7 y PostgreSQL 17. El sistema permite gestionar cuentas, contactos, leads, oportunidades comerciales, contratos, productos, targets, target lists, tareas y actividades de seguimiento, con autenticación basada en Better Auth y motor de auditoría integrado.

El presente informe documenta los resultados de las pruebas de rendimiento ejecutadas sobre el módulo CRM básico, evaluando el comportamiento del sistema bajo diferentes condiciones de carga: carga normal, estrés, picos de tráfico y resistencia prolongada. Las pruebas se centran en las Server Actions del CRM y las consultas de listado con paginación, que constituyen los puntos críticos de rendimiento del sistema.

### 1.2 Objetivos

- Verificar que los tiempos de respuesta de las operaciones CRUD del CRM cumplen con los SLAs definidos.
- Identificar el punto de saturación del sistema bajo carga creciente.
- Evaluar la estabilidad del sistema ante aumentos repentinos de tráfico.
- Detectar fugas de memoria y degradación progresiva en pruebas de larga duración.
- Establecer un baseline de rendimiento para futuras comparativas y detección de regresiones.

### 1.3 Alcance

| Categoría | Componentes evaluados |
| --- | --- |
| **Server Actions** | `createAccount`, `updateAccount`, `deleteAccount`, `getAccounts` |
| **Consultas de listado** | Listado de cuentas con paginación y filtros |
| **Capas transversales** | Auditoría, control de acceso, paginación |

**Escenarios ejecutados:**

| ID | Tipo | Endpoint | VU | Duración |
| --- | --- | --- | :---: | --- |
| accounts-crud.load | LOAD | CRUD mixto | 20 | ~5 min |
| accounts-list.load | LOAD | Listado de cuentas | 50 | ~5 min |
| accounts-list.stress | STRESS | Listado de cuentas | 200 | ~11 min |
| accounts-list.spike | SPIKE | Listado de cuentas | 100 | ~6 min |
| accounts-list.soak | SOAK | Listado de cuentas | 30 | ~2 h |

### 1.4 Limitaciones

Quedan fuera del alcance de este informe:

- Pruebas sobre contactos, leads, oportunidades, contratos, actividades, dashboard y demás entidades del CRM.
- Pruebas de seguridad ofensiva.
- Pruebas de usabilidad y accesibilidad.
- Funcionalidades experimentales: pgvector/embeddings, búsqueda semántica, IA.
- Pruebas en entorno de producción.

---

## 2. Referencias

| Fuente | Descripción |
| --- | --- |
| ISO/IEC 25010 | Quality in Use / Product Quality. |
| ISO/IEC 25023 | Measurement of system and software product quality. |
| Plan de Pruebas de Rendimiento | Documento de gestión con 12 actividades, cronograma y roles RACI. |
| Diseño de Casos de Prueba de Rendimiento | Catálogo de 58 casos, 4 tipos de prueba y matriz de trazabilidad. |
| k6 | Framework open-source para pruebas de rendimiento y carga. |
| Prometheus | Recolección de métricas de infraestructura y aplicación. |
| Grafana | Visualización y análisis de métricas en dashboards. |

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
| k6 | ≥ 0.43.0 | Pruebas de carga, estrés, pico y resistencia |
| Prometheus | Última estable | Recolección de métricas |
| Grafana | Última estable | Visualización de métricas |
| Node.js | ≥ 22.12.0 | Runtime |
| Docker | ≥ 20.10 | Orquestación del entorno |

### 3.2 Stack de pruebas

- k6 como generador de carga y recolector de métricas de aplicación.
- Prometheus para métricas de infraestructura (CPU, memoria, load average).
- Grafana para visualización y dashboards de monitoreo.
- `pg_stat_statements` para análisis de consultas PostgreSQL.

### 3.3 Volumen de datos de prueba

| Entidad | Cantidad |
| --- | --- |
| Usuarios admin | 1 |
| Accounts | 10,000 |
| Contacts | 10,000 |
| Leads | 10,000 |
| Opportunities | 5,000 |
| Contracts | 5,000 |
| Activities | 50,000 |
| Audit Log | 100,000 |

### 3.4 Autenticación

Se utiliza una cookie de sesión fija obtenida mediante el flujo de autenticación estándar. Las pruebas de rendimiento no evalúan el sistema de autenticación.

### 3.5 Invocación de Server Actions

Las Server Actions de Next.js se invocan mediante POST a la URL de la página que las contiene, distinguiéndose por el header `Next-Action` cuyo valor es un hash cifrado. Se fijó la clave de cifrado mediante `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` en el build de staging para estabilizar los hashes entre despliegues. Cada Next-Action ID se capturó una sola vez y se almacena en `action-ids.js` versionado junto a los scripts de k6.

---

## 4. Estrategia de pruebas

### 4.1 Enfoque incremental

| Nivel | Tipo | Descripción | Carga | Duración |
| --- | --- | --- | --- | --- |
| 0 | Baseline | Prueba de humo | 1 VU | 5 min |
| 1 | LOAD | Carga normal esperada | 50 VU lectura, 20 VU escritura | 10-15 min |
| 2 | STRESS | Carga progresiva hasta saturación | 10 → 200+ VU | 15-20 min |
| 3 | SPIKE | Aumentos repentinos | 10 → 100-150 VU | 10-15 min |
| 4 | SOAK | Carga sostenida | 20-30 VU | 4-8 horas |

**Orden de ejecución:** LOAD → STRESS → SPIKE → SOAK

### 4.2 Criterios de aceptación

| Operación | Tipo | p95 | p99 | Error Rate |
| --- | --- | --- | --- | --- |
| Lectura | LOAD | < 500 ms | < 1 s | < 0.5% |
| Escritura | LOAD | < 800 ms | < 1.5 s | < 0.5% |
| Complejas | LOAD | < 1.5 s | < 2.5 s | < 0.5% |
| Lectura | STRESS | < 2 s | < 3 s | < 2% |
| Escritura | STRESS | < 2.5 s | < 4 s | < 2% |
| Complejas | STRESS | < 4 s | < 6 s | < 2% |
| Todas | SPIKE | < 2 s | < 3 s | < 2% |
| Todas | SOAK | < 1 s | < 1.5 s | < 0.5% |

### 4.3 Métricas recolectadas

**Aplicación:**
- Tiempo de respuesta (p50, p90, p95, p99, max)
- Throughput (RPS)
- Tasa de error (%)
- Time to First Byte (TTFB)
- Checks (assertions de k6)

**Infraestructura:**
- CPU Usage (%)
- Memory Usage (RAM)
- Load Average

---

## 5. Ejecución y resultados

### 5.1 Resumen general

| Escenario | Tipo | VU | Duración | Peticiones | RPS | Latencia mediana | p95 | p99 | Max | TTFB p95 | Err% | Umbrales |
| --- | --- | :---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :---: |
| accounts-crud.load | LOAD | 20 | 5m 1s | 5,592 | 18.58 | 55.9 ms | 171 ms | 331 ms | 844 ms | 170 ms | 0.00% | 7/7 |
| accounts-list.load | LOAD | 50 | 5m 12s | 3,819 | 12.23 | 3.71 s | 5.27 s | 5.99 s | 6.72 s | 1.18 s | 0.00% | 2/4 |
| accounts-list.stress | STRESS | 200 | 11m 0s | 8,020 | 12.15 | 12.59 s | 18.43 s | 19.40 s | 21.59 s | 2.13 s | 0.00% | 2/4 |
| accounts-list.spike | SPIKE | 100 | 6m 1s | 3,503 | 9.72 | 6.93 s | 11.49 s | 13.54 s | 14.73 s | 2.18 s | 0.00% | 2/4 |
| accounts-list.soak | SOAK | 30 | 120m 2s | 67,436 | 9.36 | 2.16 s | 3.13 s | 3.77 s | 4.97 s | 941 ms | 0.00% | 2/4 |

| Métrica | Valor global |
| --- | --- |
| Total de escenarios ejecutados | 5 |
| Total de peticiones | 88,370 |
| Total de checks | 176,710 |
| Tasa de checks exitosa | 100.00% |
| Tasa de errores global | 0.00% |

La siguiente tabla consolida todas las métricas extraídas de k6 para los 5 escenarios ejecutados. Los valores de latencia, throughput y checks corresponden a las mediciones directas del framework sin procesamiento adicional.

![Tabla resumen de métricas por escenario](out-perfortmace/tabla-resumen.png)

---

### 5.2 accounts-crud.load — Carga de operaciones CRUD

Escenario de carga normal con operaciones de escritura (creación, edición, eliminación de cuentas) ejecutadas con 20 VU durante 5 minutos.

| Campo | Detalle |
| :--- | :--- |
| **ID** | accounts-crud.load |
| **Tipo** | LOAD (PRLOAD) |
| **VU máximo** | 20 |
| **Duración** | 5 min 1 s |
| **Peticiones totales** | 5,592 |
| **Throughput** | 18.58 req/s |
| **Latencia mediana** | 55.9 ms |
| **Latencia p90** | 128 ms |
| **Latencia p95** | 171 ms |
| **Latencia p99** | 331 ms |
| **Latencia máxima** | 844 ms |
| **TTFB mediana** | 55.3 ms |
| **TTFB p95** | 170 ms |
| **Tasa de error** | 0.00% |
| **Checks** | 100.0% (11,178/11,178) |
| **Umbrales** | 7/7 PASS |

La evolución temporal de la latencia muestra un comportamiento estable durante los 5 minutos de ejecución. Las líneas de p50, p95 y p99 se mantienen planas sin picos ni degradación, lo que indica que 20 VU representan una carga bien dentro de la capacidad del sistema para operaciones de escritura.

![Evolución temporal de latencia y throughput durante accounts-crud.load](out-perfortmace/timeline-accounts-crud.load.png)

La distribución acumulada de latencia (CDF) confirma que el 95% de las peticiones completa en 171 ms y el 99% en 331 ms. La forma de la curva indica una distribución concentrada sin colas largas, consistente con operaciones de escritura simples y eficientes.

![Distribución acumulada de latencia (CDF) para accounts-crud.load](out-perfortmace/cdf-accounts-crud.load.png)

El desglose por Server Action revela que `createAccount`, `updateAccount` y `deleteAccount` presentan latencias comparables, sin que ninguna operación individual domine el perfil de rendimiento del escenario.

![Latencia desglosada por Server Action en accounts-crud.load](out-perfortmace/per-action-accounts-crud.load.png)

**Análisis:**

El escenario de carga CRUD opera dentro de todos los umbrales definidos. La latencia mediana de 55.9 ms y p95 de 171 ms indican que las Server Actions de escritura responden eficientemente con 20 usuarios concurrentes. El TTFB p95 de 170 ms confirma que el tiempo de procesamiento del servidor es el componente dominante, con overhead mínimo de red. No se registraron errores ni degradación durante la ejecución.

---

### 5.3 accounts-list.load — Carga de listado de cuentas

Escenario de carga normal sobre el listado de cuentas con paginación, ejecutado con 50 VU durante 5 minutos.

| Campo | Detalle |
| :--- | :--- |
| **ID** | accounts-list.load |
| **Tipo** | LOAD (PRLOAD) |
| **VU máximo** | 50 |
| **Duración** | 5 min 12 s |
| **Peticiones totales** | 3,819 |
| **Throughput** | 12.23 req/s |
| **Latencia mediana** | 3.71 s |
| **Latencia p90** | 4.80 s |
| **Latencia p95** | 5.27 s |
| **Latencia p99** | 5.99 s |
| **Latencia máxima** | 6.72 s |
| **TTFB mediana** | 488 ms |
| **TTFB p95** | 1.18 s |
| **Tasa de error** | 0.00% |
| **Checks** | 100.0% (7,632/7,632) |
| **Umbrales** | 2/4 FAIL |

**Umbrales fallidos:**

| Umbral | Límite | Obtenido | Estado |
| --- | --- | --- | --- |
| `http_req_duration{op:read} p(95)` | < 500 ms | 5,265 ms | FAIL |
| `http_req_duration{op:read} p(99)` | < 1,000 ms | 5,993 ms | FAIL |
| `http_req_failed{op:read} rate` | < 0.5% | 0% | PASS |
| `checks rate` | > 99% | 100% | PASS |

La evolución temporal muestra que la latencia se estabiliza alrededor de 3.7-5.3 s desde el inicio de la ejecución, sin picos significativos ni tendencia de degradación. El throughput se mantiene constante en ~12 req/s, indicando que el sistema procesa las solicitudes a ritmo fijo sin acumular cola creciente.

![Evolución temporal de latencia y throughput durante accounts-list.load](out-perfortmace/timeline-accounts-list.load.png)

La distribución acumulada muestra una curva con pendiente pronunciada entre 3 y 6 segundos, confirmando que la práctica totalidad de las peticiones cae en ese rango de latencia. No hay colas largas ni valores atípicos significativos.

![Distribución acumulada de latencia (CDF) para accounts-list.load](out-perfortmace/cdf-accounts-list.load.png)

El desglose por Server Action confirma que la latencia proviene de la consulta de listado principal, con TTFB p95 de 1.18 s atribuible al tiempo de procesamiento del Server Component y la consulta Prisma.

![Latencia desglosada por Server Action en accounts-list.load](out-perfortmace/per-action-accounts-list.load.png)

**Análisis:**

El listado de cuentas con 50 VU exhibe latencias significativamente superiores a los umbrales. La latencia mediana de 3.71 s y p95 de 5.27 s superan el umbral de 500 ms por un factor de 10.5x. El TTFB p95 de 1.18 s indica que el tiempo de procesamiento del servidor para resolver el Server Component y ejecutar la consulta Prisma es el cuello de botella principal. El payload de respuesta acumulado alcanza 480 MB en 5 minutos, lo que sugiere que la consulta retorna un volumen excesivo de datos sin paginación server-side efectiva. No se registraron errores, lo que confiere fiabilidad a las mediciones.

---

### 5.4 accounts-list.stress — Estrés de listado de cuentas

Escenario de estrés con carga progresiva de 10 a 200 VU sobre el listado de cuentas durante 11 minutos.

| Campo | Detalle |
| :--- | :--- |
| **ID** | accounts-list.stress |
| **Tipo** | STRESS (PRSTRESS) |
| **VU máximo** | 200 |
| **Duración** | 11 min 0 s |
| **Peticiones totales** | 8,020 |
| **Throughput** | 12.15 req/s |
| **Latencia mediana** | 12.59 s |
| **Latencia p90** | 17.13 s |
| **Latencia p95** | 18.43 s |
| **Latencia p99** | 19.40 s |
| **Latencia máxima** | 21.59 s |
| **TTFB mediana** | 1.20 s |
| **TTFB p95** | 2.13 s |
| **Tasa de error** | 0.00% |
| **Checks** | 100.0% (16,034/16,034) |
| **Umbrales** | 2/4 FAIL |

**Umbrales fallidos:**

| Umbral | Límite | Obtenido | Estado |
| --- | --- | --- | --- |
| `http_req_duration{op:read} p(95)` | < 2,000 ms | 18,425 ms | FAIL |
| `http_req_duration{op:read} p(99)` | < 3,000 ms | 19,404 ms | FAIL |
| `http_req_failed{op:read} rate` | < 2% | 0% | PASS |
| `checks rate` | > 99% | 100% | PASS |

La degradación bajo carga progresiva muestra que la latencia escala linealmente con el número de VU. A medida que la carga aumenta de 10 a 200 VU, la latencia p95 crece de manera proporcional sin punto de quiebre brusco. El sistema nunca colapsa ni genera errores, pero la degradación es continua y predecible.

![Degradación de latencia bajo carga progresiva en accounts-list.stress](out-perfortmace/stress-degradation-accounts-list.stress.png)

La evolución temporal confirma el patrón de degradación lineal. El throughput se mantiene constante en ~12 req/s durante toda la ejecución, independientemente del número de VU activos, lo que evidencia que el sistema alcanzó su capacidad máxima de procesamiento en el primer minuto de la prueba.

![Evolución temporal de latencia y throughput durante accounts-list.stress](out-perfortmace/timeline-accounts-list.stress.png)

La distribución acumulada presenta una curva más extendida que en el escenario LOAD, con el percentil 95 ubicado en 18.43 s. La forma de la curva sugiere una distribución bimodal provocada por la carga progresiva: las primeras peticiones (con pocos VU) tienen baja latencia y las finales (con 200 VU) concentran las latencias más altas.

![Distribución acumulada de latencia (CDF) para accounts-list.stress](out-perfortmace/cdf-accounts-list.stress.png)

El desglose por Server Action muestra que la latencia del listado escala proporcionalmente con la carga, sin que otras operaciones del endpoint contribuyan significativamente al perfil de rendimiento.

![Latencia desglosada por Server Action en accounts-list.stress](out-perfortmace/per-action-accounts-list.stress.png)

**Análisis:**

La latencia escala linealmente con la carga: de 5.27 s p95 a 50 VU (LOAD) hasta 18.43 s p95 a 200 VU (STRESS), un incremento de 3.5x para 4x más VU. El throughput se mantiene estable en ~12 req/s independientemente del número de VU, lo que indica que el sistema alcanzó su capacidad máxima de procesamiento de listados en el escenario LOAD y el estrés solo acumula cola sin mejorar el rendimiento. El sistema no registra errores ni colapsa, pero la degradación de latencia lo hace inaceptable para uso productivo con más de 20-30 VU en listados.

---

### 5.5 accounts-list.spike — Pico de tráfico en listado

Escenario de pico con aumento repentino de 10 a 100 VU en el listado de cuentas durante 6 minutos.

| Campo | Detalle |
| :--- | :--- |
| **ID** | accounts-list.spike |
| **Tipo** | SPIKE (PRSPIKE) |
| **VU máximo** | 100 |
| **Duración** | 6 min 1 s |
| **Peticiones totales** | 3,503 |
| **Throughput** | 9.72 req/s |
| **Latencia mediana** | 6.93 s |
| **Latencia p90** | 10.63 s |
| **Latencia p95** | 11.49 s |
| **Latencia p99** | 13.54 s |
| **Latencia máxima** | 14.73 s |
| **TTFB mediana** | 919 ms |
| **TTFB p95** | 2.18 s |
| **Tasa de error** | 0.00% |
| **Checks** | 100.0% (7,000/7,000) |
| **Umbrales** | 2/4 FAIL |

**Umbrales fallidos:**

| Umbral | Límite | Obtenido | Estado |
| --- | --- | --- | --- |
| `http_req_duration{op:read} p(95)` | < 2,000 ms | 11,492 ms | FAIL |
| `http_req_duration{op:read} p(99)` | < 3,000 ms | 13,538 ms | FAIL |
| `http_req_failed{op:read} rate` | < 2% | 0% | PASS |
| `checks rate` | > 99% | 100% | PASS |

El tiempo de recuperación post-pico indica cuánto tarda el sistema en volver a niveles de latencia aceptables después de un aumento repentino de carga. En este escenario, la latencia no retorna a los valores previos al pico durante el período de observación, lo que sugiere que la cola de solicitudes acumulada mantiene la latencia elevada incluso después de estabilizar los VU.

![Tiempo de recuperación tras pico de tráfico en accounts-list.spike](out-perfortmace/spike-recovery-accounts-list.spike.png)

La evolución temporal muestra el momento exacto del pico: la latencia salta de ~2 s a ~14 s cuando los VU aumentan de 10 a 100, y se estabiliza alrededor de 11-13 s durante el período de pico sostenido. El throughput desciende de ~12 a ~9.7 req/s, evidenciando saturación del endpoint.

![Evolución temporal de latencia y throughput durante accounts-list.spike](out-perfortmace/timeline-accounts-list.spike.png)

La distribución acumulada muestra una curva con dos zonas diferenciadas: una porción de bajas latencias (peticiones iniciales con pocos VU) y una porción de altas latencias (peticiones durante el pico). El percentil 95 se ubica en 11.49 s.

![Distribución acumulada de latencia (CDF) para accounts-list.spike](out-perfortmace/cdf-accounts-list.spike.png)

El desglose por Server Action confirma que la latencia del listado es la responsable del perfil del escenario, con valores que reflejan directamente la carga instantánea de VU.

![Latencia desglosada por Server Action en accounts-list.spike](out-perfortmace/per-action-accounts-list.spike.png)

**Análisis:**

El pico de 100 VU eleva la latencia p95 a 11.49 s. A pesar de la ausencia de errores, el sistema no logra recuperarse a umbrales aceptables durante el período de pico. El throughput desciende a 9.72 req/s frente a los 12.23 req/s del LOAD, lo que indica que la cola de solicitudes saturó los recursos disponibles. La estabilidad del sistema (0% errores) es positiva, pero la latencia inaceptable requiere optimización del endpoint de listado antes de exponerlo a tráfico real con picos.

---

### 5.6 accounts-list.soak — Resistencia de listado de cuentas

Escenario de resistencia con carga sostenida de 30 VU durante 2 horas sobre el listado de cuentas.

| Campo | Detalle |
| :--- | :--- |
| **ID** | accounts-list.soak |
| **Tipo** | SOAK (PRSOAK) |
| **VU máximo** | 30 |
| **Duración** | 120 min 2 s |
| **Peticiones totales** | 67,436 |
| **Throughput** | 9.36 req/s |
| **Latencia mediana** | 2.16 s |
| **Latencia p90** | 2.84 s |
| **Latencia p95** | 3.13 s |
| **Latencia p99** | 3.77 s |
| **Latencia máxima** | 4.97 s |
| **TTFB mediana** | 673 ms |
| **TTFB p95** | 941 ms |
| **Tasa de error** | 0.00% |
| **Checks** | 100.0% (134,866/134,866) |
| **Umbrales** | 2/4 FAIL |

**Umbrales fallidos:**

| Umbral | Límite | Obtenido | Estado |
| --- | --- | --- | --- |
| `http_req_duration{op:read} p(95)` | < 1,000 ms | 3,133 ms | FAIL |
| `http_req_duration{op:read} p(99)` | < 1,500 ms | 3,771 ms | FAIL |
| `http_req_failed{op:read} rate` | < 0.5% | 0% | PASS |
| `checks rate` | > 99% | 100% | PASS |

La evolución temporal a lo largo de 2 horas muestra latencia y throughput estables sin tendencia de degradación. Las líneas de p50, p95 y p99 se mantienen paralelas y planas durante toda la ejecución, lo que indica ausencia de fugas de memoria o acumulación progresiva de recursos.

![Evolución temporal de latencia y throughput durante 2 horas de accounts-list.soak](out-perfortmace/timeline-accounts-list.soak.png)

La distribución acumulada presenta una forma compacta con el percentil 95 en 3.13 s. La curva no muestra variaciones significativas respecto al patrón del escenario LOAD, confirmando que el comportamiento del endpoint es consistente independientemente de la duración de la prueba.

![Distribución acumulada de latencia (CDF) para accounts-list.soak](out-perfortmace/cdf-accounts-list.soak.png)

El desglose por Server Action se mantiene estable durante las 2 horas, sin que ninguna operación individual presente degradación progresiva. El throughput por acción se mantiene constante.

![Latencia desglosada por Server Action durante accounts-list.soak](out-perfortmace/per-action-accounts-list.soak.png)

**Análisis:**

La prueba de resistencia de 2 horas con 30 VU procesa 67,436 peticiones sin errores. La latencia se mantiene relativamente estable a lo largo de la ejecución (mediana ~2.16 s, p95 ~3.13 s), sin degradación progresiva significativa. Esto indica ausencia de fugas de memoria en el proceso Node.js durante el período evaluado. El throughput de 9.36 req/s se mantiene constante, confirmando que el sistema no degrada su capacidad de procesamiento bajo carga sostenida. El umbral de p95 < 1,000 ms no se cumple, pero la estabilidad del sistema es un resultado positivo que indica que el problema es de capacidad del endpoint, no de estabilidad del runtime.

---

## 6. Análisis comparativo entre escenarios

| Métrica | crud.load | list.load | list.stress | list.spike | list.soak |
| --- | --- | --- | --- | --- | --- |
| **Tipo** | LOAD | LOAD | STRESS | SPIKE | SOAK |
| **VU** | 20 | 50 | 200 | 100 | 30 |
| **RPS** | 18.58 | 12.23 | 12.15 | 9.72 | 9.36 |
| **p50** | 55.9 ms | 3.71 s | 12.59 s | 6.93 s | 2.16 s |
| **p95** | 171 ms | 5.27 s | 18.43 s | 11.49 s | 3.13 s |
| **p99** | 331 ms | 5.99 s | 19.40 s | 13.54 s | 3.77 s |
| **TTFB p95** | 170 ms | 1.18 s | 2.13 s | 2.18 s | 941 ms |
| **Err%** | 0% | 0% | 0% | 0% | 0% |
| **Umbrales** | 7/7 | 2/4 | 2/4 | 2/4 | 2/4 |

La comparación de latencia entre los 5 escenarios evidencia la brecha de rendimiento entre operaciones CRUD mixtas y listado de cuentas. El escenario accounts-crud.load opera en el rango de milisegundos, mientras que los 4 escenarios de listado se concentran en el rango de segundos.

![Comparación de distribución de latencia entre los 5 escenarios](out-perfortmace/cmp-latencia.png)

La comparación específica del percentil 95 muestra que accounts-crud.load cumple con el umbral de 500 ms, mientras que los escenarios de listado lo superan entre 6x (SOAK) y 37x (STRESS). Esta diferencia confirma que el cuello de botella se encuentra en la consulta de listado, no en las Server Actions de escritura.

![Comparación del percentil 95 de latencia entre escenarios](out-perfortmace/cmp-p95.png)

El throughput por escenario revela que accounts-crud.load alcanza 18.58 req/s con 20 VU, mientras que los escenarios de listado se estancan en 9-12 req/s sin importar el número de VU. La saturación del endpoint de listado es independiente de la carga aplicada.

![Comparación de throughput (RPS) entre escenarios](out-perfortmace/cmp-rps.png)

La tasa de errores es idéntica (0%) en los 5 escenarios, lo que confirma que la degradación de rendimiento no genera fallos funcionales. El sistema procesa correctamente todas las peticiones, aunque con latencia inaceptable en listados.

![Comparación de tasa de errores entre escenarios](out-perfortmace/cmp-err.png)

La comparación cruzada consolida todas las métricas en una sola visualización, permitiendo identificar correlaciones entre latencia, throughput, errores y carga de VU.

![Comparación cruzada de todas las métricas entre escenarios](out-perfortmace/cross-comparison.png)

**Análisis:**

La diferencia entre operaciones CRUD mixtas (accounts-crud.load) y listado de cuentas (accounts-list.load) es de **30x en p95** (171 ms vs 5,271 ms) con solo 2.5x más VU. Esto confirma que el cuello de botella del sistema no está en las Server Actions de escritura sino en la consulta de listado con paginación. El throughput del listado se estanca en ~12 req/s sin importar si hay 30, 50 o 200 VU, lo que indica saturación del recurso bottleneck. El sistema es estable (0% errores en todos los escenarios) pero no escalable en operaciones de lectura pesada.

---

## 7. Uso de recursos del servidor

### 7.1 accounts-list.load

Durante el escenario de carga con 50 VU, la utilización de CPU se mantuvo en niveles moderados sin alcanzar saturación. La memoria no presentó incrementos significativos, y el load average se mantuvo dentro de los límites esperados para la carga aplicada. Esto confirma que el cuello de botella no se encuentra en los recursos del servidor sino en la capa de aplicación.

![Uso de CPU durante accounts-list.load](ps-grafana/CPU-list-load.png)

![Uso de memoria (RAM) durante accounts-list.load](ps-grafana/RAM-list-load.png)

![Load Average durante accounts-list.load](ps-grafana/LOAD-AVERAGE-list-load.png)

### 7.2 accounts-list.stress

Bajo carga progresiva de hasta 200 VU, la CPU muestra un incremento proporcional pero sin alcanzar el 100%. La memoria se mantiene estable, descartando fugas bajo carga extrema. El load average refleja la acumulación de procesos en cola, consistente con la degradación de latencia observada en k6.

![Uso de CPU durante accounts-list.stress](ps-grafana/CPU-STRESS.png)

![Uso de memoria (RAM) durante accounts-list.stress](ps-grafana/RAM-STRESS.png)

![Load Average durante accounts-list.stress](ps-grafana/LOAD-AVERAGE-STRESS.png)

### 7.3 accounts-list.spike

Durante el pico de 100 VU, la CPU presenta un aumento repentino que se estabiliza durante el período de pico sostenido. La memoria no muestra incrementos correlacionados con el pico. El load average confirma la carga instantánea sobre el sistema.

![Uso de CPU durante accounts-list.spike](ps-grafana/CPU-SPIKE.png)

![Uso de memoria (RAM) durante accounts-list.spike](ps-grafana/RAM-SPIKE.png)

![Load Average durante accounts-list.spike](ps-grafana/LOAD-AVERAGE-SPIKE.png)

### 7.4 accounts-list.soak

Las 2 horas de carga sostenida con 30 VU muestran CPU y memoria estables sin tendencia de incremento progresivo. Este resultado es el más relevante para descartar fugas de memoria: la línea de memoria se mantiene plana durante todo el período de ejecución, confirmando que el proceso Node.js libera correctamente los recursos.

![Uso de CPU durante accounts-list.soak (2 horas)](ps-grafana/CPU-SOAK.png)

![Uso de memoria (RAM) durante accounts-list.soak (2 horas)](ps-grafana/RAM-SOAK.png)

![Load Average durante accounts-list.soak (2 horas)](ps-grafana/LOAD-AVERAGE-SOAK.png)

### 7.5 Consolidado

Las siguientes imágenes consolidan las métricas de infraestructura de los 4 escenarios de listado en una sola vista, permitiendo comparar el comportamiento de CPU, memoria y load average entre LOAD, STRESS, SPIKE y SOAK.

![Consolidado de CPU para los 4 escenarios de listado](ps-grafana/CPU.png)

![Consolidado de memoria (RAM) para los 4 escenarios de listado](ps-grafana/RAM.png)

![Consolidado de Load Average para los 4 escenarios de listado](ps-grafana/LOAD-AVERAGE.png)

**Análisis:**

Las métricas de infraestructura confirman que el servidor no alcanza saturación de CPU ni memoria en ninguno de los escenarios evaluados. El cuello de botella se ubica en la capa de aplicación (consultas Prisma, renderizado de Server Components) y no en los recursos del sistema operativo. La prueba de resistencia de 2 horas no muestra incremento progresivo de memoria, lo que descarta fugas de memoria en el proceso Node.js durante el período evaluado.

---

## 8. Cumplimiento de umbrales

| Escenario | Umbral evaluado | Límite | Obtenido | Estado |
| --- | --- | --- | --- | --- |
| accounts-crud.load | read p95 | < 500 ms | 171 ms | PASS |
| accounts-crud.load | read p99 | < 1,000 ms | 331 ms | PASS |
| accounts-crud.load | write p95 | < 800 ms | 171 ms | PASS |
| accounts-crud.load | write p99 | < 1,500 ms | 331 ms | PASS |
| accounts-crud.load | error rate read | < 0.5% | 0% | PASS |
| accounts-crud.load | error rate write | < 0.5% | 0% | PASS |
| accounts-crud.load | checks | > 99% | 100% | PASS |
| accounts-list.load | read p95 | < 500 ms | 5,265 ms | **FAIL** |
| accounts-list.load | read p99 | < 1,000 ms | 5,993 ms | **FAIL** |
| accounts-list.load | error rate read | < 0.5% | 0% | PASS |
| accounts-list.load | checks | > 99% | 100% | PASS |
| accounts-list.stress | read p95 | < 2,000 ms | 18,425 ms | **FAIL** |
| accounts-list.stress | read p99 | < 3,000 ms | 19,404 ms | **FAIL** |
| accounts-list.stress | error rate read | < 2% | 0% | PASS |
| accounts-list.stress | checks | > 99% | 100% | PASS |
| accounts-list.spike | read p95 | < 2,000 ms | 11,492 ms | **FAIL** |
| accounts-list.spike | read p99 | < 3,000 ms | 13,538 ms | **FAIL** |
| accounts-list.spike | error rate read | < 2% | 0% | PASS |
| accounts-list.spike | checks | > 99% | 100% | PASS |
| accounts-list.soak | read p95 | < 1,000 ms | 3,133 ms | **FAIL** |
| accounts-list.soak | read p99 | < 1,500 ms | 3,771 ms | **FAIL** |
| accounts-list.soak | error rate read | < 0.5% | 0% | PASS |
| accounts-list.soak | checks | > 99% | 100% | PASS |

La tabla de checks resume el estado de cada aserción de k6 por escenario. Los checks incluyen validaciones de HTTP status, ausencia de errores y cumplimiento de umbrales de latencia. Todos los checks de disponibilidad y errores pasan; los fallos se concentran exclusivamente en umbrales de latencia del listado.

![Resumen de estado de checks por escenario](out-perfortmace/tabla-checks.png)

La tabla de umbrales muestra la comparación detallada entre el valor límite definido en el diseño de pruebas y el valor obtenido en la ejecución. Los valores en rojo indican umbrales no cumplidos, evidenciando la magnitud de la brecha entre lo esperado y lo medido.

![Comparación detallada entre umbrales definidos y valores obtenidos](out-perfortmace/tabla-umbrales.png)

**Resumen de cumplimiento:**

| Tipo de prueba | Escenarios | Pass | Fail |
| --- | --- | :---: | :---: |
| LOAD (CRUD) | 1 | 1 | 0 |
| LOAD (List) | 1 | 0 | 1 |
| STRESS | 1 | 0 | 1 |
| SPIKE | 1 | 0 | 1 |
| SOAK | 1 | 0 | 1 |
| **Total** | **5** | **2** | **3** |

El 40% de los escenarios cumple con todos los umbrales. Los fallos se concentran exclusivamente en operaciones de listado de cuentas, donde la latencia p95 supera los límites en todos los tipos de prueba. El 100% de los escenarios opera sin errores y con checks al 100%.

---

## 9. Análisis de cuellos de botella

### 9.1 Identificación

El cuello de botella principal del sistema se encuentra en el endpoint de listado de cuentas con paginación. La evidencia es consistente en los 4 escenarios de listado:

| Indicador | CRUD (baseline) | Listado | Factor |
| --- | --- | --- | ---: |
| p95 latency | 171 ms | 5,265 ms | 30.8x |
| TTFB p95 | 170 ms | 1,180 ms | 6.9x |
| Throughput | 18.58 req/s | 12.23 req/s | 0.66x |
| Payload 5 min | ~4.8 MB | ~480 MB | 100x |

### 9.2 Causas probables

1. **Consulta Prisma sin paginación server-side efectiva**: el payload de 480 MB en 5 minutos indica que la consulta retorna un volumen excesivo de registros por página. Con 10,000 accounts en la base de datos, una consulta sin `take` acotado o con `include` de tablas relacionadas (contacts, watchers, assigned_to_user) genera un result set de alto costo.

2. **Renderizado de Server Components**: el listado se resuelve como Server Component, lo que implica que la consulta Prisma y el renderizado del HTML se ejecutan secuencialmente en el servidor. El TTFB p95 de 1.18 s sugiere que el tiempo de procesamiento del servidor es el componente dominante.

3. **N+1 en relaciones**: si el `include` de Prisma resuelve relaciones (contacts, watchers) como queries adicionales por cada account del listado, el costo se multiplica linealmente con el número de registros.

4. **Ausencia de caché**: no se detecta caché de resultados de listado entre peticiones concurrentes de distintos VU.

### 9.3 Impacto

- Con 50 VU, el sistema procesa solo 12.23 req/s con p95 de 5.27 s.
- Con 200 VU, el throughput no mejora (12.15 req/s) y la latencia escala a 18.43 s.
- El sistema soporta la carga sin errores pero con latencia inaceptable para uso productivo.

---

## 10. Conclusiones

1. Se ejecutaron **5 escenarios de prueba** (LOAD, STRESS, SPIKE, SOAK) con un total de **88,370 peticiones** y **176,710 checks**, todos exitosos.

2. La tasa de errores global es **0.00%** en todos los escenarios, lo que confirma la estabilidad del sistema bajo carga.

3. Las **operaciones CRUD de escritura** (accounts-crud.load) cumplen con todos los umbrales: p95 de 171 ms con 20 VU.

4. El **listado de cuentas** no cumple con los umbrales de latencia en ninguno de los 4 escenarios evaluados. La latencia p95 varía de 3.13 s (SOAK, 30 VU) a 18.43 s (STRESS, 200 VU), superando los límites de 500 ms a 2,000 ms definidos.

5. El **throughput del listado** se estanca en ~12 req/s sin escalar con el aumento de VU, indicando saturación del recurso bottleneck.

6. No se detectaron **fugas de memoria** en la prueba de resistencia de 2 horas. La latencia y el throughput se mantienen estables durante todo el período.

7. El **servidor** no alcanza saturación de CPU ni memoria, confirmando que el cuello de botella está en la capa de aplicación (consultas Prisma, renderizado).

8. De los 58 casos de prueba diseñados, se ejecutaron **5 escenarios** correspondientes a 2 entidades (accounts CRUD y accounts list). Los escenarios sobre contactos, leads, oportunidades, contratos, actividades y dashboard quedan pendientes.

---

## 11. Recomendaciones

1. **Optimizar la consulta de listado de cuentas**: implementar paginación server-side con `skip`/`take` en Prisma, reducir el `include` al mínimo necesario y evaluar la inclusión de índices en las columnas de ordenación.

2. **Reducir el payload de respuesta**: el listado actual transfiere ~480 MB en 5 minutos. Evaluar la implementación de virtual scrolling o paginación por cursor para reducir el volumen de datos transferidos por petición.

3. **Implementar caché de resultados de listado**: considerar caché a nivel de Server Component o stale-while-revalidate para consultas de listado frecuentes.

4. **Ejecutar los escenarios restantes**: diseñar y ejecutar pruebas de rendimiento sobre contactos, leads, oportunidades, contratos, actividades y dashboard para completar la cobertura del catálogo de 58 casos.

5. **Re-ejecutar LOAD con diferentes volúmenes de datos**: evaluar el impacto del volumen de registros (1k, 10k, 50k, 100k accounts) sobre la latencia del listado para determinar la escalabilidad del endpoint.

6. **Establecer baseline**: usar los resultados de accounts-crud.load como referencia para futuras comparativas y detección de regresiones de rendimiento en Server Actions de escritura.

---

## Anexo A. Archivos de evidencia

| Archivo | Descripción |
| --- | --- |
| `tabla-resumen.csv` | Consolidado tabular de todos los escenarios |
| `tabla-resumen.png` | Imagen de la tabla resumen |
| `tabla-checks.png` | Estado de checks por escenario |
| `tabla-umbrales.png` | Comparación umbral vs obtenido |
| `resumen.json` | Datos numéricos completos por escenario |
| `cdf-*.png` | Distribución acumulada de latencia por escenario |
| `timeline-*.png` | Evolución temporal de métricas por escenario |
| `per-action-*.png` | Desglose de métricas por Server Action |
| `cmp-*.png` | Comparación cruzada entre escenarios |
| `spike-recovery-*.png` | Tiempo de recuperación post-pico |
| `stress-degradation-*.png` | Degradación bajo carga progresiva |
| `ps-grafana/*.png` | Métricas de infraestructura (CPU, RAM, Load Average) |

---

**Versión:** 1.1
**Fecha de elaboración:** 09/07/2026
