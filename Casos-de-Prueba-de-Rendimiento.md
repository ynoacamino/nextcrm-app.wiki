# Diseño de Casos de Prueba de Rendimiento — NextCRM (Módulo CRM)

**Equipo:** Pseudoxyops perpulchra  
**Proyecto:** NextCRM · CRM open-source sobre Next.js 16 / React 19 / TypeScript / Prisma 7 / PostgreSQL  
**Alcance de este documento:** definir y detallar los casos de prueba de rendimiento para el CRM básico del fork. Cada caso de prueba especifica los pasos de ejecución, las métricas a monitorear, los criterios de éxito y fallo, y la trazabilidad con los escenarios definidos en el Plan de Pruebas de Rendimiento.

---

## Tabla de contenidos

- [1. Introducción](#1-introducción)
  - [1.1. Alcance](#11-alcance)
  - [1.2. Referencias](#12-referencias)
  - [1.3. Glosario](#13-glosario)
- [2. Convenciones y formato de casos de prueba](#2-convenciones-y-formato-de-casos-de-prueba)
- [3. Casos de prueba de carga (LOAD)](#3-casos-de-prueba-de-carga-load)
  - [CP-REND-LOAD-01: Listado de cuentas con paginación y filtros](#cp-rend-load-01-listado-de-cuentas-con-paginación-y-filtros)
  - [CP-REND-LOAD-02: Creación de contactos](#cp-rend-load-02-creación-de-contactos)
  - [CP-REND-LOAD-03: Conversión de leads a oportunidad](#cp-rend-load-03-conversión-de-leads-a-oportunidad)
  - [CP-REND-LOAD-04: Dashboard con resúmenes](#cp-rend-load-04-dashboard-con-resúmenes)
  - [CP-REND-LOAD-05: Actividad mixta (escenario de usuario real)](#cp-rend-load-05-actividad-mixta-escenario-de-usuario-real)
- [4. Casos de prueba de estrés (STRESS)](#4-casos-de-prueba-de-estrés-stress)
  - [CP-REND-STRESS-01: Aumento progresivo de usuarios hasta el punto de quiebre](#cp-rend-stress-01-aumento-progresivo-de-usuarios-hasta-el-punto-de-quiebre)
  - [CP-REND-STRESS-02: Listado con filtros complejos y pesados](#cp-rend-stress-02-listado-con-filtros-complejos-y-pesados)
- [5. Casos de prueba de pico (SPIKE)](#5-casos-de-prueba-de-pico-spike)
  - [CP-REND-SPIKE-01: Aumento repentino de tráfico en el listado de oportunidades](#cp-rend-spike-01-aumento-repentino-de-tráfico-en-el-listado-de-oportunidades)
  - [CP-REND-SPIKE-02: Pico de operaciones mixtas (lectura y escritura)](#cp-rend-spike-02-pico-de-operaciones-mixtas-lectura-y-escritura)
- [6. Casos de prueba de resistencia (SOAK)](#6-casos-de-prueba-de-resistencia-soak)
  - [CP-REND-SOAK-01: Carga sostenida de operaciones CRUD](#cp-rend-soak-01-carga-sostenida-de-operaciones-crud)
- [7. Casos de prueba de frontend (FRONT)](#7-casos-de-prueba-de-frontend-front)
  - [CP-REND-FRONT-01: Rendimiento de la página de listado de cuentas](#cp-rend-front-01-rendimiento-de-la-página-de-listado-de-cuentas)
- [8. Matriz de trazabilidad](#8-matriz-de-trazabilidad)
- [9. Aprobación](#9-aprobación)

---

## 1. Introducción

### 1.1. Alcance

Este documento detalla los casos de prueba de rendimiento para el módulo CRM de NextCRM. Su propósito es proporcionar una guía paso a paso para la ejecución de las pruebas, asegurando que se cubran todos los escenarios críticos definidos en el Plan de Pruebas de Rendimiento. Cada caso de prueba incluye los pasos de configuración, ejecución, las métricas a monitorear y los criterios de éxito y fallo.

### 1.2. Referencias

- Plan de Pruebas de Rendimiento — NextCRM (v2.0)
- ISO/IEC 25010 — Quality in Use / Product Quality
- ISO/IEC 25023 — Measurement of system and software product quality
- Repositorio bajo prueba: https://github.com/ynoacamino/nextcrm-app
- Documentación de k6: https://k6.io/docs/

### 1.3. Glosario

| Término | Definición |
|---------|------------|
| **CP** | Caso de Prueba (Test Case) |
| **VU** | Virtual User: usuario simulado en pruebas de rendimiento |
| **p95** | Percentil 95: el 95% de las peticiones tienen un tiempo de respuesta menor o igual a este valor |
| **p99** | Percentil 99: el 99% de las peticiones tienen un tiempo de respuesta menor o igual a este valor |
| **RPS** | Requests Per Second: peticiones por segundo |
| **SLA** | Service Level Agreement: acuerdo de nivel de servicio |
| **Think Time** | Tiempo de espera simulado entre acciones de un usuario |
| **Throughput** | Número de transacciones procesadas por unidad de tiempo |

---

## 2. Convenciones y formato de casos de prueba

### 2.1. Identificadores

- **Formato:** `CP-REND-[TIPO]-[NÚMERO]`
- **TIPOS:**
  - `LOAD`: Prueba de Carga
  - `STRESS`: Prueba de Estrés
  - `SPIKE`: Prueba de Pico
  - `SOAK`: Prueba de Resistencia
  - `FRONT`: Prueba de Frontend

### 2.2. Prioridades

| Prioridad | Descripción |
|-----------|-------------|
| **Alta** | Crítico para el cumplimiento de los SLAs; debe ejecutarse en cada ciclo |
| **Media** | Importante pero no bloqueante; se ejecuta en ciclos mayores |
| **Baja** | Complementario; se ejecuta según disponibilidad |

### 2.3. Estados

| Estado | Descripción |
|--------|-------------|
| **Pendiente** | Caso de prueba no ejecutado aún |
| **En Ejecución** | Actualmente en ejecución |
| **Pasada** | Cumple con todos los criterios de éxito |
| **Fallida** | No cumple con uno o más criterios de éxito |
| **Bloqueada** | No se puede ejecutar debido a un problema externo |

### 2.4. Estructura de cada caso de prueba

Cada caso de prueba contendrá los siguientes campos:

- **ID:** Identificador único
- **Prioridad:** Alta / Media / Baja
- **Escenario Asociado:** Referencia al escenario del Plan de Pruebas
- **Descripción:** Breve descripción del objetivo
- **Precondiciones:** Condiciones que deben cumplirse antes de la ejecución
- **Pasos de Ejecución:** Secuencia de acciones a realizar (incluyendo script k6)
- **Métricas a Monitorear:** Lista de métricas clave
- **Criterio de Éxito:** Condiciones que determinan que la prueba ha pasado
- **Criterio de Fallo:** Condiciones que determinan que la prueba ha fallado

---

## 3. Casos de prueba de carga (LOAD)

**Objetivo:** Verificar el rendimiento del sistema bajo las condiciones de carga normal o esperada en producción.

---

### CP-REND-LOAD-01: Listado de cuentas con paginación y filtros

| Campo | Valor |
|-------|-------|
| **ID** | CP-REND-LOAD-01 |
| **Prioridad** | Alta |
| **Escenario Asociado** | LOAD-01 |
| **Descripción** | Simular 50 usuarios concurrentes accediendo al módulo de cuentas, aplicando filtros de búsqueda y navegando por las páginas de resultados. |

**Precondiciones:**
- Base de datos poblada con al menos 10,000 registros de cuentas.
- Usuarios autenticados (mockeados en k6).
- Entorno de staging disponible y estable.

**Pasos de Ejecución (Script k6):**
1. Configurar 50 VU (Usuarios Virtuales).
2. Cada VU realiza un bucle durante 10 minutos:
   a. Navega a la página de listado de cuentas (`/accounts`).
   b. Aplica un filtro de búsqueda por nombre de cuenta (ej: "Tech").
   c. Ordena los resultados por fecha de creación (descendente).
   d. Navega a la siguiente página de resultados (página 2).
   e. Aplica un filtro por "Industria" (ej: "Technology").
   f. Vuelve a la primera página.
3. Configurar un `think time` de 2-5 segundos entre acciones.
4. Ejecutar la prueba y recolectar métricas.

**Métricas a Monitorear:**
- Tiempo de respuesta de la API/Server Action (p50, p95, p99).
- Tiempo de carga de la página (desde la petición hasta el renderizado completo).
- Uso de CPU y Memoria del servidor Next.js.
- Número de consultas a la base de datos y su tiempo de ejecución.
- Throughput (RPS - Requests Per Second).

**Criterio de Éxito:**
- Tiempo de respuesta p95 < 500ms.
- Tasa de error < 0.5%.
- Uso de CPU < 70%.
- No hay errores 5xx o timeouts.

**Criterio de Fallo:**
- Tiempo de respuesta p95 >= 500ms.
- Tasa de error >= 0.5%.
- Se producen errores 5xx o timeouts.
- Uso de CPU >= 70%.

---

### CP-REND-LOAD-02: Creación de contactos

| Campo | Valor |
|-------|-------|
| **ID** | CP-REND-LOAD-02 |
| **Prioridad** | Alta |
| **Escenario Asociado** | LOAD-02 |
| **Descripción** | Simular la creación masiva de nuevos contactos para evaluar la respuesta de las operaciones de escritura. |

**Precondiciones:**
- Datos de prueba para la creación de contactos (nombre, email, cuenta asociada, etc.).
- Existencia de cuentas previamente creadas para asociar los contactos.
- Usuarios autenticados.

**Pasos de Ejecución (Script k6):**
1. Configurar 20 VU.
2. Cada VU ejecuta un bucle durante 10 minutos:
   a. Genera datos únicos para un nuevo contacto (nombre, email, teléfono).
   b. Envía una petición para crear el contacto (`createContact`).
   c. Espera la respuesta y valida que el contacto se haya creado correctamente (código 201/200).
   d. Espera un `think time` de 3-7 segundos antes de la siguiente iteración.
3. Ejecutar la prueba y recolectar métricas.

**Métricas a Monitorear:**
- Tiempo de respuesta de la operación de creación (p50, p95, p99).
- Throughput de operaciones de creación por segundo.
- Uso de CPU/Memoria del servidor Next.js.
- Uso de CPU/Memoria/IO de la base de datos.
- Tasa de error y tipos de errores.

**Criterio de Éxito:**
- Tiempo de respuesta p95 < 800ms.
- Tasa de error < 1%.
- Uso de CPU < 70%.
- Todas las creaciones se completan exitosamente.

**Criterio de Fallo:**
- Tiempo de respuesta p95 >= 800ms.
- Tasa de error >= 1%.
- Se producen errores de timeout o de base de datos (ej. violación de unicidad).

---

### CP-REND-LOAD-03: Conversión de leads a oportunidad

| Campo | Valor |
|-------|-------|
| **ID** | CP-REND-LOAD-03 |
| **Prioridad** | Media |
| **Escenario Asociado** | LOAD-03 |
| **Descripción** | Evaluar el rendimiento de la operación compleja de convertir un lead, que dispara múltiples acciones en cadena (creación de cuenta, contacto y oportunidad). |

**Precondiciones:**
- Existencia de Leads en estado "Calificado" para la conversión.
- Usuarios autenticados con permisos para convertir leads.

**Pasos de Ejecución (Script k6):**
1. Configurar 10 VU.
2. Cada VU ejecuta un bucle durante 10 minutos:
   a. Obtiene un Lead "Calificado" (previamente creado en la carga de datos).
   b. Envía una petición para convertirlo (`convertLead`).
   c. Espera la respuesta y valida que todas las entidades se hayan creado correctamente (Cuenta, Contacto, Oportunidad).
   d. Verifica que el Lead cambie de estado a "Convertido".
   e. Espera un `think time` de 5-10 segundos.
3. Ejecutar la prueba y recolectar métricas.

**Métricas a Monitorear:**
- Tiempo de respuesta de la operación completa de conversión (p95).
- Número de queries a la base de datos y su tiempo total.
- Uso de recursos (CPU, Memoria) durante la operación.
- Tasa de éxito y errores específicos.

**Criterio de Éxito:**
- Tiempo de respuesta p95 < 1.5 segundos.
- Tasa de éxito > 99%.
- Todas las entidades se crean correctamente.

**Criterio de Fallo:**
- Tiempo de respuesta p95 >= 1.5 segundos.
- Tasa de éxito <= 99%.
- Alguna entidad no se crea correctamente (inconsistencia de datos).

---

### CP-REND-LOAD-04: Dashboard con resúmenes

| Campo | Valor |
|-------|-------|
| **ID** | CP-REND-LOAD-04 |
| **Prioridad** | Media |
| **Escenario Asociado** | LOAD-04 |
| **Descripción** | Simular la carga del dashboard principal, el cual agrega información de múltiples entidades (cuentas, oportunidades, actividades). |

**Precondiciones:**
- Suficientes datos en las tablas para generar reportes significativos.
- Usuarios autenticados.

**Pasos de Ejecución (Script k6):**
1. Configurar 30 VU.
2. Cada VU navega a la página del dashboard (`/dashboard`).
3. La página debe cargar completamente, incluyendo todas las llamadas a API para los widgets (ej. número de oportunidades por etapa, últimas actividades, etc.).
4. Cada VU repite la acción cada 30-60 segundos (con think time).
5. Ejecutar la prueba durante 10 minutos.

**Métricas a Monitorear:**
- Tiempo de respuesta para la carga completa de la página.
- Número total de peticiones API para cargar el dashboard.
- Tiempo de agregación de datos por parte del backend.
- Uso de CPU y Memoria durante la generación de reportes.

**Criterio de Éxito:**
- Tiempo de carga de página p95 < 1 segundo.
- Todos los widgets del dashboard se cargan correctamente.
- No hay errores en las peticiones API.

**Criterio de Fallo:**
- Tiempo de carga de página p95 >= 1 segundo.
- Algún widget del dashboard falla o no carga.
- Se producen errores 5xx.

---

### CP-REND-LOAD-05: Actividad mixta (escenario de usuario real)

| Campo | Valor |
|-------|-------|
| **ID** | CP-REND-LOAD-05 |
| **Prioridad** | Alta |
| **Escenario Asociado** | LOAD-05 |
| **Descripción** | Simular un escenario de usuario más realista y variado, combinando diferentes operaciones CRUD para distintos tipos de usuarios. |

**Precondiciones:**
- Datos de prueba iniciales en todas las tablas.
- Usuarios autenticados con diferentes roles.

**Pasos de Ejecución (Script k6):**
1. Configurar 40 VU.
2. Cada VU selecciona aleatoriamente un perfil de comportamiento:
   - **Vendedor (60%):** Ve listados de contactos, crea leads, convierte leads, ve oportunidades.
   - **Administrador (20%):** Gestiona cuentas, crea contratos, revisa el dashboard.
   - **Soporte (20%):** Busca cuentas y contactos, crea actividades.
3. Cada VU repite su secuencia de acciones durante 15 minutos.
4. Configurar `think time` variable según el perfil.
5. Ejecutar la prueba y recolectar métricas agregadas.

**Métricas a Monitorear:**
- Tiempo de respuesta promedio y percentiles para cada tipo de operación.
- Throughput general del sistema.
- Métricas de infraestructura generales (CPU, Memoria, Red, DB).
- Tasa de error por tipo de operación.

**Criterio de Éxito:**
- Tiempo de respuesta p95 para todas las operaciones < 1 segundo.
- Tasa de error general < 1%.
- Estabilidad del sistema (sin picos de CPU/memoria anómalos).
- El sistema mantiene el rendimiento durante toda la prueba.

**Criterio de Fallo:**
- Cualquier operación excede significativamente su umbral de tiempo.
- La tasa de error supera el 1%.
- Se observan picos anómalos en el uso de recursos.

---

## 4. Casos de prueba de estrés (STRESS)

**Objetivo:** Identificar el punto de quiebre del sistema y su comportamiento bajo cargas extremas para entender sus límites.

---

### CP-REND-STRESS-01: Aumento progresivo de usuarios hasta el punto de quiebre

| Campo | Valor |
|-------|-------|
| **ID** | CP-REND-STRESS-01 |
| **Prioridad** | Alta |
| **Escenario Asociado** | STRESS-01 |
| **Descripción** | Incrementar gradualmente la carga de usuarios hasta que el sistema comience a fallar o sus tiempos de respuesta se degraden inaceptablemente. |

**Precondiciones:**
- Entorno de pruebas aislado.
- Monitoreo completo configurado (Prometheus, Grafana, pg_stat_statements).
- Conocimiento de los límites de infraestructura.

**Pasos de Ejecución (Script k6):**
1. Iniciar con 10 VU.
2. Aumentar la carga en "escalones" de +10 VU cada 2 minutos.
3. Ejecutar un escenario mixto de operaciones de listado y creación.
4. Continuar hasta que se observe un fallo generalizado (errores 5xx, timeouts) o una degradación severa (p95 > 5s).
5. Registrar el punto exacto de quiebre.

**Métricas a Monitorear:**
- Número de usuarios concurrentes (VU) en el momento del quiebre.
- Tiempos de respuesta en cada escalón de carga.
- Uso de CPU, Memoria y Conexiones de la Base de Datos.
- Throughput máximo alcanzado.

**Criterio de Éxito:**
- Identificar claramente el punto de quiebre.
- Documentar el comportamiento del sistema al sobrepasar el límite (errores, tiempos de recuperación).
- El sistema se degrada gradualmente (no crash abrupto).

**Criterio de Fallo:**
- El sistema falla sin previo aviso (crash) en lugar de una degradación gradual.
- No se puede identificar un punto de quiebre claro.

---

### CP-REND-STRESS-02: Listado con filtros complejos y pesados

| Campo | Valor |
|-------|-------|
| **ID** | CP-REND-STRESS-02 |
| **Prioridad** | Media |
| **Escenario Asociado** | STRESS-02 |
| **Descripción** | Someter a estrés la funcionalidad de listado/búsqueda, utilizando filtros que generen consultas SQL complejas. |

**Precondiciones:**
- Datos con alta cardinalidad para los filtros (ej. múltiples roles, industrias, fechas).
- Índices de base de datos configurados según el esquema.

**Pasos de Ejecución (Script k6):**
1. Configurar una rampa de carga de 10 a 100 VU en un periodo de 15 minutos.
2. Cada VU ejecuta un listado de cuentas aplicando simultáneamente:
   - Filtro por nombre (búsqueda parcial con LIKE).
   - Filtro por rango de fecha de creación.
   - Filtro por país y ciudad.
   - Ordenación por múltiples campos.
3. Medir el tiempo de respuesta en cada nivel de carga.

**Métricas a Monitorear:**
- Tiempo de ejecución de la query en PostgreSQL (usando `pg_stat_statements`).
- Tiempo de respuesta de la API.
- Uso de conexiones a la base de datos.
- Uso de CPU/IO de la base de datos.

**Criterio de Éxito:**
- El sistema mantiene tiempos de respuesta < 2s hasta el punto de saturación.
- Se documenta el impacto de la complejidad de la query en el rendimiento.
- Se identifican las consultas más costosas para optimización.

**Criterio de Fallo:**
- Las consultas toman > 5s incluso con pocos usuarios (evidenciando falta de índices).
- Se agotan las conexiones de la base de datos.
- El sistema se vuelve inestable con pocos usuarios.

---

## 5. Casos de prueba de pico (SPIKE)

**Objetivo:** Evaluar la capacidad del sistema para manejar aumentos repentinos y masivos de tráfico, y su capacidad de recuperación.

---

### CP-REND-SPIKE-01: Aumento repentino de tráfico en el listado de oportunidades

| Campo | Valor |
|-------|-------|
| **ID** | CP-REND-SPIKE-01 |
| **Prioridad** | Alta |
| **Escenario Asociado** | SPIKE-01 |
| **Descripción** | Simular un pico de usuarios accediendo simultáneamente a la página de listado de oportunidades. |

**Precondiciones:**
- Volumen de datos de oportunidades considerable (10,000+ registros).
- Usuarios autenticados.

**Pasos de Ejecución (Script k6):**
1. Mantener una carga base de 10 VU durante 2 minutos.
2. De repente, aumentar la carga a 100 VU en menos de 1 minuto (usando la función `ramp` de k6).
3. Mantener esa carga durante 5 minutos.
4. Reducir la carga a 10 VU de forma gradual (en 2 minutos).
5. Observar el comportamiento durante todo el proceso.

**Métricas a Monitorear:**
- Tiempo de respuesta durante el pico (p50, p95, p99).
- Tasa de error durante el pico.
- Tiempo de recuperación (tiempo que tarda en volver a la normalidad después del pico).
- Uso de recursos (CPU/Memoria) y número de conexiones DB.

**Criterio de Éxito:**
- No debería haber errores 5xx durante el pico.
- El sistema debe recuperarse y estabilizarse en menos de 1 minuto después del pico.
- Los tiempos de respuesta no deben dispararse más allá de 3s.

**Criterio de Fallo:**
- Se producen errores 5xx durante el pico.
- El sistema no se recupera después de 2 minutos.
- Los tiempos de respuesta superan los 5s.

---

### CP-REND-SPIKE-02: Pico de operaciones mixtas (lectura y escritura)

| Campo | Valor |
|-------|-------|
| **ID** | CP-REND-SPIKE-02 |
| **Prioridad** | Media |
| **Escenario Asociado** | SPIKE-02 |
| **Descripción** | Someter al sistema a un pico de tráfico con una mezcla de operaciones de listado y creación. |

**Precondiciones:**
- Datos de prueba listos.
- Usuarios autenticados.

**Pasos de Ejecución (Script k6):**
1. Iniciar con 20 VU ejecutando operaciones de listado y creación (proporción 70/30).
2. Aumentar a 150 VU en 1 minuto.
3. Mantener el pico durante 3 minutos.
4. Reducir a 20 VU en 2 minutos.
5. Monitorear el comportamiento durante todo el proceso.

**Métricas a Monitorear:**
- Tiempo de respuesta por tipo de operación.
- Tasa de error por tipo de operación.
- Tiempo de recuperación.
- Uso de recursos (especialmente conexiones DB).

**Criterio de Éxito:**
- Tasa de error < 1% durante el pico.
- Tiempo de recuperación < 1 minuto.
- El sistema mantiene estabilidad operativa.

**Criterio de Fallo:**
- Tasa de error >= 1% durante el pico.
- El sistema se vuelve inestable o no responde.
- El tiempo de recuperación supera los 2 minutos.

---

## 6. Casos de prueba de resistencia (SOAK)

**Objetivo:** Detectar problemas de memoria, fugas de recursos y degradación del rendimiento a lo largo del tiempo bajo una carga constante.

---

### CP-REND-SOAK-01: Carga sostenida de operaciones CRUD

| Campo | Valor |
|-------|-------|
| **ID** | CP-REND-SOAK-01 |
| **Prioridad** | Alta |
| **Escenario Asociado** | SOAK-01 |
| **Descripción** | Someter al sistema a una carga constante y moderada durante un periodo prolongado para observar su comportamiento a largo plazo. |

**Precondiciones:**
- Entorno de pruebas estable y aislado.
- Monitoreo continuo configurado.
- Datos de prueba suficientes para 4 horas de ejecución.

**Pasos de Ejecución (Script k6):**
1. Configurar 30 VU.
2. Ejecutar un escenario mixto de operaciones CRUD (listar, crear, editar, eliminar) de forma constante durante 4 horas.
3. La eliminación debe ser "blanda" (soft-delete) o sobre datos temporales para no afectar al resto de pruebas.
4. Registrar métricas cada 30 minutos para análisis de tendencias.

**Métricas a Monitorear:**
- **Primordiales:** Uso de memoria RAM del proceso de Next.js y PostgreSQL a lo largo del tiempo.
- Tiempo de respuesta (promedio y percentiles) por intervalos de 30 minutos.
- Número de conexiones a la base de datos.
- Garbage Collection del Node.js.
- Uso de CPU a lo largo del tiempo.

**Criterio de Éxito:**
- La memoria utilizada se mantiene estable (sin un crecimiento lineal continuo). Una fluctuación es normal (±10%).
- La degradación del tiempo de respuesta no supera el 10% respecto a la media de la primera hora de prueba.
- Sin errores fatales o "out of memory".
- El número de conexiones DB se mantiene estable.

**Criterio de Fallo:**
- Se observa una fuga de memoria (uso de memoria aumenta sin cesar).
- El tiempo de respuesta se degrada en más de un 10% de forma continua.
- Se producen errores "out of memory" o caídas del servicio.

---

## 7. Casos de prueba de frontend (FRONT)

**Objetivo:** Evaluar la experiencia del usuario desde la perspectiva del navegador, midiendo métricas de rendimiento web (Web Vitals).

---

### CP-REND-FRONT-01: Rendimiento de la página de listado de cuentas

| Campo | Valor |
|-------|-------|
| **ID** | CP-REND-FRONT-01 |
| **Prioridad** | Alta |
| **Escenario Asociado** | N/A (Específico de Frontend) |
| **Descripción** | Medir las métricas de rendimiento de la página de listado de cuentas en un navegador simulado. |

**Precondiciones:**
- Aplicación desplegada y accesible desde el entorno de pruebas.
- Navegador Chrome/Chromium disponible para pruebas.

**Pasos de Ejecución (Lighthouse / Web Vitals):**
1. Acceder a la página de listado de cuentas con la cache del navegador limpia.
2. Ejecutar una auditoría de rendimiento con Lighthouse (o similar) en modo "Mobile" y "Desktop".
3. Repetir la prueba 3 veces y tomar el promedio.
4. Registrar los resultados y comparar con umbrales.

**Métricas a Monitorear:**
- **LCP (Largest Contentful Paint):** Tiempo de renderizado del elemento más grande.
- **FID (First Input Delay):** Tiempo de respuesta a la primera interacción del usuario.
- **CLS (Cumulative Layout Shift):** Estabilidad visual de la página.
- **TTI (Time to Interactive):** Tiempo hasta que la página es completamente interactiva.
- **FCP (First Contentful Paint):** Primer renderizado de contenido.

**Criterio de Éxito:**
- LCP < 2.5s
- FID < 100ms
- CLS < 0.1
- TTI < 3s
- FCP < 1.8s

**Criterio de Fallo:**
- Cualquiera de las métricas supera los umbrales establecidos.
- La página experimenta cambios de layout significativos.

---

## 8. Matriz de trazabilidad

| ID de Caso de Prueba | Escenario de Prueba (Plan) | Requisito de Rendimiento (SLA) | Riesgo Mitigado |
|----------------------|----------------------------|--------------------------------|-----------------|
| CP-REND-LOAD-01 | LOAD-01 | p95 < 500ms | R1, R2 |
| CP-REND-LOAD-02 | LOAD-02 | p95 < 800ms | R2, R4 |
| CP-REND-LOAD-03 | LOAD-03 | p95 < 1.5s | R2, R5 |
| CP-REND-LOAD-04 | LOAD-04 | p95 < 1s | R1, R4 |
| CP-REND-LOAD-05 | LOAD-05 | p95 < 1s | R2, R5, R9 |
| CP-REND-STRESS-01 | STRESS-01 | Identificar punto de quiebre | R6 |
| CP-REND-STRESS-02 | STRESS-02 | p95 < 2s hasta saturación | R5, R10 |
| CP-REND-SPIKE-01 | SPIKE-01 | Sin errores 5xx, Recuperación < 1min | R3 |
| CP-REND-SPIKE-02 | SPIKE-02 | Tasa error < 1%, Recuperación < 1min | R3 |
| CP-REND-SOAK-01 | SOAK-01 | Memoria estable, sin degradación > 10% | R9 |
| CP-REND-FRONT-01 | N/A | LCP<2.5s, FID<100ms, CLS<0.1 | R8 |

---

## 9. Aprobación

| Rol | Nombre | Firma | Fecha |
|-----|--------|-------|-------|
| Test Lead | @S-kkipie | | |
| Performance Architect | @ynoacamino | | |
| Project Manager | | | |

---

**Versión:** 1.0  
**Fecha de última actualización:** 06/07/2026  
**Próxima revisión:** Según avance del proyecto