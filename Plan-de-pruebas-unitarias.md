# Plan de Pruebas Unitarias — Módulo CRM Activities

## 1. Introducción

El presente documento define la planificación de pruebas unitarias para el módulo **CRM Activities** de la aplicación NextCRM. Este módulo proporciona seguimiento de actividades (notas, llamadas, correos, reuniones y tareas) vinculadas a las cinco entidades principales del CRM: Accounts, Contacts, Leads, Opportunities y Contracts.

El objetivo es validar que cada componente del módulo funcione de manera independiente, cubriendo acciones server (CRUD), componente UI ( ActivitiesView, ActivityForm, ActivityEntry), paginación con cursor compuesto y revalidación de paths.

---

## 2. Objetivos

- Verificar el funcionamiento correcto de los 4 server actions: `getActivitiesByEntity`, `createActivity`, `updateActivity` y `deleteActivity`
- Validar la lógica de paginación con cursor compuesto `(date, id)` en `getActivitiesByEntity`
- Validar la creación y gestión de `crm_ActivityLinks` en operaciones de creación y actualización
- Verificar que cada mutación revalida el path correcto del CRM entity
- Validar el comportamiento de los 3 componentes UI: `ActivitiesView`, `ActivityForm` y `ActivityEntry`
- Detectar errores en etapas tempranas antes de la integración
- Garantizar estabilidad del código y mantenibilidad del sistema

---

## 3. Alcance

### 3.1 Módulos bajo prueba

| Módulo | Descripción | Archivos |
|--------|-------------|----------|
| **Server Actions** | Lógica de negocio en capa server | 4 archivos en `actions/crm/activities/` |
| **Componentes UI** | Lógica real de render/estado | 3 archivos en `components/crm/activities/` |
| **Wrappers de entidad** | Fetch server + render ActivitiesView | 5 archivos ActivitiesSection.tsx |
| **Modelo de datos** | Esquema Prisma | `prisma/schema.prisma` |
| **Authorization** | Permisos de lectura/escritura | `lib/authz/` |

### 3.2 Detalle de componentes a probar

**Server Actions:**

- `actions/crm/activities/get-activities-by-entity.ts` — feed con paginación cursor
- `actions/crm/activities/create-activity.ts` — creación + links + revalidatePath
- `actions/crm/activities/update-activity.ts` — actualización + replace links + revalidatePath múltiple
- `actions/crm/activities/delete-activity.ts` — soft-delete + revalidatePath por link

**Componentes UI (lógica real):**

- `components/crm/activities/ActivitiesView.tsx` — feed con estado local, paginación "Load more", callbacks optimistas
- `components/crm/activities/ActivityForm.tsx` — Sheet create/edit, validación, auto-status por tipo, metadata JSONB
- `components/crm/activities/ActivityEntry.tsx` — fila con icono/tipo, badge/estado, tooltip timestamp, edit/delete inline

**Wrappers por entidad (5 archivos — stateless, solo fetch + render):**

- `app/[locale]/(routes)/crm/accounts/[accountId]/components/ActivitiesSection.tsx`
- `app/[locale]/(routes)/crm/contacts/[contactId]/components/ActivitiesSection.tsx`
- `app/[locale]/(routes)/crm/leads/[leadId]/components/ActivitiesSection.tsx`
- `app/[locale]/(routes)/crm/opportunities/[opportunityId]/components/ActivitiesSection.tsx`
- `app/[locale]/(routes)/crm/contracts/[contractId]/components/ActivitiesSection.tsx`

### 3.3 Fuera del alcance

- Pruebas de integración con base de datos real
- Pruebas de rendimiento (load testing)
- Pruebas E2E
- Pruebas de interfaz gráfica (visual regression)
- Pruebas de API HTTP

---

## 4. Estrategia de Pruebas

### 4.1 Enfoque

Se aplicarán pruebas unitarias sobre cada componente de manera aislada, utilizando **Jest** como framework de ejecución y **jest-mock** para simular dependencias (Prisma client, next/cache revalidatePath, auth session).

Para components UI se utiliza **React Testing Library** para pruebas de renderizado, eventos y estado.

### 4.2 Tipos de pruebas a ejecutar

- **Unit tests** — funciones y métodos individuales
- **Snapshot tests** — validación de estructura de componentes
- **Logic tests** — lógica de paginación, cursor, condiciones

