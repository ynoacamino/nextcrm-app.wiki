# Plan de Pruebas de Integración — Módulo CRM Activities

## 1. Introducción
El presente documento define la planificación de las pruebas de integración para el módulo CRM Activities de la aplicación NextCRM. Este módulo permite gestionar actividades comerciales y de seguimiento, incluyendo notas, llamadas, reuniones y correos electrónicos, asociadas a las principales entidades del CRM: Accounts, Contacts, Leads, Opportunities y Contracts.

A diferencia de las pruebas unitarias, las pruebas de integración tienen como finalidad validar la correcta interacción entre los distintos componentes del sistema, verificando que la comunicación entre la interfaz de usuario, las acciones del servidor, la capa de acceso a datos y los mecanismos de actualización de información funcionen de manera conjunta y consistente.

---

# 2. Objetivos

## Objetivo General
Validar la correcta integración entre los componentes del módulo CRM Activities, garantizando que los flujos de negocio funcionen adecuadamente desde la interfaz de usuario hasta la persistencia de datos y la actualización de las vistas asociadas.

## Objetivos Específicos
- Verificar la integración entre los componentes de interfaz y los Server Actions.
- Validar la persistencia correcta de actividades y enlaces en la base de datos.
- Comprobar la actualización de información mediante revalidatePath.
- Verificar el correcto funcionamiento de los flujos CRUD completos.
- Validar la integración de la paginación basada en cursor compuesto.
- Garantizar la consistencia de datos entre las entidades relacionadas.
- Detectar errores de comunicación entre módulos antes de la ejecución de pruebas E2E.

---

# 3. Alcance

## 3.1 Componentes incluidos

### Interfaz de Usuario
- ActivitiesView.tsx
- ActivityForm.tsx
- ActivityEntry.tsx

### Server Actions
- getActivitiesByEntity.ts
- createActivity.ts
- updateActivity.ts
- deleteActivity.ts

### Wrappers por Entidad
- Accounts ActivitiesSection
- Contacts ActivitiesSection
- Leads ActivitiesSection
- Opportunities ActivitiesSection
- Contracts ActivitiesSection

### Persistencia de Datos
- crm_Activities
- crm_ActivityLinks
- Prisma ORM

### Infraestructura
- revalidatePath
- Sistema de autorización
- Gestión de sesiones

## 3.2 Fuera del Alcance
- Pruebas unitarias individuales.
- Pruebas de rendimiento y carga.
- Pruebas de seguridad.
- Pruebas de usabilidad.
- Pruebas End-to-End completas.
- Validación visual de la interfaz.

---

# 4. Estrategia de Pruebas

## 4.1 Enfoque
Se utilizará una estrategia de integración incremental orientada a flujos de negocio.

Cada prueba verificará la interacción real entre múltiples componentes, reduciendo el uso de mocks únicamente a servicios externos que no formen parte del módulo bajo evaluación.

## 4.2 Flujo General de Integración

```text
ActivityForm
     ↓
Server Action
     ↓
Prisma ORM
     ↓
crm_Activities
     ↓
crm_ActivityLinks
     ↓
revalidatePath
     ↓
ActivitiesView
```

---

# 5. Organización y Roles

## 5.1 Equipo de Trabajo

| Integrante | Rol |
|------------|------|
| @Larcem | Coordinación y pruebas de integración backend |
| @S-kkipie | Integración de componentes UI |
| @SebasZ03 | Integración de ActivityEntry |
| @UJKMjuandi | Integración de wrappers ActivitiesSection |
| @YoelLeon | Integración de wrappers ActivitiesSection |
| @ynoacamino | Revisión y validación |

---

# 6. Recursos y Herramientas

| Herramienta | Propósito |
|------------|-----------|
| Jest | Ejecución de pruebas |
| React Testing Library | Interacción con componentes React |
| Prisma | Persistencia de datos |
| TypeScript | Desarrollo y validación |
| Next.js | Framework de ejecución |
| GitHub | Gestión de código fuente |

---

# 7. Ambiente de Pruebas

