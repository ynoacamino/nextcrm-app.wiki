# Diseño de Flujos de Integración

# 1. Introducción

## 1.1 Objetivo

Definir y documentar los flujos de integración entre los módulos principales del sistema CRM, verificando la correcta comunicación entre componentes, la consistencia de los datos almacenados y el cumplimiento de las reglas de negocio establecidas.

## 1.2 Alcance

Este documento cubre las pruebas de integración de los módulos principales del CRM:

- Accounts (Cuentas)
- Contacts (Contactos)
- Leads (Prospectos)
- Opportunities (Oportunidades)
- Contracts (Contratos)
- Activities (Actividades)
- Sistema de autenticación
- Base de datos

## 1.3 Sistema CRM evaluado

El sistema evaluado corresponde a un CRM desarrollado con Next.js, Prisma ORM y una base de datos relacional. La aplicación permite gestionar clientes, contactos, prospectos, oportunidades comerciales, contratos y actividades de seguimiento.

---

# 2. Arquitectura de Integración

## 2.1 Módulos involucrados

| Módulo | Función |
|---------|---------|
| Login | Autenticación de usuarios |
| Accounts | Gestión de empresas y clientes |
| Contacts | Gestión de contactos asociados |
| Leads | Gestión de prospectos |
| Opportunities | Gestión de oportunidades comerciales |
| Contracts | Gestión de contratos |
| Activities | Seguimiento de actividades |
| Database | Persistencia de datos |

## 2.2 Dependencias entre módulos

- Accounts se relaciona con Contacts.
- Accounts se relaciona con Opportunities.
- Accounts se relaciona con Contracts.
- Leads puede convertirse en Accounts y Opportunities.
- Opportunities puede generar Contracts.
- Activities puede asociarse a cualquier entidad CRM.
- Todos los módulos interactúan con la Base de Datos.

## 2.3 Flujo general de datos

```text
Usuario
   ↓
Interfaz CRM
   ↓
Server Actions
   ↓
Prisma ORM
   ↓
Base de Datos

Base de Datos
   ↑
Prisma ORM
   ↑
Server Actions
   ↑
Interfaz CRM
```

---

# 3. Entorno de Pruebas

## 3.1 Base de datos utilizada

- PostgreSQL
- Prisma ORM
- Modelo relacional basado en schema.prisma

## 3.2 Datos de prueba

### Cuenta

| Campo | Valor |
|---------|---------|
| Nombre | Empresa Demo SAC |
| Email | demo@empresa.com |
| Estado | Active |

### Contacto

| Campo | Valor |
|---------|---------|
| Nombre | Juan |
| Apellido | Pérez |
| Email | juan@empresa.com |

### Lead

| Campo | Valor |
|---------|---------|
| Nombre | Carlos |
| Empresa | Prospect SAC |
| Estado | Calificado |

## 3.3 Herramientas empleadas

- Next.js
- Prisma ORM
- PostgreSQL
- GitHub
- GitHub Wiki
- Navegador Web
- Herramientas de desarrollo del navegador

---

# 4. Casos de Integración

## 4.1 INT-01 - Inicio de sesión y validación de usuario

### Objetivo

Verificar que las credenciales ingresadas sean validadas correctamente contra la base de datos.

### Módulos involucrados

- Login
- Base de Datos

### Precondiciones de BD

- Existe un usuario registrado.
- El usuario se encuentra activo.

### Flujo de integración

1. El usuario accede al formulario de inicio de sesión.
2. Ingresa usuario y contraseña.
3. El sistema consulta la base de datos.
4. Se validan las credenciales.
5. Se concede acceso al CRM.

### Aserciones

- El usuario es autenticado.
- Se crea una sesión válida.
- No se producen errores de consulta.

### Resultado esperado

El usuario accede correctamente al sistema.

---

## 4.2 INT-02 - Registro de cliente

### Objetivo

Verificar el registro de una nueva cuenta empresarial.

### Módulos involucrados

- Accounts
- Base de Datos

### Precondiciones de BD

- No existe una cuenta con el mismo nombre.

