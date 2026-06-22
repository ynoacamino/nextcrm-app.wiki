<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Informe de Defectos — Pruebas Funcionales NextCRM</h1>
<h2>Índice</h2>
<ul>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#1-introducci%C3%B3n">1. Introducción</a></li>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#2-resumen-ejecutivo">2. Resumen Ejecutivo</a></li>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#3-clasificaci%C3%B3n-de-severidad">3. Clasificación de Severidad</a></li>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#4-defectos-por-m%C3%B3dulo">4. Defectos por Módulo</a>
<ul>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#41-m%C3%B3dulo-activities">4.1 Módulo: Activities</a></li>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#42-m%C3%B3dulo-account-products">4.2 Módulo: Account-Products</a></li>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#43-m%C3%B3dulo-contacts">4.3 Módulo: Contacts</a></li>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#44-m%C3%B3dulo-leads">4.4 Módulo: Leads</a></li>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#45-m%C3%B3dulo-opportunities">4.5 Módulo: Opportunities</a></li>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#46-m%C3%B3dulo-products">4.6 Módulo: Products</a></li>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#47-m%C3%B3dulo-targets">4.7 Módulo: Targets</a></li>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#48-m%C3%B3dulo-target-lists">4.8 Módulo: Target-Lists</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#5-resumen-de-defectos">5. Resumen de Defectos</a></li>
<li><a href="https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#6-recomendaciones">6. Recomendaciones</a></li>
</ul>
<hr>
<h2>1. Introducción</h2>
<p>El presente documento registra los defectos identificados durante la ejecución de las pruebas funcionales sobre el sistema <strong>NextCRM</strong> (fork: <a href="https://github.com/ynoacamino/nextcrm-app">ynoacamino/nextcrm-app</a>), construido sobre Next.js 16, React 19, TypeScript, Prisma 7 y PostgreSQL.</p>
<p>Los defectos aquí descritos fueron detectados en la fase de pruebas funcionales manuales y se extraen directamente del <strong>Informe de Casos de Prueba Funcionales</strong>. Cada defecto referencia el caso de prueba que lo originó para facilitar su trazabilidad y reproducibilidad.</p>
<hr>
<h2>2. Resumen Ejecutivo</h2>

Métrica | Valor
-- | --
Total de casos ejecutados | 97
Casos exitosos | 80
Casos fallidos | 17
Tasa de éxito | 82.5%
Tasa de defectos | 17.5%
Defectos críticos | 6
Defectos altos | 5
Defectos medios | 4
Defectos bajos | 2


<hr>
<h2>6. Recomendaciones</h2>
<h3>Prioridad inmediata (Críticos)</h3>
<p><strong>DEF-001 / DEF-002 — Activities:</strong> Investigar la Server Action de creación de actividades (<code>createActivity</code>). El cuelgue indefinido sugiere una promesa no resuelta o un timeout silencioso en la capa de Prisma al intentar crear registros en <code>crm_Activities</code> y <code>crm_ActivityLinks</code> simultáneamente. Se recomienda revisar los logs del servidor durante la ejecución y verificar que la transacción Prisma finalice correctamente.</p>
<p><strong>DEF-006 y derivados — Account-Products:</strong> El error de servidor generalizado en todo el sub-módulo indica un problema estructural en la capa de backend (Server Action o esquema Prisma) antes incluso de llegar a las validaciones de negocio. Se recomienda revisar la ruta y los permisos de la Server Action asociada, así como los logs de PostgreSQL.</p>
<h3>Prioridad media (Validaciones de datos)</h3>
<p><strong>DEF-013 / DEF-014 — Números negativos:</strong> Agregar validación <code>min(0)</code> en los esquemas Zod correspondientes a <code>budget</code> (Opportunities) y <code>unit_price</code> (Products). Nótese que el importador CSV de Products ya tiene esta validación correctamente implementada, por lo que puede tomarse como referencia para el formulario.</p>
<p><strong>DEF-011 — Contacts:</strong> Revisar si la restricción de cuenta obligatoria es intencional. Si lo es, debe reflejarse visualmente en el formulario como campo requerido con mensaje claro. Si no lo es, debe eliminarse la restricción en la Server Action.</p>
<p><strong>DEF-012 — Leads:</strong> Verificar el esquema Zod del campo <code>last_name</code> para aceptar cadenas de longitud 1 sin provocar un error de servidor. Posiblemente existe una restricción de longitud mínima aplicada incorrectamente a nivel de base de datos.</p>
<h3>Prioridad baja (Mejoras de UX)</h3>
<p><strong>DEF-015 / DEF-016 — Importación de Targets:</strong> Aplicar las mismas validaciones de formato y mapeo que ya funcionan correctamente en la importación de Products, extendiendo la lógica existente al módulo de Targets.</p>
<p><strong>DEF-017 — Target-Lists:</strong> Verificar que el componente de edición del campo <code>name</code> esté correctamente enlazado a su manejador de eventos y que la Server Action de actualización esté siendo invocada.</p>
<hr>
<p><em>Documento generado a partir del Informe de Casos de Prueba Funcionales — NextCRM.</em>
<em>Referencia: ISO/IEC/IEEE 29119 — Pruebas de Software.</em></p></body></html><!--EndFragment-->
</body>
</html># Informe de Defectos — Pruebas Funcionales NextCRM