| Recurso | Configuración |
|----------|---------------|
| Sistema Operativo | Windows 11 |
| Framework | Next.js |
| Base de Datos | PostgreSQL mediante Prisma |
| Entorno | Desarrollo / Testing |
| Navegador | Google Chrome |
| Node.js | Versión definida por el proyecto |

---

# 8. Criterios de Inicio
- Todos los componentes estén implementados.
- Los Server Actions funcionen correctamente.
- La base de datos esté configurada.
- Las migraciones hayan sido ejecutadas.
- El sistema compile sin errores.
- Existan datos mínimos para realizar pruebas.

# 9. Criterios de Finalización
- Todos los casos de integración hayan sido ejecutados.
- No existan defectos críticos abiertos.
- Los flujos CRUD funcionen correctamente.
- La información se actualice correctamente en las vistas.
- Los resultados se encuentren documentados.

---

# 10. Casos de Prueba de Integración

| ID | Caso de Prueba | Resultado Esperado |
|----|---------------|-------------------|
| IT-01 | Crear actividad desde ActivityForm | Actividad registrada y visible en ActivitiesView |
| IT-02 | Crear actividad vinculada a una entidad | Link almacenado correctamente en crm_ActivityLinks |
| IT-03 | Crear actividad con múltiples entidades vinculadas | Todos los enlaces son registrados correctamente |
| IT-04 | Crear actividad tipo email con metadata | Metadata almacenada correctamente |
| IT-05 | Revalidación posterior a creación | Las vistas afectadas muestran la nueva actividad |
| IT-06 | Editar título de actividad | Cambio reflejado en ActivitiesView |
| IT-07 | Cambiar estado de actividad | Estado actualizado correctamente |
| IT-08 | Reemplazar entidades vinculadas | Links antiguos eliminados y nuevos creados |
| IT-09 | Revalidación después de actualización | Todas las vistas afectadas muestran los cambios |
| IT-10 | Eliminar actividad desde ActivityEntry | Registro marcado como eliminado |
| IT-11 | Revalidación tras eliminación | Actividad deja de mostrarse en el feed |
| IT-12 | Eliminación de actividad con múltiples links | Todas las entidades afectadas son actualizadas |
| IT-13 | Cargar segunda página mediante cursor | Registros adicionales recuperados correctamente |
| IT-14 | Navegar múltiples páginas consecutivas | Sin registros duplicados ni omitidos |
| IT-15 | Llegar a la última página | nextCursor igual a null |
| IT-16 | Crear → Editar → Eliminar actividad | Todo el ciclo funciona correctamente |
| IT-17 | Crear actividad y visualizarla desde ActivitiesSection | Información visible en la entidad correspondiente |
| IT-18 | Modificar actividad vinculada a múltiples entidades | Todas las entidades muestran la información actualizada |

---

# 11. Riesgos

| Riesgo | Impacto | Probabilidad | Mitigación |
|----------|----------|--------------|-------------|
| Errores de sincronización entre UI y backend | Alto | Media | Validar flujos completos |
| Problemas en revalidatePath | Alto | Media | Verificar actualización de vistas |
| Inconsistencia de links N:M | Alto | Media | Validar registros en crm_ActivityLinks |
| Cambios en esquema Prisma | Medio | Baja | Mantener migraciones actualizadas |
| Datos de prueba insuficientes | Medio | Baja | Preparar dataset mínimo controlado |

---

# 12. Cronograma

| Actividad | Fecha | Responsable |
|------------|---------|-------------|
| Elaboración del plan | 02/06/2026 | @Larcem |
| Preparación del entorno | 03/06/2026 | Todos |
| Ejecución de pruebas CRUD | 04/06/2026 | @Larcem |
| Ejecución de pruebas UI | 04/06/2026 | @S-kkipie y @SebasZ03 |
| Pruebas de wrappers | 05/06/2026 | @UJKMjuandi y @YoelLeon |
| Consolidación de resultados | 05/06/2026 | Todos |
| Elaboración de informe final | 06/06/2026 | @Larcem |

---

# 13. Entregables

| Entregable | Responsable |
|------------|-------------|
| Plan de Pruebas de Integración | @Larcem |
| Evidencias de ejecución | Todos |
| Registro de defectos encontrados | Todos |
| Informe de resultados | @Larcem |
| Validación final del módulo | Equipo completo |