### 4.3 Conceptos clave del módulo

| Concepto | Descripción |
|----------|-------------|
| Cursor pagination | `{ date: ISO string, id: uuid }` compuesto para orden estable |
| Soft-delete | `deletedAt` timestamp, no se elimina el registro físicamente |
| N:M links | Una activity puede vincularse a múltiples entidades via `crm_ActivityLinks` |
| Multi-path revalidation | Update/delete revalida todos los paths afectados (old + new links) |
| Activity types | `call`, `meeting`, `note`, `email` |
| Activity statuses | `scheduled`, `completed`, `cancelled` |
| Metadata JSONB | Almacena datos específicos del tipo (ej: `subject` para emails) |

### 4.4 Dependencias simuladas (mocks)

```
- @/lib/prisma          → prismadb (mocked)
- @/lib/auth-server    → getSession (mocked)
- next/cache            → revalidatePath (mocked/jest fn)
- date-fns              → formatDistanceToNow (mocked para tiempo estable)
```

---

## 5. Organización y Roles

### 5.1 Equipo de trabajo

| Colaborador | Rol en el proyecto |
|-------------|-------------------|
| **@Larcem** | Desarrollador — Server Actions |
| **@S-kkipie** | Desarrollador — Componentes UI |
| **@SebasZ03** | Desarrollador — Componentes UI |
| **@UJKMjuandi** | Desarrollador — Wrappers ActivitiesSection |
| **@YoelLeon** | Desarrollador — Wrappers ActivitiesSection |
| **@ynoacamino** | Revisión y consistencia |

### 5.2 Distribución de trabajo

| Miembro | Archivos asignados | Casos de prueba | Tiempo estimado |
|---------|-------------------|-----------------|-----------------|
| **@Larcem** | Server Actions: `get-activities-by-entity.ts`, `create-activity.ts`, `update-activity.ts`, `delete-activity.ts` | CT-01 al CT-34 (34 casos) | 6 horas |
| **@S-kkipie** | Componente UI: `ActivitiesView.tsx`, `ActivityForm.tsx` | CT-35 al CT-65 (31 casos) | 5 horas |
| **@SebasZ03** | Componente UI: `ActivityEntry.tsx` | CT-66 al CT-82 (17 casos) | 3 horas |
| **@UJKMjuandi** | Wrappers ActivitiesSection: Accounts, Contacts, Leads, Opportunities, Contracts | Tests de integración y smoke tests | 2 horas |
| **@YoelLeon** | Wrappers ActivitiesSection: Accounts, Contacts, Leads, Opportunities, Contracts | Tests de integración y smoke tests | 2 horas |

### 5.3 Historial de horas por sección

| Sección | Responsables | Horas estimadas |
|---------|--------------|-----------------|
| Server Actions (4 archivos) | @Larcem | 6 h |
| ActivitiesView + ActivityForm | @S-kkipie | 5 h |
| ActivityEntry | @SebasZ03 | 3 h |
| ActivitiesSection wrappers (5 archivos) | @UJKMjuandi, @YoelLeon | 2 h c/u |
| Revisión y merge | @Larcem, @S-kkipie | 2 h |
| **Total** | | **~20 horas** |

---

## 6. Recursos y Herramientas

| Herramienta | Propósito |
|-------------|-----------|
| **Jest** | Ejecución de tests unitarios |
| **React Testing Library** | Tests de componentes React |
| **jest-mock** | Simulación de módulos y funciones |
| **TypeScript** | Lenguaje del proyecto |
| **Vitest** | Alternativa si el proyecto usa Vitest (verificar `package.json`) |

---

## 7. Ambiente de Pruebas

| Recurso | Configuración |
|---------|---------------|
| Directorio de tests | `actions/crm/activities/__tests__/` y `components/crm/activities/__tests__/` |
| Framework | Jest (verificar `package.json` para confirmar) |
| Mocking strategy | Mock por archivo con `jest.mock()` a nivel de módulo |
| Variables de entorno | No requieren base de datos real — todo mockeado |

---

## 8. Criterios de Inicio

Las pruebas unitarias iniciarán cuando:

