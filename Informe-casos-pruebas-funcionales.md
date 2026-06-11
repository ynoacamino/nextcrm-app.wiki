# Informe de Casos de Prueba Funcionales del Sistema NextCRM

## Índice
- [1. Introducción](#1-introducción)
- [2. Propósito](#2-propósito)
- [3. Alcance](#3-alcance)
- [4. Referencias](#4-referencias)
- [5. Entorno de pruebas](#5-entorno-de-pruebas)
- [6. Resultados de Pruebas Funcionales](#6-resultados-de-pruebas-funcionales)
- [7. Limitaciones](#7-limitaciones)
- [8. Estrategia y métodos de prueba aplicados](#8-estrategia-y-métodos-de-prueba-aplicados)
- [9. Conclusión](#9-conclusión)

## 1. Introducción

El presente informe documenta la ejecución de pruebas funcionales realizadas sobre **NextCRM**, un sistema CRM open-source construido sobre Next.js 16, React 19, TypeScript, Prisma 7 y PostgreSQL. El objetivo es evaluar la calidad funcional del CRM básico, identificar defectos potenciales y verificar el cumplimiento de los requisitos establecidos en el diseño de casos de prueba.

## 2. Propósito

Este documento sirve como referencia para:

- Describir el enfoque de pruebas adoptado y los niveles de cobertura alcanzados.
- Detallar la configuración del entorno de pruebas.
- Proporcionar evidencia sobre el comportamiento del sistema en escenarios controlados.
- Facilitar la reproducibilidad de las pruebas por parte del equipo de desarrollo y QA.

## 3. Alcance

Las pruebas abarcan los siguientes componentes y funcionalidades del CRM básico de NextCRM:

- **Frontend (Next.js 16 / React 19):** Formularios de creación, edición y eliminación de entidades CRM, validaciones de interfaz, navegación entre módulos y gestión de permisos por rol.
- **Backend (Server Actions / TypeScript / Prisma 7):** Lógica de negocio de cuentas, contactos, leads, oportunidades, contratos, actividades, productos, tareas, account-products, targets y target-lists.
- **Base de datos (PostgreSQL):** Persistencia de datos, eliminación lógica, restauración, relaciones entre entidades y control de concurrencia por versión.

No se incluyen en el alcance las pruebas de infraestructura subyacente, las pruebas de rendimiento, las integraciones reales con servicios externos ni las funcionalidades avanzadas de IA, búsqueda semántica (pgvector), procesos Inngest y servidor MCP.

## 4. Referencias

- **ISO/IEC/IEEE 29119:** Estándar internacional para pruebas de software.
- **Diseño de Casos de Prueba Funcionales — NextCRM:** Documento de diseño con requisitos funcionales, técnicas y casos de prueba.
- **Diseño de Casos de Prueba Unitarios — NextCRM (Módulo CRM):** Definición de unidades y estrategia de mocking.
- **Manual de Usuario — CRM Activities:** Guía de uso del módulo de actividades.
- **Repositorio oficial (fork):** [https://github.com/ynoacamino/nextcrm-app](https://github.com/ynoacamino/nextcrm-app)

## 5. Entorno de pruebas

### 5.1 Configuración del entorno

Las pruebas se ejecutan en un entorno local o de integración que replica la arquitectura de NextCRM. El stack tecnológico utilizado es:

- **Framework frontend/backend:** Next.js 16 con React 19 y TypeScript.
- **ORM y base de datos:** Prisma 7 con PostgreSQL.
- **Autenticación:** Better Auth.
- **Pruebas unitarias:** Vitest con React Testing Library.
- **Navegadores:** Google Chrome, Mozilla Firefox y Brave en sus últimas versiones estables.
- **Sistemas operativos:** Windows 11 y distribuciones Linux (Ubuntu 22.04/24.04).

El entorno se configura mediante variables de entorno locales y una base de datos PostgreSQL de pruebas inicializada con los esquemas actualizados del proyecto.

## 6. Resultados de Pruebas Funcionales

### 6.1. Gestión de Cuentas (Accounts)

#### 6.1.1. Crear cuenta

**CPF-0001-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0001-01 | Verificar la creación de una cuenta con todos los campos obligatorios y opcionales válidos. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Cuenta creada exitosamente, estado Active

**Resultado obtenido:** Cuenta creada exitosamente, estado Active

**Evidencia:**

![CPF-0001-01](images/functional-tests/CPF-0001-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0001-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0001-02 | Verificar que el sistema rechace el campo name vacío. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: name requerido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: name requerido

**Evidencia:**

![CPF-0001-02](images/functional-tests/CPF-0001-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0001-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0001-03 | Verificar que el sistema acepte un name de longitud mínima válida (1 carácter). | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Cuenta creada exitosamente

**Resultado obtenido:** Cuenta creada exitosamente

**Evidencia:**

![CPF-0001-03](images/functional-tests/CPF-0001-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0001-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0001-04 | Verificar que el sistema rechace un name que exceda 100 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: name excede 100 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: name excede 100 caracteres

**Evidencia:**

![CPF-0001-04](images/functional-tests/CPF-0001-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0001-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0001-05 | Verificar que el sistema rechace un email con formato inválido. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: email inválido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: email inválido

**Evidencia:**

![CPF-0001-05](images/functional-tests/CPF-0001-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0001-06**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0001-06 | Verificar que el sistema rechace una website con URL inválida. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: website inválida

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: website inválida

**Evidencia:**

![CPF-0001-06](images/functional-tests/CPF-0001-06.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0001-07**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0001-07 | Verificar que el sistema rechace office_phone con más de 50 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: teléfono excede 50 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: teléfono excede 50 caracteres

**Evidencia:**

![CPF-0001-07](images/functional-tests/CPF-0001-07.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0001-08**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0001-08 | Verificar que el sistema rechace description con más de 1000 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: descripción excede 1000 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: descripción excede 1000 caracteres

**Evidencia:**

![CPF-0001-08](images/functional-tests/CPF-0001-08.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.1.2. Editar cuenta

**CPF-0016-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0016-01 | Verificar la actualización de una cuenta con datos válidos y versión correcta. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Cuenta actualizada exitosamente, versión incrementada

**Resultado obtenido:** Cuenta actualizada exitosamente, versión incrementada

**Evidencia:**

![CPF-0016-01](images/functional-tests/CPF-0016-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0016-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0016-02 | Verificar que el sistema rechace el campo name vacío al editar. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: name requerido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: name requerido

**Evidencia:**

![CPF-0016-02](images/functional-tests/CPF-0016-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0016-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0016-03 | Verificar que el sistema rechace un name que exceda 100 caracteres al editar. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: name excede 100 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: name excede 100 caracteres

**Evidencia:**

![CPF-0016-03](images/functional-tests/CPF-0016-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0016-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0016-04 | Verificar que el sistema detecte conflicto de concurrencia con versión desactualizada. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: conflicto de concurrencia

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: conflicto de concurrencia

**Evidencia:**

![CPF-0016-04](images/functional-tests/CPF-0016-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.1.3. Eliminar y restaurar cuenta

**CPF-0002-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0002-01 | Verificar la eliminación lógica de una cuenta activa por un usuario admin. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Cuenta eliminada lógicamente

**Resultado obtenido:** Cuenta eliminada lógicamente

**Evidencia:**

![CPF-0002-01](images/functional-tests/CPF-0002-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0002-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0002-02 | Verificar la restauración de una cuenta eliminada por un usuario admin. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Cuenta restaurada exitosamente

**Resultado obtenido:** Cuenta restaurada exitosamente

**Evidencia:**

![CPF-0002-02](images/functional-tests/CPF-0002-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0002-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0002-03 | Verificar la eliminación lógica de una cuenta activa por un usuario manager. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Cuenta eliminada lógicamente

**Resultado obtenido:** Cuenta eliminada lógicamente

**Evidencia:**

![CPF-0002-03](images/functional-tests/CPF-0002-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0002-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0002-04 | Verificar que un usuario manager no pueda restaurar una cuenta eliminada. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: sin permisos para restaurar

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: sin permisos para restaurar

**Evidencia:**

![CPF-0002-04](images/functional-tests/CPF-0002-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0002-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0002-05 | Verificar que un usuario user no pueda restaurar una cuenta eliminada. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: sin permisos para restaurar

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: sin permisos para restaurar

**Evidencia:**

![CPF-0002-05](images/functional-tests/CPF-0002-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0002-06**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0002-06 | Verificar la eliminación lógica de una cuenta activa por un usuario user asignado. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Cuenta eliminada lógicamente

**Resultado obtenido:** Cuenta eliminada lógicamente

**Evidencia:**

![CPF-0002-06](images/functional-tests/CPF-0002-06.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.1.4. Gestionar observadores de cuenta

**CPF-0017-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0017-01 | Verificar que un usuario con acceso pueda agregarse como watcher de una cuenta. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Watcher agregado exitosamente

**Resultado obtenido:** Watcher agregado exitosamente

**Evidencia:**

![CPF-0017-01](images/functional-tests/CPF-0017-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0017-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0017-02 | Verificar que el sistema no duplique watchers al intentar agregar uno existente. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Sin cambios, no se duplica el watcher

**Resultado obtenido:** Alert con Error, no da información adicional sobre el error

**Evidencia:**

![CPF-0017-02](images/functional-tests/CPF-0017-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0017-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0017-03 | Verificar que un usuario watcher pueda removerse de una cuenta. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Watcher eliminado exitosamente

**Resultado obtenido:** Watcher eliminado exitosamente

**Evidencia:**

![CPF-0017-03](images/functional-tests/CPF-0017-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0017-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0017-04 | Verificar que un usuario sin acceso no pueda agregarse como watcher. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Incapacidad de ver el account para agregarlo como watcher, error de permisos

**Resultado obtenido:** El sistema no muestra el account en la lista para agregarlo como watcher

**Evidencia:**

![CPF-0017-04](images/functional-tests/CPF-0017-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

### 6.2. Gestión de Contactos

#### 6.2.1. Crear contacto

**CPF-0003-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0003-01 | Verificar la creación de un contacto con last_name válido, email y cuenta asociada. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Contacto creado y vinculado a cuenta

**Resultado obtenido:** Contacto creado y vinculado a cuenta

**Evidencia:**

![CPF-0003-01](images/functional-tests/CPF-0003-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0003-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0003-02 | Verificar la creación de un contacto sin cuenta asociada. | Manual | Fallido | Se encontró un defecto: el sistema no permite crear un contacto sin asociarlo a una cuenta. |

**Resultado esperado:** Contacto creado sin cuenta

**Resultado obtenido:** Error: No se pudo crear el contacto

**Evidencia:**

![CPF-0003-02](images/functional-tests/CPF-0003-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0003-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0003-03 | Verificar que el sistema rechace el campo last_name vacío. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: last_name requerido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: last_name requerido

**Evidencia:**

![CPF-0003-03](images/functional-tests/CPF-0003-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0003-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0003-04 | Verificar que el sistema rechace un email con formato inválido. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: email inválido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: email inválido

**Evidencia:**

![CPF-0003-04](images/functional-tests/CPF-0003-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0003-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0003-05 | Verificar que el sistema rechace una cuenta inexistente. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: cuenta no encontrada

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: cuenta no encontrada

**Evidencia:**

![CPF-0003-05](images/functional-tests/CPF-0003-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.2.2. Editar contacto

**CPF-0018-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0018-01 | Verificar la actualización de un contacto con datos válidos. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Contacto actualizado exitosamente

**Resultado obtenido:** Contacto actualizado exitosamente

**Evidencia:**

![CPF-0018-01](images/functional-tests/CPF-0018-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0018-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0018-02 | Verificar que el sistema rechace el campo last_name vacío al editar. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: last_name requerido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: last_name requerido

**Evidencia:**

![CPF-0018-02](images/functional-tests/CPF-0018-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0018-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0018-03 | Verificar que el sistema rechace un email con formato inválido al editar. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: email inválido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: email inválido

**Evidencia:**

![CPF-0018-03](images/functional-tests/CPF-0018-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0018-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0018-04 | Verificar que el sistema rechace una cuenta inexistente al editar. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: cuenta no encontrada

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: cuenta no encontrada

**Evidencia:**

![CPF-0018-04](images/functional-tests/CPF-0018-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.2.3. Eliminar y restaurar contacto

**CPF-0019-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0019-01 | Verificar la eliminación lógica de un contacto activo por un usuario admin. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Contacto eliminado lógicamente

**Resultado obtenido:** Contacto eliminado lógicamente

**Evidencia:**

![CPF-0019-01](images/functional-tests/CPF-0019-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0019-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0019-02 | Verificar la restauración de un contacto eliminado por un usuario admin. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Contacto restaurado exitosamente

**Resultado obtenido:** Contacto restaurado exitosamente

**Evidencia:**

![CPF-0019-02](images/functional-tests/CPF-0019-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0019-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0019-03 | Verificar que un usuario user no pueda restaurar un contacto eliminado. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: sin permisos para restaurar

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: sin permisos para restaurar

**Evidencia:**

![CPF-0019-03](images/functional-tests/CPF-0019-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

### 6.3. Gestión de Leads (Leads)

#### 6.3.1. Crear lead

**CPF-0004-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0004-01 | Verificar la creación de un lead con last_name, email y teléfono válidos. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Lead creado exitosamente

**Resultado obtenido:** Lead creado exitosamente

**Evidencia:**

![CPF-0004-01](images/functional-tests/CPF-0004-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0004-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0004-02 | Verificar que el sistema acepte un last_name de longitud mínima válida. | Manual | Fallido | No volvio a cargar la pagina |

**Resultado esperado:** Lead creado exitosamente

**Resultado obtenido:** Corrupcion en el servidor

**Evidencia:**

![CPF-0004-02](images/functional-tests/CPF-0004-02.png)

Se muestra el comportamiento inesperado del sistema para este caso de prueba, indicando un posible defecto en la validación de last_name.

---

**CPF-0004-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0004-03 | Verificar que el sistema rechace el campo last_name vacío. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: last_name requerido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: last_name requerido

**Evidencia:**

![CPF-0004-03](images/functional-tests/CPF-0004-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0004-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0004-04 | Verificar que el sistema rechace un last_name que exceda 30 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: last_name excede 30 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: last_name excede 30 caracteres

**Evidencia:**

![CPF-0004-04](images/functional-tests/CPF-0004-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0004-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0004-05 | Verificar que el sistema rechace un email con formato inválido. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: email inválido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: email inválido

**Evidencia:**

![CPF-0004-05](images/functional-tests/CPF-0004-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0004-06**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0004-06 | Verificar que el sistema rechace un phone con más de 15 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: teléfono excede 15 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: teléfono excede 15 caracteres

**Evidencia:**

![CPF-0004-06](images/functional-tests/CPF-0004-06.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.3.2. Editar, eliminar y restaurar lead

**CPF-0021-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0021-01 | Verificar la actualización de un lead con last_name válido. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Lead actualizado exitosamente

**Resultado obtenido:** Lead actualizado exitosamente

**Evidencia:**

![CPF-0021-01](images/functional-tests/CPF-0021-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0021-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0021-02 | Verificar que el sistema rechace un last_name que exceda 30 caracteres al editar. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: last_name excede 30 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: last_name excede 30 caracteres

**Evidencia:**

![CPF-0021-02](images/functional-tests/CPF-0021-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0021-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0021-03 | Verificar la eliminación lógica de un lead activo por un usuario admin. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Lead eliminado lógicamente

**Resultado obtenido:** Lead eliminado lógicamente

**Evidencia:**


![CPF-0021-03](images/functional-tests/CPF-0021-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0021-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0021-04 | Verificar la restauración de un lead eliminado por un usuario admin. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Lead restaurado exitosamente

**Resultado obtenido:** Lead restaurado exitosamente

**Evidencia:**


![CPF-0021-04](images/functional-tests/CPF-0021-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0021-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0021-05 | Verificar que un usuario user no pueda restaurar un lead eliminado. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** No se muestra el boton para restaurar/

**Resultado obtenido:** El sistema no muestra el lead eliminado en la lista, por lo que no se puede intentar restaurarlo, mostrando el comportamiento esperado para un usuario sin permisos de restauración.

**Evidencia:**


![CPF-0021-05](images/functional-tests/CPF-0021-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.3.3. Convertir lead

**CPF-0022-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0022-01 | Verificar la conversión de un lead con last_name y company en cuenta, contacto y oportunidad. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Cuenta, contacto y oportunidad creados

**Resultado obtenido:** Cuenta, contacto y oportunidad creados

**Evidencia:**


![CPF-0022-01](images/functional-tests/CPF-0022-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0022-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0022-02 | Verificar la conversión de un lead solo con last_name en contacto y oportunidad. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Contacto y oportunidad creados

**Resultado obtenido:** Contacto y oportunidad creados

**Evidencia:**


![CPF-0022-02](images/functional-tests/CPF-0022-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

### 6.4. Gestión de Oportunidades (Opportunities)

#### 6.4.1. Crear oportunidad

**CPF-0005-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0005-01 | Verificar la creación de una oportunidad con name, close_date y budget válidos. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Oportunidad creada exitosamente, estado ACTIVE

**Resultado obtenido:** Oportunidad creada exitosamente, estado ACTIVE

**Evidencia:**


![CPF-0005-01](images/functional-tests/CPF-0005-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0005-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0005-02 | Verificar que el sistema rechace el campo name vacío. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: name requerido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: name requerido

**Evidencia:**


![CPF-0005-02](images/functional-tests/CPF-0005-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0005-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0005-03 | Verificar que el sistema rechace el campo close_date vacío. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: close_date requerida

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: close_date requerida

**Evidencia:**


![CPF-0005-03](images/functional-tests/CPF-0005-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0005-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0005-04 | Verificar que el sistema rechace un budget no numérico. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: budget inválido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: budget inválido

**Evidencia:**


![CPF-0005-04](images/functional-tests/CPF-0005-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0005-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0005-05 | Verificar que el sistema rechace un budget negativo. | Manual | Fallido | Se encontró un defecto: el sistema no rechaza el presupuesto negativo. |

**Resultado esperado:** Error: presupuesto negativo

**Resultado obtenido:** El sistema permite guardar o procesar el valor negativo; no se muestra el mensaje de error esperado.

**Evidencia:**

![CPF-0005-05](images/functional-tests/CPF-0005-05-FALLIDO.png)

Se muestra el comportamiento fallido del sistema para este caso de prueba.

---

**CPF-0005-06**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0005-06 | Verificar que el sistema rechace una currency con menos de 3 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: moneda debe tener 3 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: moneda debe tener 3 caracteres

**Evidencia:**


![CPF-0005-06](images/functional-tests/CPF-0005-06.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0005-07**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0005-07 | Verificar que el sistema fuerce el estado ACTIVE al actualizar una oportunidad INACTIVE. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Estado de oportunidad forzado a ACTIVE

**Resultado obtenido:** Estado de oportunidad forzado a ACTIVE

**Evidencia:**


![CPF-0005-07](images/functional-tests/CPF-0005-07.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

### 6.5. Gestión de Contratos (Contracts)

#### 6.5.1. Crear contrato

**CPF-0006-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0006-01 | Verificar la creación de un contrato con title, value y currency válidos. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Contrato creado exitosamente

**Resultado obtenido:** Contrato creado exitosamente

**Evidencia:**


![CPF-0006-01](images/functional-tests/CPF-0006-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0006-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0006-02 | Verificar que el sistema rechace un title con menos de 3 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: title mínimo 3 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: title mínimo 3 caracteres

**Evidencia:**


![CPF-0006-02](images/functional-tests/CPF-0006-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0006-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0006-03 | Verificar que el sistema acepte un title de longitud mínima válida. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Contrato creado exitosamente

**Resultado obtenido:** Contrato creado exitosamente

**Evidencia:**


![CPF-0006-03](images/functional-tests/CPF-0006-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0006-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0006-04 | Verificar que el sistema rechace un title que exceda 255 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: title excede 255 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: title excede 255 caracteres

**Evidencia:**


![CPF-0006-04](images/functional-tests/CPF-0006-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0006-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0006-05 | Verificar que el sistema rechace el campo value vacío. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: value requerido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: value requerido

**Evidencia:**


![CPF-0006-05](images/functional-tests/CPF-0006-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0006-06**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0006-06 | Verificar que el sistema rechace una currency inválida. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: moneda inválida

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: moneda inválida

**Evidencia:**


![CPF-0006-06](images/functional-tests/CPF-0006-06.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0006-07**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0006-07 | Verificar que el sistema rechace description con más de 255 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: descripción excede 255 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: descripción excede 255 caracteres

**Evidencia:**


![CPF-0006-07](images/functional-tests/CPF-0006-07.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.5.2. Editar, eliminar y restaurar contrato

**CPF-0023-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0023-01 | Verificar la actualización de un contrato con title válido. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Contrato actualizado exitosamente

**Resultado obtenido:** Contrato actualizado exitosamente

**Evidencia:**


![CPF-0023-01](images/functional-tests/CPF-0023-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0023-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0023-02 | Verificar que el sistema rechace un title con menos de 3 caracteres al editar. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: title mínimo 3 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: title mínimo 3 caracteres

**Evidencia:**


![CPF-0023-02](images/functional-tests/CPF-0023-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0023-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0023-03 | Verificar la eliminación lógica de un contrato activo por un usuario admin. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Contrato eliminado lógicamente

**Resultado obtenido:** Contrato eliminado lógicamente

**Evidencia:**


![CPF-0023-03](images/functional-tests/CPF-0023-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0023-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0023-04 | Verificar la restauración de un contrato eliminado por un usuario admin. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Contrato restaurado exitosamente

**Resultado obtenido:** Contrato restaurado exitosamente

**Evidencia:**


![CPF-0023-04](images/functional-tests/CPF-0023-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0023-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0023-05 | Verificar que un usuario user no pueda restaurar un contrato eliminado. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: sin permisos para restaurar

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: sin permisos para restaurar

**Evidencia:**


![CPF-0023-05](images/functional-tests/CPF-0023-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

### 6.6. Gestión de Actividades (Activities)

#### 6.6.1. Crear actividad vinculada a múltiples entidades


**CPF-0007-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0007-01 | Verificar la creación de una actividad meeting vinculada a una cuenta. | Manual | Fallido | Se encontró un defecto: al presionar "Guardar" la operación no termina y el sistema se queda colgado. |

**Resultado esperado:** Actividad creada y vinculada a cuenta

**Resultado obtenido:** Tras completar el formulario y presionar "Guardar", el indicador de carga permanece activo indefinidamente. La actividad no se crea y la interfaz no responde.

**Evidencia:**


![CPF-0007-01](images/functional-tests/CPF-0007-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---


**CPF-0007-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0007-02 | Verificar la creación de una actividad note vinculada a múltiples entidades. | Manual | Fallido | Se encontró un defecto: al presionar "Guardar" la operación no termina y el sistema se queda colgado. |

**Resultado esperado:** Actividad creada con múltiples links

**Resultado obtenido:** Tras completar el formulario y presionar "Guardar", el indicador de carga permanece activo indefinidamente. La actividad no se crea y la interfaz no responde.

**Evidencia:**


![CPF-0007-02](images/functional-tests/CPF-0007-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0007-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0007-03 | Verificar que el sistema rechace un type no permitido. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** El sistema impide seleccionar un tipo de actividad no permitido.

**Resultado obtenido:** El campo `type` es un selector desplegable; solo muestra los tipos permitidos (`call`, `meeting`, `note`, `email`). No es posible introducir manualmente un valor no permitido, por lo que el caso no aplica como rechazo explícito.

**Evidencia:**


![CPF-0007-03](images/functional-tests/CPF-0007-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0007-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0007-04 | Verificar que el sistema rechace el campo title vacío. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: title requerido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: title requerido

**Evidencia:**


![CPF-0007-04](images/functional-tests/CPF-0007-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0007-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0007-05 | Verificar que el sistema rechace el campo date vacío. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: date requerida

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: date requerida

**Evidencia:**


![CPF-0007-05](images/functional-tests/CPF-0007-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0007-06**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0007-06 | Verificar que el sistema rechace duration de 0 minutos en una llamada. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: duración mínima 1 minuto

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: duración mínima 1 minuto

**Evidencia:**


![CPF-0007-06](images/functional-tests/CPF-0007-06.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.6.2. Editar y eliminar actividad


**CPF-0024-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0024-01 | Verificar la actualización de una actividad cambiando título y links. | Manual | Fallido | No se pudo ejecutar: el sistema no es capaz de crear una actividad (CPF-0007-01 fallido), por lo que no existe una actividad para editar. |

**Resultado esperado:** Actividad actualizada exitosamente

**Resultado obtenido:** No se pudo llegar a la edición de una actividad porque la creación previa no funciona. Al presionar "Guardar" en el formulario de creación, la operación se queda colgada y no se genera el registro.

**Evidencia:**


![CPF-0024-01](images/functional-tests/CPF-0024-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---


**CPF-0024-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0024-02 | Verificar que el sistema rechace el campo title vacío al editar. | Manual | Fallido | No se pudo ejecutar: el sistema no es capaz de crear una actividad (CPF-0007-01 fallido), por lo que no existe una actividad para editar. |

**Resultado esperado:** Error: title requerido

**Resultado obtenido:** No se pudo llegar a la edición de una actividad porque la creación previa no funciona. Al presionar "Guardar" en el formulario de creación, la operación se queda colgada y no se genera el registro.

**Evidencia:**


![CPF-0024-02](images/functional-tests/CPF-0024-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---


**CPF-0024-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0024-03 | Verificar la eliminación lógica de una actividad existente. | Manual | Fallido | No se pudo ejecutar: el sistema no es capaz de crear una actividad (CPF-0007-01 fallido), por lo que no existe una actividad para eliminar. |

**Resultado esperado:** Actividad eliminada lógicamente

**Resultado obtenido:** No se pudo llegar a la eliminación de una actividad porque la creación previa no funciona. Al presionar "Guardar" en el formulario de creación, la operación se queda colgada y no se genera el registro.

**Evidencia:**


![CPF-0024-03](images/functional-tests/CPF-0024-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

### 6.7. Gestión de Productos (Products)

#### 6.7.1. Crear producto

**CPF-0008-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0008-01 | Verificar la creación de un producto por un usuario admin con todos los campos válidos. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Producto creado exitosamente

**Resultado obtenido:** Producto creado exitosamente

**Evidencia:**


![CPF-0008-01](images/functional-tests/CPF-0008-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0008-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0008-02 | Verificar que un usuario user no pueda crear productos. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: sin permisos

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: sin permisos

**Evidencia:**


![CPF-0008-02](images/functional-tests/CPF-0008-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0008-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0008-03 | Verificar que el sistema rechace el campo name vacío. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: name requerido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: name requerido

**Evidencia:**


![CPF-0008-03](images/functional-tests/CPF-0008-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0008-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0008-04 | Verificar que el sistema rechace un type inválido. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: type inválido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: type inválido

**Evidencia:**


![CPF-0008-04](images/functional-tests/CPF-0008-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---


**CPF-0008-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0008-05 | Verificar que el sistema rechace un unit_price negativo. | Manual | Fallido | Se encontró un defecto: el sistema permite crear un producto con `unit_price` negativo. |

**Resultado esperado:** Error: precio inválido

**Resultado obtenido:** El sistema permite crear el producto con `unit_price` negativo; no se muestra mensaje de error ni se rechaza la entrada.

**Evidencia:**


![CPF-0008-05](images/functional-tests/CPF-0008-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0008-06**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0008-06 | Verificar que el sistema rechace una currency inválida. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: moneda inválida

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: moneda inválida

**Evidencia:**


![CPF-0008-06](images/functional-tests/CPF-0008-06.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0008-07**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0008-07 | Verificar que el sistema rechace un SKU duplicado. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: SKU ya existe

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: SKU ya existe

**Evidencia:**


![CPF-0008-07](images/functional-tests/CPF-0008-07.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.7.2. Importar productos masivamente desde CSV

**CPF-0009-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0009-01 | Verificar la importación exitosa de 10 productos desde CSV válido. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** 10 productos importados exitosamente

**Resultado obtenido:** 10 productos importados exitosamente

**Evidencia:**


![CPF-0009-01](images/functional-tests/CPF-0009-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0009-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0009-02 | Verificar la importación exitosa del límite superior de 500 productos. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** 500 productos importados exitosamente

**Resultado obtenido:** 500 productos importados exitosamente

**Evidencia:**


![CPF-0009-02](images/functional-tests/CPF-0009-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0009-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0009-03 | Verificar que el sistema rechace un CSV con más de 500 filas. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: límite de 500 filas excedido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: límite de 500 filas excedido

**Evidencia:**


![CPF-0009-03](images/functional-tests/CPF-0009-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0009-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0009-04 | Verificar que el sistema rechace un archivo con formato no soportado. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: formato no soportado

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: formato no soportado

**Evidencia:**


![CPF-0009-04](images/functional-tests/CPF-0009-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0009-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0009-05 | Verificar que el sistema rechace una fila con name vacío. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: campo requerido faltante

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: campo requerido faltante

**Evidencia:**


![CPF-0009-05](images/functional-tests/CPF-0009-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0009-06**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0009-06 | Verificar que el sistema rechace SKUs duplicados dentro del archivo. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: SKU duplicado en archivo

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: SKU duplicado en archivo

**Evidencia:**


![CPF-0009-06](images/functional-tests/CPF-0009-06.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0009-07**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0009-07 | Verificar que el sistema rechace una categoría inexistente. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: categoría no encontrada

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: categoría no encontrada

**Evidencia:**


![CPF-0009-07](images/functional-tests/CPF-0009-07.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0009-08**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0009-08 | Verificar que el sistema rechace un unit_price negativo en una fila. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: precio negativo

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: precio negativo

**Evidencia:**


![CPF-0009-08](images/functional-tests/CPF-0009-08.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.7.3. Editar y eliminar producto

**CPF-0025-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0025-01 | Verificar la actualización de un producto con name válido y SKU único. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Producto actualizado exitosamente

**Resultado obtenido:** Producto actualizado exitosamente

**Evidencia:**


![CPF-0025-01](images/functional-tests/CPF-0025-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0025-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0025-02 | Verificar que el sistema rechace el campo name vacío al editar. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: name requerido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: name requerido

**Evidencia:**


![CPF-0025-02](images/functional-tests/CPF-0025-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0025-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0025-03 | Verificar que el sistema rechace un SKU duplicado al editar. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: SKU duplicado

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: SKU duplicado

**Evidencia:**


![CPF-0025-03](images/functional-tests/CPF-0025-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0025-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0025-04 | Verificar la eliminación lógica de un producto por un usuario admin. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Producto eliminado lógicamente

**Resultado obtenido:** Producto eliminado lógicamente

**Evidencia:**


![CPF-0025-04](images/functional-tests/CPF-0025-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0025-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0025-05 | Verificar que un usuario user no pueda eliminar productos. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: sin permisos

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: sin permisos

**Evidencia:**


![CPF-0025-05](images/functional-tests/CPF-0025-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

### 6.8. Gestión de Tareas (Tasks)

#### 6.8.1. Crear tarea CRM

**CPF-0010-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0010-01 | Verificar la creación de una tarea con title, user, priority y content válidos. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Tarea creada y notificada exitosamente

**Resultado obtenido:** Tarea creada y notificada exitosamente

**Evidencia:**


![CPF-0010-01](images/functional-tests/CPF-0010-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0010-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0010-02 | Verificar que el sistema rechace un title con menos de 3 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: title mínimo 3 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: title mínimo 3 caracteres

**Evidencia:**


![CPF-0010-02](images/functional-tests/CPF-0010-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0010-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0010-03 | Verificar que el sistema rechace el campo user vacío. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: user requerido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: user requerido

**Evidencia:**


![CPF-0010-03](images/functional-tests/CPF-0010-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0010-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0010-04 | Verificar que el sistema rechace un priority con menos de 3 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: priority mínimo 3 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: priority mínimo 3 caracteres

**Evidencia:**


![CPF-0010-04](images/functional-tests/CPF-0010-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0010-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0010-05 | Verificar que el sistema rechace un content con menos de 3 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: content mínimo 3 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: content mínimo 3 caracteres

**Evidencia:**


![CPF-0010-05](images/functional-tests/CPF-0010-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0010-06**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0010-06 | Verificar que el sistema rechace content con más de 500 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: content excede 500 caracteres

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: content excede 500 caracteres

**Evidencia:**


![CPF-0010-06](images/functional-tests/CPF-0010-06.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0010-07**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0010-07 | Verificar que el sistema rechace priority con más de 10 caracteres. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** El sistema impide seleccionar una `priority` con más de 10 caracteres.

**Resultado obtenido:** El campo `priority` es un selector desplegable con valores predefinidos dentro del límite permitido. No es posible introducir manualmente un valor mayor a 10 caracteres, por lo que el caso no aplica como rechazo explícito.

**Evidencia:**


![CPF-0010-07](images/functional-tests/CPF-0010-07.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.8.2. Eliminar tarea CRM

**CPF-0026-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0026-01 | Verificar la eliminación en cascada de una tarea con comentarios y documentos. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Tarea y relaciones eliminadas exitosamente

**Resultado obtenido:** Tarea y relaciones eliminadas exitosamente

**Evidencia:**


![CPF-0026-01](images/functional-tests/CPF-0026-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0026-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0026-02 | Verificar que el sistema rechace eliminar una tarea inexistente. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: tarea no encontrada

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: tarea no encontrada

**Evidencia:**


![CPF-0026-02](images/functional-tests/CPF-0026-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0026-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0026-03 | Verificar que un usuario sin permiso no pueda eliminar una tarea de otro usuario. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: sin permisos

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: sin permisos

**Evidencia:**


![CPF-0026-03](images/functional-tests/CPF-0026-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

### 6.9. Gestión de Productos por Cuenta (Account-Products)

#### 6.9.1. Asignar producto a cuenta


**CPF-0011-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0011-01 | Verificar la asignación de un producto ACTIVE a una cuenta con datos válidos. | Manual | Fallido | Se encontró un defecto: al intentar asignar el producto el sistema muestra una página de error del servidor. |

**Resultado esperado:** Asignación creada exitosamente, estado ACTIVE

**Resultado obtenido:** El sistema redirige a una página de error: "This page couldn't load. A server error occurred. Reload to try again." Se observa un error en la consola del navegador.

**Evidencia:**


![CPF-0011-01](images/functional-tests/CPF-0011-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---


**CPF-0011-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0011-02 | Verificar que el sistema rechace una quantity de 0. | Manual | Fallido | Se encontró un defecto: al intentar asignar el producto el sistema muestra una página de error del servidor. |

**Resultado esperado:** Error: cantidad mínima 1

**Resultado obtenido:** El sistema redirige a una página de error: "This page couldn't load. A server error occurred. Reload to try again." Se observa un error en la consola del navegador.

**Evidencia:**


![CPF-0011-02](images/functional-tests/CPF-0011-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0011-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0011-03 | Verificar que el sistema rechace un producto en estado DRAFT. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** El sistema impide seleccionar un producto en estado `DRAFT` para la asignación.

**Resultado obtenido:** Los productos con estado `DRAFT` no aparecen en el selector de productos, por lo que no es posible seleccionarlos para asignar a una cuenta.

**Evidencia:**


![CPF-0011-03](images/functional-tests/CPF-0011-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0011-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0011-04 | Verificar que un usuario user sin permiso no pueda asignar productos. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** El sistema impide que un usuario sin permisos asigne productos a la cuenta.

**Resultado obtenido:** Un usuario `user` que no tiene la cuenta asignada no puede acceder a la página de la cuenta; por tanto, no puede llegar a la funcionalidad de asignación de productos.

**Evidencia:**


![CPF-0011-04](images/functional-tests/CPF-0011-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0011-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0011-05 | Verificar que el sistema rechace un producto ya asignado ACTIVE a la cuenta. | Manual | Fallido | Se encontró un defecto: al intentar asignar el producto el sistema muestra una página de error del servidor. |

**Resultado esperado:** Error: duplicado activo/pendiente

**Resultado obtenido:** El sistema redirige a una página de error: "This page couldn't load. A server error occurred. Reload to try again." Se observa un error en la consola del navegador.

**Evidencia:**


![CPF-0011-05](images/functional-tests/CPF-0011-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0011-06**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0011-06 | Verificar que el sistema rechace fechas incoherentes. | Manual | Fallido | Se encontró un defecto: al intentar asignar el producto el sistema muestra una página de error del servidor. |

**Resultado esperado:** Error: end_date anterior a start_date

**Resultado obtenido:** El sistema redirige a una página de error: "This page couldn't load. A server error occurred. Reload to try again." Se observa un error en la consola del navegador.

**Evidencia:**

![CPF-0011-06](images/functional-tests/CPF-0011-06.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0011-07**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0011-07 | Verificar que el sistema rechace una currency inválida. | Manual | Fallido | Se encontró un defecto: al intentar asignar el producto el sistema muestra una página de error del servidor. |

**Resultado esperado:** Error: moneda inválida

**Resultado obtenido:** El sistema redirige a una página de error: "This page couldn't load. A server error occurred. Reload to try again." Se observa un error en la consola del navegador.

**Evidencia:**

![CPF-0011-07](images/functional-tests/CPF-0011-07.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

### 6.10. Gestión de Objetivos (Targets)

#### 6.10.1. Convertir target

**CPF-0012-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0012-01 | Verificar la conversión de un target con last_name y company en cuenta y contacto. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Cuenta y contacto creados, target convertido

**Resultado obtenido:** Cuenta y contacto creados, target convertido

**Evidencia:**


![CPF-0012-01](images/functional-tests/CPF-0012-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0012-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0012-02 | Verificar la conversión de un target solo con company en cuenta y contacto. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Cuenta y contacto creados

**Resultado obtenido:** Cuenta y contacto creados

**Evidencia:**


![CPF-0012-02](images/functional-tests/CPF-0012-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0012-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0012-03 | Verificar la idempotencia al convertir un target ya convertido. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Devuelve mismos IDs, sin duplicados

**Resultado obtenido:** Devuelve mismos IDs, sin duplicados

**Evidencia:**


![CPF-0012-03](images/functional-tests/CPF-0012-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0012-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0012-04 | Verificar que el sistema rechace un target sin last_name ni company. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: datos insuficientes

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: datos insuficientes

**Evidencia:**


![CPF-0012-04](images/functional-tests/CPF-0012-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0012-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0012-05 | Verificar que el sistema rechace un target inexistente. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: target no encontrado

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: target no encontrado

**Evidencia:**


![CPF-0012-05](images/functional-tests/CPF-0012-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.10.2. Importar targets masivamente

**CPF-0013-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0013-01 | Verificar la importación exitosa de 20 targets desde CSV válido. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** 20 targets importados exitosamente

**Resultado obtenido:** 20 targets importados exitosamente

**Evidencia:**


![CPF-0013-01](images/functional-tests/CPF-0013-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0013-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0013-02 | Verificar que el sistema descarte una fila sin last_name ni company. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Fila descartada / error

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Fila descartada / error

**Evidencia:**


![CPF-0013-02](images/functional-tests/CPF-0013-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0013-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0013-03 | Verificar que el sistema rechace un CSV con columnas no mapeadas. | Manual | Fallido | Se encontró un defecto: el sistema no rechaza un CSV con columnas no mapeadas. |

**Resultado esperado:** Error: mapeo requerido

**Resultado obtenido:** El sistema procesa el archivo sin exigir el mapeo de todas las columnas; no se muestra el mensaje de error esperado.

**Evidencia:**

![CPF-0013-03](images/functional-tests/CPF-0013-03-FALLIDO.png)

Se muestra el comportamiento fallido del sistema para este caso de prueba.

---

**CPF-0013-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0013-04 | Verificar que el sistema rechace un archivo con formato no soportado. | Manual | Fallido | Se encontró un defecto: el sistema no rechaza el formato no soportado. |

**Resultado esperado:** Error: formato no soportado

**Resultado obtenido:** El sistema acepta o procesa el archivo a pesar de su formato no soportado; no se muestra el mensaje de error esperado.

**Evidencia:**

![CPF-0013-04](images/functional-tests/CPF-0013-04-FALLIDO.png)

Se muestra el comportamiento fallido del sistema para este caso de prueba.

---

#### 6.10.3. Crear, editar y eliminar target

**CPF-0027-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0027-01 | Verificar la creación de un target con last_name válido. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Target creado exitosamente

**Resultado obtenido:** Target creado exitosamente

**Evidencia:**


![CPF-0027-01](images/functional-tests/CPF-0027-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0027-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0027-02 | Verificar la creación de un target con company válido. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Target creado exitosamente

**Resultado obtenido:** Target creado exitosamente

**Evidencia:**


![CPF-0027-02](images/functional-tests/CPF-0027-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0027-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0027-03 | Verificar que el sistema rechace un target sin last_name ni company. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: last_name o company requerido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: last_name o company requerido

**Evidencia:**


![CPF-0027-03](images/functional-tests/CPF-0027-03.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0027-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0027-04 | Verificar la actualización de un target con last_name válido. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Target actualizado exitosamente

**Resultado obtenido:** Target actualizado exitosamente

**Evidencia:**


![CPF-0027-04](images/functional-tests/CPF-0027-04.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0027-05**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0027-05 | Verificar la eliminación lógica de un target por un usuario admin. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Target eliminado lógicamente

**Resultado obtenido:** Target eliminado lógicamente

**Evidencia:**


![CPF-0027-05](images/functional-tests/CPF-0027-05.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

### 6.11. Gestión de Listas de Objetivos (Target-Lists)

#### 6.11.1. Crear lista de targets y agregar targets

**CPF-0014-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0014-01 | Verificar la creación de una lista de targets con name válido y dos targets. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Lista creada con 2 targets

**Resultado obtenido:** Lista creada con 2 targets

**Evidencia:**


![CPF-0014-01](images/functional-tests/CPF-0014-01.jpg)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0014-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0014-02 | Verificar que el sistema rechace el campo name vacío. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** El sistema impide crear la lista si el campo `name` está vacío.

**Resultado obtenido:** El campo `name` vacío desactiva el botón de creación, impidiendo enviar el formulario sin mostrar un mensaje de error.

**Evidencia:**

![CPF-0014-02](images/functional-tests/CPF-0014-02.jpg)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0014-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0014-03 | Verificar que el sistema rechace un target inexistente en la lista. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: target no encontrado

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: target no encontrado

**Evidencia:**

![CPF-0014-03](images/functional-tests/CPF-0014-03.jpg)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0014-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0014-04 | Verificar que el sistema omita duplicados al agregar targets a una lista. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Lista con id1 e id2, sin duplicados

**Resultado obtenido:** Lista con id1 e id2, sin duplicados

**Evidencia:**

![CPF-0014-04-a](images/functional-tests/CPF-0014-04-a.jpg)

![CPF-0014-04-b](images/functional-tests/CPF-0014-04-b.jpg)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

#### 6.11.2. Editar y eliminar lista de targets


**CPF-0028-01**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0028-01 | Verificar la actualización de una lista de targets con name válido. | Manual | Fallido | Se encontró un defecto: el sistema no permite editar el nombre de la lista de targets. |

**Resultado esperado:** Lista actualizada exitosamente

**Resultado obtenido:** El sistema no permite editar el nombre de la lista; la interfaz no responde o no habilita la edición del campo `name`.

**Evidencia:**


![CPF-0028-01](images/functional-tests/CPF-0028-01.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0028-02**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0028-02 | Verificar que el sistema rechace el campo name vacío al editar. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: name requerido

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: name requerido

**Evidencia:**


![CPF-0028-02](images/functional-tests/CPF-0028-02.png)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0028-03**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0028-03 | Verificar la eliminación lógica de una lista por un usuario admin. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Lista eliminada lógicamente

**Resultado obtenido:** Lista eliminada lógicamente

**Evidencia:**


![CPF-0028-03](images/functional-tests/CPF-0028-03.jpg)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

**CPF-0028-04**

| ID | Descripción | Tipo | Estado | Defectos |
| :---- | :---- | :---- | :---- | :---- |
| CPF-0028-04 | Verificar que un usuario user no pueda eliminar una lista. | Manual | Exitoso | No se encontraron defectos |

**Resultado esperado:** Error: sin permisos

**Resultado obtenido:** El sistema rechaza la entrada mostrando el mensaje esperado: Error: sin permisos

**Evidencia:**

![CPF-0028-04](images/functional-tests/CPF-0028-04.jpg)

Se muestra el comportamiento esperado del sistema para este caso de prueba.

---

## 7. Limitaciones

- No se realizan pruebas de carga ni de rendimiento bajo estrés.
- Las pruebas no cubren la validación de la infraestructura en la nube ni del entorno de producción.
- No se prueban integraciones reales con servicios de correo electrónico, pasarelas de pago ni servicios externos.
- Las funcionalidades avanzadas de IA, búsqueda semántica (pgvector), procesos Inngest y servidor MCP quedan fuera del alcance.

## 8. Estrategia y métodos de prueba aplicados

### 8.1 Técnicas de diseño de pruebas

Durante la ejecución de pruebas se aplicaron las siguientes técnicas de caja negra:

- **Partición de equivalencia:** Se dividieron los datos de entrada en clases válidas e inválidas para reducir la cantidad de pruebas sin perder cobertura funcional. Por ejemplo, se probaron campos obligatorios vacíos, formatos de correo válidos e inválidos, y roles de usuario con diferentes permisos.
- **Análisis de valores límite:** Se probaron valores cercanos a los extremos permitidos, como límites de caracteres en campos de texto, cantidades mínimas y máximas, y rangos de fechas.
- **Tablas de decisión:** Se organizaron combinaciones de condiciones y respuestas esperadas para validar reglas complejas, como permisos por rol, duplicados y transiciones de estado.
- **Transición de estados:** Se verificaron los ciclos de vida de las entidades, incluyendo eliminación lógica, restauración y conversión de leads/targets.
- **Pruebas basadas en casos de uso:** Se recorrieron paso a paso los flujos principales del sistema desde la perspectiva del usuario final.

## 9. Conclusión

El enfoque de pruebas de NextCRM combina técnicas de caja negra aplicadas sobre el CRM básico, cubriendo los módulos críticos de cuentas, contactos, leads, oportunidades, contratos, actividades, productos, tareas, account-products, targets y target-lists. La ejecución documentada permite identificar defectos funcionales, validar reglas de negocio y garantizar que el sistema se comporta correctamente ante datos válidos, inválidos y en condiciones límite.

Se recomienda continuar con la ejecución de los casos de prueba restantes, documentar los defectos encontrados en la sección de resultados y complementar este informe con pruebas end-to-end y no funcionales en etapas posteriores del proyecto.