### Flujo de integración

1. El usuario accede al módulo Accounts.
2. Selecciona Crear Cuenta.
3. Ingresa los datos requeridos.
4. Guarda el registro.
5. El sistema ejecuta create-account.
6. La información se almacena en crm_Accounts.

### Aserciones

- Se genera un identificador único.
- La cuenta se registra correctamente.
- Los datos son persistidos en la base de datos.

### Resultado esperado

La nueva cuenta aparece en la lista de cuentas activas.

---

## 4.3 INT-03 - Actualización de información de cliente

### Objetivo

Validar la modificación de información existente de una cuenta.

### Módulos involucrados

- Accounts
- Audit Log
- Base de Datos

### Precondiciones de BD

- Existe una cuenta registrada.

### Flujo de integración

1. El usuario abre una cuenta existente.
2. Modifica los datos.
3. Guarda los cambios.
4. El sistema ejecuta update-account.
5. Se actualiza el registro.
6. Se registra la modificación en el historial.

### Aserciones

- Los cambios se almacenan correctamente.
- Se registra fecha y usuario responsable.
- La información actualizada es visible inmediatamente.

### Resultado esperado

La cuenta muestra la nueva información registrada.

---

## 4.4 INT-04 - Conversión de lead a cliente

### Objetivo

Verificar la conversión de un prospecto en cliente potencial.

### Módulos involucrados

- Leads
- Accounts
- Opportunities
- Base de Datos

### Precondiciones de BD

- Existe un lead registrado.
- El lead posee información válida.

### Flujo de integración

1. El usuario accede al detalle del lead.
2. Selecciona la opción Convertir.
3. El sistema genera una nueva cuenta.
4. El sistema genera una oportunidad comercial.
5. Se vinculan los registros creados.

### Aserciones

- Se crea una cuenta.
- Se crea una oportunidad.
- Los datos del lead son transferidos correctamente.
- No se pierde información durante el proceso.

### Resultado esperado

El prospecto queda registrado como cliente y oportunidad activa.

---

## 4.5 INT-05 - Generación de reporte

### Objetivo

Validar la generación de reportes utilizando información consolidada del CRM.

### Módulos involucrados

- Accounts
- Contacts
- Opportunities
- Contracts
- Base de Datos

### Precondiciones de BD

- Existen registros almacenados en el sistema.

### Flujo de integración

1. El usuario accede al módulo de reportes.
2. Selecciona los filtros deseados.
3. El sistema consulta la información requerida.
4. Se consolidan los datos.
5. Se genera el reporte.

### Aserciones

- El reporte contiene información válida.
- La cantidad de registros coincide con la base de datos.
- No existen errores de generación.

### Resultado esperado

El sistema genera correctamente el reporte solicitado.

---
## 4.6 INT-06 - Registro de contacto asociado a cuenta

### Objetivo

Verificar que un contacto pueda registrarse y asociarse correctamente a una cuenta existente.

### Módulos involucrados

* Accounts
* Contacts
* Base de Datos

### Precondiciones de BD

* Existe una cuenta activa en `crm_Accounts`.
* El usuario tiene permisos para crear contactos.

### Flujo de integración

1. El usuario accede al módulo Contacts.
2. Selecciona "Crear Contacto".
3. Ingresa los datos requeridos.
4. Selecciona una cuenta existente.
5. Guarda el registro.

### Aserciones

* El contacto es creado correctamente.
* El campo `account` contiene el ID de la cuenta seleccionada.
* El contacto aparece asociado a la cuenta.

### Resultado esperado

El contacto queda vinculado correctamente a la cuenta seleccionada.

---

## 4.7 INT-07 - Consulta de contactos por cuenta

### Objetivo

Validar la recuperación de contactos asociados a una cuenta específica.

### Módulos involucrados

* Accounts
* Contacts
* Base de Datos

### Precondiciones de BD

* Existe una cuenta registrada.
* Existen contactos asociados a dicha cuenta.

### Flujo de integración

1. El usuario abre una cuenta.
2. Accede a la pestaña Contacts.
3. El sistema consulta los contactos asociados.

