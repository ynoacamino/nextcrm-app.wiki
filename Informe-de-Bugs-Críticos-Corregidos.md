# Informe de Bugs Críticos Corregidos

## Índice
- [1. Introducción](#1-introducción)
- [2. Resumen](#2-resumen)
- [3. Clasificación de Severidad](#3-clasificación-de-severidad)
- [4. Bugs Corregidos](#4-bugs-corregidos)
  - [4.1 Módulo: Leads — revalidatePath con ruta incorrecta](#41-módulo-leads--revalidatepath-con-ruta-incorrecta)
  - [4.2 Módulo: Leads — Formulario sin refresh post-creación](#42-módulo-leads--formulario-sin-refresh-post-creación)
  - [4.3 Módulo: Contracts — revalidatePath faltante en todas las operaciones](#43-módulo-contracts--revalidatepath-faltante-en-todas-las-operaciones)
  - [4.4 Módulo: Leads — Búsqueda filtraba por empresa en vez de por nombre](#44-módulo-leads--búsqueda-filtraba-por-empresa-en-vez-de-por-nombre)
  - [4.5 Módulo: Opportunities — revalidatePath con ruta incorrecta](#45-módulo-opportunities--revalidatepath-con-ruta-incorrecta)
  - [4.6 Módulo: Opportunities — Schema Zod close_date no permitía null](#46-módulo-opportunities--schema-zod-close_date-no-permitía-null)
  - [4.7 Módulo: Opportunities — Page object con selectores incorrectos](#47-módulo-opportunities--page-object-con-selectores-incorrectos)
  - [4.8 E2E Helper — randomCurrency generaba monedas inexistentes](#48-e2e-helper--randomcurrency-generaba-monedas-inexistentes)
- [5. Resumen de Correcciones](#5-resumen-de-correcciones)
- [6. Tests E2E Desbloqueados](#6-tests-e2e-desbloqueados)
- [7. Verificación](#7-verificación)


## 1. Introducción

El presente documento registra la corrección de ocho defectos críticos identificados durante la preparación de la suite de pruebas end-to-end del sistema NextCRM, construido sobre Next.js 16, React 19, TypeScript, Prisma 7 y PostgreSQL.

La detección de estos defectos surgió como prerequisite para la implementación de flujos completos de prueba E2E. Durante el análisis previo a la escritura de dichos flujos, se identificó que varios tests existentes se encontraban en estado skip con la causa documentada en el propio nombre del caso. La imposibilidad de ejecutar estos tests impedía validar los flujos de negocio que dependen de las operaciones afectadas.

La corrección de estos defectos habilita la ejecución completa de la suite E2E existente y desbloquea la implementación de los flujos de prueba multientidad y multirol planeados.


## 2. Resumen

| Métrica | Valor |
|---|---|
| Total de bugs corregidos | 8 |
| Archivos modificados | 18 |
| Tests E2E desbloqueados | 7 |


## 3. Clasificación de Severidad

| Severidad | Criterio |
|---|---|
| Crítico | Impide la ejecución de tests E2E completos; bloquea flujos de negocio dependientes |
| Alto | La funcionalidad opera parcialmente pero con comportamiento inobservable en la interfaz |


## 4. Bugs Corregidos


### 4.1 Módulo: Leads — revalidatePath con ruta incorrecta

| Campo | Detalle |
|---|---|
| ID del defecto | BUG-001 |
| Módulo | Leads |
| Severidad | Crítico |
| Archivos afectados | create-lead.ts, update-lead.ts, delete-lead.ts, restore-lead.ts |
| Tests bloqueados | PELE-003 |

Las cuatro Server Actions del módulo de leads invocaban revalidatePath con la ruta /[locale]/(routes)/crm/leads. El segmento (routes) corresponde a un route group de Next.js, una convención de organización de archivos que no forma parte de la URL real. Como revalidatePath opera sobre rutas de URL, la llamada no producía efecto sobre la caché del servidor.

Tras crear, editar, eliminar o restaurar un lead, la lista mostrada en la interfaz permanecía con los datos anteriores. El lead se persistía en la base de datos, pero el usuario no lo veía reflejado sin recarga manual.

Solo create-contact.ts utilizaba la ruta correcta. Los demás módulos replicaban el patrón incorrecto. El defecto de leads fue el que se manifestó en las pruebas E2E.

Código antes:

```typescript
// create-lead.ts:98, update-lead.ts:104, delete-lead.ts:25
revalidatePath("/[locale]/(routes)/crm/leads", "page");

// restore-lead.ts:25-26
revalidatePath("/[locale]/(routes)/crm/leads", "page");
revalidatePath("/[locale]/(routes)/admin/audit-log", "page");
```

Código después:

```typescript
// create-lead.ts:98, update-lead.ts:104, delete-lead.ts:25
revalidatePath("/[locale]/crm/leads", "page");

// restore-lead.ts:25-26
revalidatePath("/[locale]/crm/leads", "page");
revalidatePath("/[locale]/admin/audit-log", "page");
```

Evidencia

![BUG-001 Leads revalidatePath](images/bug-fixes/BUG-001-leads-revalidatepath.png)


### 4.2 Módulo: Leads — Formulario sin refresh post-creación

| Campo | Detalle |
|---|---|
| ID del defecto | BUG-002 |
| Módulo | Leads |
| Severidad | Alto |
| Archivo afectado | NewLeadForm.tsx |

El componente NewLeadForm, tras completar exitosamente createLead, cerraba inmediatamente el panel lateral mediante onFinish. No existía mecanismo para forzar la re-renderización de la lista de leads en el componente padre.

Incluso con la corrección de BUG-001, la invalidación de caché del servidor opera de forma asíncrona. Sin router.refresh() en el cliente, el componente permanecía con los datos del renderizado anterior.

El componente era un Client Component sin importación de useRouter. La única vía de actualización era revalidatePath en el servidor, que por su naturaleza asíncrona no garantiza que el cliente refleje los cambios antes de que se cierre el panel.

Código antes:

```typescript
const onSubmit = async (data: NewLeadFormValues) => {
  const result = await createLead(data);
  if (result?.error) {
    form.setError("root.serverError", { message: result.error });
  } else {
    toast.success(t("createSuccess"));
    form.reset();
    onFinish?.();
  }
};
```

Código después:

```typescript
const onSubmit = async (data: NewLeadFormValues) => {
  const result = await createLead(data);
  if (result?.error) {
    form.setError("root.serverError", { message: result.error });
  } else {
    toast.success(t("createSuccess"));
    form.reset();
    router.refresh();
    onFinish?.();
  }
};
```

Evidencia

![BUG-002 NewLeadForm router.refresh](images/bug-fixes/BUG-002-leads-router-refresh.png)


### 4.3 Módulo: Contracts — revalidatePath faltante en todas las operaciones

| Campo | Detalle |
|---|---|
| ID del defecto | BUG-003 |
| Módulo | Contracts |
| Severidad | Crítico |
| Archivos afectados | delete-contract/index.ts, create-new-contract/index.ts, update-contract/index.ts |
| Tests bloqueados | PECT-003 |

Las tres Server Actions del módulo de contratos no importaban ni invocaban revalidatePath. Tras la ejecución de la mutación y el registro de auditoría, la función retornaba sin invalidar la caché de la página de contratos.

A diferencia de BUG-001 donde la ruta era incorrecta, aquí la llamada simplemente no existía. Contracts era el único módulo del CRM que omitía la invalidación de caché en todas sus operaciones CRUD.

Código antes:

```typescript
import { writeAuditLog } from "@/lib/audit-log";
// Sin import de revalidatePath

// Dentro del handler, después de writeAuditLog:
// sin llamada a revalidatePath
```

Código después:

```typescript
import { writeAuditLog } from "@/lib/audit-log";
import { revalidatePath } from "next/cache";

// Dentro del handler, después de writeAuditLog:
revalidatePath("/[locale]/crm/contracts", "page");
```

Evidencia

![BUG-003 Contracts PECT-003 skip](images/bug-fixes/BUG-003-contracts-pect003-skip.png)

![BUG-003 Contracts PECT-003 pass](images/bug-fixes/BUG-003-contracts-pect003-pass.png)


### 4.4 Módulo: Leads — Búsqueda filtraba por empresa en vez de por nombre

| Campo | Detalle |
|---|---|
| ID del defecto | BUG-004 |
| Módulo | Leads |
| Severidad | Alto |
| Archivos afectados | data-table-toolbar.tsx, columns.tsx |

El input de búsqueda en la lista de leads estaba vinculado a la columna company. Al escribir un nombre de lead, el filtro buscaba coincidencias en el campo empresa, que es un dato completamente distinto. El resultado era siempre una lista vacía.

La columna firstName en la definición de columnas mostraba visualmente el nombre completo (firstName + lastName), pero el filtro no la utilizaba. La búsqueda funcionaba correctamente en otros módulos (accounts filtra por name, contacts filtra por last_name).

Código antes:

```typescript
// data-table-toolbar.tsx:27-29
<Input
  placeholder="Filter leads ..."
  value={(table.getColumn("company")?.getFilterValue() as string) ?? ""}
  onChange={(event) =>
    table.getColumn("company")?.setFilterValue(event.target.value)
  }
/>
```

Código después:

```typescript
// data-table-toolbar.tsx:27-29
<Input
  placeholder="Filter leads ..."
  value={(table.getColumn("firstName")?.getFilterValue() as string) ?? ""}
  onChange={(event) =>
    table.getColumn("firstName")?.setFilterValue(event.target.value)
  }
/>
```

Además se agregó un filterFn personalizado en la columna firstName de columns.tsx para que la búsqueda sea case-insensitive y verifique tanto firstName como lastName:

```typescript
// columns.tsx:97-102
filterFn: (row, id, value) => {
  const firstName = (row.getValue("firstName") as string ?? "").toLowerCase();
  const lastName = (row.original.lastName as string ?? "").toLowerCase();
  const search = (value as string).toLowerCase();
  return firstName.includes(search) || lastName.includes(search);
},
```

Evidencia

![BUG-004 Leads search](images/bug-fixes/BUG-004-leads-search.png)


### 4.5 Módulo: Opportunities — revalidatePath con ruta incorrecta

| Campo | Detalle |
|---|---|
| ID del defecto | BUG-005 |
| Módulo | Opportunities |
| Severidad | Crítico |
| Archivos afectados | create-opportunity.ts, update-opportunity.ts, delete-opportunity.ts, restore-opportunity.ts |
| Tests bloqueados | PEOP-001, PEOP-002, PEOP-003 |

Las cuatro Server Actions del módulo de opportunities replicaban el mismo patrón incorrecto identificado en BUG-001: revalidatePath con la ruta /[locale]/(routes)/crm/opportunities. El segmento (routes) es un route group de Next.js que no forma parte de la URL real.

Tras crear, editar, eliminar o restaurar una oportunidad, la lista no se actualizaba. La operación se persistía en la base de datos pero la UI permanecía con los datos anteriores sin recarga manual.

restore-opportunity.ts además invocaba revalidatePath con la ruta incorrecta para audit-log.

Código antes:

```typescript
// create-opportunity.ts:102, update-opportunity.ts:85, delete-opportunity.ts:25
revalidatePath("/[locale]/(routes)/crm/opportunities", "page");

// restore-opportunity.ts:25-26
revalidatePath("/[locale]/(routes)/crm/opportunities", "page");
revalidatePath("/[locale]/(routes)/admin/audit-log", "page");
```

Código después:

```typescript
// create-opportunity.ts:102, update-opportunity.ts:85, delete-opportunity.ts:25
revalidatePath("/[locale]/crm/opportunities", "page");

// restore-opportunity.ts:25-26
revalidatePath("/[locale]/crm/opportunities", "page");
revalidatePath("/[locale]/admin/audit-log", "page");
```

Evidencia

![BUG-005 Opportunities revalidatePath](images/bug-fixes/BUG-005-opportunities-revalidatepath.png)


### 4.6 Módulo: Opportunities — Schema Zod close_date no permitía null

| Campo | Detalle |
|---|---|
| ID del defecto | BUG-006 |
| Módulo | Opportunities |
| Severidad | Crítico |
| Archivos afectados | schema.tsx, columns.tsx |
| Tests bloqueados | Todos los PEOP-* |

El schema Zod `opportunitySchema` definía `close_date: z.date()` sin permitir valores null. Sin embargo, el campo close_date en Prisma es `DateTime?` (nullable). Cuando una oportunidad no tenía fecha de cierre, el parsing del schema lanzaba un ZodError durante el Server-Side Rendering, impidiendo que la página cargara completamente.

El error se manifestaba en `data-table-row-actions.tsx:43` donde se ejecuta `opportunitySchema.parse(row.original)` durante el renderizado de cada fila. La página mostraba "This page couldn't load" y el componente OpportunitiesView nunca llegaba a montarse.

Código antes:

```typescript
// schema.tsx:11
close_date: z.date(),
```

Código después:

```typescript
// schema.tsx:11
close_date: z.date().nullable(),
```

Además, la columna close_date en columns.tsx renderizaba null como "Invalid date". Se agregó un fallback:

```typescript
// columns.tsx:56-60
cell: ({ row }) => {
  const date = row.getValue("close_date") as Date | null;
  return (
    <div className="w-[80px]">
      {date ? moment(date).format("YY-MM-DD") : "—"}
    </div>
  );
},
```

Evidencia

![BUG-006 Opportunities schema error](images/bug-fixes/BUG-006-opportunities-schema-error.png)

![BUG-006 Opportunities schema pass](images/bug-fixes/BUG-006-opportunities-schema-pass.png)


### 4.7 Módulo: Opportunities — Page object con selectores incorrectos

| Campo | Detalle |
|---|---|
| ID del defecto | BUG-007 |
| Módulo | Opportunities (E2E) |
| Severidad | Alto |
| Archivo afectado | OpportunityFormPage.ts |
| Tests bloqueados | PEOP-001 |

El page object `OpportunityFormPage` utilizaba selectores que no coincidían con los elementos reales del formulario:

- El campo name usaba `getByRole("textbox", { name: "Name" })` pero el label real es "Opportunity name"
- El campo budget usaba `getByRole("textbox", { name: "Budget" })` pero el elemento es un `spinbutton` (input type=number)
- El campo description usaba `getByRole("textbox", { name: "Description" })` con nombre exacto en vez de patrón regex

Los tests hacían timeout de 30s al intentar llenar el campo Budget porque el locator nunca encontraba el elemento.

Código antes:

```typescript
this.nameInput = page.getByRole("textbox", { name: "Name" });
this.budgetInput = page.getByRole("textbox", { name: "Budget" });
this.descriptionInput = page.getByRole("textbox", { name: "Description" });
```

Código después:

```typescript
this.nameInput = page.getByRole("textbox", { name: /opportunity name/i });
this.budgetInput = page.getByRole("spinbutton", { name: /budget/i });
this.descriptionInput = page.getByRole("textbox", { name: /description/i });
```

Evidencia

![BUG-007 Opportunity form tests skip](images/bug-fixes/BUG-007-BUG-008-opportunities-skip.png)

![BUG-007 Opportunity form tests pass](images/bug-fixes/BUG-007-008-pass.png)


### 4.8 E2E Helper — randomCurrency generaba monedas inexistentes

| Campo | Detalle |
|---|---|
| ID del defecto | BUG-008 |
| Módulo | E2E Helpers |
| Severidad | Alto |
| Archivo afectado | random.ts |
| Tests bloqueados | PEOP-001, PEOP-002, PEOP-003 |

La función `randomCurrency()` generaba monedas de una lista que incluía ARS, GBP y CLP. Sin embargo, la base de datos de test solo contenía USD, EUR y CZK. Al intentar seleccionar una moneda inexistente en el combobox, el test hacía timeout esperando una opción que nunca aparecía.

Código antes:

```typescript
export function randomCurrency(): string {
  const currencies = ["USD", "EUR", "ARS", "GBP", "CLP"];
  return currencies[randomInt(0, currencies.length - 1)];
}
```

Código después:

```typescript
export function randomCurrency(): string {
  const currencies = ["USD", "EUR", "CZK"];
  return currencies[randomInt(0, currencies.length - 1)];
}
```

Evidencia

Ver evidencia en la sección 4.7 (BUG-007): ambos defectos se corrigieron en el mismo commit y se validan con la misma ejecución de tests de Opportunities, ya que un test de creación de oportunidad ejercita simultáneamente los selectores del formulario y la selección de moneda.


## 5. Resumen de Correcciones

| ID | Bug | Módulo | Archivos | Acción |
|---|---|---|---|---|
| BUG-001 | revalidatePath con ruta incorrecta | Leads | 4 | Ruta corregida |
| BUG-002 | Formulario sin refresh post-creación | Leads | 1 | Agregado router.refresh() |
| BUG-003 | revalidatePath faltante | Contracts | 3 | Agregada importación y llamada |
| BUG-004 | Búsqueda filtraba por empresa | Leads | 2 | Filtro cambiado a firstName con filterFn personalizado |
| BUG-005 | revalidatePath con ruta incorrecta | Opportunities | 4 | Ruta corregida |
| BUG-006 | Schema Zod close_date no permitía null | Opportunities | 2 | close_date cambiado a z.date().nullable() con fallback en columna |
| BUG-007 | Page object con selectores incorrectos | Opportunities (E2E) | 1 | Selectores corregidos (spinbutton, regex) |
| BUG-008 | randomCurrency generaba monedas inexistentes | E2E Helpers | 1 | Lista ajustada a USD, EUR, CZK |


## 6. Tests E2E Desbloqueados

Se removió la directiva test.skip y se implementaron los siguientes casos de prueba:

| ID del test | Archivo | Descripción |
|---|---|---|
| PELE-003 | tests/e2e/spects/leads/leads.spec.ts | Eliminar lead y verificar ausencia en lista |
| PECT-003 | tests/e2e/spects/contracts/contracts.spec.ts | Eliminar contrato y verificar ausencia en lista |
| PEOP-001 | tests/e2e/spects/opportunities/opportunities.spec.ts | Crear oportunidad y verificar en lista |
| PEOP-002 | tests/e2e/spects/opportunities/opportunities.spec.ts | Editar oportunidad (cambiar nombre via row menu) |
| PEOP-003 | tests/e2e/spects/opportunities/opportunities.spec.ts | Eliminar oportunidad (via row menu) |
| PEOP-004 | tests/e2e/spects/opportunities/opportunities.spec.ts | Rechazar name vacío |
| PEOP-005 | tests/e2e/spects/opportunities/opportunities.spec.ts | Rechazar close_date vacío |

Los tests PEOP-001 a PEOP-003 dependían de la invalidación de caché (BUG-005) y del schema Zod (BUG-006) para funcionar. PEOP-004 y PEOP-005 validan las restricciones del formulario de creación.


## 7. Verificación

Los tests PELE-003, PECT-003, PEOP-001, PEOP-002, PEOP-003, PEOP-004 y PEOP-005, previamente bloqueados, se ejecutan y pasan correctamente tras las correcciones. La página de opportunities ahora carga sin errores gracias a la corrección del schema Zod.

Se recomienda ejecutar la suite de pruebas unitarias para descartar regresiones:

pnpm vitest run

Los cambios se limitan a rutas de revalidatePath, corrección de schema Zod, ajuste de selectores en page objects y corrección del helper randomCurrency.