- Los archivos del módulo estén completamente implementados
- El código compile sin errores (`npm run build` succeeds)
- Existan todos los server actions y componentes listados
- El entorno de testing esté configurado (`jest.config.ts` existente)
- Los mocks necesarios estén identificados

---

## 9. Criterios de Finalización

Las pruebas finalizarán cuando:

- Todas las pruebas unitarias sean ejecutadas (100% pass rate)
- No existan errores críticos (solo warnings menores aceptables)
- La cobertura mínima alcance el **80%** para el módulo
- Los resultados estén documentados en este plan
- Todos los entregables estén completos

---

## 10. Casos de Prueba

### 10.1 Server Actions

#### 10.1.1 `getActivitiesByEntity`

| # | Caso de prueba | Entrada | Resultado esperado | Responsable |
|---|----------------|---------|-------------------|--------------|
| CT-01 | Retorna array vacío cuando el usuario no está autenticado | `entityType="account"`, sin sesión | `{ data: [], nextCursor: null }`, sin query a BD | @Larcem |
| CT-02 | Retorna array vacío cuando el usuario no tiene permisos sobre la entidad | `entityType="account"`, usuario sin acceso | `{ data: [], nextCursor: null }`, sin query a activities | @Larcem |
| CT-03 | Retorna actividades cuando el usuario tiene acceso a la entidad | `entityType="account"`, usuario con rol `user` | Array con actividades y cursor o null | @Larcem |
| CT-04 | Manager puede leer actividades de cualquier entidad | `entityType="account"`, rol `manager` | Actividades visibles | @Larcem |
| CT-05 | Sin actividades asociadas retorna data vacío | `entityType="account"` sin links | `{ data: [], nextCursor: null }` | @Larcem |
| CT-06 | Paginación: primera página retorna cursor válido | Sin cursor, 25+ registros | `nextCursor: { date, id }` | @Larcem |
| CT-07 | Paginación: última página retorna cursor null | Cursor de última página | `nextCursor: null` | @Larcem |
| CT-08 | Paginación: segunda página usa cursor de forma correcta | Cursor válido de página anterior | Registros siguientes ordenados por `date desc, id desc` | @Larcem |
| CT-09 | Filtra actividades eliminadas (soft-delete) | Activity con `deletedAt` no null | No incluida en resultados | @Larcem |
| CT-10 | Incluye created_by_user y links en el resultado | Activity con relaciones | Objeto con `created_by_user` y `links` | @Larcem |
| CT-11 | Error de base de datos retorna estructura válida con data vacío | Prisma lanza excepción | `{ data: [], nextCursor: null }` sin lanzar | @Larcem |

#### 10.1.2 `createActivity`

| # | Caso de prueba | Entrada | Resultado esperado | Responsable |
|---|----------------|---------|-------------------|--------------|
| CT-12 | Crea actividad exitosamente con link único | Payload con `type="note"`, `links=[{entityType:"account",entityId}]` | Actividad creada en BD, links creados, revalidatePath llamado | @Larcem |
| CT-13 | Crea actividad sin sesión retorna error | Sin session | `{ error: "Unauthorized" }` | @Larcem |
| CT-14 | Crea actividad con múltiples links | Payload con 2+ links | Todos los links insertados en `crm_ActivityLinks` | @Larcem |
| CT-15 | Crea actividad con metadata (email con subject) | Payload con `type="email"`, `metadata: {subject}` | Metadata guardado en JSONB | @Larcem |
| CT-16 | Crea actividad sin metadata guarda null | Payload sin metadata | `metadata: null` en base de datos | @Larcem |
| CT-17 | Revalida path correcto para cada link después de crear | Payload con links múltiples | `revalidatePath` llamado por cada link único | @Larcem |
| CT-18 | El resultado incluye created_by_user y links | Tras creación exitosa | Objeto con relaciones completas | @Larcem |
| CT-19 | Error de transacción retorna mensaje de error | Prisma lanza error | `{ error: "Failed to create activity" }` | @Larcem |

#### 10.1.3 `updateActivity`