### Aserciones

* Solo aparecen contactos pertenecientes a la cuenta.
* La información coincide con la base de datos.

### Resultado esperado

Se muestran correctamente los contactos asociados a la cuenta.

---

## 4.8 INT-08 - Registro de Lead

### Objetivo

Verificar el registro de nuevos prospectos en el CRM.

### Módulos involucrados

* Leads
* Base de Datos

### Precondiciones de BD

* No existe un lead con el mismo correo electrónico.

### Flujo de integración

1. El usuario accede al módulo Leads.
2. Selecciona "Crear Lead".
3. Completa la información requerida.
4. Guarda el registro.

### Aserciones

* El lead es registrado correctamente.
* Se genera un identificador único.
* La información queda almacenada en `crm_Leads`.

### Resultado esperado

El prospecto queda disponible para seguimiento comercial.

---

## 4.9 INT-09 - Creación de Opportunity desde Account

### Objetivo

Validar la creación de una oportunidad comercial vinculada a una cuenta.

### Módulos involucrados

* Accounts
* Opportunities
* Base de Datos

### Precondiciones de BD

* Existe una cuenta activa.

### Flujo de integración

1. El usuario abre una cuenta.
2. Selecciona "Nueva Oportunidad".
3. Completa la información requerida.
4. Guarda el registro.

### Aserciones

* La oportunidad es creada correctamente.
* Se vincula a la cuenta correspondiente.
* Aparece en el pipeline comercial.

### Resultado esperado

La oportunidad queda asociada a la cuenta seleccionada.

---

## 4.10 INT-10 - Asociación de Contact a Opportunity

### Objetivo

Verificar que un contacto pueda asociarse a una oportunidad existente.

### Módulos involucrados

* Contacts
* Opportunities
* Base de Datos

### Precondiciones de BD

* Existe una oportunidad registrada.
* Existe un contacto registrado.

### Flujo de integración

1. El usuario abre una oportunidad.
2. Selecciona "Agregar Contacto".
3. Elige un contacto existente.
4. Guarda los cambios.

### Aserciones

* La relación se almacena correctamente.
* El contacto aparece dentro de la oportunidad.

### Resultado esperado

El contacto queda vinculado a la oportunidad seleccionada.

---

## 4.11 INT-11 - Registro de Activity en Opportunity

### Objetivo

Verificar el registro de actividades asociadas a oportunidades comerciales.

### Módulos involucrados

* Opportunities
* Activities
* Base de Datos

### Precondiciones de BD

* Existe una oportunidad activa.

### Flujo de integración

1. El usuario abre una oportunidad.
2. Accede a la pestaña Activities.
3. Selecciona "Registrar Actividad".
4. Completa la información.
5. Guarda la actividad.

### Aserciones

* Se crea un registro en Activities.
* Se crea una relación en ActivityLinks.
* La actividad aparece en el historial de la oportunidad.

### Resultado esperado

La actividad queda correctamente asociada a la oportunidad.

---

## 4.12 INT-12 - Registro de Activity en Contact

### Objetivo

Validar el registro de actividades relacionadas con un contacto.

### Módulos involucrados

* Contacts
* Activities
* Base de Datos

### Precondiciones de BD

* Existe un contacto registrado.

### Flujo de integración

1. El usuario abre un contacto.
2. Accede a Activities.
3. Registra una llamada, reunión o nota.
4. Guarda la actividad.

### Aserciones

* La actividad se almacena correctamente.
* El contacto muestra la actividad registrada.

### Resultado esperado

La actividad queda asociada al contacto seleccionado.

---

## 4.13 INT-13 - Generación de Contract desde Opportunity

### Objetivo

Validar la creación de contratos a partir de oportunidades ganadas.

### Módulos involucrados

* Opportunities
* Contracts
* Accounts
* Base de Datos

### Precondiciones de BD

* Existe una oportunidad en estado "Closed Won".

### Flujo de integración

1. El usuario abre una oportunidad ganada.
2. Selecciona "Generar Contrato".
3. Completa los datos contractuales.
4. Guarda el contrato.