## Índice
- [[1. Introducción](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#1-introducci%C3%B3n)](#1-introducción)
- [[2. Resumen Ejecutivo](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#2-resumen-ejecutivo)](#2-resumen-ejecutivo)
- [[3. Clasificación de Severidad](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#3-clasificaci%C3%B3n-de-severidad)](#3-clasificación-de-severidad)
- [[4. Defectos por Módulo](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#4-defectos-por-m%C3%B3dulo)](#4-defectos-por-módulo)
  - [[4.1 Módulo: Activities](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#41-m%C3%B3dulo-activities)](#41-módulo-activities)
  - [[4.2 Módulo: Account-Products](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#42-m%C3%B3dulo-account-products)](#42-módulo-account-products)
  - [[4.3 Módulo: Contacts](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#43-m%C3%B3dulo-contacts)](#43-módulo-contacts)
  - [[4.4 Módulo: Leads](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#44-m%C3%B3dulo-leads)](#44-módulo-leads)
  - [[4.5 Módulo: Opportunities](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#45-m%C3%B3dulo-opportunities)](#45-módulo-opportunities)
  - [[4.6 Módulo: Products](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#46-m%C3%B3dulo-products)](#46-módulo-products)
  - [[4.7 Módulo: Targets](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#47-m%C3%B3dulo-targets)](#47-módulo-targets)
  - [[4.8 Módulo: Target-Lists](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#48-m%C3%B3dulo-target-lists)](#48-módulo-target-lists)
- [[5. Resumen de Defectos](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#5-resumen-de-defectos)](#5-resumen-de-defectos)
- [[6. Recomendaciones](https://claude.ai/chat/1d98ee2f-2f94-41d1-8314-300fbdcba0a0#6-recomendaciones)](#6-recomendaciones)

---

## 1. Introducción

El presente documento registra los defectos identificados durante la ejecución de las pruebas funcionales sobre el sistema **NextCRM** (fork: [[ynoacamino/nextcrm-app](https://github.com/ynoacamino/nextcrm-app)](https://github.com/ynoacamino/nextcrm-app)), construido sobre Next.js 16, React 19, TypeScript, Prisma 7 y PostgreSQL.

Los defectos aquí descritos fueron detectados en la fase de pruebas funcionales manuales y se extraen directamente del **Informe de Casos de Prueba Funcionales**. Cada defecto referencia el caso de prueba que lo originó para facilitar su trazabilidad y reproducibilidad.

---

## 2. Resumen Ejecutivo

| Métrica | Valor |
|---|---|
| Total de casos ejecutados | 97 |
| Casos exitosos | 80 |
| Casos fallidos | 17 |
| Tasa de éxito | 82.5% |
| Tasa de defectos | 17.5% |
| Defectos críticos | 6 |
| Defectos altos | 5 |
| Defectos medios | 4 |
| Defectos bajos | 2 |

---

## 3. Clasificación de Severidad

| Severidad | Criterio |
|---|---|
| 🔴 **Crítico** | Bloquea completamente una funcionalidad principal; impide continuar con otros casos de prueba dependientes |
| 🟠 **Alto** | La funcionalidad no opera correctamente pero existe algún flujo alternativo o afecta funcionalidad secundaria |
| 🟡 **Medio** | Validación de negocio ausente; el sistema acepta datos inválidos pero no provoca error del servidor |
| 🟢 **Bajo** | Comportamiento incorrecto menor; afecta la experiencia del usuario pero no la integridad de datos |

---

## 4. Defectos por Módulo

---

### 4.1 Módulo: Activities

---

#### DEF-001 — El sistema se cuelga indefinidamente al crear una actividad de tipo Meeting

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-001 |
| **Caso de Prueba** | CPF-0007-01 |
| **Módulo** | Activities |
| **Severidad** | 🔴 Crítico |
| **Estado** | Abierto |

**Descripción:**
Al completar el formulario de creación de una actividad de tipo `Meeting` vinculada a una cuenta y presionar el botón "Guardar", el indicador de carga permanece activo indefinidamente. La actividad nunca se registra en el sistema y la interfaz deja de responder, requiriendo recarga manual de la página.

**Resultado esperado:**
La actividad es creada exitosamente, se vincula a la cuenta indicada y aparece en el feed de actividades de la entidad correspondiente.

**Resultado obtenido:**
El spinner de carga se activa al presionar "Guardar" y no finaliza. La actividad no se crea y no se muestra ningún mensaje de error al usuario.

**Impacto:**
Bloquea por completo la funcionalidad de registro de actividades del tipo Meeting. Al no poder crear actividades, los casos de prueba de edición (CPF-0024-01) y eliminación (CPF-0024-03) tampoco pueden ejecutarse, generando un efecto cascada en tres casos adicionales.

**Evidencia:** `images/functional-tests/CPF-0007-01.png`

---

#### DEF-002 — El sistema se cuelga indefinidamente al crear una actividad de tipo Note con múltiples entidades vinculadas

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-002 |
| **Caso de Prueba** | CPF-0007-02 |
| **Módulo** | Activities |
| **Severidad** | 🔴 Crítico |
| **Estado** | Abierto |

**Descripción:**
Al crear una actividad de tipo `Note` vinculada a múltiples entidades (por ejemplo, una cuenta y un contacto simultáneamente) y presionar "Guardar", el sistema queda en estado de carga indefinido. El registro no se persiste y no hay retroalimentación de error.

**Resultado esperado:**
La actividad es creada con múltiples `ActivityLinks` asociados y aparece correctamente en los feeds de todas las entidades vinculadas.

**Resultado obtenido:**
El indicador de carga permanece activo sin fin. No se crea ninguna actividad ni se notifica el error al usuario.

**Impacto:**
Bloquea la característica de vinculación múltiple de actividades, que es una de las funcionalidades centrales del módulo. Junto con DEF-001, deja el módulo de Activities completamente inoperante para crear registros.

**Evidencia:** `images/functional-tests/CPF-0007-02.png`

---

#### DEF-003 — No se puede editar una actividad existente (bloqueado por DEF-001)

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-003 |
| **Caso de Prueba** | CPF-0024-01 |
| **Módulo** | Activities |
| **Severidad** | 🔴 Crítico |
| **Estado** | Abierto (bloqueado por DEF-001) |

**Descripción:**
El caso de prueba de edición de actividades no pudo ejecutarse porque la creación previa de una actividad (prerequisito) falla debido a DEF-001. No existe ninguna actividad en el sistema sobre la cual aplicar la edición.

**Resultado esperado:**
Una actividad existente puede editarse (cambiar título, links, campos condicionales) y los cambios se reflejan inmediatamente en el feed.

**Resultado obtenido:**
No se puede llegar al paso de edición. Al presionar "Guardar" en la creación, la operación se cuelga y no genera el registro previo necesario.

**Impacto:**
La funcionalidad de edición de actividades es completamente inaccesible en el entorno actual.

**Evidencia:** `images/functional-tests/CPF-0024-01.png`

---

#### DEF-004 — No se puede validar el campo title vacío al editar (bloqueado por DEF-001)

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-004 |
| **Caso de Prueba** | CPF-0024-02 |
| **Módulo** | Activities |
| **Severidad** | 🔴 Crítico |
| **Estado** | Abierto (bloqueado por DEF-001) |

**Descripción:**
No fue posible verificar que el sistema rechace un `title` vacío durante la edición, dado que no existe ninguna actividad creada (DEF-001 impide la creación).

**Resultado esperado:**
Al intentar guardar una edición con el campo `title` vacío, el sistema muestra el mensaje "Error: title requerido".

**Resultado obtenido:**
No aplica. No existe actividad sobre la cual ejecutar el caso de prueba.

**Evidencia:** `images/functional-tests/CPF-0024-02.png`

---

#### DEF-005 — No se puede verificar la eliminación lógica de actividades (bloqueado por DEF-001)

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-005 |
| **Caso de Prueba** | CPF-0024-03 |
| **Módulo** | Activities |
| **Severidad** | 🔴 Crítico |
| **Estado** | Abierto (bloqueado por DEF-001) |

**Descripción:**
La eliminación lógica de actividades no pudo verificarse porque no existe ningún registro de actividad creado en el sistema (bloqueado por DEF-001).

**Resultado esperado:**
Una actividad existente puede eliminarse lógicamente (se marca con `deletedAt`) y desaparece de todos los feeds donde estaba vinculada.

**Resultado obtenido:**
No aplica. No existe actividad sobre la cual ejecutar la eliminación.

**Evidencia:** `images/functional-tests/CPF-0024-03.png`

---

### 4.2 Módulo: Account-Products

---

#### DEF-006 — Error de servidor al intentar asignar un producto activo a una cuenta

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-006 |
| **Caso de Prueba** | CPF-0011-01 |
| **Módulo** | Account-Products |
| **Severidad** | 🔴 Crítico |
| **Estado** | Abierto |

**Descripción:**
Al intentar asignar un producto en estado `ACTIVE` a una cuenta con datos válidos, el sistema redirige al usuario a una página de error del servidor en lugar de completar la operación. Se observan errores en la consola del navegador.

**Resultado esperado:**
La asignación se crea exitosamente con estado `ACTIVE` y queda registrada en la cuenta correspondiente.

**Resultado obtenido:**
El sistema muestra: *"This page couldn't load. A server error occurred. Reload to try again."* La asignación no se realiza.

**Impacto:**
Bloquea por completo el sub-módulo de Account-Products. Al no poder crear asignaciones, los casos de validación (CPF-0011-02, 05, 06, 07) tampoco pudieron ejecutarse correctamente.

**Evidencia:** `images/functional-tests/CPF-0011-01.png`

---

#### DEF-007 — Error de servidor al validar quantity igual a 0 en asignación de producto

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-007 |
| **Caso de Prueba** | CPF-0011-02 |
| **Módulo** | Account-Products |
| **Severidad** | 🟠 Alto |
| **Estado** | Abierto (posiblemente bloqueado por DEF-006) |

**Descripción:**
Al intentar asignar un producto con `quantity = 0`, el sistema responde con un error de servidor en lugar de mostrar el mensaje de validación esperado.

**Resultado esperado:**
El sistema muestra "Error: cantidad mínima 1" e impide la creación de la asignación.

**Resultado obtenido:**
Error de servidor: *"This page couldn't load. A server error occurred."*

**Evidencia:** `images/functional-tests/CPF-0011-02.png`

---

#### DEF-008 — Error de servidor al intentar asignar un producto ya activo (duplicado)

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-008 |
| **Caso de Prueba** | CPF-0011-05 |
| **Módulo** | Account-Products |
| **Severidad** | 🟠 Alto |
| **Estado** | Abierto |

**Descripción:**
Al intentar asignar a una cuenta un producto que ya tiene una asignación activa, el sistema responde con un error de servidor en lugar de informar sobre el duplicado.

**Resultado esperado:**
El sistema muestra "Error: duplicado activo/pendiente" e impide crear una segunda asignación activa del mismo producto.

**Resultado obtenido:**
Error de servidor: *"This page couldn't load. A server error occurred."*

**Evidencia:** `images/functional-tests/CPF-0011-05.png`

---

#### DEF-009 — Error de servidor al ingresar fechas incoherentes (end_date anterior a start_date)

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-009 |
| **Caso de Prueba** | CPF-0011-06 |
| **Módulo** | Account-Products |
| **Severidad** | 🟠 Alto |
| **Estado** | Abierto |

**Descripción:**
Al ingresar una `end_date` anterior a la `start_date` en el formulario de asignación de producto, el sistema responde con un error de servidor en lugar de mostrar una validación de negocio.

**Resultado esperado:**
El sistema muestra "Error: end_date anterior a start_date" y bloquea el envío del formulario.

**Resultado obtenido:**
Error de servidor: *"This page couldn't load. A server error occurred."*

**Evidencia:** `images/functional-tests/CPF-0011-06.png`

---

#### DEF-010 — Error de servidor al ingresar una currency inválida en asignación de producto

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-010 |
| **Caso de Prueba** | CPF-0011-07 |
| **Módulo** | Account-Products |
| **Severidad** | 🟠 Alto |
| **Estado** | Abierto |

**Descripción:**
Al ingresar una moneda (`currency`) con formato inválido en la asignación de un producto a una cuenta, el sistema responde con un error de servidor en lugar de rechazar la entrada.

**Resultado esperado:**
El sistema muestra "Error: moneda inválida" e impide guardar la asignación.

**Resultado obtenido:**
Error de servidor: *"This page couldn't load. A server error occurred."*

**Evidencia:** `images/functional-tests/CPF-0011-07.png`

---

### 4.3 Módulo: Contacts

---

#### DEF-011 — El sistema no permite crear un contacto sin asociarlo a una cuenta

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-011 |
| **Caso de Prueba** | CPF-0003-02 |
| **Módulo** | Contacts |
| **Severidad** | 🟡 Medio |
| **Estado** | Abierto |

**Descripción:**
Al intentar crear un contacto sin seleccionar ninguna cuenta asociada, el sistema arroja un error genérico impidiendo la creación. El requisito funcional establece que un contacto debería poder existir de manera independiente sin requerir obligatoriamente una cuenta.

**Resultado esperado:**
El contacto se crea exitosamente sin cuenta asociada.

**Resultado obtenido:**
El sistema responde: *"Error: No se pudo crear el contacto"*, sin especificar que la cuenta es obligatoria ni reflejarlo como campo requerido en el formulario.

**Impacto:**
La restricción no documentada en el formulario puede generar confusión en usuarios que intenten registrar contactos independientes.

**Evidencia:** `images/functional-tests/CPF-0003-02.png`

---

### 4.4 Módulo: Leads

---

#### DEF-012 — Error de servidor al crear un lead con last_name de longitud mínima válida (1 carácter)

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-012 |
| **Caso de Prueba** | CPF-0004-02 |
| **Módulo** | Leads |
| **Severidad** | 🟡 Medio |
| **Estado** | Abierto |

**Descripción:**
Al intentar crear un lead con un `last_name` de un solo carácter (valor mínimo válido), el servidor entra en un estado de corrupción. La página no vuelve a cargar correctamente tras el intento.

**Resultado esperado:**
El lead se crea exitosamente con un `last_name` de 1 carácter.

**Resultado obtenido:**
El servidor reporta corrupción y la página no se recupera sin recarga manual.

**Impacto:**
Posible error en la validación del esquema Prisma o en la Server Action que no maneja correctamente cadenas de un solo carácter.

**Evidencia:** `images/functional-tests/CPF-0004-02.png`

---

### 4.5 Módulo: Opportunities

---

#### DEF-013 — El sistema permite guardar un presupuesto (budget) con valor negativo

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-013 |
| **Caso de Prueba** | CPF-0005-05 |
| **Módulo** | Opportunities |
| **Severidad** | 🟡 Medio |
| **Estado** | Abierto |

**Descripción:**
Al ingresar un valor negativo en el campo `budget` durante la creación de una oportunidad, el sistema acepta y persiste el dato sin mostrar ningún mensaje de validación. No existe restricción que impida guardar presupuestos negativos.

**Resultado esperado:**
El sistema muestra "Error: presupuesto negativo" y bloquea el guardado de la oportunidad.

**Resultado obtenido:**
La oportunidad se crea exitosamente con un `budget` negativo. No se muestra ningún mensaje de error.

**Impacto:**
Datos financieros incorrectos pueden afectar reportes, análisis de pipeline y cálculos de proyección de ingresos.

**Evidencia:** `images/functional-tests/CPF-0005-05-FALLIDO.png`

---

### 4.6 Módulo: Products

---

#### DEF-014 — El sistema permite crear un producto con unit_price negativo

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-014 |
| **Caso de Prueba** | CPF-0008-05 |
| **Módulo** | Products |
| **Severidad** | 🟡 Medio |
| **Estado** | Abierto |

**Descripción:**
Al ingresar un `unit_price` con valor negativo al crear un producto, el sistema no rechaza la entrada y persiste el registro con precio negativo. No existe validación de rango mínimo para el precio unitario.

**Resultado esperado:**
El sistema muestra "Error: precio inválido" e impide crear un producto con precio negativo.

**Resultado obtenido:**
El producto se crea exitosamente con `unit_price` negativo. No se muestra ningún mensaje de error.

**Impacto:**
Productos con precios negativos pueden generar errores en cálculos de facturación, cotizaciones y asignaciones a cuentas. Nótese que la importación CSV sí valida precios negativos (CPF-0009-08 exitoso), lo que indica una inconsistencia entre la validación del formulario y la del importador.

**Evidencia:** `images/functional-tests/CPF-0008-05.png`

---

### 4.7 Módulo: Targets

---

#### DEF-015 — El sistema no rechaza un archivo CSV con columnas no mapeadas en importación de targets

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-015 |
| **Caso de Prueba** | CPF-0013-03 |
| **Módulo** | Targets |
| **Severidad** | 🟢 Bajo |
| **Estado** | Abierto |

**Descripción:**
Al importar un archivo CSV cuyos encabezados de columna no coinciden con los campos esperados por el sistema (columnas no mapeadas), el proceso de importación continúa sin exigir un mapeo válido. El sistema no muestra el error esperado.

**Resultado esperado:**
El sistema muestra "Error: mapeo requerido" y bloquea la importación hasta que el usuario defina el mapeo de columnas.

**Resultado obtenido:**
El sistema procesa el archivo ignorando las columnas no reconocidas sin notificar al usuario sobre el problema de mapeo.

**Impacto:**
Puede resultar en importaciones silenciosas de datos incompletos, donde campos importantes quedan vacíos sin que el usuario lo sepa.

**Evidencia:** `images/functional-tests/CPF-0013-03-FALLIDO.png`

---

#### DEF-016 — El sistema acepta archivos con formato no soportado en importación de targets

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-016 |
| **Caso de Prueba** | CPF-0013-04 |
| **Módulo** | Targets |
| **Severidad** | 🟢 Bajo |
| **Estado** | Abierto |

**Descripción:**
Al intentar importar un archivo con un formato distinto al CSV esperado (por ejemplo, `.xlsx` o `.txt`), el sistema lo acepta o procesa parcialmente en lugar de rechazarlo con un mensaje de error.

**Resultado esperado:**
El sistema muestra "Error: formato no soportado" y bloquea la importación.

**Resultado obtenido:**
El sistema acepta el archivo y lo procesa sin mostrar ningún mensaje de error relacionado con el formato.

**Impacto:**
Puede generar importaciones corruptas o parciales sin advertencia al usuario. Nótese que la importación de productos sí valida el formato (CPF-0009-04 exitoso), lo que indica una inconsistencia entre módulos.

**Evidencia:** `images/functional-tests/CPF-0013-04-FALLIDO.png`

---

### 4.8 Módulo: Target-Lists

---

#### DEF-017 — El sistema no permite editar el nombre de una lista de targets

| Campo | Detalle |
|---|---|
| **ID Defecto** | DEF-017 |
| **Caso de Prueba** | CPF-0028-01 |
| **Módulo** | Target-Lists |
| **Severidad** | 🟠 Alto |
| **Estado** | Abierto |

**Descripción:**
Al intentar modificar el campo `name` de una lista de targets existente, la interfaz no responde o no habilita la edición del campo. No es posible guardar ningún cambio en el nombre de la lista.

**Resultado esperado:**
El nombre de la lista se actualiza exitosamente y el cambio se refleja de inmediato en la interfaz.

**Resultado obtenido:**
La interfaz no permite editar el campo `name`; el botón de guardado no tiene efecto o el campo permanece bloqueado.

**Impacto:**
Los usuarios no pueden corregir errores tipográficos ni actualizar el nombre de las listas de targets existentes, obligándolos a eliminar y recrear la lista.

**Evidencia:** `images/functional-tests/CPF-0028-01.png`

---

## 5. Resumen de Defectos

| ID | Módulo | Descripción breve | Severidad | Estado |
|---|---|---|---|---|
| DEF-001 | Activities | Sistema colgado al crear actividad Meeting | 🔴 Crítico | Abierto |
| DEF-002 | Activities | Sistema colgado al crear actividad Note con múltiples entidades | 🔴 Crítico | Abierto |
| DEF-003 | Activities | No se puede editar actividad (bloqueado por DEF-001) | 🔴 Crítico | Abierto |
| DEF-004 | Activities | No se valida title vacío al editar (bloqueado por DEF-001) | 🔴 Crítico | Abierto |
| DEF-005 | Activities | No se puede eliminar actividad (bloqueado por DEF-001) | 🔴 Crítico | Abierto |
| DEF-006 | Account-Products | Error de servidor al asignar producto a cuenta | 🔴 Crítico | Abierto |
| DEF-007 | Account-Products | Error de servidor al validar quantity = 0 | 🟠 Alto | Abierto |
| DEF-008 | Account-Products | Error de servidor al asignar producto duplicado | 🟠 Alto | Abierto |
| DEF-009 | Account-Products | Error de servidor con fechas incoherentes | 🟠 Alto | Abierto |
| DEF-010 | Account-Products | Error de servidor con currency inválida | 🟠 Alto | Abierto |
| DEF-011 | Contacts | No permite crear contacto sin cuenta | 🟡 Medio | Abierto |
| DEF-012 | Leads | Error de servidor con last_name de 1 carácter | 🟡 Medio | Abierto |
| DEF-013 | Opportunities | Acepta budget negativo sin validar | 🟡 Medio | Abierto |
| DEF-014 | Products | Acepta unit_price negativo sin validar | 🟡 Medio | Abierto |
| DEF-015 | Targets | No rechaza CSV con columnas no mapeadas | 🟢 Bajo | Abierto |
| DEF-016 | Targets | Acepta archivos con formato no soportado | 🟢 Bajo | Abierto |
| DEF-017 | Target-Lists | No permite editar nombre de lista de targets | 🟠 Alto | Abierto |

---

## 6. Recomendaciones

### Prioridad inmediata (Críticos)

**DEF-001 / DEF-002 — Activities:** Investigar la Server Action de creación de actividades (`createActivity`). El cuelgue indefinido sugiere una promesa no resuelta o un timeout silencioso en la capa de Prisma al intentar crear registros en `crm_Activities` y `crm_ActivityLinks` simultáneamente. Se recomienda revisar los logs del servidor durante la ejecución y verificar que la transacción Prisma finalice correctamente.

**DEF-006 y derivados — Account-Products:** El error de servidor generalizado en todo el sub-módulo indica un problema estructural en la capa de backend (Server Action o esquema Prisma) antes incluso de llegar a las validaciones de negocio. Se recomienda revisar la ruta y los permisos de la Server Action asociada, así como los logs de PostgreSQL.

### Prioridad media (Validaciones de datos)

**DEF-013 / DEF-014 — Números negativos:** Agregar validación `min(0)` en los esquemas Zod correspondientes a `budget` (Opportunities) y `unit_price` (Products). Nótese que el importador CSV de Products ya tiene esta validación correctamente implementada, por lo que puede tomarse como referencia para el formulario.

**DEF-011 — Contacts:** Revisar si la restricción de cuenta obligatoria es intencional. Si lo es, debe reflejarse visualmente en el formulario como campo requerido con mensaje claro. Si no lo es, debe eliminarse la restricción en la Server Action.

**DEF-012 — Leads:** Verificar el esquema Zod del campo `last_name` para aceptar cadenas de longitud 1 sin provocar un error de servidor. Posiblemente existe una restricción de longitud mínima aplicada incorrectamente a nivel de base de datos.

### Prioridad baja (Mejoras de UX)

**DEF-015 / DEF-016 — Importación de Targets:** Aplicar las mismas validaciones de formato y mapeo que ya funcionan correctamente en la importación de Products, extendiendo la lógica existente al módulo de Targets.

**DEF-017 — Target-Lists:** Verificar que el componente de edición del campo `name` esté correctamente enlazado a su manejador de eventos y que la Server Action de actualización esté siendo invocada.

---

*Documento generado a partir del Informe de Casos de Prueba Funcionales — NextCRM.*
*Referencia: ISO/IEC/IEEE 29119 — Pruebas de Software.*