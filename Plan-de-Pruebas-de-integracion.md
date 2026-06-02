# Plan de Pruebas de Integración — NextCRM (Módulo CRM)

**Equipo:** Pseudoxyops perpulchra

**Proyecto:** NextCRM · CRM open-source sobre Next.js 16 / React 19 / TypeScript / Prisma 7 / PostgreSQL

**Alcance de este documento:** exclusivamente pruebas de integración del CRM básico del fork. Las pruebas verifican la correcta interacción entre componentes, Server Actions, Prisma ORM, PostgreSQL, autenticación y módulos transversales del CRM.

# Tabla de contenidos

1. Introducción
   1.1 Alcance
   1.2 Referencias
   1.3 Glosario
2. Contexto de las pruebas
   2.1 Proyecto y subprocesos de prueba
   2.2 Elementos de prueba
   2.3 Alcance de la prueba
   2.4 Suposiciones y restricciones
   2.5 Partes interesadas
3. Comunicación de las pruebas
4. Registro de riesgos
5. Estrategia de prueba
   5.1 Subprocesos de prueba
   5.2 Entregables de prueba
   5.3 Técnicas de diseño de prueba
   5.4 Criterios de finalización
   5.5 Métricas
   5.6 Requisitos del entorno de pruebas
   5.6.1 Ambiente de pruebas
   5.6.2 Herramientas de pruebas
   5.7 Re-testing y regresión
   5.8 Criterios de suspensión y reanudación
6. Actividades y estimaciones de prueba
7. Personal
   7.1 Roles y responsabilidades (RACI)
   7.2 Necesidades de contratación
   7.3 Necesidades de entrenamiento
8. Cronograma

# 1. Introducción

## 1.1 Alcance

Este plan proporciona el marco para planificar, gestionar y ejecutar las pruebas de integración del CRM básico de NextCRM. El objetivo es verificar la correcta interacción entre componentes de interfaz, Server Actions, Prisma, PostgreSQL, autenticación, autorización y módulos transversales.

## 1.2 Referencias

- ISO/IEC/IEEE 29119 — Software Testing.
- Repositorio bajo prueba (fork): ynoacamino/nextcrm-app.
- Repositorio original (upstream): pdovhomilja/nextcrm-app.
- README.md, CHANGELOG.md y AGENTS.md.
- Código fuente del CRM: actions/, app/, components/, hooks/, store/, lib/.
- prisma/schema.prisma.

## 1.3 Glosario

- CRM: Customer Relationship Management.
- Prueba de integración: prueba que valida la interacción entre múltiples módulos.
- Prisma: ORM utilizado para persistencia.
- PostgreSQL: base de datos utilizada por el sistema.
- Server Action: función del lado servidor utilizada para mutaciones.
- CI/CD: Continuous Integration / Continuous Delivery.
- RACI: Responsible, Accountable, Consulted, Informed.

# 2. Contexto de las pruebas

## 2.1 Proyecto y subprocesos de prueba

Las pruebas cubrirán:

- Accounts ↔ Contacts
- Leads ↔ Accounts
- Leads ↔ Contacts
- Leads ↔ Opportunities
- Opportunities ↔ Contracts
- Activities ↔ Entidades CRM
- Auditoría ↔ Operaciones CRUD
- Control de acceso ↔ Server Actions

## 2.2 Elementos de prueba

- Componentes React integrados.
- Formularios.
- Server Actions.
- Prisma ORM.
- PostgreSQL.
- Better Auth.
- Actividades.
- Historial de auditoría.
- Borrado lógico.

## 2.3 Alcance de la prueba

### Incluido

- Integración UI → Server Actions → Prisma → PostgreSQL.
- Integración de entidades CRM.
- Integración de autenticación y autorización.
- Integración de auditoría.
- Integración de soft delete.

### Excluido

- Pruebas unitarias.
- Pruebas E2E completas.
- Pruebas de rendimiento.
- Pentesting.
- IA, MCP, Inngest, Embeddings.
- Targets y Productos.

## 2.4 Suposiciones y restricciones

### Suposiciones

- PostgreSQL disponible.
- Migraciones aplicadas.
- Datos de prueba disponibles.

### Restricciones

- Entorno controlado.
- Sin servicios productivos.
- Base de datos dedicada para pruebas.

## 2.5 Partes interesadas

| Rol | Responsabilidades |
|------|------|
| Test Lead | Dirección del proceso |
| Test Analyst | Diseño y ejecución |
| Test Architect | Estrategia de integración |
| Test Automation | Automatización y soporte |

# 3. Comunicación de las pruebas

Objetivo: asegurar seguimiento de defectos, estado de ejecución y cobertura de flujos.

| Punto | Propósito | Frecuencia |
|---------|---------|---------|
| Reunión inicial | Presentar estrategia | Inicio |
| Stand-up | Seguimiento | Diario |
| Revisión de defectos | Seguimiento de incidencias | Diario |
| Revisión de avances | Estado general | Semanal |
| Retrospectiva | Mejora continua | Fin de ciclo |

