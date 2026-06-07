# Manual de Usuario - CRM Activities (Seguimiento de Actividades)

## Tabla de Contenidos

1. [Introducción](#introducción)
2. [Conceptos Básicos](#conceptos-básicos)
3. [Tipos de Actividades](#tipos-de-actividades)
4. [Crear una Actividad](#crear-una-actividad)
5. [Ver Actividades](#ver-actividades)
6. [Editar una Actividad](#editar-una-actividad)
7. [Eliminar una Actividad](#eliminar-una-actividad)
8. [Enlazar Actividades a Múltiples Entidades](#enlazar-actividades-a-múltiples-entidades)

---

## Introducción

El módulo CRM Activities permite registrar y rastrear todas las interacciones con clientes. Cada actividad (llamada, reunión, correo, nota, tarea) se vincula automáticamente a una o más entidades CRM y aparece en un feed cronológico con paginación.

**Beneficios:**

- Un solo lugar para ver todo lo que sucedió con un cliente
- Vincula una actividad a múltiples contactos u oportunidades simultáneamente
- Historial completo con fechas, duraciones y resultados
- Sincronización en tiempo real en todas las páginas
- Base para reportes y análisis de actividades
- Auditoría completa de quién registró cada actividad y cuándo

---

## Conceptos Básicos

### ¿Dónde están las Actividades?

Las Actividades están disponibles en las páginas de detalle de 5 entidades CRM:

- **Accounts** (Cuentas/Empresas)
- **Contacts** (Contactos/Personas)
- **Leads** (Prospectos)
- **Opportunities** (Oportunidades)
- **Contracts** (Contratos)

### Estructura de una Actividad

Cada actividad contiene:

| Campo | Descripción | Obligatorio |
|-------|------------|------------|
| **Tipo** | Call, Meeting, Email, Note, Task |  Sí |
| **Título** | Breve descripción (ej: "Llamada de seguimiento") |  Sí |
| **Descripción** | Detalles completos de la interacción |  No |
| **Fecha** | Cuándo ocurrió o ocurrirá |  Sí |
| **Hora** | Hora de la actividad |  Sí |
| **Duración** | Minutos (solo para Calls y Meetings) |  No |
| **Estado** | Scheduled, Completed, Cancelled |  Sí |
| **Resultado** | Qué pasó (solo para Calls y Meetings) |  No |
| **Asunto de Email** | Línea de asunto (solo para Emails) |  No |

---

## Tipos de Actividades

### 1. Call (Llamada Telefónica)

Registra cualquier conversación telefónica con el cliente.

**Campos específicos:**
- Duración en minutos
- Resultado o conclusión de la llamada

**Campos adicionales disponibles:**
- Descripción detallada de qué se discutió
- Fecha y hora exacta de la llamada
- Estado (Scheduled, Completed, Cancelled)

**Caso de uso:**
Después de hablar con un cliente por teléfono, registra la llamada para que todo el equipo sepa qué se discutió, cuánto tiempo duró y qué acciones se deben tomar. Esto crea un registro permanente que puede consultarse en auditorías posteriores.

**Ejemplo:**
- Título: "Llamada de seguimiento con VP de Ventas de TechCorp"
- Descripción: "Discutimos la expansión de licencias. Cliente interesado en duplicar volumen. Acuerdan evaluación técnica la próxima semana."
- Duración: 30 minutos
- Resultado: "Cliente confirmó necesidad. Próximo paso: demo técnica"

---

### 2. Meeting (Reunión Presencial o Virtual)

Registra reuniones, ya sean presenciales, por videoconferencia o híbridas.

**Campos específicos:**
- Duración en minutos
- Resultado u conclusiones alcanzadas

**Campos adicionales disponibles:**
- Descripción detallada de temas discutidos
- Fecha y hora
- Estado (Scheduled, Completed, Cancelled)
- Participantes (se registra a nivel de Contactos vinculados)

**Caso de uso:**
Después de una reunión (presencial o virtual) con el cliente, registra qué se acordó, decisiones tomadas y próximos pasos. Es importante capturar el contexto para que otros miembros del equipo entiendan el estado del deal.

**Ejemplo:**
- Título: "Reunión Trimestral - Revisión de Contrato TechCorp"
- Descripción: "Revisamos performance del contrato. Cliente satisfecho con servicio. Solicitaron optimizaciones en reporting. Agendamos demo de nueva versión para febrero."
- Duración: 60 minutos
- Resultado: "Acuerdo para extender contrato un año adicional"

---

### 3. Email (Comunicación por Correo Electrónico)

Registra intercambios de correos electrónicos importantes o hitos de comunicación.

**Campos específicos:**
- Asunto del email

**Campos adicionales disponibles:**
- Descripción (contenido del email o resumen)
- Fecha del email
- Estado (Scheduled para envios futuros, Completed para enviados)

**Caso de uso:**
Registra correos importantes que deben quedar documentados: propuestas, confirmaciones, cambios, actualizaciones de precio, etc. No necesitas registrar CADA email, pero sí los que sean relevantes para la transacción o relación.

**Ejemplo:**
- Título: "Propuesta Enviada - Renovación de Licencias"
- Asunto: "Proposal: NextCRM Professional - Annual Renewal 2026"
- Descripción: "Se envió propuesta para renovación anual con descuento por volumen del 15%. Incluye nuevas características de reportes. Cliente debe responder hasta el 15 de febrero."

---

### 4. Note (Nota/Observación)

Registra observaciones, comentarios o información general sobre el cliente.

**Campos específicos:**
- Ninguno adicional (información estructurada es opcional)

**Campos disponibles:**
- Descripción detallada (puede ser texto libre, sin límite)
- Fecha de la nota
- Estado (por defecto: Completed)

**Caso de uso:**
Captura información importante que no encaja en otras categorías: contexto del cliente, cambios organizacionales, limitaciones presupuestarias, planes futuros, etc. Las notas ayudan al equipo a comprender el contexto.

**Ejemplo:**
- Título: "Cambio de Estrategia de Compra - TechCorp"
- Descripción: "Durante conversación informal con Juan García (VP), mencionó que TechCorp está consolidando proveedores. Buscan reducir de 8 a 3 proveedores principales. Nuestro producto está en evaluación. Ventana de decisión: Q2 2026."
. El panel es un formulario slide-out que se expande desde el borde derecho de la pantalla.

**Estructura del Formulario:**

1. Header del panel
   - Título: "Log Activity" (crear) o "Edit Activity" (editar)
   - Botón X para cerrar

2. Campos Principales (siempre visibles)
   - **Type** (REQUERIDO): Desplegable con opciones Call, Meeting, Email, Note, Task
   - **Title** (REQUERIDO): Campo de texto corto (máximo 255 caracteres)
   - **Description**: Área de texto multilinea para detalles
   - **Date** (REQUERIDO): Selector de fecha (calendario)
   - **Time** (REQUERIDO): Selector de hora (HH:MM)
   - **Status** (REQUERIDO): Desplegable con Scheduled, Completed, Cancelled

3. Campos Condicionales (aparecen según el Type)

   Si Type = Call o Meeting:
   - **Duration**: Campo numérico en minutos
   - **Outcome**: Área de texto para resultado/conclusiones

   Si Type = Email:
   - **Email Subject**: Campo de texto para asunto del email

   Si Type = Note:
   - Solo Description

   Si Type = Task:
   - Solo Description

**Notas importantes:**

- El campo Type es obligatorio y debe seleccionarse primero
- El campo Title es obligatorio para todas las actividades
- La Date y Time son requeridas (por defecto se llenan con fecha/hora actual)
- Al cambiar el Type, los campos condicionales aparecen/desaparecen automáticamente
- Description es opcional pero recomendado para todos los tipos
- Status por defecto es "Completed" para Email, Note, Task y "Scheduled" para Call, Meeting

Descripción de imagen esperada para formulario:
Captura de un panel deslizable que aparece desde la derecha. El panel contiene:
- Header oscuro con título "Log Activity" y botón X blanco
- Campos organizados verticalmente
- Cada campo tiene etiqueta gris sobre él
- Campo Type mostrado como dropdown con opción seleccionada
- Campo Title mostrando placeholder "Brief description"
- Campo Description como textarea amplio
- Campos Date y Time lado a lado
- Campos Duration y Outcome visibles (porque Type seleccionado es Call)
- Botones Cancel (gris) y Save (azul) al final del panel
### Paso 2: Encontrar la Sección de Actividades

En la página de detalle, busca la pestaña **"Activities"** (generalmente cerca de "History" y otros detalles).


### Paso 3: Hacer Clic en "Log Activity"

En la esquina superior derecha de la tarjeta de Actividades, verás un botón **"+ Log activity"** (con icono de plus).

### Paso 4: Completar el Formulario

Se abrirá un panel (Sheet) en el lado derecho con los campos a completar:

```
┌─────────────────────────────────┐
│         Log Activity            │
├─────────────────────────────────┤
│                                 │
│  Type: [Call ▼]                │
│                                 │
│  Title: [________________]       │
│         (ej: "Llamada de seguimiento")
│                                 │
│  Description: [________________] │
│              [________________]  │
│              [________________]  │
│                                 │
│  Date: [2026-01-15]             │
│  Time: [14:30]                  │
│                                 │
│  Duration: [45] min             │
│                                 │
│  Status: [Completed ▼]          │
│                                 │
│  Outcome: [________________]     │
│          (ej: "Aceptó propuesta")│
│                                 │
│  [Cancel] [Save]                │
└─────────────────────────────────┘
```

**Notas importantes:**
- El campo **Type** es obligatorio
- El campo **Title** es obligatorio (máx. 255 caracteres)
- Al cambiar el **Type**, algunos campos aparecen/desaparecen automáticamente:
  - **Call/Meeting:** muestran Duration + Outcome
  - **Email:** muestra Asunto del email
  - **Note/Task:** solo descripción

## Paso 5: Guardar

Haz clic en el botón "Save" en la parte inferior del panel. El sistema validará que:
- Todos los campos requeridos están completos
- La fecha es válida
- La hora es válida
- El título no está vacío

Si hay errores, se mostrarán mensajes de validación debajo de cada campo.

Si todo es correcto, el panel se cerrará y la actividad aparecerá al principio del feed (más reciente primero).

**Confirmación:** Se mostrará un mensaje toast en la esquina inferior derecha: "Activity logged" o "Activity created"

---

## Ver Actividades

### Feed de Actividades

El feed muestra todas las actividades enlazadas a esa entidad, ordenadas por fecha descendente (más reciente primero).

La vista del feed es un panel Card con:

1. **Header**
   - Título: "Activities"
   - Botón "+ Log activity" (esquina superior derecha)

2. **Cuerpo del Feed**
   - Cada actividad en una tarjeta individual
   - Ordenadas de más reciente a más antigua
   - Separadas por espacios visuales
   - Scroll vertical si hay mu en el feed, ves:

| Elemento | Qué muestra |
|----------|-----------|
| **Ícono de Tipo** | Call (teléfono), Meeting (personas), Email (correo), Note (documento), Task (check) |
| **Título** | Nombre/descripción breve de la actividad (texto que ingresaste) |
| **Tipo (etiqueta)** | Texto "Call", "Meeting", "Email", "Note", "Task" |
| **Fecha y Hora** | Cuándo ocurrió (formato: "15 Jan 2026, 2:30 PM") |
| **Creado por** | Nombre del usuario que registró la actividad (texto pequeño gris) |
| **Descripción (preview)** | Primeras 2-3 líneas de la descripción (truncada si es muy larga) |
| **Duración** | Solo visible si es Call o Meeting (ej: "45 min") |
| **Resultado (preview)** | Primeras líneas del campo Outcome si existe |
| **Botón Menú del Feed

Si hay más de 10 actividades registradas para la entidad:

- Se muestran las 10 más recientes inicialmente
- Al final del feed aparece botón "Load more"
- Al hacer clic, carga las siguientes 10 actividades
- Durante carga: botón muestra spinner "Loading..."
- Esto continúa hasta que se cargan todas las actividades

Descripción de imagen esperada para paginación:
Captura del final de un feed mostrando:
- Última actividad visible (de las primeras 10)
- Debajo: Botón centrado "Load more" con color gris/neutral
- Al hacer clic, el botón cambia a "Loading..." con spinner
- Después carga las siguientes 10 y el botón desaparece si no hay más
- Botón para ver más (si hay descripción larga)ies" y botón azul "+ Log activity" a la derecha. Debajo hay varias tarjetas stacked verticalmente, cada una representando una actividad. Cada tarjeta tiene:
- Ícono a la izquierda (teléfono, personas, correo, nota, check)
- Contenido principal en el centro
- Botón de menú (tres puntos) a la derecha
- Borde inferior gris separando actividades

### Información que ves en cada Actividad

Para cada actividad registrada, ves:

| Elemento | Qué muestra |
|----------|-----------|
| **Icono** | Tipo de actividad ( Call,  Meeting,  Email,  Note,  Task) |
| **Título** | Nombre/descripción breve de la actividad |
| **Tipo** | "Call", "Meeting", "Email", "Note", "Task" |
| **Fecha/Hora** | Cuándo ocurrió (formato: "15 Jan 2026, 2:30 PM") |
| **Descripción** | Primeras líneas de la descripción completa |
| **Duración** | Solo si es Call o Meeting | Puede estar en la primera pantalla (primeras 10) o necesitar hacer "Load more" para encontrarla.

### Paso 2: Hacer Clic en el Icono de Menú

En la esquina derecha de cada tarjeta de actividad, verás un icono de tres puntos (...) y un botón de edición.

Haz clic en los tres puntos.

### Paso 3: Seleccionar "Edit"

Se abre un menú desplegable con opciones:
- Edit
- Delete

Selecciona "Edit".

Descripción de imagen esperada para menú de contexto:
Captura de una actividad card con el cursor pasando sobre ella. En la esquina superior derecha aparece un menú desplegable pequeño con dos opciones verticales:
- Edit (con ícono de lápiz)
- Delete (con ícono de papelera, texto rojo)

### Paso 4: Panel de Edición Abre

Se abre el mismo panel que en "Crear" pero con todos los campos pre-llenados con los datos existentes.

Modificar los campos que necesites:
- Type (puede cambiar)
- Title
- Description
- Date/Time
- Status
- Duration (si aplicable)
- Outcome (si aplicable)
- Email Subject (si aplicable)

### Paso 5: Guardar Cambios

Haz clic en botón "Save" o "Update" al final del panel.

Se validan los cambios y se cierra el panel.

**Confirmación:** Mensaje toast "Activity updated"

**Resultado:** Los cambios se aplican inmediatamente en el feed (se actualiza la card con nueva información)
Se abrirá el formulario de edición con todos los campos pre-llenados.

### Paso 4: Modificar los Camposactividad que deseas eliminar.

### Paso 2: Hacer Clic en el Menú

Haz clic en los tres puntos (...) en la esquina derecha de la tarjeta.

### Paso 3: Seleccionar "Delete"

Del menú desplegable, selecciona "Delete".

Se abrirá un diálogo de confirmación (modal).

### Paso 4: Confirmar Eliminación

**Dialog de Confirmación:**

El dialog muestra:
- Título: "Delete Activity?"
- Mensaje: "Are you sure you want to delete this activity? This action cannot be undone."
- Título/descripción de la actividad a eliminar
- Dos botones:
  - "Cancel" (gris, izquierda)
  - "Delete" (rojo, derecha)

Haz clic en "Delete" (botón rojo) para confirmar.

Descripción de imagen esperada para diálogo de confirmación:
Captura de un modal/overlay que cubre la pantalla. El dialog es una tarjeta blanca centrada mostrando:
- Título en rojo/oscuro: "Delete Activity?"
- Texto descriptivo debajo: "Are you sure you want to delete this activity?"
- Información de la actividad (título y fecha)
- Dos botones en la parte inferior: "Cancel" (gris) a la izquierda y "Delete" (rojo/peligro) a la derecha

### Resultado

La actividad se elimina permanentemente de:
- El feed de la entidad actual
- Los feeds de cualquier otra entidad vinculada (si estaba enlazada a múltiples)
- La base de datos (marca como deletedAt pero no purga físicamente)

El feed se actualiza automáticamente removiendo la tarjeta.

**Confirmación:** Mensaje toast "Activity deleted"

**Advertencia:** Esta acción es permanente. No hay papelera de reciclaje. La actividad eliminada solo puede ser recuperada por un administrador restaurando desde backup
Haz clic en los **tres puntos** (...) o el ícono de menú.

### Paso 3: Seleccionar "Delete"

Se abrirá un diálogo de confirmación:

```
┌─────────────────────────────────┐
│   ¿Eliminar esta actividad?     │
│                                 │
│ "Llamada de seguimiento"        │
│                                 │
│ Esta acción no se puede deshacer│
│                                 │
│  [Cancelar]  [Eliminar]         │
└─────────────────────────────────┘
```

### Paso 4: Confirmar Eliminación

Haz clic en **"Delete"** para confirmar.

**Resultado:** La actividad se elimina del feed y de la base de datos.

---

## Enlazar Actividades a Múltiples Entidades

### Característica de Múltiples Enlaces

Una de las características más poderosas de CRM Activities es que **una sola actividad se puede vincular a múltiples registros CRM**. Esto evita duplicación de datos y proporciona visibilidad transversal.

### Cómo Funciona Internamente

Cuando creas una actividad:

1. Se registra un registro en **crm_Activities** con toda la información
2. Se crean uno o más registros en **crm_ActivityLinks** que apuntan a esa actividad y a cada entidad vinculada
3. Cuando consultas el feed de cualquier entidad, se muestran todas las actividades vinculadas a esa entidad

### Caso de Uso Completo

**Escenario:** Realizas una reunión trimestral con TechCorp que involucra:
- Empresa: TechCorp International
- Contacto 1: Juan García (VP de Ventas)
- Contacto 2: María López (IT Manager)  
- Oportunidad: "Renovación de Licencias - $50,000"
- Contrato: "Service Agreement TechCorp - 2026"

**Registro de Actividad:**
- Tipo: Meeting
- Título: "Quarterly Review - License Renewal Discussion"
- Descripción: "Reunión con VP de Ventas y IT Manager. Discutimos expansión de licencias. Cliente solicitó demo de nuevas características. Acordamos siguiente step para enero 15."
- Fecha: 12 Jan 2026
- Hora: 14:00
- Duración: 60 minutos
- Resultado: "Cliente interesado en duplicar licencias. Enviando propuesta modificada."

**Esta ÚNICA actividad ahora aparece en:**

1. Feed de Actividades de la Cuenta (TechCorp International) 
   - Vendedor que abre la cuenta verá esta reunión
   
2. Feed de Actividades del Contacto 1 (Juan García)
   - Cualquiera asignado a Juan verá la reunión
   
3. Feed de Actividades del Contacto 2 (María López)
   - Equipo verá que María participó
   
4. Feed de Actividades de la Oportunidad (Renovación de Licencias)
   - Gerente de oportunidades ve el progreso
   
5. Feed de Actividades del Contrato (Service Agreement)
   - Encargado de contratos sabe de la reunión

**Ventajas:**

- Una sola entrada de datos (no repetir información)
- Visibilidad 360° del cliente desde cualquier módulo
- Auditoría consistente (quién creó, cuándo, qué se discutió)
- Reportes pueden consolidar actividades por cliente global

### Cómo Crear con Múltiples Enlaces

Cuando estás en una página de detalle (ej: Oportunidad) y creas una actividad desde allí:

1. La actividad se vincula automáticamente a esa entidad (Oportunidad)
2. Si la oportunidad está vinculada a una Cuenta y Contactos, la actividad también se vincula a ellos
3. Si quieres agregar enlaces adicionales después de crear, debes:
   - Crear la actividad en una entidad
   - Navegar a otra entidad relacionada
   - Ir a su sección de Activities
   - Editar la actividad (si aparece) o crear una nueva

**Nota:** La interfaz actual permite crear desde cualquier entidad y se aplican automáticamente las relaciones existentes. Para múltiples enlaces complejos, es recomendable crear la actividad en la entidad "padre" (Cuenta) para que se propague a todas las relacionadas.

Descripción de imagen esperada para múltiples enlaces:
Diagrama o visualización que muestre:
- Centro: Rectángulo representando "Activity - Meeting"
- Alrededor: 5 círculos/óvalos conectados con líneas al centro:
  1. TechCorp (Accounts)
  2. Juan García (Contacts)
  3. María López (Contacts)
  4. Renovación de Licencias (Opportunities)
  5. Service Agreement (Contracts)
- Debajo: Explicación "Una actividad enlazada a 5 entidades"

---
