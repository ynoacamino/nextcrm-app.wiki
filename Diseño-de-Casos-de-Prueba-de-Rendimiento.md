# Diseño de Casos de Prueba de Rendimiento

## Índice
- [1. Introducción](#1-introducción)
- [2. Referencias](#2-referencias)
- [3. Configuración del entorno](#3-configuración-del-entorno)
- [4. Estrategia de pruebas](#4-estrategia-de-pruebas)
- [5. Catálogo de pruebas](#5-catálogo-de-pruebas)
  - [5.1 Pruebas de Carga (LOAD)](#51-pruebas-de-carga-load)
  - [5.2 Pruebas de Estrés (STRESS)](#52-pruebas-de-estrés-stress)
  - [5.3 Pruebas de Pico (SPIKE)](#53-pruebas-de-pico-spike)
  - [5.4 Pruebas de Resistencia (SOAK)](#54-pruebas-de-resistencia-soak)
- [6. Matriz de trazabilidad](#6-matriz-de-trazabilidad)
- [7. Análisis de riesgos](#7-análisis-de-riesgos)
- [8. Criterios de finalización](#8-criterios-de-finalización)

---

## 1. Introducción

### 1.1 Propósito

Definir y documentar el conjunto de pruebas de rendimiento que evalúan el comportamiento del sistema NextCRM-App bajo diferentes condiciones de carga. El propósito es verificar que el sistema cumple con los umbrales de rendimiento establecidos, identificar cuellos de botella, evaluar la estabilidad bajo estrés y determinar los límites de escalabilidad de los componentes críticos del CRM.

### 1.2 Objetivos específicos

- Verificar que los tiempos de respuesta de las operaciones CRUD del CRM cumplen con los SLAs definidos.
- Identificar el punto de saturación del sistema bajo carga creciente.
- Evaluar la estabilidad del sistema ante aumentos repentinos de tráfico.
- Detectar fugas de memoria, degradación progresiva y problemas de recursos en pruebas de larga duración.
- Validar la escalabilidad del sistema con el aumento de usuarios concurrentes.
- Identificar consultas lentas en PostgreSQL y operaciones costosas en Server Actions.
- Establecer un baseline de rendimiento para futuras comparativas y detección de regresiones.

### 1.3 Alcance y limitaciones

#### 1.3.1 Alcance

El presente diseño cubre las siguientes áreas y operaciones del CRM:

**Server Actions:**
- `createAccount`, `updateAccount`, `deleteAccount`, `getAccounts`
- `createContact`, `updateContact`, `deleteContact`, `getContactsByAccountId`
- `createLead`, `updateLead`, `deleteLead`, `convertTarget`, `getLeads`
- `createOpportunity`, `updateOpportunity`, `getOpportunity`
- `createNewContract`, `updateContract`, `deleteContract`, `addContractLineItem`
- `createActivity`, `updateActivity`, `deleteActivity`, `getActivitiesByEntity`

**Consultas de listado y filtrado:**
- Listado de cuentas con paginación y filtros
- Listado de contactos con ordenación y búsqueda
- Listado de oportunidades con filtros por etapa
- Búsqueda de leads por nombre y email

**Renderizado de páginas:**
- Dashboard con resúmenes agregados
- Listado de cuentas con tabla de datos
- Detalle de entidad con actividades asociadas

**Capas transversales:**
- Auditoría (`writeAuditLog`, `diffObjects`)
- Control de acceso y validación de permisos
- Paginación y ordenación en tablas de datos

#### 1.3.2 Limitaciones

Quedan explícitamente fuera del alcance:

- Pruebas unitarias y de integración
- Pruebas funcionales manuales y de aceptación (UAT)
- Pruebas de seguridad ofensiva
- Módulos no CRM: Invoices, Projects, Documents, Email, Campaigns, Reports
- Funcionalidades experimentales: pgvector/embeddings, búsqueda semántica, IA (E2B, Firecrawl)
- Pruebas en entorno de producción
- Pruebas de red o ancho de banda
- Pruebas de usabilidad, accesibilidad o experiencia de usuario

### 1.4 Convención de identificadores

Todos los casos de rendimiento se identifican con un código PR<XX>-NNN:

| Prefijo | Tipo de prueba | Casos |
|---------|----------------|-------|
| PRLOAD-NNN | Pruebas de Carga | 25 |
| PRSTRESS-NNN | Pruebas de Estrés | 16 |
| PRSPIKE-NNN | Pruebas de Pico | 8 |
| PRSOAK-NNN | Pruebas de Resistencia | 9 |
| **Total** | | **58** |

Cada identificador se numera correlativamente de 001 a NNN dentro de su prefijo.

---

## 2. Referencias

1. ISO/IEC 25010, ISO/IEC 25023
2. Plan de Pruebas de Rendimiento NextCRM
3. Diseño de Pruebas de Integración NextCRM
4. README.md y documentación técnica del proyecto
5. Documentación de k6, Prometheus, Grafana, PostgreSQL, Prisma
6. Next.js — Data Security, "Overwriting encryption keys (advanced)": explica que `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` fija la clave de cifrado de Server Actions entre builds e instancias del servidor. https://nextjs.org/docs/app/guides/data-security#overwriting-encryption-keys-advanced
7. vercel/next.js, Discussion #90140 — "How to configure deterministic IDs for Server Actions to allow external access?": confirma que el hash del header `Next-Action` es no determinístico por defecto y que la clave de cifrado fija es la vía soportada para estabilizarlo. https://github.com/vercel/next.js/discussions/90140
8. vercel/next.js, Discussion #73098 — "Clarity on server actions action Ids changes in next.js 15": confirma que con `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` definida, el Next-Action ID se mantiene estable entre builds y servidores mientras no cambie el código de la acción. https://github.com/vercel/next.js/discussions/73098
9. vercel/next.js, Discussion #68561 — "How to read nextjs server action function name and parameters in middleware?": documenta la rotación del hash del Next-Action ID en cada build cuando no se fija una clave de cifrado. https://github.com/vercel/next.js/discussions/68561

---

## 3. Configuración del entorno

### 3.1 Entorno técnico

| Componente | Versión |
|------------|---------|
| Next.js | 16.2.6 |
| React | 19.2.4 |
| TypeScript | 5.9.3 |
| Prisma ORM | 7.6 |
| PostgreSQL | 17 |
| Better Auth | 1.6.2 |
| k6 | ≥ 0.43.0 |
| Prometheus | Última estable |
| Grafana | Última estable |
| Node.js | ≥ 22.12.0 |
| Docker | ≥ 20.10 |

### 3.2 Stack de pruebas

- k6
- Prometheus
- Grafana
- pg_stat_statements
- Docker Compose

### 3.3 Estrategia de autenticación

- Se utiliza una cookie de sesión fija obtenida mediante el flujo de autenticación estándar.
- Las pruebas de rendimiento no evalúan el sistema de autenticación.

### 3.4 Prerrequisitos

#### 3.4.1 Configuración inicial

1. Ejecutar `docker compose -f docker-compose.dev.yaml up -d`
2. Ejecutar `pnpm exec prisma migrate deploy`
3. Ejecutar el script de generación de datos masivos
4. Fijar `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` antes del build de staging (ver 4.5) para que los Next-Action ID no cambien entre despliegues
5. Configurar Prometheus y Grafana
6. Validar conectividad de k6 con la aplicación

#### 3.4.2 Volumen de datos de prueba

| Entidad | Cantidad |
|---------|----------|
| Usuario admin | 1 |
| Accounts | 10,000 |
| Contacts | 10,000 |
| Leads | 10,000 |
| Opportunities | 5,000 |
| Contracts | 5,000 |
| Activities | 50,000 |
| Audit Log | 100,000 |

#### 3.4.3 Aislamiento entre suites

- Cada suite se ejecuta en un entorno aislado.
- No se ejecutan pruebas en paralelo sobre el mismo entorno.
- Después de cada suite, se verifica la recuperación del sistema.

---

## 4. Estrategia de pruebas

### 4.1 Enfoque incremental

| Nivel | Tipo | Descripción | Carga | Duración |
|-------|------|-------------|------|----------|
| 0 | Baseline | Prueba de humo | 1 VU | 5 min |
| 1 | Carga (LOAD) | Carga normal esperada | 50 VU lectura, 20 VU escritura | 10-15 min |
| 2 | Estrés (STRESS) | Carga progresiva hasta saturación | 10 → 200+ VU | 15-20 min |
| 3 | Pico (SPIKE) | Aumentos repentinos | 10 → 100-150 VU | 10-15 min |
| 4 | Resistencia (SOAK) | Carga sostenida | 20-30 VU | 4-8 horas |

**Orden de ejecución:** LOAD → STRESS → SPIKE → SOAK

### 4.2 Estrategia de mocking

| Dependencia | Mockeada |
|-------------|----------|
| @/lib/prisma (prismadb) | No |
| next/cache (revalidatePath) | No |
| @/lib/auth-server (getSession) | Sí |
| inngest (inngest.send) | Sí |
| lib/audit-log (writeAuditLog) | No |
| lib/sendmail | Sí |
| API externas (OpenAI, E2B, Firecrawl) | Sí |

### 4.3 Umbrales de aceptación

| Operación | Tipo | p95 | p99 | Error Rate |
|-----------|------|-----|-----|------------|
| Lectura | LOAD | < 500ms | < 1s | < 0.5% |
| Escritura | LOAD | < 800ms | < 1.5s | < 0.5% |
| Complejas | LOAD | < 1.5s | < 2.5s | < 0.5% |
| Lectura | STRESS | < 2s | < 3s | < 2% |
| Escritura | STRESS | < 2.5s | < 4s | < 2% |
| Complejas | STRESS | < 4s | < 6s | < 2% |
| Todas | SPIKE | < 2s | < 3s | < 2% |
| Todas | SOAK | < 1s | < 1.5s | < 0.5% |

### 4.4 Métricas recolectadas

**Aplicación:**
- Tiempo de respuesta (p50, p95, p99)
- Throughput (RPS)
- Tasa de error (%)
- Tiempo de carga (TTFB)

**Infraestructura:**
- CPU Usage (%)
- Memory Usage (%)
- Network I/O

**Base de datos:**
- Conexiones activas
- Consultas lentas (> 100ms)
- Uso de CPU y memoria de PostgreSQL

### 4.5 Estrategia de invocación de Server Actions desde k6

**Problema:** las Server Actions de Next.js no exponen una URL propia por operación. Todas se invocan mediante POST a la misma URL de la página que las contiene, y se distinguen únicamente por el header `Next-Action`, cuyo valor es un hash cifrado. Por defecto, Next.js recalcula ese hash en cada build y lo varía entre instancias del servidor en despliegues self-hosted con múltiples réplicas. Esto significa que un ID capturado hoy puede dejar de funcionar en el siguiente despliegue, y que k6 no puede tratarlas como endpoints REST convencionales con URL fija. Las operaciones de solo lectura (listados, dashboard, detalle de entidad) no tienen este problema porque se resuelven en Server Components que responden a un GET normal.

**Solución adoptada:** fijar la clave de cifrado de Server Actions mediante la variable de entorno `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` en el build del entorno de staging usado para las pruebas de rendimiento. Con la clave fija, el hash de cada Server Action se mantiene estable entre builds mientras no cambie el código fuente de la acción. El procedimiento es:

1. Generar la clave una vez con `openssl rand -base64 32` y documentarla como parte de la configuración del entorno (sección 3.4).
2. Compilar el build de staging con esa clave fija.
3. Capturar cada Next-Action ID una sola vez, inspeccionando la pestaña de red del navegador mientras se ejecuta manualmente cada operación crítica del catálogo (sección 5).
4. Mantener un mapa estático `action-ids.js` versionado junto a los scripts de k6, con la relación `nombreServerAction -> hash`.

**Invocación en k6:**

```javascript
import http from 'k6/http';

const ACTION_IDS = {
  createContact: '00bd5986a758215cec60b60be7ccb39f644a494adf',
  createAccount: '<hash capturado>',
  // resto de Server Actions del catálogo
};

export default function (data) {
  const res = http.post(
    'https://staging.nextcrm.local/contacts',
    JSON.stringify([{ name: `Test ${__VU}-${__ITER}`, email: `test${__VU}-${__ITER}@test.com` }]),
    {
      headers: {
        'Content-Type': 'text/plain;charset=UTF-8',
        'Next-Action': ACTION_IDS.createContact,
        Cookie: data.sessionCookie,
      },
    }
  );
}
```

**Riesgo residual:** si el equipo de desarrollo modifica el código de una Server Action durante el ciclo de pruebas, su hash cambia aunque la clave de cifrado sea fija (ver R-10 en la sección 7). Mitigación: recapturar los IDs afectados antes de cada ciclo y actualizar `action-ids.js`.

**Alternativa descartada:** exponer cada Server Action detrás de una API Route dedicada solo para pruebas. Se descarta porque Next.js aplica sobre las Server Actions una capa adicional de deserialización y re-hidratación de argumentos que un Route Handler no replica, lo que sesgaría la medición del tiempo de respuesta real.

---

## 5. Catálogo de pruebas

### 5.1 Pruebas de Carga (LOAD)

**Escenario base:** 50 VU para lecturas, 20 VU para escrituras, 10-15 minutos por escenario.

| ID | Descripción |
|----|-------------|
| PRLOAD-001 | Tiempo de respuesta del listado de cuentas con paginación |
| PRLOAD-002 | Throughput del listado de cuentas con paginación |
| PRLOAD-003 | Tasa de error del listado de cuentas con paginación |
| PRLOAD-004 | Tiempo de respuesta del listado de contactos con filtros |
| PRLOAD-005 | Throughput del listado de contactos con filtros |
| PRLOAD-006 | Tiempo de respuesta de creación de contacto |
| PRLOAD-007 | Throughput de creación de contacto |
| PRLOAD-008 | Tasa de error de creación de contacto |
| PRLOAD-009 | Tiempo de respuesta de conversión de lead |
| PRLOAD-010 | Throughput de conversión de lead |
| PRLOAD-011 | Tiempo de respuesta de actualización de oportunidad |
| PRLOAD-012 | Tiempo de respuesta del dashboard con resúmenes |
| PRLOAD-013 | Tiempo de respuesta de creación de actividad con vínculos |
| PRLOAD-014 | Tiempo de respuesta del listado de actividades por entidad |
| PRLOAD-015 | Tiempo de respuesta de búsqueda de leads por nombre |
| PRLOAD-016 | Tiempo de respuesta de búsqueda de leads por email |
| PRLOAD-017 | Tiempo de respuesta del listado de oportunidades por etapa |
| PRLOAD-018 | Tiempo de respuesta de creación de cuenta |
| PRLOAD-019 | Tiempo de respuesta de actualización de cuenta |
| PRLOAD-020 | Tiempo de respuesta de eliminación lógica de contacto |
| PRLOAD-021 | Tiempo de respuesta de adición de partida a contrato |
| PRLOAD-022 | Tiempo de respuesta de página de detalle de cuenta |
| PRLOAD-023 | Tiempo de respuesta de ordenación de cuentas por nombre |
| PRLOAD-024 | Tiempo de respuesta de ordenación por fecha de creación |
| PRLOAD-025 | Tiempo de respuesta de paginación de cuentas (página 2) |

### 5.2 Pruebas de Estrés (STRESS)

**Escenario base:** Carga progresiva de 10 a 200+ VU, 15-20 minutos por escenario.

| ID | Descripción |
|----|-------------|
| PRSTRESS-001 | Punto de saturación del listado de cuentas (10-200+ VU) |
| PRSTRESS-002 | Punto de saturación de creación de contactos (10-100 VU) |
| PRSTRESS-003 | Punto de saturación de conversión de leads (10-50 VU) |
| PRSTRESS-004 | Punto de saturación del listado de oportunidades (10-150 VU) |
| PRSTRESS-005 | Punto de saturación del dashboard (10-100 VU) |
| PRSTRESS-006 | Punto de saturación de creación de actividades (5-30 VU) |
| PRSTRESS-007 | Tasa de error durante aumento de carga (listado de cuentas) |
| PRSTRESS-008 | Tasa de error durante aumento de carga (creación de contactos) |
| PRSTRESS-009 | Degradación de tiempo de respuesta (listado de cuentas) |
| PRSTRESS-010 | Degradación de tiempo de respuesta (creación de oportunidades) |
| PRSTRESS-011 | Estabilidad al 80% de capacidad máxima de conexiones PostgreSQL |
| PRSTRESS-012 | Estabilidad al 80% de uso de CPU de la aplicación |
| PRSTRESS-013 | Estabilidad al 80% de uso de memoria de la aplicación |
| PRSTRESS-014 | Identificación del cuello de botella principal |
| PRSTRESS-015 | Recuperación post-saturación |
| PRSTRESS-016 | Capacidad máxima de throughput (RPS) |

### 5.3 Pruebas de Pico (SPIKE)

**Escenario base:** Aumento de 10 a 100-150 VU en 1 minuto, mantenido 3-5 minutos.

| ID | Descripción |
|----|-------------|
| PRSPIKE-001 | Ausencia de errores 5xx en listado de cuentas (10→100 VU) |
| PRSPIKE-002 | Ausencia de errores 5xx en creación de contactos (10→80 VU) |
| PRSPIKE-003 | Recuperación post-pico (tiempo para volver a p95 < 1s) |
| PRSPIKE-004 | Manejo de pico combinado (lectura + escritura, 10→150 VU) |
| PRSPIKE-005 | Tiempo de respuesta p95 durante pico (listado de cuentas) |
| PRSPIKE-006 | Tiempo de respuesta p95 durante pico (creación de oportunidades) |
| PRSPIKE-007 | Tasa de error durante pico (operaciones de lectura) |
| PRSPIKE-008 | Tasa de error durante pico (operaciones de escritura) |

### 5.4 Pruebas de Resistencia (SOAK)

**Escenario base:** Carga sostenida de 20-30 VU durante 4-8 horas.

| ID | Descripción |
|----|-------------|
| PRSOAK-001 | Degradación < 10% en tiempo de respuesta (listado de cuentas, 4h) |
| PRSOAK-002 | Degradación < 10% en tiempo de respuesta (creación de contactos, 4h) |
| PRSOAK-003 | Estabilidad de memoria del proceso Next.js (4h) |
| PRSOAK-004 | Estabilidad de memoria de PostgreSQL (4h) |
| PRSOAK-005 | Estabilidad de conexiones a PostgreSQL (4h) |
| PRSOAK-006 | Degradación < 10% en throughput (8h, 20 VU) |
| PRSOAK-007 | Ausencia de errores de timeout (4h) |
| PRSOAK-008 | Ausencia de errores de conexión a BD (4h) |
| PRSOAK-009 | Estabilidad de memoria de herramientas de monitoreo |

---

## 6. Matriz de trazabilidad

### 6.1 Trazabilidad PR → Server Action → Métrica

| ID PR | Server Action | Métrica principal |
|-------|---------------|-------------------|
| PRLOAD-001, PRSTRESS-001, PRSPIKE-001, PRSOAK-001 | getAccounts | Tiempo de respuesta, Throughput, Error Rate |
| PRLOAD-002, PRSTRESS-016, PRSOAK-006 | getAccounts | Throughput (RPS) |
| PRLOAD-003, PRSTRESS-007, PRSPIKE-007 | getAccounts | Tasa de error |
| PRLOAD-004, PRSTRESS-004, PRSPIKE-005, PRSOAK-002 | getContactsByAccountId, getLeads, getOpportunity | Tiempo de respuesta |
| PRLOAD-005, PRSOAK-006 | getContactsByAccountId, getLeads | Throughput |
| PRLOAD-006, PRSTRESS-002, PRSPIKE-002, PRSOAK-002 | createContact | Tiempo de respuesta |
| PRLOAD-007, PRSTRESS-016, PRSOAK-006 | createContact | Throughput |
| PRLOAD-008, PRSTRESS-008, PRSPIKE-008 | createContact | Tasa de error |
| PRLOAD-009, PRSTRESS-003 | convertTarget | Tiempo de respuesta |
| PRLOAD-010, PRSTRESS-016 | convertTarget | Throughput |
| PRLOAD-011 | updateOpportunity | Tiempo de respuesta |
| PRLOAD-012, PRSTRESS-005 | Dashboard | Tiempo de respuesta |
| PRLOAD-013, PRSTRESS-006 | createActivity | Tiempo de respuesta |
| PRLOAD-014 | getActivitiesByEntity | Tiempo de respuesta |
| PRLOAD-015, PRLOAD-016 | getLeads | Tiempo de respuesta |
| PRLOAD-017 | getOpportunity | Tiempo de respuesta |
| PRLOAD-018 | createAccount | Tiempo de respuesta |
| PRLOAD-019 | updateAccount | Tiempo de respuesta |
| PRLOAD-020 | deleteContact | Tiempo de respuesta |
| PRLOAD-021 | addContractLineItem | Tiempo de respuesta |
| PRLOAD-022 | getAccountById, getActivitiesByEntity | Tiempo de respuesta |
| PRLOAD-023, PRLOAD-024, PRLOAD-025 | getAccounts | Tiempo de respuesta |
| PRSTRESS-009, PRSTRESS-010 | getAccounts, createOpportunity | Degradación |
| PRSTRESS-011, PRSTRESS-012, PRSTRESS-013 | Todas | Estabilidad |
| PRSTRESS-014 | Todas | Cuellos de botella |
| PRSTRESS-015 | Todas | Recuperación |
| PRSPIKE-003 | Todas | Tiempo de recuperación |
| PRSPIKE-004 | Todas | Manejo de pico |
| PRSOAK-003, PRSOAK-004 | Todas | Estabilidad de memoria |
| PRSOAK-005 | Todas | Conexiones DB |
| PRSOAK-007, PRSOAK-008 | Todas | Timeout/conexión |

### 6.2 Cobertura de Server Actions

| Server Action | Pruebas que la cubren |
|---------------|----------------------|
| getAccounts | PRLOAD-001, PRLOAD-002, PRLOAD-003, PRLOAD-023, PRLOAD-024, PRLOAD-025, PRSTRESS-001, PRSTRESS-007, PRSTRESS-009, PRSPIKE-001, PRSPIKE-003, PRSPIKE-005, PRSOAK-001, PRSOAK-006 |
| getContactsByAccountId | PRLOAD-004, PRLOAD-005, PRSTRESS-004, PRSOAK-006 |
| getLeads | PRLOAD-004, PRLOAD-005, PRLOAD-015, PRLOAD-016 |
| getOpportunity | PRLOAD-004, PRLOAD-017 |
| getActivitiesByEntity | PRLOAD-014, PRLOAD-022 |
| getAccountById | PRLOAD-022 |
| createContact | PRLOAD-006, PRLOAD-007, PRLOAD-008, PRSTRESS-002, PRSTRESS-008, PRSPIKE-002, PRSPIKE-008, PRSOAK-002, PRSOAK-006 |
| createAccount | PRLOAD-018 |
| createOpportunity | PRLOAD-018, PRSTRESS-010 |
| updateAccount | PRLOAD-019 |
| updateOpportunity | PRLOAD-011 |
| deleteContact | PRLOAD-020 |
| convertTarget | PRLOAD-009, PRLOAD-010, PRSTRESS-003, PRSTRESS-016 |
| addContractLineItem | PRLOAD-021 |
| createActivity | PRLOAD-013, PRSTRESS-006 |

---

## 7. Análisis de riesgos

| ID | Riesgo | Prob. | Impacto | Severidad | Mitigación |
|----|--------|-------|---------|-----------|------------|
| R-01 | Entorno no replica producción | 3 | 5 | 15 | Validar configuración antes de ejecutar |
| R-02 | Datos de prueba insuficientes | 3 | 5 | 15 | Generar volumen representativo (10k+ registros) |
| R-03 | Interferencia con otras ejecuciones | 3 | 4 | 12 | Ejecutar en horarios de baja actividad |
| R-04 | Variabilidad de red | 3 | 3 | 9 | Múltiples iteraciones, analizar p95/p99 |
| R-05 | Falta de monitoreo | 2 | 5 | 10 | Configurar Prometheus/Grafana previamente |
| R-06 | Saturación afecta otros servicios | 3 | 4 | 12 | Carga gradual, plan de contingencia |
| R-07 | Fugas de memoria no detectadas | 3 | 4 | 12 | Pruebas de resistencia de 4-8 horas |
| R-08 | Configuración incorrecta de herramientas | 2 | 4 | 8 | Verificar configuración pre-ejecución |
| R-09 | Cambios en código durante pruebas | 4 | 3 | 12 | Congelar versión durante ejecución |
| R-10 | El Next-Action ID de una Server Action cambia si se modifica su código fuente durante el ciclo de pruebas, incluso con la clave de cifrado fija | 3 | 4 | 12 | Recapturar el hash afectado y actualizar `action-ids.js` antes de reanudar la suite |

---

## 8. Criterios de finalización

La suite de pruebas de rendimiento se considera completa cuando se cumplen las siguientes condiciones:

1. Se ejecutaron todos los escenarios definidos (LOAD, STRESS, SPIKE, SOAK)
2. Se alcanzaron los umbrales de rendimiento definidos en la sección 4.3:
   - Tiempo de respuesta p95 < 1s para operaciones de lectura en LOAD
   - Tiempo de respuesta p95 < 1.5s para operaciones de escritura en LOAD
   - Tasa de éxito > 99.5% en LOAD
   - Error rate < 0.5% en LOAD
3. Se identificaron y documentaron todos los cuellos de botella
4. Se generaron recomendaciones de optimización para cada hallazgo
5. El sistema soporta al menos 50 usuarios concurrentes con degradación aceptable
6. No hay fugas de memoria significativas en pruebas de resistencia
7. El informe final fue aprobado por el Test Lead y el Performance Architect