| # | Caso de prueba | Entrada | Resultado esperado | Responsable |
|---|----------------|---------|-------------------|--------------|
| CT-20 | Actualiza título exitosamente | `{ id, title: "nuevo" }` | Título actualizado, links preservados | @Larcem |
| CT-21 | Actualiza status de scheduled a completed | `{ id, status: "completed" }` | Status actualizado, `updatedBy` seteado | @Larcem |
| CT-22 | Reemplaza links completamente | `{ id, links: [{entityType:"contact",entityId}] }` | Links antiguos eliminados, nuevos insertados | @Larcem |
| CT-23 | No modifica links si no se envían en payload | `{ id, title }` (sin links) | Links originales intactos | @Larcem |
| CT-24 | Revalida paths old y new tras cambio de links | Links modificados | `revalidatePath` llamado para entityId old y new | @Larcem |
| CT-25 | Sin sesión retorna error | Sin session | `{ error: "Unauthorized" }` | @Larcem |
| CT-26 | Actividad no existente retorna error | ID inexistente | Error en transacción | @Larcem |
| CT-27 | Resultado incluye created_by_user y links actualizados | Tras actualización | Objeto con relaciones completas | @Larcem |
| CT-28 | Error de base de datos retorna mensaje de error | Prisma lanza excepción | `{ error: "Failed to update activity" }` | @Larcem |

#### 10.1.4 `deleteActivity`

| # | Caso de prueba | Entrada | Resultado esperado | Responsable |
|---|----------------|---------|-------------------|--------------|
| CT-29 | Soft-delete exitoso | `activityId` válido | `deletedAt` actualizado, `deletedBy` seteado, links preservados | @Larcem |
| CT-30 | Sin sesión retorna error | Sin session | `{ error: "Unauthorized" }` | @Larcem |
| CT-31 | Revalida todos los paths de links tras soft-delete | Activity con múltiples links | `revalidatePath` llamado por cada entity | @Larcem |
| CT-32 | Actividad no existente retorna error | ID inexistente | Error en transacción | @Larcem |
| CT-33 | Actividad ya eliminada (soft-delete previo) no vuelve a eliminar | `deletedAt` ya existe | No lanza error, revalida paths existentes | @Larcem |
| CT-34 | Error de base de datos retorna mensaje de error | Prisma lanza excepción | `{ error: "Failed to delete activity" }` | @Larcem |

---

### 10.2 Componentes UI

#### 10.2.1 `ActivitiesView`

| # | Caso de prueba | Entrada | Resultado esperado | Responsable |
|---|----------------|---------|-------------------|--------------|
| CT-35 | Renderiza mensaje vacío cuando no hay actividades | `initialData: { data: [], nextCursor: null }` | Mensaje "No activities yet" visible | @S-kkipie |
| CT-36 | Renderiza lista de actividades correctamente | `initialData` con 3 actividades | 3 `<ActivityEntry>` renderizados | @S-kkipie |
| CT-37 | Botón "Log activity" abre ActivityForm | Click en botón | `setCreateOpen(true)` llamado | @S-kkipie |
| CT-38 | Botón "Load more" aparece cuando existe cursor | `cursor` no null | Botón visible | @S-kkipie |
| CT-39 | Botón "Load more" no aparece en última página | `cursor` null | Botón no visible | @S-kkipie |
| CT-40 | Load more llama `getActivitiesByEntity` con cursor | Click en botón | Acción invocada con cursor actual | @S-kkipie |
| CT-41 | Load more append results al estado existente | Resultados previos + nuevos | Estado concatenado correctamente | @S-kkipie |
| CT-42 | onCreated agrega nueva actividad al inicio del feed | Nueva actividad | Prepended al estado | @S-kkipie |
| CT-43 | onUpdated reemplaza actividad en el feed | Actividad actualizada | Reemplaza por ID | @S-kkipie |
| CT-44 | onDeleted elimina actividad del feed | ID eliminado | Filtrado del estado | @S-kkipie |
| CT-45 | Loading state deshabilita botón Load more | `isPending: true` | Botón deshabilitado con texto "Loading..." | @S-kkipie |

#### 10.2.2 `ActivityForm`