### Aserciones

* El contrato es creado correctamente.
* Se vincula con la cuenta correspondiente.
* Se almacena el valor contractual.

### Resultado esperado

El contrato queda disponible para gestión y seguimiento.

---

## 4.14 INT-14 - Consulta de historial (Audit Log)

### Objetivo

Verificar la visualización de cambios realizados sobre los registros CRM.

### Módulos involucrados

* Accounts
* Contacts
* Leads
* Opportunities
* Contracts
* Audit Log

### Precondiciones de BD

* Existe al menos una modificación registrada.

### Flujo de integración

1. El usuario abre un registro CRM.
2. Accede a la pestaña History.
3. El sistema consulta el historial de cambios.

### Aserciones

* Se muestra fecha y hora del cambio.
* Se identifica al usuario responsable.
* Se muestran los valores anteriores y actuales.

### Resultado esperado

El historial refleja correctamente todas las modificaciones realizadas.

---

## 4.15 INT-15 - Eliminación lógica (Soft Delete)

### Objetivo

Validar la eliminación lógica de registros sin perder información histórica.

### Módulos involucrados

* CRM Modules
* Base de Datos

### Precondiciones de BD

* Existe un registro activo.

### Flujo de integración

1. El usuario selecciona un registro.
2. Ejecuta la acción Eliminar.
3. El sistema actualiza el campo `deletedAt`.
4. El registro deja de mostrarse en las consultas normales.

### Aserciones

* El registro permanece almacenado en la base de datos.
* El campo `deletedAt` contiene una fecha válida.
* El registro no aparece en listados activos.

### Resultado esperado

El registro queda marcado como eliminado sin ser borrado físicamente de la base de datos.
---

# 5. Matriz de Integraciones

| ID | Módulo Origen | Módulo Destino | Descripción |
|------|------|------|------|
| INT-01 | Login | Base de Datos | Validación de credenciales |
| INT-02 | Accounts | Base de Datos | Registro de cuenta cliente |
| INT-03 | Accounts | Base de Datos | Actualización de información |
| INT-04 | Leads | Accounts / Opportunities | Conversión de prospecto |
| INT-05 | Reportes | Base de Datos | Generación de reportes |
| INT-06 | Accounts | Contacts | Registro de contacto asociado a cuenta |
| INT-07 | Accounts | Contacts | Consulta de contactos asociados a una cuenta |
| INT-08 | Leads | Base de Datos | Registro de prospecto (Lead) |
| INT-09 | Accounts | Opportunities | Creación de oportunidad comercial |
| INT-10 | Contacts | Opportunities | Asociación de contacto a oportunidad |
| INT-11 | Opportunities | Activities | Registro de actividad en oportunidad |
| INT-12 | Contacts | Activities | Registro de actividad en contacto |
| INT-13 | Opportunities | Contracts | Generación de contrato desde oportunidad ganada |
| INT-14 | CRM Modules | Audit Log | Consulta de historial de cambios |
| INT-15 | CRM Modules | Base de Datos | Eliminación lógica mediante Soft Delete |

---

# 6. Riesgos Identificados

## 6.1 Riesgos técnicos

- Fallos de conectividad con la base de datos.
- Errores en Server Actions.
- Problemas de autenticación y autorización.
- Dependencias incorrectas entre módulos.

## 6.2 Riesgos de datos

- Duplicidad de cuentas.
- Pérdida de información durante conversiones.
- Registros inconsistentes.
- Actualizaciones incompletas.

## 6.3 Riesgos de integración

- Fallas en relaciones entre Accounts y Contacts.
- Errores al convertir Leads en Opportunities.
- Inconsistencias entre Opportunities y Contracts.
- Problemas en la asociación de Activities con entidades CRM.

---

# 7. Conclusiones

Los casos de integración definidos permiten validar los procesos críticos del CRM, garantizando la correcta interacción entre los módulos principales y la base de datos. Las pruebas propuestas ayudan a detectar errores de comunicación entre componentes, asegurar la integridad de la información y mejorar la calidad general del sistema antes de su despliegue en producción.