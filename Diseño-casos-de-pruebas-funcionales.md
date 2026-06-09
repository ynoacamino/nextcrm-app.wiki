# Diseño de Casos de Prueba Funcionales del Sistema NextCRM

## Índice
- [1. Propósito](#1-propósito)
- [2. Alcance de las Pruebas](#2-alcance-de-las-pruebas)
- [3. Referencias](#3-referencias)
- [4. Requisitos Funcionales a Cubrir](#4-requisitos-funcionales-a-cubrir)
- [5. Técnicas de Prueba](#5-técnicas-de-prueba)
- [6. Diseño de Casos de Prueba](#6-diseño-de-casos-de-prueba)
- [7. Matriz de Trazabilidad](#7-matriz-de-trazabilidad)
- [8. Conclusiones](#8-conclusiones)

## 1. Propósito

El presente documento tiene como finalidad definir y organizar el diseño de los casos de prueba funcionales para el sistema **NextCRM**, con el propósito de garantizar su calidad funcional mediante la aplicación de técnicas de pruebas de caja negra.

Los objetivos específicos contemplan la elaboración de casos de prueba a partir de los requisitos funcionales establecidos, la utilización de técnicas de diseño como partición de equivalencia, análisis de valores límite, tablas de decisión y transición de estados, así como la creación de una matriz de trazabilidad que permita relacionar los requisitos con los casos de prueba correspondientes.

## 2. Alcance de las Pruebas

### 2.1 Funcionalidades en Alcance

El alcance de este documento se centra en el **CRM básico** de NextCRM, correspondiente a los módulos funcionales identificados en el diseño de pruebas unitarias del proyecto. Se contemplan las siguientes funcionalidades:

- **Gestión de Cuentas (Accounts):** Creación, edición, eliminación lógica, restauración, búsqueda, consulta por scope de rol y gestión de observadores (watch/unwatch).
- **Gestión de Contactos (Contacts):** Creación, edición, eliminación lógica, restauración y consultas por cuenta u oportunidad.
- **Gestión de Leads (Prospectos):** Creación, edición, eliminación lógica, restauración y consultas con scope de rol.
- **Gestión de Oportunidades (Opportunities):** Creación, edición, eliminación lógica, restauración, cálculo de ingresos esperados y consultas con includes.
- **Gestión de Contratos (Contracts):** Creación, edición, eliminación lógica, restauración y consultas por cuenta con includes.
- **Gestión de Actividades (Activities):** Creación, edición, eliminación y vinculación de actividades a una o múltiples entidades del CRM.
- **Gestión de Productos (Products):** Creación, edición, eliminación lógica, importación masiva y consulta de categorías.
- **Gestión de Tareas (Tasks):** Creación de comentarios, asignación y desvinculación de documentos, eliminación y consulta de tareas asignadas a usuarios.
- **Gestión de Productos por Cuenta (Account-Products):** Asignación, actualización y cancelación de productos asignados a cuentas.
- **Gestión de Objetivos (Targets):** Creación, edición, eliminación lógica, conversión a lead, importación masiva y sugerencia de mapeo de columnas.
- **Gestión de Listas de Objetivos (Target-Lists):** Creación, edición, eliminación lógica, adición y remoción de objetivos en listas.

### 2.2 Funcionalidades Fuera de Alcance

Las siguientes funcionalidades y tipos de pruebas no son objeto de este documento:

- **Pruebas de caja blanca y unitarias:** Están cubiertas en el documento de diseño de casos de prueba unitarios.
- **Funcionalidades avanzadas de IA:** Agente E2B, búsqueda semántica con pgvector y recomendaciones por similitud de embeddings.
- **Procesos asíncronos y eventos:** Flujos de Inngest, servidor MCP y procesamiento en segundo plano.
- **Integraciones reales:** Envío real de correos electrónicos, pasarelas de pago y servicios externos.
- **Pruebas de rendimiento, estrés y carga:** Serán abordadas en un plan de pruebas no funcionales independiente.
- **Pruebas end-to-end (E2E):** El enfoque es funcional a nivel de diseño de casos, no automatización de flujos completos en navegador.

## 3. Referencias

1. **Estándares de Ingeniería de Software y Pruebas**
   - **ISO/IEC/IEEE 29119:** Estándar internacional para pruebas de software (conceptos, procesos, documentación y técnicas de diseño de pruebas).

2. **Documentación del Proyecto NextCRM**
   - **Manual de Usuario — CRM Activities:** Guía de uso del módulo de actividades y seguimiento de interacciones.
   - **Diseño de Casos de Prueba Unitarios — NextCRM (Módulo CRM):** Definición de unidades, técnicas de caja negra/caja blanca y estrategia de mocking.
   - **Plan de Pruebas Unitarias — NextCRM (v1.1):** Documento de gestión de pruebas unitarias (Vitest/React Testing Library).
   - **Especificación de Productos y Account-Products:** `docs/superpowers/specs/2026-04-05-products-module-design.md`.
   - **Especificación de Actividades CRM:** `docs/superpowers/specs/2026-03-28-crm-activities-design.md`.
   - **Repositorio NextCRM (Fork):** `https://github.com/ynoacamino/nextcrm-app`.

## 4. Requisitos Funcionales a Cubrir

A continuación se detallan los requisitos funcionales del CRM básico de NextCRM que serán cubiertos por el diseño de casos de prueba. Los códigos siguen la convención `RF-{módulo}-{número}` y están alineados con las operaciones CRUD, reglas de negocio y validaciones identificadas en el código fuente.

| Cód. | Nombre | Descripción resumida | Prioridad | Requisito(s) asociado(s) |
|------|--------|---------------------|-----------|-------------------------|
| RF-ACC-01 | Crear cuenta | El sistema debe permitir crear una cuenta con `name` obligatorio y campos opcionales validados. | Alta | — |
| RF-ACC-02 | Editar cuenta | El sistema debe permitir modificar los datos de una cuenta existente. | Alta | RF-ACC-01 |
| RF-ACC-03 | Eliminar cuenta | El sistema debe realizar eliminación lógica de cuentas registrando `deletedAt` y `deletedBy`. | Alta | RF-ACC-01 |
| RF-ACC-04 | Restaurar cuenta | El sistema debe permitir restaurar cuentas eliminadas únicamente a usuarios con rol `admin`. | Media | RF-ACC-03 |
| RF-ACC-05 | Gestionar observadores | El sistema debe permitir agregar o quitar observadores (watchers) en una cuenta. | Media | RF-ACC-01 |
| RF-ACC-06 | Crear tarea en cuenta | El sistema debe permitir crear tareas asociadas a una cuenta. | Media | RF-ACC-01 |
| RF-CON-01 | Crear contacto | El sistema debe permitir crear contactos con `last_name` obligatorio. | Alta | — |
| RF-CON-02 | Editar contacto | El sistema debe permitir modificar contactos existentes. | Alta | RF-CON-01 |
| RF-CON-03 | Eliminar contacto | El sistema debe realizar eliminación lógica de contactos. | Alta | RF-CON-01 |
| RF-CON-04 | Restaurar contacto | El sistema debe permitir restaurar contactos eliminados únicamente a `admin`. | Media | RF-CON-03 |
| RF-LEA-01 | Crear lead | El sistema debe permitir crear leads con `last_name` obligatorio (máximo 30 caracteres). | Alta | — |
| RF-LEA-02 | Editar lead | El sistema debe permitir modificar leads existentes. | Alta | RF-LEA-01 |
| RF-LEA-03 | Eliminar lead | El sistema debe realizar eliminación lógica de leads. | Alta | RF-LEA-01 |
| RF-LEA-04 | Restaurar lead | El sistema debe permitir restaurar leads eliminados únicamente a `admin`. | Media | RF-LEA-03 |
| RF-LEA-05 | Convertir lead | El sistema debe permitir convertir un lead en una cuenta, contacto y oportunidad, detectando duplicados. | Alta | RF-LEA-01 |
| RF-OPP-01 | Crear oportunidad | El sistema debe permitir crear oportunidades con `name` y `close_date` obligatorios. | Alta | — |
| RF-OPP-02 | Editar oportunidad | El sistema debe permitir modificar oportunidades; al editar, el estado se fuerza a `ACTIVE`. | Alta | RF-OPP-01 |
| RF-OPP-03 | Eliminar oportunidad | El sistema debe realizar eliminación lógica de oportunidades. | Alta | RF-OPP-01 |
| RF-OPP-04 | Restaurar oportunidad | El sistema debe permitir restaurar oportunidades eliminadas únicamente a `admin`. | Media | RF-OPP-03 |
| RF-OPP-05 | Marcar oportunidad inactiva | El sistema debe permitir que `admin` o el usuario asignado marque una oportunidad como `INACTIVE`. | Media | RF-OPP-01 |
| RF-CTR-01 | Crear contrato | El sistema debe permitir crear contratos con `title` (3-255 caracteres) y `value` obligatorios. | Alta | — |
| RF-CTR-02 | Editar contrato | El sistema debe permitir modificar contratos existentes. | Alta | RF-CTR-01 |
| RF-CTR-03 | Eliminar contrato | El sistema debe realizar eliminación lógica de contratos. | Alta | RF-CTR-01 |
| RF-CTR-04 | Restaurar contrato | El sistema debe permitir restaurar contratos eliminados únicamente a `admin`. | Media | RF-CTR-03 |
| RF-ACT-01 | Crear actividad | El sistema debe permitir crear actividades con `type`, `title` y `date` obligatorios vinculadas a entidades CRM. | Alta | — |
| RF-ACT-02 | Editar actividad | El sistema debe permitir editar actividades y reemplazar sus links asociados. | Alta | RF-ACT-01 |
| RF-ACT-03 | Eliminar actividad | El sistema debe realizar eliminación lógica de actividades. | Alta | RF-ACT-01 |
| RF-PRO-01 | Crear producto | El sistema debe permitir crear productos con `name`, `type`, `unit_price` y `currency` obligatorios (solo `manager`/`admin`). | Alta | — |
| RF-PRO-02 | Editar producto | El sistema debe permitir modificar productos existentes. | Alta | RF-PRO-01 |
| RF-PRO-03 | Eliminar producto | El sistema debe realizar eliminación lógica de productos. | Alta | RF-PRO-01 |
| RF-PRO-04 | Importar productos | El sistema debe permitir importar hasta 500 productos desde CSV validando tipos, monedas y SKU únicos. | Alta | RF-PRO-01 |
| RF-TAS-01 | Crear tarea | El sistema debe permitir crear tareas CRM con `title`, `user`, `priority` y `content` obligatorios. | Alta | — |
| RF-TAS-02 | Eliminar tarea | El sistema debe permitir eliminar tareas CRM en cascada. | Alta | RF-TAS-01 |
| RF-ACP-01 | Asignar producto a cuenta | El sistema debe permitir asignar productos `ACTIVE` a cuentas con `quantity` ≥ 1 y fechas coherentes. | Alta | RF-PRO-01, RF-ACC-01 |
| RF-ACP-02 | Cancelar asignación | El sistema debe permitir cambiar el estado de una asignación a `CANCELLED` sin eliminar el registro. | Alta | RF-ACP-01 |
| RF-TGT-01 | Crear target | El sistema debe permitir crear targets con al menos `last_name` o `company`. | Alta | — |
| RF-TGT-02 | Editar target | El sistema debe permitir modificar targets existentes. | Alta | RF-TGT-01 |
| RF-TGT-03 | Eliminar target | El sistema debe realizar eliminación lógica de targets. | Alta | RF-TGT-01 |
| RF-TGT-04 | Convertir target | El sistema debe permitir convertir un target en una cuenta y un contacto de forma idempotente. | Alta | RF-TGT-01 |
| RF-TGT-05 | Importar targets | El sistema debe permitir importar targets desde CSV validando `last_name` o `company` por fila. | Alta | RF-TGT-01 |
| RF-TGL-01 | Crear lista de targets | El sistema debe permitir crear listas de targets con `name` obligatorio. | Alta | — |
| RF-TGL-02 | Editar lista de targets | El sistema debe permitir modificar listas de targets. | Alta | RF-TGL-01 |
| RF-TGL-03 | Eliminar lista de targets | El sistema debe realizar eliminación lógica de listas de targets. | Alta | RF-TGL-01 |
| RF-TGL-04 | Agregar targets a lista | El sistema debe permitir agregar targets a una lista omitiendo duplicados. | Alta | RF-TGL-01, RF-TGT-01 |

## 5. Técnicas de Prueba

Para garantizar una cobertura efectiva de las funcionalidades del CRM básico de NextCRM, se aplicarán exclusivamente técnicas de **caja negra**. A continuación se describen las técnicas seleccionadas y su justificación de uso.

### 5.1 Partición de Equivalencia

Se utiliza para agrupar los datos de entrada en clases válidas e inválidas, reduciendo la cantidad de casos de prueba necesarios sin perder cobertura significativa. En NextCRM, esta técnica es útil para validar formularios de creación y edición de entidades como cuentas, contactos, leads, oportunidades y productos.

**Ejemplos de aplicación:**
- Creación de cuenta: nombre vacío vs. nombre válido.
- Creación de oportunidad: budget numérico válido vs. no numérico.
- Creación de contacto: correo con formato válido vs. formato inválido.
- Importación CSV: fila con todos los campos requeridos vs. fila con campos faltantes.

### 5.2 Análisis de Valores Límite

Se aplica para probar valores en los extremos de los rangos permitidos. Es especialmente relevante en campos con restricciones de longitud, formato numérico o rangos de fechas, como los presentes en contratos, productos y objetivos.

**Ejemplos de aplicación:**
- Título de actividad: 0, 1, 255 y 256 caracteres.
- Duración de llamada o reunión: 0 minutos, valor negativo, valor muy alto.
- Fechas de contrato: startDate igual, anterior o posterior a endDate.
- `last_name` de lead: 0, 1, 30 y 31 caracteres.
- `quantity` de account-product: 0, 1 y valores muy altos.

### 5.3 Tablas de Decisión

Permiten modelar combinaciones de condiciones que determinan un resultado. Son útiles para validar reglas de negocio basadas en múltiples variables, como permisos por rol, estados de entidades y combinaciones de campos obligatorios.

**Ejemplos de aplicación:**
- Usuario sin sesión, usuario estándar, manager o admin intenta eliminar/restaurar una entidad.
- Combinaciones de campos obligatorios en la creación de un lead (nombre, correo, empresa).
- Conversión de target a cuenta/contacto según existencia de `last_name` o `company`.
- Asignación de producto a cuenta según estado del producto y duplicados existentes.

### 5.4 Transición de Estados

Esta técnica verifica que las entidades cambien de estado de manera correcta ante acciones del usuario. En NextCRM es relevante para el ciclo de vida de registros con eliminación lógica (*soft delete*), restauración, estados de oportunidades y estados de asignaciones de productos.

**Ejemplos de aplicación:**
- Cuenta activa → eliminada lógicamente → restaurada por admin.
- Oportunidad `ACTIVE` → `INACTIVE` → no se puede restaurar mediante `update`.
- Asignación de producto `ACTIVE` → `CANCELLED`.
- Target activo → convertido a cuenta/contacto.

### 5.5 Pruebas Basadas en Casos de Uso

Se recorren los flujos principales desde la perspectiva del usuario final, asegurando que las operaciones críticas del CRM funcionen correctamente de extremo a extremo dentro del alcance funcional.

**Ejemplos de aplicación:**
- Flujo de creación de una cuenta, seguido de la creación de un contacto asociado y una oportunidad.
- Registro de una actividad vinculada a múltiples entidades.
- Asignación de un producto activo a una cuenta con fechas de vigencia válidas.

## 6. Diseño de Casos de Prueba

A continuación se desarrollan los casos de prueba funcionales organizados por módulo. Cada caso sigue la estructura estandarizada:

- **ID**: Código identificador único del caso de prueba (`CPF-XXXX`).
- **Funcionalidad**: Breve título que indica el propósito de la prueba.
- **Descripción**: Explicación clara y concisa del objetivo del caso de prueba.
- **Requisito Asociado**: Código del requerimiento funcional asociado.
- **Precondiciones**: Condiciones que deben cumplirse antes de ejecutar la prueba.
- **Datos de Entrada**: Información o parámetros requeridos para ejecutar la prueba.
- **Pasos de Ejecución**: Secuencia detallada de acciones que debe seguir el evaluador.
- **Técnicas de Pruebas**: Técnicas de caja negra utilizadas para diseñar el caso.
- **Prioridad**: Nivel de importancia del caso (Alta, Media, Baja).

Además, cada funcionalidad incluye las técnicas aplicadas (partición de equivalencia, valores límite, tablas de decisión, transición de estados) y un catálogo de pruebas con los casos concretos a ejecutar.

---

### 6.1. Gestión de Cuentas (Accounts)

#### 6.1.1. Crear cuenta

| ID | CPF-0001 |
| :---- | :---- |
| **Funcionalidad** | Crear cuenta |
| **Descripción** | Verificar que el sistema permita crear una cuenta con `name` obligatorio y campos opcionales validados, registrando audit log y evento de negocio. |
| **Requisito Asociado** | RF-ACC-01 |
| **Precondiciones** | Usuario autenticado con rol `admin`, `manager` o `user`. |
| **Datos de Entrada** | `name`, `email`, `website`, `office_phone`, `billing_street`, `billing_postal_code`, `description`, `assigned_to`, etc. |
| **Pasos de Ejecución** | 1. Acceder al formulario de creación de cuenta. 2. Completar los campos requeridos y opcionales. 3. Presionar "Guardar". 4. Verificar redirección o mensaje de éxito. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión, Transición de estados |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN1-PE-001 | `name` | 1-100 caracteres, no vacío | 0 caracteres, >100 caracteres |
| FN1-PE-002 | `email` | String vacío o formato email válido | Formato email inválido |
| FN1-PE-003 | `website` | String vacío o URL válida | URL inválida |
| FN1-PE-004 | `office_phone` | ≤50 caracteres | >50 caracteres |
| FN1-PE-005 | `description` | ≤1000 caracteres | >1000 caracteres |

**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN1-VL-001 | `name` | 1 carácter | 0 caracteres | 100 caracteres | 101 caracteres |
| FN1-VL-002 | `office_phone` | 0 caracteres | — | 50 caracteres | 51 caracteres |
| FN1-VL-003 | `description` | 0 caracteres | — | 1000 caracteres | 1001 caracteres |

**Tablas de decisión**

| Cod. | `name` válido | `email` válido | `website` válido | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN1-TD-001 | Sí | Sí | Sí | Cuenta creada exitosamente |
| FN1-TD-002 | No | — | — | Error: `name` requerido |
| FN1-TD-003 | Sí | No | — | Error: email inválido |
| FN1-TD-004 | Sí | Sí | No | Error: website inválida |

**Transición de estados**

![](https://ynoa-uploader.ynoacamino.me/uploads/1781238726_231.png)

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0001-01 | FN1-PE-001, FN1-PE-002, FN1-PE-003, FN1-TD-001 | `name`: "Acme Corp", `email`: "hola@acme.com", `website`: "https://acme.com" | Cuenta creada, estado "Active" | f+ |
| CPF-0001-02 | FN1-PE-001, FN1-TD-002, FN1-VL-001 | `name`: "" | Error: `name` requerido | f- |
| CPF-0001-03 | FN1-VL-001 | `name`: "A" | Cuenta creada | f+ |
| CPF-0001-04 | FN1-VL-001 | `name`: 101 caracteres | Error: `name` excede 100 caracteres | f- |
| CPF-0001-05 | FN1-PE-002, FN1-TD-003 | `name`: "Acme", `email`: "correo-invalido" | Error: email inválido | f- |
| CPF-0001-06 | FN1-PE-003, FN1-TD-004 | `name`: "Acme", `website`: "no-es-url" | Error: website inválida | f- |
| CPF-0001-07 | FN1-VL-002 | `name`: "Acme", `office_phone`: 51 caracteres | Error: teléfono excede 50 caracteres | f- |
| CPF-0001-08 | FN1-VL-003 | `name`: "Acme", `description`: 1001 caracteres | Error: descripción excede 1000 caracteres | f- |

---

#### 6.1.2. Eliminar y restaurar cuenta

| ID | CPF-0002 |
| :---- | :---- |
| **Funcionalidad** | Eliminar y restaurar cuenta |
| **Descripción** | Verificar que el sistema permita eliminar una cuenta de forma lógica y que únicamente un usuario `admin` pueda restaurarla. |
| **Requisito Asociado** | RF-ACC-03, RF-ACC-04 |
| **Precondiciones** | Existe una cuenta activa. |
| **Datos de Entrada** | ID de cuenta, rol del usuario. |
| **Pasos de Ejecución** | 1. Seleccionar cuenta activa. 2. Presionar "Eliminar". 3. Verificar soft delete. 4. Intentar restaurar con distintos roles. |
| **Técnicas de Pruebas** | Tablas de decisión, Transición de estados |
| **Prioridad** | Alta |

**Tablas de decisión**

| Cod. | Rol | Acción | Estado cuenta | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN2-TD-001 | admin | Eliminar | Activa | Soft delete exitoso |
| FN2-TD-002 | admin | Restaurar | Eliminada | Restauración exitosa |
| FN2-TD-003 | manager | Eliminar | Activa | Soft delete exitoso |
| FN2-TD-004 | manager | Restaurar | Eliminada | Error: sin permisos |
| FN2-TD-005 | user | Eliminar | Activa | Soft delete si tiene permiso de escritura |
| FN2-TD-006 | user | Restaurar | Eliminada | Error: sin permisos |

**Transición de estados**

![](https://ynoa-uploader.ynoacamino.me/uploads/1781238747_282.png)

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0002-01 | FN2-TD-001 | Rol `admin`, cuenta activa | Cuenta eliminada lógicamente (`deletedAt` != null) | f+ |
| CPF-0002-02 | FN2-TD-002 | Rol `admin`, cuenta eliminada | Cuenta restaurada (`deletedAt` = null) | f+ |
| CPF-0002-03 | FN2-TD-003 | Rol `manager`, cuenta activa | Cuenta eliminada lógicamente | f+ |
| CPF-0002-04 | FN2-TD-004 | Rol `manager`, cuenta eliminada | Error: sin permisos para restaurar | f- |
| CPF-0002-05 | FN2-TD-006 | Rol `user`, cuenta eliminada | Error: sin permisos para restaurar | f- |
| CPF-0002-06 | FN2-TD-005 | Rol `user` asignado a cuenta, cuenta activa | Cuenta eliminada lógicamente | f+ |

---

### 6.2. Gestión de Contactos (Contacts)

#### 6.2.1. Crear contacto

| ID | CPF-0003 |
| :---- | :---- |
| **Funcionalidad** | Crear contacto |
| **Descripción** | Verificar que el sistema permita crear un contacto con `last_name` obligatorio, datos opcionales y cuenta asociada. |
| **Requisito Asociado** | RF-CON-01 |
| **Precondiciones** | Usuario autenticado. Existe al menos una cuenta si se desea asociar. |
| **Datos de Entrada** | `first_name`, `last_name`, `email`, `account`, `birthday_day/month/year`, etc. |
| **Pasos de Ejecución** | 1. Acceder al formulario de contacto. 2. Ingresar datos. 3. Guardar. 4. Verificar creación y notificación al asignado. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN3-PE-001 | `last_name` | ≥1 carácter | Vacío |
| FN3-PE-002 | `email` | Vacío o formato válido | Formato inválido |
| FN3-PE-003 | `account` | UUID válido existente o vacío | UUID inexistente |

**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Observación |
| :---- | :---- | :---- | :---- | :---- |
| FN3-VL-001 | `last_name` | 1 carácter | 0 caracteres | Obligatorio |

**Tablas de decisión**

| Cod. | `last_name` | `email` | `account` | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN3-TD-001 | Sí | Sí | Sí | Contacto creado con cuenta |
| FN3-TD-002 | Sí | Sí | No | Contacto creado sin cuenta |
| FN3-TD-003 | No | — | — | Error: `last_name` requerido |
| FN3-TD-004 | Sí | No | — | Error: email inválido |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0003-01 | FN3-PE-001, FN3-PE-002, FN3-TD-001 | `last_name`: "García", `email`: "garcia@mail.com", `account`: uuid válido | Contacto creado y vinculado a cuenta | f+ |
| CPF-0003-02 | FN3-TD-002 | `last_name`: "García", `account`: vacío | Contacto creado sin cuenta | f+ |
| CPF-0003-03 | FN3-TD-003, FN3-VL-001 | `last_name`: "" | Error: `last_name` requerido | f- |
| CPF-0003-04 | FN3-TD-004 | `last_name`: "García", `email`: "sin-arroba" | Error: email inválido | f- |
| CPF-0003-05 | FN3-PE-003 | `last_name`: "García", `account`: uuid inexistente | Error: cuenta no encontrada | f- |

---

### 6.3. Gestión de Leads (Leads)

#### 6.3.1. Crear lead

| ID | CPF-0004 |
| :---- | :---- |
| **Funcionalidad** | Crear lead |
| **Descripción** | Verificar que el sistema permita crear leads con `last_name` obligatorio (1-30 caracteres), teléfono y correo validados. |
| **Requisito Asociado** | RF-LEA-01 |
| **Precondiciones** | Usuario autenticado. |
| **Datos de Entrada** | `first_name`, `last_name`, `company`, `email`, `phone`, `assigned_to`, etc. |
| **Pasos de Ejecución** | 1. Acceder al formulario de lead. 2. Ingresar datos. 3. Guardar. 4. Verificar creación y asignación por defecto. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN4-PE-001 | `last_name` | 1-30 caracteres | Vacío, >30 caracteres |
| FN4-PE-002 | `email` | Vacío o email válido | Formato inválido |
| FN4-PE-003 | `phone` | ≤15 caracteres | >15 caracteres |

**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN4-VL-001 | `last_name` | 1 carácter | 0 caracteres | 30 caracteres | 31 caracteres |
| FN4-VL-002 | `phone` | 0 caracteres | — | 15 caracteres | 16 caracteres |

**Tablas de decisión**

| Cod. | `last_name` | `email` | `phone` | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN4-TD-001 | Sí | Sí | Sí | Lead creado |
| FN4-TD-002 | No | — | — | Error: `last_name` requerido |
| FN4-TD-003 | Sí | No | — | Error: email inválido |
| FN4-TD-004 | Sí | Sí | No | Error: teléfono excede 15 caracteres |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0004-01 | FN4-TD-001 | `last_name`: "López", `email`: "lopez@mail.com", `phone`: "+51999999999" | Lead creado exitosamente | f+ |
| CPF-0004-02 | FN4-VL-001 | `last_name`: "A" | Lead creado | f+ |
| CPF-0004-03 | FN4-TD-002 | `last_name`: "" | Error: `last_name` requerido | f- |
| CPF-0004-04 | FN4-VL-001 | `last_name`: 31 caracteres | Error: `last_name` excede 30 caracteres | f- |
| CPF-0004-05 | FN4-TD-003 | `last_name`: "López", `email`: "mail" | Error: email inválido | f- |
| CPF-0004-06 | FN4-VL-002 | `last_name`: "López", `phone`: 16 caracteres | Error: teléfono excede 15 caracteres | f- |

---

### 6.4. Gestión de Oportunidades (Opportunities)

#### 6.4.1. Crear oportunidad

| ID | CPF-0005 |
| :---- | :---- |
| **Funcionalidad** | Crear oportunidad |
| **Descripción** | Verificar que el sistema permita crear oportunidades con `name` y `close_date` obligatorios, y que las actualizaciones de estado se comporten según las reglas de negocio. |
| **Requisito Asociado** | RF-OPP-01, RF-OPP-02, RF-OPP-05 |
| **Precondiciones** | Usuario autenticado. Existe cuenta/contacto opcional para vincular. |
| **Datos de Entrada** | `name`, `close_date`, `account`, `contact`, `budget`, `expected_revenue`, `currency`, `assigned_to`. |
| **Pasos de Ejecución** | 1. Acceder al formulario. 2. Ingresar datos. 3. Guardar. 4. Verificar creación con estado `ACTIVE`. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión, Transición de estados |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN5-PE-001 | `name` | ≥1 carácter | Vacío |
| FN5-PE-002 | `close_date` | Fecha válida futura o presente | Vacía, fecha inválida |
| FN5-PE-003 | `budget` | String numérico ≥ 0 | No numérico, negativo |
| FN5-PE-004 | `currency` | 3 caracteres ISO válidos | Diferente de 3 caracteres |

**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Observación |
| :---- | :---- | :---- | :---- | :---- |
| FN5-VL-001 | `name` | 1 carácter | 0 caracteres | Obligatorio |
| FN5-VL-002 | `budget` | 0 | -0.01 | Numérico |

**Tablas de decisión**

| Cod. | `name` | `close_date` | `budget` | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN5-TD-001 | Sí | Sí | Sí | Oportunidad creada |
| FN5-TD-002 | No | — | — | Error: `name` requerido |
| FN5-TD-003 | Sí | No | — | Error: `close_date` requerida |
| FN5-TD-004 | Sí | Sí | No | Error: `budget` inválido |

**Transición de estados**

![](https://ynoa-uploader.ynoacamino.me/uploads/1781238757_448.png)

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0005-01 | FN5-TD-001 | `name`: "Venta Q3", `close_date`: "2026-12-31", `budget`: "5000" | Oportunidad creada estado `ACTIVE` | f+ |
| CPF-0005-02 | FN5-TD-002 | `name`: "" | Error: `name` requerido | f- |
| CPF-0005-03 | FN5-TD-003 | `name`: "Venta Q3", `close_date`: "" | Error: `close_date` requerida | f- |
| CPF-0005-04 | FN5-TD-004 | `name`: "Venta Q3", `budget`: "no-numero" | Error: `budget` inválido | f- |
| CPF-0005-05 | FN5-VL-002 | `budget`: "-100" | Error: presupuesto negativo | f- |
| CPF-0005-06 | FN5-PE-004 | `currency`: "US" | Error: moneda debe tener 3 caracteres | f- |
| CPF-0005-07 | — | Actualizar oportunidad `INACTIVE` | Estado se fuerza a `ACTIVE` tras update (comportamiento esperado) | f+ |

---

### 6.5. Gestión de Contratos (Contracts)

#### 6.5.1. Crear contrato

| ID | CPF-0006 |
| :---- | :---- |
| **Funcionalidad** | Crear contrato |
| **Descripción** | Verificar que el sistema permita crear contratos con `title` (3-255 caracteres) y `value` obligatorios, además de fechas y estado. |
| **Requisito Asociado** | RF-CTR-01 |
| **Precondiciones** | Usuario autenticado. Existe cuenta para vincular. |
| **Datos de Entrada** | `title`, `value`, `startDate`, `endDate`, `account`, `currency`, `status`. |
| **Pasos de Ejecución** | 1. Acceder al formulario. 2. Ingresar datos. 3. Guardar. 4. Verificar creación. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN6-PE-001 | `title` | 3-255 caracteres | <3, >255, vacío |
| FN6-PE-002 | `value` | String numérico | No numérico, vacío |
| FN6-PE-003 | `currency` | 3 caracteres ISO o vacío | Diferente de 3 caracteres |
| FN6-PE-004 | `description` | ≤255 caracteres | >255 caracteres |

**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN6-VL-001 | `title` | 3 caracteres | 2 caracteres | 255 caracteres | 256 caracteres |
| FN6-VL-002 | `description` | 0 caracteres | — | 255 caracteres | 256 caracteres |

**Tablas de decisión**

| Cod. | `title` | `value` | `currency` | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN6-TD-001 | Sí | Sí | Sí | Contrato creado |
| FN6-TD-002 | No | — | — | Error: `title` inválido |
| FN6-TD-003 | Sí | No | — | Error: `value` inválido |
| FN6-TD-004 | Sí | Sí | No | Error: `currency` inválido |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0006-01 | FN6-TD-001 | `title`: "Contrato A", `value`: "10000", `currency`: "USD" | Contrato creado | f+ |
| CPF-0006-02 | FN6-TD-002, FN6-VL-001 | `title`: "AB" | Error: `title` mínimo 3 caracteres | f- |
| CPF-0006-03 | FN6-VL-001 | `title`: "ABC" | Contrato creado | f+ |
| CPF-0006-04 | FN6-VL-001 | `title`: 256 caracteres | Error: `title` excede 255 caracteres | f- |
| CPF-0006-05 | FN6-TD-003 | `title`: "Contrato A", `value`: "" | Error: `value` requerido | f- |
| CPF-0006-06 | FN6-TD-004 | `title`: "Contrato A", `value`: "10000", `currency`: "US" | Error: moneda inválida | f- |
| CPF-0006-07 | FN6-VL-002 | `description`: 256 caracteres | Error: descripción excede 255 caracteres | f- |

---

### 6.6. Gestión de Actividades (Activities)

#### 6.6.1. Crear actividad vinculada a múltiples entidades

| ID | CPF-0007 |
| :---- | :---- |
| **Funcionalidad** | Crear actividad vinculada a múltiples entidades |
| **Descripción** | Verificar que el sistema permita crear una actividad de tipo `call`, `meeting`, `note` o `email` vinculada a una o más entidades CRM. |
| **Requisito Asociado** | RF-ACT-01 |
| **Precondiciones** | Usuario autenticado. Existen entidades CRM a vincular. |
| **Datos de Entrada** | `type`, `title`, `date`, `description`, `duration`, `status`, `links` (entityType, entityId). |
| **Pasos de Ejecución** | 1. Acceder al formulario de actividad. 2. Seleccionar tipo. 3. Completar título, fecha y descripción. 4. Vincular una o más entidades. 5. Guardar. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN7-PE-001 | `type` | `call`, `meeting`, `note`, `email` | Valor no perteneciente al enum |
| FN7-PE-002 | `title` | No vacío | Vacío |
| FN7-PE-003 | `date` | Fecha/hora válida | Vacía, formato inválido |
| FN7-PE-004 | `links` | Al menos un link con `entityType` y `entityId` válidos | Sin links, link con tipo inválido |
| FN7-PE-005 | `duration` | ≥1 entero (solo call/meeting) | 0, negativo, en note/email |
**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Observación |
| :---- | :---- | :---- | :---- | :---- |
| FN7-VL-001 | `duration` | 1 minuto | 0 minutos | Para call/meeting |

**Tablas de decisión**

| Cod. | `type` | `title` | `date` | `links` | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN7-TD-001 | válido | Sí | Sí | Sí | Actividad creada |
| FN7-TD-002 | inválido | — | — | — | Error: tipo inválido |
| FN7-TD-003 | válido | No | — | — | Error: `title` requerido |
| FN7-TD-004 | válido | Sí | No | — | Error: `date` requerida |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0007-01 | FN7-TD-001 | `type`: "meeting", `title`: "Reunión inicial", `date`: "2026-06-20T10:00", `links`: [{account}] | Actividad creada y vinculada | f+ |
| CPF-0007-02 | FN7-TD-001 | `type`: "note", `title`: "Nota", `date`: "2026-06-20T10:00", `links`: [{account}, {contact}, {opportunity}] | Actividad creada con múltiples links | f+ |
| CPF-0007-03 | FN7-TD-002 | `type`: "task" | Error: tipo no permitido | f- |
| CPF-0007-04 | FN7-TD-003 | `title`: "" | Error: `title` requerido | f- |
| CPF-0007-05 | FN7-TD-004 | `date`: "" | Error: `date` requerida | f- |
| CPF-0007-06 | FN7-VL-001 | `type`: "call", `duration`: 0 | Error: duración mínima 1 minuto | f- |

---

### 6.7. Gestión de Productos (Products)

#### 6.7.1. Crear producto

| ID | CPF-0008 |
| :---- | :---- |
| **Funcionalidad** | Crear producto |
| **Descripción** | Verificar que solo usuarios `manager` o `admin` puedan crear productos con `name`, `type`, `unit_price` y `currency` obligatorios. |
| **Requisito Asociado** | RF-PRO-01 |
| **Precondiciones** | Usuario autenticado. |
| **Datos de Entrada** | `name`, `type`, `unit_price`, `currency`, `sku`, `status`, `categoryId`, `tax_rate`, etc. |
| **Pasos de Ejecución** | 1. Acceder al formulario. 2. Ingresar datos. 3. Guardar. 4. Verificar creación o rechazo por rol. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN8-PE-001 | `name` | 1-255 caracteres | Vacío, >255 caracteres |
| FN8-PE-002 | `type` | `PRODUCT` o `SERVICE` | Otro valor |
| FN8-PE-003 | `unit_price` | String numérico ≥ 0 | Vacío, negativo, no numérico |
| FN8-PE-004 | `currency` | 3 caracteres ISO válidos | Diferente de 3 caracteres |
| FN8-PE-005 | `sku` | Único, ≤100 caracteres | Duplicado, >100 caracteres |

**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN8-VL-001 | `name` | 1 carácter | 0 caracteres | 255 caracteres | 256 caracteres |
| FN8-VL-002 | `sku` | 0 caracteres | — | 100 caracteres | 101 caracteres |

**Tablas de decisión**

| Cod. | Rol | `name` | `type` | `unit_price` | `currency` | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| FN8-TD-001 | admin/manager | Sí | Sí | Sí | Sí | Producto creado |
| FN8-TD-002 | user | — | — | — | — | Error: sin permisos |
| FN8-TD-003 | admin/manager | No | — | — | — | Error: `name` requerido |
| FN8-TD-004 | admin/manager | Sí | No | — | — | Error: `type` inválido |
| FN8-TD-005 | admin/manager | Sí | Sí | No | — | Error: `unit_price` inválido |
| FN8-TD-006 | admin/manager | Sí | Sí | Sí | No | Error: `currency` inválida |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0008-01 | FN8-TD-001 | Rol `admin`, `name`: "Laptop", `type`: "PRODUCT", `unit_price`: "1200", `currency`: "USD" | Producto creado | f+ |
| CPF-0008-02 | FN8-TD-002 | Rol `user`, datos válidos | Error: sin permisos | f- |
| CPF-0008-03 | FN8-TD-003 | `name`: "" | Error: `name` requerido | f- |
| CPF-0008-04 | FN8-TD-004 | `type`: "GOODS" | Error: `type` inválido | f- |
| CPF-0008-05 | FN8-TD-005 | `unit_price`: "-50" | Error: precio inválido | f- |
| CPF-0008-06 | FN8-TD-006 | `currency`: "DOLAR" | Error: moneda inválida | f- |
| CPF-0008-07 | FN8-PE-005 | `sku`: duplicado existente | Error: SKU ya existe | f- |

---

#### 6.7.2. Importar productos masivamente

| ID | CPF-0009 |
| :---- | :---- |
| **Funcionalidad** | Importar productos masivamente desde CSV |
| **Descripción** | Verificar que el sistema permita importar hasta 500 filas de productos validando campos requeridos, SKU único, moneda habilitada y categoría existente. |
| **Requisito Asociado** | RF-PRO-04 |
| **Precondiciones** | Usuario autenticado con rol `manager` o `admin`. Existe archivo CSV. |
| **Datos de Entrada** | Archivo CSV con columnas: `name`, `type`, `unit_price`, `currency`, `sku`, `category`, etc. |
| **Pasos de Ejecución** | 1. Acceder a importación. 2. Cargar archivo CSV. 3. Mapear columnas. 4. Ejecutar importación. 5. Verificar resultados. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN9-PE-001 | Cantidad de filas | 1-500 | 0, >500 |
| FN9-PE-002 | `name` por fila | No vacío | Vacío |
| FN9-PE-003 | `type` por fila | `PRODUCT`/`SERVICE` | Otro valor |
| FN9-PE-004 | `unit_price` por fila | ≥0 numérico | Negativo, no numérico |
| FN9-PE-005 | `currency` por fila | Moneda habilitada, 3 caracteres | Moneda no habilitada |
| FN9-PE-006 | `sku` | Único en archivo y en base de datos | Duplicado en archivo o base de datos |
| FN9-PE-007 | `category` | Nombre de categoría existente y activa | Categoría inexistente |

**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN9-VL-001 | Filas CSV | 1 fila | 0 filas | 500 filas | 501 filas |

**Tablas de decisión**

| Cod. | Formato CSV | Filas ≤500 | Campos requeridos | SKU único | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN9-TD-001 | válido | Sí | Sí | Sí | Importación exitosa |
| FN9-TD-002 | inválido | — | — | — | Error: formato no soportado |
| FN9-TD-003 | válido | No | — | — | Error: excede 500 filas |
| FN9-TD-004 | válido | Sí | No | — | Error: campos faltantes |
| FN9-TD-005 | válido | Sí | Sí | No | Error: SKU duplicado |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0009-01 | FN9-TD-001 | CSV con 10 filas válidas, SKU únicos | 10 productos importados | f+ |
| CPF-0009-02 | FN9-VL-001 | CSV con 500 filas válidas | 500 productos importados | f+ |
| CPF-0009-03 | FN9-VL-001, FN9-TD-003 | CSV con 501 filas | Error: límite de 500 filas excedido | f- |
| CPF-0009-04 | FN9-TD-002 | Archivo .xlsx | Error: formato no soportado | f- |
| CPF-0009-05 | FN9-TD-004 | Fila con `name` vacío | Error: campo requerido faltante | f- |
| CPF-0009-06 | FN9-TD-005 | Dos filas con mismo SKU | Error: SKU duplicado en archivo | f- |
| CPF-0009-07 | FN9-PE-007 | Categoría "NoExiste" | Error: categoría no encontrada | f- |
| CPF-0009-08 | FN9-PE-004 | `unit_price`: "-10" en una fila | Error: precio negativo | f- |

---

### 6.8. Gestión de Tareas (Tasks)

#### 6.8.1. Crear tarea

| ID | CPF-0010 |
| :---- | :---- |
| **Funcionalidad** | Crear tarea CRM |
| **Descripción** | Verificar que el sistema permita crear tareas asociadas a una cuenta con `title`, `user`, `priority` y `content` validados. |
| **Requisito Asociado** | RF-TAS-01 |
| **Precondiciones** | Usuario autenticado. Existe cuenta. |
| **Datos de Entrada** | `title`, `user`, `priority`, `content`, `dueDateAt`, `tags`, `account`. |
| **Pasos de Ejecución** | 1. Acceder al formulario de tarea. 2. Completar campos. 3. Guardar. 4. Verificar notificación al usuario asignado. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN10-PE-001 | `title` | 3-255 caracteres | <3, >255, vacío |
| FN10-PE-002 | `user` | 3-255 caracteres | <3, >255, vacío |
| FN10-PE-003 | `priority` | 3-10 caracteres | <3, >10, vacío |
| FN10-PE-004 | `content` | 3-500 caracteres | <3, >500, vacío |

**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN10-VL-001 | `title` | 3 caracteres | 2 caracteres | 255 caracteres | 256 caracteres |
| FN10-VL-002 | `user` | 3 caracteres | 2 caracteres | 255 caracteres | 256 caracteres |
| FN10-VL-003 | `priority` | 3 caracteres | 2 caracteres | 10 caracteres | 11 caracteres |
| FN10-VL-004 | `content` | 3 caracteres | 2 caracteres | 500 caracteres | 501 caracteres |

**Tablas de decisión**

| Cod. | `title` | `user` | `priority` | `content` | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN10-TD-001 | Sí | Sí | Sí | Sí | Tarea creada |
| FN10-TD-002 | No | — | — | — | Error: `title` inválido |
| FN10-TD-003 | Sí | No | — | — | Error: `user` inválido |
| FN10-TD-004 | Sí | Sí | No | — | Error: `priority` inválida |
| FN10-TD-005 | Sí | Sí | Sí | No | Error: `content` inválido |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0010-01 | FN10-TD-001 | `title`: "Seguimiento", `user`: "Juan Pérez", `priority`: "high", `content`: "Llamar al cliente" | Tarea creada y notificada | f+ |
| CPF-0010-02 | FN10-TD-002, FN10-VL-001 | `title`: "AB" | Error: `title` mínimo 3 caracteres | f- |
| CPF-0010-03 | FN10-TD-003 | `user`: "" | Error: `user` requerido | f- |
| CPF-0010-04 | FN10-TD-004 | `priority`: "XY" | Error: `priority` mínimo 3 caracteres | f- |
| CPF-0010-05 | FN10-TD-005 | `content`: "XY" | Error: `content` mínimo 3 caracteres | f- |
| CPF-0010-06 | FN10-VL-004 | `content`: 501 caracteres | Error: `content` excede 500 caracteres | f- |
| CPF-0010-07 | FN10-VL-003 | `priority`: "critical-11" | Error: `priority` excede 10 caracteres | f- |

---

### 6.9. Gestión de Productos por Cuenta (Account-Products)

#### 6.9.1. Asignar producto a cuenta

| ID | CPF-0011 |
| :---- | :---- |
| **Funcionalidad** | Asignar producto a cuenta |
| **Descripción** | Verificar que el sistema permita asignar un producto `ACTIVE` a una cuenta con `quantity` ≥ 1, fechas coherentes y sin duplicados activos/pendientes. |
| **Requisito Asociado** | RF-ACP-01 |
| **Precondiciones** | Usuario autenticado con permiso de escritura sobre la cuenta. Existe producto `ACTIVE` y cuenta activa. |
| **Datos de Entrada** | `accountId`, `productId`, `quantity`, `currency`, `start_date`, `end_date`, `renewal_date`, `custom_price`. |
| **Pasos de Ejecución** | 1. Acceder al formulario de asignación. 2. Seleccionar producto y cuenta. 3. Ingresar cantidad y fechas. 4. Guardar. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión, Transición de estados |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN11-PE-001 | `quantity` | Entero ≥ 1 | 0, negativo, decimal |
| FN11-PE-002 | `currency` | 3 caracteres ISO | Diferente de 3 caracteres |
| FN11-PE-003 | `start_date` | Fecha válida | Vacía, fecha inválida |
| FN11-PE-004 | `end_date` | Posterior a `start_date` o vacía | Anterior a `start_date` |
| FN11-PE-005 | `productId` | Producto existente, `ACTIVE`, no eliminado | Producto inexistente, `DRAFT`, `ARCHIVED`, eliminado |
| FN11-PE-006 | Duplicado | No existe otra asignación ACTIVE/PENDING del mismo producto en la cuenta | Existe asignación ACTIVE/PENDING |

**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Observación |
| :---- | :---- | :---- | :---- | :---- |
| FN11-VL-001 | `quantity` | 1 | 0 | Entero |

**Tablas de decisión**

| Cod. | Producto válido | Permiso escritura | Sin duplicado | Fechas coherentes | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN11-TD-001 | Sí | Sí | Sí | Sí | Asignación creada |
| FN11-TD-002 | No | — | — | — | Error: producto no disponible |
| FN11-TD-003 | Sí | No | — | — | Error: sin permisos |
| FN11-TD-004 | Sí | Sí | No | — | Error: producto ya asignado |
| FN11-TD-005 | Sí | Sí | Sí | No | Error: fechas incoherentes |

**Transición de estados**

![](https://ynoa-uploader.ynoacamino.me/uploads/1781238773_796.png)

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0011-01 | FN11-TD-001 | Producto `ACTIVE`, cuenta con permiso, `quantity`: 1, fechas coherentes | Asignación creada estado `ACTIVE` | f+ |
| CPF-0011-02 | FN11-VL-001 | `quantity`: 0 | Error: cantidad mínima 1 | f- |
| CPF-0011-03 | FN11-TD-002 | Producto `DRAFT` | Error: producto no disponible | f- |
| CPF-0011-04 | FN11-TD-003 | Usuario `user` sin permiso sobre cuenta | Error: sin permisos | f- |
| CPF-0011-05 | FN11-TD-004 | Producto ya asignado `ACTIVE` a la cuenta | Error: duplicado activo/pendiente | f- |
| CPF-0011-06 | FN11-TD-005 | `start_date`: "2026-06-20", `end_date`: "2026-06-19" | Error: `end_date` anterior a `start_date` | f- |
| CPF-0011-07 | FN11-PE-002 | `currency`: "US" | Error: moneda inválida | f- |

---

### 6.10. Gestión de Objetivos (Targets)

#### 6.10.1. Convertir target

| ID | CPF-0012 |
| :---- | :---- |
| **Funcionalidad** | Convertir target a cuenta y contacto |
| **Descripción** | Verificar que el sistema permita convertir un target en una cuenta y un contacto de forma idempotente, requiriendo `last_name` o `company`. |
| **Requisito Asociado** | RF-TGT-04 |
| **Precondiciones** | Usuario autenticado. Existe target no convertido con `last_name` o `company`. |
| **Datos de Entrada** | ID del target. |
| **Pasos de Ejecución** | 1. Seleccionar target. 2. Presionar "Convertir". 3. Verificar creación de cuenta y contacto. 4. Verificar `converted_at` e IDs. |
| **Técnicas de Pruebas** | Partición de equivalencia, Tablas de decisión, Transición de estados |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN12-PE-001 | Target | No convertido, con `last_name` o `company` | Sin `last_name` ni `company` |
| FN12-PE-002 | Idempotencia | Target ya convertido | — |

**Tablas de decisión**

| Cod. | Target existe | No convertido | Tiene `last_name`/`company` | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN12-TD-001 | Sí | Sí | Sí | Crea cuenta y contacto, marca convertido |
| FN12-TD-002 | Sí | No | — | Devuelve IDs existentes (idempotente) |
| FN12-TD-003 | Sí | Sí | No | Error: datos insuficientes |
| FN12-TD-004 | No | — | — | Error: target no encontrado |

**Transición de estados**

![](https://ynoa-uploader.ynoacamino.me/uploads/1781238785_852.png)

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0012-01 | FN12-TD-001 | Target con `last_name`: "Ruiz", `company`: "Acme" | Cuenta y contacto creados, target convertido | f+ |
| CPF-0012-02 | FN12-TD-001 | Target solo con `company`: "Acme" | Cuenta y contacto creados | f+ |
| CPF-0012-03 | FN12-TD-002 | Target ya convertido | Devuelve mismos IDs, sin duplicados | f+ |
| CPF-0012-04 | FN12-TD-003 | Target sin `last_name` ni `company` | Error: datos insuficientes | f- |
| CPF-0012-05 | FN12-TD-004 | ID de target inexistente | Error: target no encontrado | f- |

---

#### 6.10.2. Importar targets

| ID | CPF-0013 |
| :---- | :---- |
| **Funcionalidad** | Importar targets masivamente |
| **Descripción** | Verificar que el sistema permita importar targets desde CSV validando que cada fila tenga `last_name` o `company`. |
| **Requisito Asociado** | RF-TGT-05 |
| **Precondiciones** | Usuario autenticado. Archivo CSV disponible. |
| **Datos de Entrada** | Archivo CSV con columnas de targets. |
| **Pasos de Ejecución** | 1. Cargar CSV. 2. Sugerir/mapear columnas. 3. Ejecutar importación. 4. Verificar filas válidas e inválidas. |
| **Técnicas de Pruebas** | Partición de equivalencia, Tablas de decisión |
| **Prioridad** | Media |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN13-PE-001 | Fila CSV | Tiene `last_name` o `company` | Sin `last_name` ni `company` |
| FN13-PE-002 | Mapeo | Columnas mapeadas a campos válidos | Columnas no mapeadas |

**Tablas de decisión**

| Cod. | Formato CSV | Mapeo válido | `last_name`/`company` | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN13-TD-001 | Sí | Sí | Sí | Importación exitosa |
| FN13-TD-002 | No | — | — | Error: formato inválido |
| FN13-TD-003 | Sí | No | — | Error: mapeo incompleto |
| FN13-TD-004 | Sí | Sí | No | Error: fila descartada |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0013-01 | FN13-TD-001 | CSV con 20 filas válidas | 20 targets importados | f+ |
| CPF-0013-02 | FN13-TD-004 | Fila con solo email y teléfono | Fila descartada / error | f- |
| CPF-0013-03 | FN13-TD-003 | CSV con columnas no mapeadas | Error: mapeo requerido | f- |
| CPF-0013-04 | FN13-TD-002 | Archivo .json | Error: formato no soportado | f- |

---

### 6.11. Gestión de Listas de Objetivos (Target-Lists)

#### 6.11.1. Crear lista y agregar targets

| ID | CPF-0014 |
| :---- | :---- |
| **Funcionalidad** | Crear lista de targets y agregar targets |
| **Descripción** | Verificar que el sistema permita crear listas con `name` obligatorio y agregar targets omitiendo duplicados. |
| **Requisito Asociado** | RF-TGL-01, RF-TGL-04 |
| **Precondiciones** | Usuario autenticado. Existen targets. |
| **Datos de Entrada** | `name`, `description`, `targetIds[]`. |
| **Pasos de Ejecución** | 1. Crear lista con `name`. 2. Seleccionar targets. 3. Agregar a lista. 4. Verificar que duplicados se omitan. |
| **Técnicas de Pruebas** | Partición de equivalencia, Tablas de decisión |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN14-PE-001 | `name` | ≥1 carácter | Vacío |
| FN14-PE-002 | `targetIds` | Array con IDs existentes | IDs inexistentes, duplicados |

**Tablas de decisión**

| Cod. | `name` | `targetIds` válidos | Duplicados | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN14-TD-001 | Sí | Sí | No | Lista creada, targets agregados |
| FN14-TD-002 | No | — | — | Error: `name` requerido |
| FN14-TD-003 | Sí | No | — | Error: targets no encontrados |
| FN14-TD-004 | Sí | Sí | Sí | Targets agregados, duplicados omitidos |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0014-01 | FN14-TD-001 | `name`: "Prospectos Q3", `targetIds`: [id1, id2] | Lista creada con 2 targets | f+ |
| CPF-0014-02 | FN14-TD-002 | `name`: "" | Error: `name` requerido | f- |
| CPF-0014-03 | FN14-TD-003 | `targetIds`: ["uuid-inexistente"] | Error: target no encontrado | f- |
| CPF-0014-04 | FN14-TD-004 | `targetIds`: [id1, id1, id2] | Lista con id1 e id2 (sin duplicados) | f+ |

---

### 6.13. Editar Cuenta (RF-ACC-02)

| ID | CPF-0016 |
| :---- | :---- |
| **Funcionalidad** | Editar cuenta |
| **Descripción** | Verificar que el sistema permita modificar una cuenta existente respetando validaciones y control de concurrencia por versión. |
| **Requisito Asociado** | RF-ACC-02 |
| **Precondiciones** | Existe una cuenta activa. Usuario autenticado con permiso de escritura. |
| **Datos de Entrada** | `id`, `name`, `email`, `website`, `version`. |
| **Pasos de Ejecución** | 1. Abrir formulario de edición. 2. Modificar campos. 3. Guardar. 4. Verificar incremento de versión y audit log. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN16-PE-001 | `name` | 1-100 caracteres | Vacío, >100 caracteres |
| FN16-PE-002 | `version` | Coincide con versión actual en BD | Desactualizada |

**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN16-VL-001 | `name` | 1 carácter | 0 caracteres | 100 caracteres | 101 caracteres |

**Tablas de decisión**

| Cod. | `name` válido | `version` correcta | Acción del Sistema |
| :---- | :---- | :---- | :---- |
| FN16-TD-001 | Sí | Sí | Cuenta actualizada |
| FN16-TD-002 | No | — | Error: `name` inválido |
| FN16-TD-003 | Sí | No | Error: conflicto de concurrencia |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0016-01 | FN16-TD-001 | `name`: "Acme Actualizado", `version`: correcta | Cuenta actualizada, versión +1 | f+ |
| CPF-0016-02 | FN16-TD-002 | `name`: "" | Error: `name` requerido | f- |
| CPF-0016-03 | FN16-VL-001 | `name`: 101 caracteres | Error: `name` excede 100 caracteres | f- |
| CPF-0016-04 | FN16-TD-003 | `version`: anterior a la actual | Error: conflicto de concurrencia | f- |

---

### 6.14. Gestionar Observadores de Cuenta (RF-ACC-05)

| ID | CPF-0017 |
| :---- | :---- |
| **Funcionalidad** | Agregar y quitar observadores de cuenta |
| **Descripción** | Verificar que usuarios con acceso puedan agregarse o quitarse como watchers de una cuenta. |
| **Requisito Asociado** | RF-ACC-05 |
| **Precondiciones** | Existe cuenta activa. Usuario autenticado. |
| **Datos de Entrada** | `accountId`, `userId`. |
| **Pasos de Ejecución** | 1. Ejecutar `watchAccount`. 2. Verificar registro en junction table. 3. Ejecutar `unwatchAccount`. 4. Verificar eliminación. |
| **Técnicas de Pruebas** | Tablas de decisión, Transición de estados |
| **Prioridad** | Media |

**Tablas de decisión**

| Cod. | Usuario tiene acceso | Ya es watcher | Acción | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN17-TD-001 | Sí | No | watch | Watcher agregado |
| FN17-TD-002 | Sí | Sí | watch | Sin cambios (no duplica) |
| FN17-TD-003 | Sí | Sí | unwatch | Watcher eliminado |
| FN17-TD-004 | No | — | watch | Error: sin permisos |

**Transición de estados**

| Estado inicial | Acción | Estado esperado |
| :---- | :---- | :---- |
| Sin watcher | watch | Con watcher |
| Con watcher | unwatch | Sin watcher |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0017-01 | FN17-TD-001 | Usuario con acceso, no watcher | Watcher agregado | f+ |
| CPF-0017-02 | FN17-TD-002 | Usuario ya watcher | Sin duplicados | f+ |
| CPF-0017-03 | FN17-TD-003 | Usuario watcher | Watcher eliminado | f+ |
| CPF-0017-04 | FN17-TD-004 | Usuario sin acceso | Error: sin permisos | f- |

---

### 6.15. Editar Contacto (RF-CON-02)

| ID | CPF-0018 |
| :---- | :---- |
| **Funcionalidad** | Editar contacto |
| **Descripción** | Verificar la edición de contactos con validación de `last_name`, email y cuenta asociada. |
| **Requisito Asociado** | RF-CON-02 |
| **Precondiciones** | Existe contacto activo. |
| **Datos de Entrada** | `id`, `first_name`, `last_name`, `email`, `accountId`. |
| **Pasos de Ejecución** | 1. Abrir formulario de edición. 2. Modificar campos. 3. Guardar. 4. Verificar cambios. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN18-PE-001 | `last_name` | ≥1 carácter | Vacío |
| FN18-PE-002 | `email` | Vacío o formato válido | Formato inválido |
| FN18-PE-003 | `accountId` | UUID existente o vacío | UUID inexistente |

**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Observación |
| :---- | :---- | :---- | :---- | :---- |
| FN18-VL-001 | `last_name` | 1 carácter | 0 caracteres | Obligatorio |

**Tablas de decisión**

| Cod. | `last_name` | `email` | `accountId` | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN18-TD-001 | Sí | Sí | Sí/vacío | Contacto actualizado |
| FN18-TD-002 | No | — | — | Error: `last_name` requerido |
| FN18-TD-003 | Sí | No | — | Error: email inválido |
| FN18-TD-004 | Sí | Sí | No | Error: cuenta no encontrada |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0018-01 | FN18-TD-001 | `last_name`: "García López", `email`: "nuevo@mail.com` | Contacto actualizado | f+ |
| CPF-0018-02 | FN18-TD-002 | `last_name`: "" | Error: `last_name` requerido | f- |
| CPF-0018-03 | FN18-TD-003 | `email`: "sin-formato" | Error: email inválido | f- |
| CPF-0018-04 | FN18-TD-004 | `accountId`: uuid inexistente | Error: cuenta no encontrada | f- |

---

### 6.16. Eliminar y Restaurar Contacto (RF-CON-03, RF-CON-04)

| ID | CPF-0019 |
| :---- | :---- |
| **Funcionalidad** | Eliminar y restaurar contacto |
| **Descripción** | Verificar soft delete y restauración de contactos con control de permisos por rol. |
| **Requisito Asociado** | RF-CON-03, RF-CON-04 |
| **Precondiciones** | Existe contacto activo o eliminado. |
| **Datos de Entrada** | ID de contacto, rol del usuario. |
| **Pasos de Ejecución** | 1. Eliminar contacto. 2. Verificar soft delete. 3. Intentar restaurar según rol. |
| **Técnicas de Pruebas** | Tablas de decisión, Transición de estados |
| **Prioridad** | Alta |

**Tablas de decisión**

| Cod. | Rol | Acción | Estado contacto | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN19-TD-001 | admin | Eliminar | Activa | Soft delete exitoso |
| FN19-TD-002 | admin | Restaurar | Eliminada | Restauración exitosa |
| FN19-TD-003 | user | Restaurar | Eliminada | Error: sin permisos |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0019-01 | FN19-TD-001 | Rol `admin`, contacto activo | Contacto eliminado lógicamente | f+ |
| CPF-0019-02 | FN19-TD-002 | Rol `admin`, contacto eliminado | Contacto restaurado | f+ |
| CPF-0019-03 | FN19-TD-003 | Rol `user`, contacto eliminado | Error: sin permisos para restaurar | f- |

---

### 6.17. Editar, Eliminar y Restaurar Lead (RF-LEA-02, RF-LEA-03, RF-LEA-04)

| ID | CPF-0021 |
| :---- | :---- |
| **Funcionalidad** | Editar, eliminar y restaurar lead |
| **Descripción** | Verificar el ciclo de vida completo de un lead: edición, soft delete y restauración. |
| **Requisito Asociado** | RF-LEA-02, RF-LEA-03, RF-LEA-04 |
| **Precondiciones** | Existe lead activo o eliminado. |
| **Datos de Entrada** | `id`, `last_name`, `email`, `rol`. |
| **Pasos de Ejecución** | 1. Editar lead. 2. Eliminar lead. 3. Intentar restaurar según rol. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión, Transición de estados |
| **Prioridad** | Alta |

**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN21-VL-001 | `last_name` | 1 carácter | 0 caracteres | 30 caracteres | 31 caracteres |

**Tablas de decisión**

| Cod. | `last_name` válido | Acción | Rol | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN21-TD-001 | Sí | Editar | cualquiera con permiso | Lead actualizado |
| FN21-TD-002 | No | Editar | — | Error: `last_name` inválido |
| FN21-TD-003 | — | Eliminar | admin/manager/user con permiso | Soft delete |
| FN21-TD-004 | — | Restaurar | admin | Restauración exitosa |
| FN21-TD-005 | — | Restaurar | user/manager | Error: sin permisos |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0021-01 | FN21-TD-001 | `last_name`: "Ruiz Actualizado" | Lead actualizado | f+ |
| CPF-0021-02 | FN21-TD-002, FN21-VL-001 | `last_name`: 31 caracteres | Error: `last_name` excede 30 caracteres | f- |
| CPF-0021-03 | FN21-TD-003 | Rol `admin`, lead activo | Lead eliminado lógicamente | f+ |
| CPF-0021-04 | FN21-TD-004 | Rol `admin`, lead eliminado | Lead restaurado | f+ |
| CPF-0021-05 | FN21-TD-005 | Rol `user`, lead eliminado | Error: sin permisos para restaurar | f- |

---

### 6.19. Convertir Lead (RF-LEA-05)

| ID | CPF-0022 |
| :---- | :---- |
| **Funcionalidad** | Convertir lead |
| **Descripción** | Verificar que un lead se convierta en cuenta, contacto y oportunidad, detectando duplicados y siendo idempotente. |
| **Requisito Asociado** | RF-LEA-05 |
| **Precondiciones** | Existe lead no convertido. |
| **Datos de Entrada** | `leadId`. |
| **Pasos de Ejecución** | 1. Seleccionar lead. 2. Ejecutar conversión. 3. Verificar creación de entidades y estado convertido. |
| **Técnicas de Pruebas** | Partición de equivalencia, Tablas de decisión, Transición de estados |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN22-PE-001 | Lead | No convertido, con `last_name` o `company` | Ya convertido, sin `last_name` ni `company` |

**Tablas de decisión**

| Cod. | Lead existe | No convertido | Tiene `last_name`/`company` | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN22-TD-001 | Sí | Sí | Sí | Crea cuenta, contacto y oportunidad |
| FN22-TD-002 | Sí | No | — | Devuelve entidades existentes (idempotente) |
| FN22-TD-003 | Sí | Sí | No | Error: datos insuficientes |
| FN22-TD-004 | No | — | — | Error: lead no encontrado |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0022-01 | FN22-TD-001 | Lead con `last_name`: "Ruiz", `company`: "Acme" | Cuenta, contacto y oportunidad creados | f+ |
| CPF-0022-02 | FN22-TD-001 | Lead solo con `last_name`: "Ruiz" | Contacto y oportunidad creados | f+ |

---

### 6.20. Editar, Eliminar y Restaurar Contrato (RF-CTR-02, RF-CTR-03, RF-CTR-04)

| ID | CPF-0023 |
| :---- | :---- |
| **Funcionalidad** | Editar, eliminar y restaurar contrato |
| **Descripción** | Verificar el ciclo de vida de un contrato con validaciones y control de permisos. |
| **Requisito Asociado** | RF-CTR-02, RF-CTR-03, RF-CTR-04 |
| **Precondiciones** | Existe contrato activo o eliminado. |
| **Datos de Entrada** | `id`, `title`, `value`, `rol`. |
| **Pasos de Ejecución** | 1. Editar contrato. 2. Eliminar contrato. 3. Intentar restaurar según rol. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores límite, Tablas de decisión, Transición de estados |
| **Prioridad** | Alta |

**Valores límite**

| Cod. | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN23-VL-001 | `title` | 3 caracteres | 2 caracteres | 255 caracteres | 256 caracteres |

**Tablas de decisión**

| Cod. | `title` válido | Acción | Rol | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN23-TD-001 | Sí | Editar | con permiso | Contrato actualizado |
| FN23-TD-002 | No | Editar | — | Error: `title` inválido |
| FN23-TD-003 | — | Eliminar | con permiso | Soft delete |
| FN23-TD-004 | — | Restaurar | admin | Restauración exitosa |
| FN23-TD-005 | — | Restaurar | user/manager | Error: sin permisos |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0023-01 | FN23-TD-001 | `title`: "Contrato Actualizado" | Contrato actualizado | f+ |
| CPF-0023-02 | FN23-TD-002, FN23-VL-001 | `title`: "AB" | Error: `title` mínimo 3 caracteres | f- |
| CPF-0023-03 | FN23-TD-003 | Rol `admin`, contrato activo | Contrato eliminado lógicamente | f+ |
| CPF-0023-04 | FN23-TD-004 | Rol `admin`, contrato eliminado | Contrato restaurado | f+ |
| CPF-0023-05 | FN23-TD-005 | Rol `user`, contrato eliminado | Error: sin permisos para restaurar | f- |

---

### 6.21. Editar y Eliminar Actividad (RF-ACT-02, RF-ACT-03)

| ID | CPF-0024 |
| :---- | :---- |
| **Funcionalidad** | Editar y eliminar actividad |
| **Descripción** | Verificar que se pueda modificar una actividad y sus links, así como eliminarla lógicamente. |
| **Requisito Asociado** | RF-ACT-02, RF-ACT-03 |
| **Precondiciones** | Existe actividad activa vinculada a entidades. |
| **Datos de Entrada** | `id`, `title`, `links[]`, `rol`. |
| **Pasos de Ejecución** | 1. Editar actividad cambiando título y links. 2. Eliminar actividad. 3. Verificar propagación. |
| **Técnicas de Pruebas** | Partición de equivalencia, Tablas de decisión, Transición de estados |
| **Prioridad** | Alta |

**Tablas de decisión**

| Cod. | `title` válido | Links válidos | Acción | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN24-TD-001 | Sí | Sí | Editar | Actividad actualizada |
| FN24-TD-002 | No | — | Editar | Error: `title` requerido |
| FN24-TD-003 | — | — | Eliminar (con permiso) | Soft delete y links eliminados |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0024-01 | FN24-TD-001 | Nuevo título y links válidos | Actividad actualizada | f+ |
| CPF-0024-02 | FN24-TD-002 | `title`: "" | Error: `title` requerido | f- |
| CPF-0024-03 | FN24-TD-003 | Eliminar actividad existente | Actividad eliminada lógicamente | f+ |

---

### 6.22. Editar y Eliminar Producto (RF-PRO-02, RF-PRO-03)

| ID | CPF-0025 |
| :---- | :---- |
| **Funcionalidad** | Editar y eliminar producto |
| **Descripción** | Verificar la edición de productos manteniendo SKU único y la eliminación lógica con control de rol. |
| **Requisito Asociado** | RF-PRO-02, RF-PRO-03 |
| **Precondiciones** | Existe producto activo. |
| **Datos de Entrada** | `id`, `name`, `sku`, `rol`. |
| **Pasos de Ejecución** | 1. Editar producto. 2. Intentar SKU duplicado. 3. Eliminar producto. |
| **Técnicas de Pruebas** | Partición de equivalencia, Tablas de decisión, Transición de estados |
| **Prioridad** | Alta |

**Tablas de decisión**

| Cod. | `name` válido | SKU único | Rol | Acción | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- | :---- |
| FN25-TD-001 | Sí | Sí | admin/manager | Editar | Producto actualizado |
| FN25-TD-002 | No | — | — | Editar | Error: `name` inválido |
| FN25-TD-003 | Sí | No | — | Editar | Error: SKU duplicado |
| FN25-TD-004 | — | — | admin/manager | Eliminar | Soft delete |
| FN25-TD-005 | — | — | user | Eliminar | Error: sin permisos |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0025-01 | FN25-TD-001 | `name`: "Laptop Pro", SKU único, rol `manager` | Producto actualizado | f+ |
| CPF-0025-02 | FN25-TD-002 | `name`: "" | Error: `name` requerido | f- |
| CPF-0025-03 | FN25-TD-003 | `sku`: SKU existente de otro producto | Error: SKU duplicado | f- |
| CPF-0025-04 | FN25-TD-004 | Rol `admin`, producto activo | Producto eliminado lógicamente | f+ |
| CPF-0025-05 | FN25-TD-005 | Rol `user`, producto activo | Error: sin permisos | f- |

---

### 6.23. Eliminar Tarea CRM (RF-TAS-02)

| ID | CPF-0026 |
| :---- | :---- |
| **Funcionalidad** | Eliminar tarea CRM |
| **Descripción** | Verificar que la eliminación de una tarea elimine en cascada comentarios y documentos asociados. |
| **Requisito Asociado** | RF-TAS-02 |
| **Precondiciones** | Existe tarea con comentarios y documentos. |
| **Datos de Entrada** | `taskId`, `rol`. |
| **Pasos de Ejecución** | 1. Seleccionar tarea. 2. Eliminar. 3. Verificar eliminación de comentarios y documentos. |
| **Técnicas de Pruebas** | Tablas de decisión, Transición de estados |
| **Prioridad** | Media |

**Tablas de decisión**

| Cod. | Tarea existe | Tiene relaciones | Rol | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN26-TD-001 | Sí | Sí | admin/manager/creador | Tarea y relaciones eliminadas |
| FN26-TD-002 | Sí | No | admin/manager/creador | Tarea eliminada |
| FN26-TD-003 | No | — | — | Error: tarea no encontrada |
| FN26-TD-004 | Sí | — | otro user | Error: sin permisos |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0026-01 | FN26-TD-001 | Tarea con comentarios y documentos, creador | Tarea y relaciones eliminadas | f+ |
| CPF-0026-02 | FN26-TD-003 | `taskId` inexistente | Error: tarea no encontrada | f- |
| CPF-0026-03 | FN26-TD-004 | Tarea de otro usuario | Error: sin permisos | f- |

---

### 6.24. Crear, Editar y Eliminar Target (RF-TGT-01, RF-TGT-02, RF-TGT-03)

| ID | CPF-0027 |
| :---- | :---- |
| **Funcionalidad** | Crear, editar y eliminar target |
| **Descripción** | Verificar el ciclo de vida de un target, donde `last_name` o `company` son obligatorios. |
| **Requisito Asociado** | RF-TGT-01, RF-TGT-02, RF-TGT-03 |
| **Precondiciones** | Usuario autenticado. Existe target para editar/eliminar. |
| **Datos de Entrada** | `last_name`, `company`, `email`, `rol`. |
| **Pasos de Ejecución** | 1. Crear target. 2. Editar target. 3. Eliminar target. |
| **Técnicas de Pruebas** | Partición de equivalencia, Tablas de decisión, Transición de estados |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
| :---- | :---- | :---- | :---- |
| FN27-PE-001 | `last_name`/`company` | Al menos uno presente | Ambos vacíos |

**Tablas de decisión**

| Cod. | `last_name`/`company` | Acción | Acción del Sistema |
| :---- | :---- | :---- | :---- |
| FN27-TD-001 | Sí | Crear | Target creado |
| FN27-TD-002 | No | Crear | Error: `last_name` o `company` requerido |
| FN27-TD-003 | Sí | Editar | Target actualizado |
| FN27-TD-004 | — | Eliminar (admin) | Soft delete |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0027-01 | FN27-TD-001 | `last_name`: "Ruiz" | Target creado | f+ |
| CPF-0027-02 | FN27-TD-001 | `company`: "Acme" | Target creado | f+ |
| CPF-0027-03 | FN27-TD-002 | `last_name`: "", `company`: "" | Error: `last_name` o `company` requerido | f- |
| CPF-0027-04 | FN27-TD-003 | `last_name`: "Ruiz Actualizado" | Target actualizado | f+ |
| CPF-0027-05 | FN27-TD-004 | Rol `admin`, target activo | Target eliminado lógicamente | f+ |

---

### 6.25. Editar y Eliminar Lista de Targets (RF-TGL-02, RF-TGL-03)

| ID | CPF-0028 |
| :---- | :---- |
| **Funcionalidad** | Editar y eliminar lista de targets |
| **Descripción** | Verificar la edición y eliminación lógica de listas de targets con control de permisos. |
| **Requisito Asociado** | RF-TGL-02, RF-TGL-03 |
| **Precondiciones** | Existe lista de targets. |
| **Datos de Entrada** | `id`, `name`, `rol`. |
| **Pasos de Ejecución** | 1. Editar nombre de lista. 2. Eliminar lista. |
| **Técnicas de Pruebas** | Partición de equivalencia, Tablas de decisión, Transición de estados |
| **Prioridad** | Alta |

**Tablas de decisión**

| Cod. | `name` válido | Rol | Acción | Acción del Sistema |
| :---- | :---- | :---- | :---- | :---- |
| FN28-TD-001 | Sí | admin/manager | Editar | Lista actualizada |
| FN28-TD-002 | No | — | Editar | Error: `name` requerido |
| FN28-TD-003 | — | admin/manager | Eliminar | Soft delete |
| FN28-TD-004 | — | user | Eliminar | Error: sin permisos |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0028-01 | FN28-TD-001 | `name`: "Lista Q3 Actualizada", rol `manager` | Lista actualizada | f+ |
| CPF-0028-02 | FN28-TD-002 | `name`: "" | Error: `name` requerido | f- |
| CPF-0028-03 | FN28-TD-003 | Rol `admin`, lista activa | Lista eliminada lógicamente | f+ |
| CPF-0028-04 | FN28-TD-004 | Rol `user`, lista activa | Error: sin permisos | f- |

---

 |

## 7. Matriz de Trazabilidad

La siguiente matriz relaciona cada requisito funcional identificado en la Sección 4 con los casos de prueba diseñados en la Sección 6 que lo cubren. Esto permite verificar que cada requisito cuenta con al menos un caso de prueba asociado y facilita el seguimiento del alcance de las pruebas.

| Requisito ID | Descripción | Casos de prueba asociados |
| :---- | :---- | :---- |
| RF-ACC-01 | Crear cuenta | CPF-0001 |
| RF-ACC-02 | Editar cuenta | CPF-0016 |
| RF-ACC-03 | Eliminar cuenta | CPF-0002 |
| RF-ACC-04 | Restaurar cuenta | CPF-0002 |
| RF-ACC-05 | Gestionar observadores | CPF-0017 |
| RF-ACC-06 | Crear tarea en cuenta | CPF-0010 |
| RF-CON-01 | Crear contacto | CPF-0003 |
| RF-CON-02 | Editar contacto | CPF-0018 |
| RF-CON-03 | Eliminar contacto | CPF-0019 |
| RF-CON-04 | Restaurar contacto | CPF-0019 |
| RF-LEA-01 | Crear lead | CPF-0004 |
| RF-LEA-02 | Editar lead | CPF-0021 |
| RF-LEA-03 | Eliminar lead | CPF-0021 |
| RF-LEA-04 | Restaurar lead | CPF-0021 |
| RF-LEA-05 | Convertir lead | CPF-0022 |
| RF-OPP-01 | Crear oportunidad | CPF-0005 |
| RF-OPP-02 | Editar oportunidad | CPF-0005 |
| RF-OPP-03 | Eliminar oportunidad | CPF-0005 |
| RF-OPP-04 | Restaurar oportunidad | CPF-0005 |
| RF-OPP-05 | Marcar oportunidad inactiva | CPF-0005 |
| RF-CTR-01 | Crear contrato | CPF-0006 |
| RF-CTR-02 | Editar contrato | CPF-0023 |
| RF-CTR-03 | Eliminar contrato | CPF-0023 |
| RF-CTR-04 | Restaurar contrato | CPF-0023 |
| RF-ACT-01 | Crear actividad | CPF-0007 |
| RF-ACT-02 | Editar actividad | CPF-0024 |
| RF-ACT-03 | Eliminar actividad | CPF-0024 |
| RF-PRO-01 | Crear producto | CPF-0008 |
| RF-PRO-02 | Editar producto | CPF-0025 |
| RF-PRO-03 | Eliminar producto | CPF-0025 |
| RF-PRO-04 | Importar productos | CPF-0009 |
| RF-TAS-01 | Crear tarea | CPF-0010 |
| RF-TAS-02 | Eliminar tarea | CPF-0026 |
| RF-ACP-01 | Asignar producto a cuenta | CPF-0011 |
| RF-ACP-02 | Cancelar asignación | CPF-0011 |
| RF-TGT-01 | Crear target | CPF-0027 |
| RF-TGT-02 | Editar target | CPF-0027 |
| RF-TGT-03 | Eliminar target | CPF-0027 |
| RF-TGT-04 | Convertir target | CPF-0012 |
| RF-TGT-05 | Importar targets | CPF-0013 |
| RF-TGL-01 | Crear lista de targets | CPF-0014 |
| RF-TGL-02 | Editar lista de targets | CPF-0028 |
| RF-TGL-03 | Eliminar lista de targets | CPF-0028 |
| RF-TGL-04 | Agregar targets a lista | CPF-0014 |

## 8. Conclusiones

El presente documento estableció el diseño de casos de prueba funcionales para el CRM básico de NextCRM, cubriendo los 11 módulos identificados en el alcance del proyecto. A partir del análisis del código fuente, se definieron requisitos funcionales reales, validaciones Zod, reglas de negocio y transiciones de estado que fueron modeladas mediante técnicas de caja negra.

Se diseñaron 26 funcionalidades críticas representadas por casos de prueba con IDs `CPF-0001` a `CPF-0028`, incluyendo 134 casos concretos en los catálogos de prueba. Las técnicas aplicadas fueron:

- **Partición de equivalencia**, para reducir el espacio de entrada en campos obligatorios, opcionales y formatos.
- **Análisis de valores límite**, para verificar longitudes máximas/mínimas, cantidades y rangos numéricos.
- **Tablas de decisión**, para modelar combinaciones de condiciones como permisos por rol, duplicados y fechas coherentes.
- **Transición de estados**, para validar ciclos de vida de entidades con soft delete, restauración, conversión de leads/targets y estados de asignaciones.
- **Pruebas basadas en casos de uso**, para recorrer flujos principales desde la perspectiva del usuario final.

La matriz de trazabilidad demuestra que los 44 requisitos funcionales identificados cuentan con al menos un caso de prueba asociado, alcanzando una cobertura funcional del 100% dentro del alcance definido. Los módulos de mayor riesgo funcional identificados son **Accounts**, **Opportunities**, **Products** (importación masiva), **Account-Products**, **Leads** (conversión), **Targets** (conversión e importación) y **Contracts**, debido a sus reglas de negocio, validaciones complejas y dependencias entre entidades. Se recomienda priorizar la ejecución de los casos de prueba asociados a estos módulos durante la fase de pruebas funcionales.

Finalmente, se sugiere complementar este diseño con pruebas end-to-end y pruebas no funcionales en etapas posteriores del proyecto.