| # | Caso de prueba | Entrada | Resultado esperado | Responsable |
|---|----------------|---------|-------------------|--------------|
| CT-46 | Renderiza Sheet al abrir (open=true) | `open: true` | Sheet visible | @S-kkipie |
| CT-47 | Título "Log Activity" en modo creación | `activity: undefined` | Título correcto | @S-kkipie |
| CT-48 | Título "Edit Activity" en modo edición | `activity` proporcionado | Título correcto | @S-kkipie |
| CT-49 | Select tipo muestra opciones call/meeting/note/email | Tipo inicial | 4 opciones visibles | @S-kkipie |
| CT-50 | Cambiar tipo actualiza campos visibles | Cambiar tipo a `email` | Campo email subject aparece | @S-kkipie |
| CT-51 | Campo duration visible solo para call y meeting | Tipo `call` | Campo duration visible | @S-kkipie |
| CT-52 | Campo outcome visible solo para call y meeting | Tipo `meeting` | Campo outcome visible | @S-kkipie |
| CT-53 | Campo email subject visible solo para tipo email | Tipo `email` | Campo subject visible | @S-kkipie |
| CT-54 | Submit sin título muestra toast error | Título vacío | toast error "Title is required" | @S-kkipie |
| CT-55 | Submit sin date muestra toast error | Date vacío | toast error "Date is required" | @S-kkipie |
| CT-56 | Submit con datos válidos llama createActivity | Datos completos | Acción invocada | @S-kkipie |
| CT-57 | Submit en edit mode llama updateActivity | `activity` proporcionado | Acción correcta invocada | @S-kkipie |
| CT-58 | Toast success tras creación exitosa | Respuesta exitosa | "Activity logged" | @S-kkipie |
| CT-59 | Toast success tras actualización exitosa | Respuesta exitosa | "Activity updated" | @S-kkipie |
| CT-60 | Toast error en creación fallida | Respuesta con error | toast error con mensaje | @S-kkipie |
| CT-61 | onSaved y onOpenChange(false) tras éxito | Respuesta exitosa | Sheet se cierra | @S-kkipie |
| CT-62 | Botón Cancel cierra Sheet sin acción | Click en Cancel | `onOpenChange(false)` | @S-kkipie |
| CT-63 | Auto-set status según tipo en modo creación | Tipo `note` | Status = `completed` por defecto | @S-kkipie |
| CT-64 | Auto-set no modifica status en modo edición | Tipo `note`, edit mode | Status original preservado | @S-kkipie |
| CT-65 | Campo duration acepta solo números | Input no numérico | Parser correcto | @S-kkipie |

#### 10.2.3 `ActivityEntry`

| # | Caso de prueba | Entrada | Resultado esperado | Responsable |
|---|----------------|---------|-------------------|--------------|
| CT-66 | Renderiza icono correcto según tipo | `type: "call"` | Icono Phone visible | @SebasZ03 |
| CT-67 | Renderiza icono meeting con Users | `type: "meeting"` | Icono Users visible | @SebasZ03 |
| CT-68 | Renderiza icono note con FileText | `type: "note"` | Icono FileText visible | @SebasZ03 |
| CT-69 | Renderiza icono email con Mail | `type: "email"` | Icono Mail visible | @SebasZ03 |
| CT-70 | Badge muestra tipo correcto | `type: "call"` | Badge "Call" | @SebasZ03 |
| CT-71 | Badge muestra status con variante correcta | `status: "completed"` | Badge variant "default" | @SebasZ03 |
| CT-72 | Timestamp relativo visible | Fecha cualquiera | Texto `formatDistanceToNow` visible | @SebasZ03 |
| CT-73 | Tooltip muestra fecha completa en locale | Hover sobre timestamp | Fecha completa visible | @SebasZ03 |
| CT-74 | Botón edit abre ActivityForm en edit mode | Click en lápiz | `setEditOpen(true)` | @SebasZ03 |
| CT-75 | Botón delete muestra AlertDialog | Click en trash | AlertDialog visible | @SebasZ03 |
| CT-76 | Confirmación delete llama deleteActivity | Confirmar AlertDialog | Acción invocada con ID | @SebasZ03 |
| CT-77 | onDeleted llamado tras deleteActivity exitoso | Respuesta exitosa | Callback con ID | @SebasZ03 |
| CT-78 | Descripción renderiza si existe | `description: "texto"` | Párrafo visible | @SebasZ03 |
| CT-79 | Outcome renderiza si existe | `outcome: "resultado"` | Texto "Outcome: resultado" visible | @SebasZ03 |
| CT-80 | Descripción truncada a 2 líneas | Descripción larga | `line-clamp-2` aplicado | @SebasZ03 |
| CT-81 | Loading state deshabilita botones | `deleting: true` | Botón delete deshabilitado | @SebasZ03 |
| CT-82 | Toast error en delete fallido | Respuesta con error | toast error | @SebasZ03 |