# 4. Registro de riesgos

| N° | Riesgo | Prob. | Impacto | Severidad |
|----|---------|--------|---------|-----------|
| 1 | Inconsistencia Prisma/PostgreSQL | 3 | 5 | 15 |
| 2 | Migraciones incorrectas | 3 | 5 | 15 |
| 3 | Datos de prueba insuficientes | 4 | 3 | 12 |
| 4 | Dependencias entre módulos no documentadas | 4 | 4 | 16 |
| 5 | Problemas de autenticación | 3 | 4 | 12 |

# 5. Estrategia de prueba

## 5.1 Subprocesos de prueba

### Accounts ↔ Contacts

- Crear cuenta.
- Asociar contacto.
- Consultar relación.

### Leads ↔ Accounts/Contacts/Opportunities

- Registrar lead.
- Convertir lead.
- Verificar persistencia.

### Opportunities ↔ Contracts

- Crear oportunidad.
- Crear contrato.
- Verificar integridad referencial.

### Activities

- Registrar actividad.
- Asociarla a múltiples entidades.
- Consultarla desde módulos relacionados.

### Auditoría

- Registrar cambios.
- Consultar historial.

### Soft Delete

- Marcar deletedAt.
- Validar exclusión de consultas.

## 5.2 Entregables de prueba

- Plan de Pruebas de Integración.
- Casos de prueba.
- Evidencias.
- Registro de defectos.
- Matriz de trazabilidad.
- Informe final.

## 5.3 Técnicas de diseño de prueba

- Integración incremental.
- Integración vertical.
- Casos de uso.
- Transición de estados.
- Tablas de decisión.
- Validación de interfaces.

## 5.4 Criterios de finalización

- 100% de flujos críticos ejecutados.
- Defectos críticos cerrados.
- Sin bloqueantes abiertos.
- Informe final aprobado.

## 5.5 Métricas

- Pruebas ejecutadas.
- Pruebas aprobadas.
- Defectos encontrados.
- Defectos corregidos.
- Tasa de éxito.
- Cobertura de flujos.

## 5.6 Requisitos del entorno de pruebas

### 5.6.1 Ambiente de pruebas

| Componente | Detalle |
|------------|----------|
| Runtime | Node.js |
| Framework | Next.js 16 |
| ORM | Prisma 7 |
| Base de datos | PostgreSQL |
| CI | GitHub Actions |

### 5.6.2 Herramientas de pruebas

| Herramienta | Función |
|------------|----------|
| Jest | Ejecución de pruebas |
| Playwright | Soporte de flujos |
| Prisma | Persistencia |
| PostgreSQL | Base de datos |
| GitHub Actions | CI/CD |

## 5.7 Re-testing y regresión

Todo defecto corregido será reejecutado dentro del flujo afectado. Se realizará regresión sobre los procesos críticos del CRM.

## 5.8 Criterios de suspensión y reanudación

### 5.8.1 Criterios de suspensión

- Base de datos no disponible.
- Migraciones corruptas.
- Fallos críticos de autenticación.
- Entorno inestable.

### 5.8.2 Criterios de reanudación

- Entorno restaurado.
- Defectos críticos corregidos.
- Validación del Test Architect.
- Aprobación del Test Lead.

# 6. Actividades y estimaciones de prueba

A1. Definición de estrategia de integración.

A2. Diseño de casos.

A3. Configuración de entorno.

A4. Primer ciclo.

A5. Segundo ciclo.

A6. Regresión.

A7. Informe final.

# 7. Personal

## 7.1 Roles y responsabilidades (RACI)

| Integrante | Rol |
|------------|-----|
| @S-kkipie | Test Lead |
| @ynoacamino | Test Architect |
| @Larcem | Test Analyst |
| @SebasZ03 | Test Analyst |
| @UJKMjuandi | Test Automation |
| @YoelLeon | Test Automation |

## 7.2 Necesidades de contratación

No se identifican necesidades adicionales de contratación.

## 7.3 Necesidades de entrenamiento

Capacitación en Prisma, PostgreSQL, Playwright, integración de Server Actions y gestión de entornos de pruebas.

# 8. Cronograma

| Fase | Actividad | Inicio | Fin | Responsable |
|------|-----------|---------|-----|-------------|
| 1 | A1. Estrategia | Por definir | Por definir | Test Architect |
| 2 | A2. Casos de prueba | Por definir | Por definir | Test Analyst |
| 3 | A3. Entorno | Por definir | Por definir | Test Architect |
| 4 | A4. Primer ciclo | Por definir | Por definir | Test Analyst |
| 5 | A5. Segundo ciclo | Por definir | Por definir | Test Analyst |
| 6 | A6. Regresión | Por definir | Por definir | Test Lead |
| 7 | A7. Informe final | Por definir | Por definir | Test Lead |