---

### 10.3 Wrappers ActivitiesSection

| # | Caso de prueba | Descripción | Responsable |
|---|----------------|-------------|--------------|
| CT-83 | Smoke test Accounts ActivitiesSection | Renderiza sin errores en page de account | @UJKMjuandi |
| CT-84 | Smoke test Contacts ActivitiesSection | Renderiza sin errores en page de contact | @UJKMjuandi |
| CT-85 | Smoke test Leads ActivitiesSection | Renderiza sin errores en page de lead | @UJKMjuandi |
| CT-86 | Smoke test Opportunities ActivitiesSection | Renderiza sin errores en page de opportunity | @YoelLeon |
| CT-87 | Smoke test Contracts ActivitiesSection | Renderiza sin errores en page de contract | @YoelLeon |
| CT-88 | Flujo completo create → edit → delete | Integration test across all server actions | @Larcem |

### 10.4 Casos de Integración

| # | Caso de prueba | Descripción | Responsable |
|---|----------------|-------------|--------------|
| CT-89 | Links múltiples se revalidan correctamente | Crear actividad con 2+ links y verificar revalidatePath llamado para cada uno | @Larcem |
| CT-90 | Cursor pagination estables | Verificar que el cursor `(date, id)` recupera resultados consistentes | @Larcem |

---

## 11. Riesgos

| Riesgo | Impacto | Probabilidad | Mitigación |
|--------|---------|--------------|------------|
| Cambios en API de Prisma rompen mocks | Alto | Media | Usar `as any` consistentemente como en el código existente |
| `revalidatePath` no es capturable en tests | Alto | Media | Mockear `next/cache` como jest.fn y verificar llamadas |
| Componentes UI requieren entorno Next.js real | Medio | Baja | Usar render de RTL sin server components |
| Cobertura insuficiente por dependencias externas | Alto | Media | Mockear thoroughly auth-server y prisma |
| Desincronización entre miembros por cambios en producción | Medio | Media | Communicar cambios via canal dedicado antes de implementar |
| Retraso de un miembro bloquea la entrega final | Alto | Media | Cada miembro trabaja en archivos independientes sin dependencias cruzadas |

---

## 12. Cronograma

| Actividad | Fecha | Responsable | Entregable |
|-----------|-------|-------------|------------|
| Análisis y planificación | 28/05/2026 | @Larcem | Este documento |
| Implementación server action tests | 29/05/2026 | @Larcem | `__tests__/*.test.ts` para los 4 server actions |
| Implementación ActivitiesView + ActivityForm | 30/05/2026 | @S-kkipie | Tests para ambos componentes UI |
| Implementación ActivityEntry | 30/05/2026 | @SebasZ03 | Tests para ActivityEntry |
| Implementación ActivitiesSection wrappers | 30/05/2026 | @UJKMjuandi, @YoelLeon | Smoke tests para los 5 wrappers |
| Ejecución y ajuste | 31/05/2026 | Todos | Reporte de cobertura |
| Documentación final | 01/06/2026 | @Larcem | Documento de resultados |

---

## 13. Entregables por miembro

| Entregable | Responsable | Archivos |
|------------|-------------|----------|
| Tests `getActivitiesByEntity` | @Larcem | `get-activities-by-entity.test.ts` |
| Tests `createActivity` | @Larcem | `create-activity.test.ts` |
| Tests `updateActivity` | @Larcem | `update-activity.test.ts` |
| Tests `deleteActivity` | @Larcem | `delete-activity.test.ts` |
| Tests `ActivitiesView` + `ActivityForm` | @S-kkipie | `ActivitiesView.test.ts`, `ActivityForm.test.ts` |
| Tests `ActivityEntry` | @SebasZ03 | `ActivityEntry.test.ts` |
| Tests wrappers ActivitiesSection | @UJKMjuandi, @YoelLeon | 5 archivos de smoke test |
| Reporte de cobertura | @Larcem | Output Jest `--coverage` |
| Registro de defectos | Todos | Issues en los tests |
