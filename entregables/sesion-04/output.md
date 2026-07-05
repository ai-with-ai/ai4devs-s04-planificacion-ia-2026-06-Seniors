# Backlog de User Stories — FlowSync MVP

> **Fuente**: PRD FlowSync v1.0 · Q3 2026
> **Elaborado por**: Product Owner (ejercicio de decomposición)
> **Convención**: los criterios o stories marcados con **(asumido)** se basan en una inferencia razonable coherente con el producto, pero no están expresados literalmente en el PRD.

---

## 1. Autenticación y gestión de cuenta

---

**Como** usuario visitante,
**quiero** registrarme con mi email y una contraseña,
**para** tener acceso a mi espacio personal de tareas en FlowSync.

**Criterios de aceptación**
- **Given** que accedo a la pantalla de registro,
  **When** introduzco un email válido y una contraseña de al menos 8 caracteres y confirmo el registro,
  **Then** se crea mi cuenta y soy redirigido a la pantalla de bienvenida.
- **Given** que intento registrarme,
  **When** introduzco una contraseña de menos de 8 caracteres,
  **Then** el formulario muestra un mensaje de error indicando el requisito mínimo de longitud y no crea la cuenta.
- **Given** que intento registrarme,
  **When** el email que introduzco ya existe en el sistema,
  **Then** el sistema lo indica con un mensaje claro y me ofrece un enlace para ir al inicio de sesión.
- **Given** que intento registrarme,
  **When** introduzco un email con formato inválido (sin `@` o sin dominio),
  **Then** el formulario muestra un mensaje de error indicando que el email no es válido y no crea la cuenta. **(asumido)**

---

**Como** usuario recién registrado,
**quiero** ver una pantalla de bienvenida que explique en una frase qué hace FlowSync,
**para** entender el valor del producto antes de empezar a usarlo.

**Criterios de aceptación**
- **Given** que completo el registro exitosamente,
  **When** el sistema me redirige,
  **Then** veo una pantalla de bienvenida con una frase que describe la propuesta de valor de FlowSync y una llamada a la acción para crear mi primera tarea.
- **Given** que estoy en la pantalla de bienvenida,
  **When** hago clic en la llamada a la acción,
  **Then** accedo directamente al formulario de creación de tarea. **(asumido)**
- **Given** que estoy en la pantalla de bienvenida,
  **When** no hago ninguna acción,
  **Then** la pantalla permanece visible hasta que yo decida navegar, sin redirigirme automáticamente. **(asumido)**

---

**Como** usuario registrado,
**quiero** iniciar sesión con mi email y contraseña,
**para** acceder a mi espacio personal de tareas en FlowSync.

**Criterios de aceptación**
- **Given** que accedo a la pantalla de inicio de sesión,
  **When** introduzco mi email y contraseña correctos,
  **Then** accedo a mi listado de tareas en FlowSync. **(asumido)**
- **Given** que intento iniciar sesión,
  **When** introduzco una contraseña incorrecta para un email registrado,
  **Then** el formulario muestra un mensaje de error indicando que las credenciales no son válidas y no me permite acceder. **(asumido)**
- **Given** que intento iniciar sesión,
  **When** introduzco un email que no está registrado en el sistema,
  **Then** el formulario muestra un mensaje de error indicando que las credenciales no son válidas y no me permite acceder. **(asumido)**
- **Given** que he iniciado sesión,
  **When** navego por la aplicación,
  **Then** mi sesión se mantiene activa mediante un token de acceso sin necesidad de volver a introducir mis credenciales.

---

**Como** usuario autenticado,
**quiero** cerrar sesión en FlowSync,
**para** finalizar mi sesión activa en el dispositivo.

**Criterios de aceptación**
- **Given** que estoy autenticado en FlowSync,
  **When** hago clic en la opción de cerrar sesión,
  **Then** mi sesión se termina y soy redirigido a la pantalla de inicio de sesión. **(asumido)**
- **Given** que he cerrado sesión,
  **When** intento acceder directamente a una URL de la aplicación que requiere autenticación,
  **Then** soy redirigido a la pantalla de inicio de sesión sin poder ver mis tareas. **(asumido)**
- **Given** que cierro sesión,
  **When** el proceso se completa,
  **Then** mis tareas y datos permanecen intactos en mi cuenta para cuando vuelva a iniciar sesión. **(asumido)**

---

## 2. Gestión de tareas (CRUD y estados)

---

**Como** usuario autenticado,
**quiero** crear una tarea indicando al menos un título,
**para** registrar un nuevo pendiente en FlowSync.

**Criterios de aceptación**
- **Given** que accedo al formulario de creación de tarea,
  **When** introduzco únicamente un título y confirmo la creación,
  **Then** la tarea se crea con estado `pending` y aparece en mi listado de tareas.
- **Given** que accedo al formulario de creación de tarea,
  **When** introduzco un título, una descripción y una fecha límite y confirmo,
  **Then** la tarea se crea con todos los campos proporcionados y estado `pending`.
- **Given** que accedo al formulario de creación de tarea,
  **When** intento confirmar la creación sin introducir un título,
  **Then** el formulario muestra un mensaje de error indicando que el título es obligatorio y no crea la tarea. **(asumido)**
- **Given** que accedo al formulario de creación de tarea,
  **When** introduzco un título sin fecha límite ni descripción,
  **Then** la tarea se crea correctamente con los campos opcionales vacíos.

---

**Como** usuario autenticado,
**quiero** ver el listado de todas mis tareas,
**para** tener una visión global de mis pendientes y su estado actual.

**Criterios de aceptación**
- **Given** que tengo tareas creadas,
  **When** accedo al listado de tareas,
  **Then** veo todas mis tareas con al menos su título y estado visibles. **(asumido)**
- **Given** que tengo tareas con fecha límite,
  **When** accedo al listado,
  **Then** la fecha límite de cada tarea es visible en el listado. **(asumido)**
- **Given** que tengo tareas en distintos estados (`pending`, `completed`, `archived`),
  **When** accedo al listado sin aplicar ningún filtro,
  **Then** veo tareas de todos los estados. **(asumido)**

---

**Como** usuario autenticado,
**quiero** editar cualquier campo de una tarea existente,
**para** actualizar la información de un pendiente cuando cambian las circunstancias.

**Criterios de aceptación**
- **Given** que tengo una tarea en mi listado,
  **When** edito su título y guardo los cambios,
  **Then** la tarea muestra el nuevo título en el listado.
- **Given** que tengo una tarea con o sin fecha límite,
  **When** modifico su fecha límite y guardo los cambios,
  **Then** la tarea muestra la nueva fecha límite.
- **Given** que tengo una tarea con descripción,
  **When** edito su descripción y guardo los cambios,
  **Then** la tarea muestra la nueva descripción.
- **Given** que edito una tarea,
  **When** elimino el título (lo dejo vacío) e intento guardar,
  **Then** el sistema muestra un mensaje de error indicando que el título es obligatorio y no guarda los cambios. **(asumido)**

---

**Como** usuario autenticado,
**quiero** borrar una tarea,
**para** eliminar de mi listado pendientes que ya no son relevantes.

**Criterios de aceptación**
- **Given** que tengo una tarea en mi listado,
  **When** la borro,
  **Then** la tarea desaparece definitivamente del listado y deja de estar accesible. **(asumido)**
- **Given** que quiero borrar una tarea,
  **When** confirmo la acción de borrado,
  **Then** la tarea se elimina y no aparece en ningún filtro ni vista del listado. **(asumido)**
- **Given** que tengo una tarea en mi listado,
  **When** la borro,
  **Then** el resto de mis tareas permanecen intactas. **(asumido)**

---

**Como** usuario autenticado,
**quiero** cambiar el estado de una tarea entre `pending`, `completed` y `archived`,
**para** reflejar el progreso real de mis pendientes.

**Criterios de aceptación**
- **Given** que una tarea acaba de ser creada,
  **When** aparece en el listado,
  **Then** su estado es `pending`.
- **Given** que tengo una tarea en estado `pending`,
  **When** la marco como `completed`,
  **Then** la tarea muestra el estado `completed` en el listado.
- **Given** que tengo una tarea en estado `pending`,
  **When** la cambio a `archived`,
  **Then** la tarea muestra el estado `archived` en el listado.
- **Given** que tengo una tarea en estado `completed` o `archived`,
  **When** quiero cambiar su estado,
  **Then** puedo cambiarla a cualquiera de los tres valores disponibles (`pending`, `completed`, `archived`). **(asumido)**

---

## 3. Organización y filtrado

---

**Como** usuario autenticado,
**quiero** filtrar mis tareas por estado,
**para** ver únicamente las tareas relevantes según el estado que me interese consultar.

**Criterios de aceptación**
- **Given** que tengo tareas en distintos estados,
  **When** aplico el filtro `pending`,
  **Then** el listado muestra únicamente las tareas con estado `pending`.
- **Given** que tengo tareas en distintos estados,
  **When** aplico el filtro `completed`,
  **Then** el listado muestra únicamente las tareas con estado `completed`.
- **Given** que tengo tareas en distintos estados,
  **When** aplico el filtro `archived`,
  **Then** el listado muestra únicamente las tareas con estado `archived`.
- **Given** que he aplicado un filtro por estado,
  **When** lo elimino o restablezco la vista sin filtro,
  **Then** el listado vuelve a mostrar tareas de todos los estados. **(asumido)**

---

**Como** usuario autenticado,
**quiero** que mis tareas aparezcan ordenadas por defecto de forma que las más relevantes para hoy sean visibles primero,
**para** identificar de un vistazo qué tengo que hacer sin necesidad de reordenarlas manualmente.

**Criterios de aceptación**
- **Given** que tengo varias tareas con distintas fechas límite,
  **When** accedo al listado sin haber cambiado el orden,
  **Then** las tareas aparecen ordenadas de forma que las más relevantes para el día actual son visibles en la parte superior, según el criterio que defina el equipo durante el refinamiento. **(asumido — el criterio exacto de ordenación queda a decisión del equipo)**
- **Given** que accedo al listado en sesiones distintas,
  **When** el orden por defecto está activo,
  **Then** el criterio de ordenación es consistente: las mismas tareas aparecen en el mismo orden. **(asumido)**
- **Given** que tengo tareas con y sin fecha límite,
  **When** el orden por defecto está activo,
  **Then** las tareas con fecha límite próxima o vencida aparecen en una posición más destacada que las que vencen en el futuro lejano o no tienen fecha. **(asumido)**

---

**Como** usuario autenticado sin tareas visibles,
**quiero** ver un estado vacío con una invitación a crear mi primera tarea,
**para** entender que el listado está vacío y saber cómo empezar a añadir contenido.

**Criterios de aceptación**
- **Given** que acabo de registrarme y aún no he creado ninguna tarea,
  **When** accedo al listado de tareas,
  **Then** veo un estado vacío con una invitación explícita a crear mi primera tarea.
- **Given** que todas mis tareas están archivadas,
  **When** accedo al listado sin ningún filtro activo,
  **Then** veo el estado vacío con la invitación a crear una nueva tarea. **(asumido)**
- **Given** que estoy en el estado vacío,
  **When** hago clic en la invitación o llamada a la acción,
  **Then** accedo al formulario de creación de tarea. **(asumido)**

---

## 4. Exportación

---

**Como** usuario autenticado,
**quiero** exportar mis tareas a un archivo CSV,
**para** llevarme mis datos y usarlos en otras herramientas o conservarlos fuera de FlowSync. **(asumido)**

**Criterios de aceptación**
- **Given** que tengo tareas en FlowSync,
  **When** solicito la exportación a CSV,
  **Then** descargo un archivo CSV que incluye al menos título, descripción, estado y fecha límite de cada tarea.
- **Given** que el archivo CSV se genera,
  **When** lo abro,
  **Then** cada tarea ocupa una fila y los campos aparecen en columnas con encabezados identificables. **(asumido)**
- **Given** que tengo tareas con campos opcionales vacíos (sin descripción o sin fecha límite),
  **When** exporto a CSV,
  **Then** las celdas de esos campos aparecen vacías sin que el archivo sea inválido ni cause errores al abrirlo. **(asumido)**
- **Given** que no tengo ninguna tarea creada,
  **When** solicito la exportación a CSV,
  **Then** el archivo descargado contiene únicamente la fila de encabezados. **(asumido)**

---

## 5. Sincronización con Google Calendar

---

**Como** usuario autenticado,
**quiero** conectar mi cuenta de Google a FlowSync mediante OAuth,
**para** habilitar la sincronización automática de mis tareas con mi Google Calendar.

**Criterios de aceptación**
- **Given** que aún no he conectado mi cuenta de Google,
  **When** inicio el proceso de autorización OAuth con Google,
  **Then** soy redirigido al flujo de autorización de Google y, tras conceder el permiso, regreso a FlowSync con la conexión establecida.
- **Given** que completo la autorización de Google,
  **When** vuelvo a FlowSync,
  **Then** la interfaz indica que mi cuenta de Google está conectada. **(asumido)**
- **Given** que inicio el proceso de autorización de Google,
  **When** rechazo el permiso en la pantalla de Google,
  **Then** regreso a FlowSync sin que la conexión quede establecida y la aplicación lo indica claramente. **(asumido)**
- **Given** que mi cuenta de Google ya está conectada,
  **When** intento iniciar el proceso de conexión de nuevo,
  **Then** el sistema me informa de que ya hay una cuenta de Google conectada. **(asumido)**

---

**Como** usuario autenticado con Google Calendar conectado,
**quiero** que mis tareas con fecha límite aparezcan automáticamente como eventos en mi Google Calendar,
**para** ver mis pendientes y mi agenda en un único lugar sin necesidad de copiarlos manualmente.

**Criterios de aceptación**
- **Given** que tengo Google Calendar conectado,
  **When** creo una tarea con fecha límite,
  **Then** aparece un evento en mi Google Calendar para esa tarea en la fecha indicada.
- **Given** que tengo Google Calendar conectado,
  **When** creo una tarea sin fecha límite,
  **Then** no se crea ningún evento en Google Calendar para esa tarea.
- **Given** que tengo Google Calendar conectado y una tarea sin fecha límite,
  **When** añado una fecha límite a esa tarea,
  **Then** se crea el evento correspondiente en Google Calendar con la fecha indicada. **(asumido)**
- **Given** que se crea un evento en mi Google Calendar a partir de una tarea,
  **When** consulto el evento en Google Calendar,
  **Then** el evento incluye al menos el título de la tarea. **(asumido)**

---

**Como** usuario autenticado con Google Calendar conectado,
**quiero** que al cambiar la fecha límite de una tarea en FlowSync el evento en Google Calendar se actualice automáticamente,
**para** que mi calendario siempre refleje la fecha más reciente sin intervención manual.

**Criterios de aceptación**
- **Given** que tengo Google Calendar conectado y una tarea con fecha límite y su evento en Google Calendar,
  **When** cambio la fecha límite de la tarea en FlowSync,
  **Then** el evento en Google Calendar se actualiza a la nueva fecha.
- **Given** que tengo Google Calendar conectado y una tarea con fecha límite,
  **When** elimino la fecha límite de la tarea en FlowSync,
  **Then** el evento correspondiente se elimina de Google Calendar. **(asumido)**
- **Given** que tengo Google Calendar conectado y cambio la fecha límite de una tarea,
  **When** la API de Google no está disponible en ese momento,
  **Then** la tarea se guarda en FlowSync con la nueva fecha y la sincronización se reintenta más tarde.

---

**Como** usuario autenticado con Google Calendar conectado,
**quiero** que al completar o borrar una tarea en FlowSync el evento correspondiente en Google Calendar se elimine o se actualice,
**para** que mi calendario no muestre eventos de tareas que ya he terminado o eliminado.

**Criterios de aceptación**
- **Given** que tengo Google Calendar conectado y una tarea con su evento en Google Calendar,
  **When** marco la tarea como `completed` en FlowSync,
  **Then** el evento correspondiente se elimina o se marca en Google Calendar según corresponda.
- **Given** que tengo Google Calendar conectado y una tarea con su evento en Google Calendar,
  **When** borro la tarea en FlowSync,
  **Then** el evento correspondiente se elimina de Google Calendar.
- **Given** que tengo Google Calendar conectado y completo o borro una tarea,
  **When** la API de Google no está disponible,
  **Then** el cambio de estado o el borrado se guarda en FlowSync y la sincronización se reintenta más tarde.

---

**Como** usuario autenticado con Google Calendar conectado,
**quiero** poder desconectar mi cuenta de Google de FlowSync en cualquier momento,
**para** dejar de sincronizar mi calendario cuando ya no lo necesite o desee.

**Criterios de aceptación**
- **Given** que tengo mi cuenta de Google conectada,
  **When** la desconecto,
  **Then** FlowSync deja de sincronizar tareas con Google Calendar desde ese momento.
- **Given** que desconecto mi cuenta de Google,
  **When** el proceso se completa,
  **Then** mis tareas en FlowSync permanecen intactas; únicamente se detiene la sincronización.
- **Given** que he desconectado mi cuenta de Google,
  **When** accedo a la interfaz de FlowSync,
  **Then** la aplicación indica que no hay ninguna cuenta de Google conectada y me ofrece la opción de conectarla de nuevo. **(asumido)**

---

**Como** usuario autenticado con Google Calendar conectado,
**quiero** que si la sincronización con Google Calendar falla mis tareas se guarden igualmente en FlowSync,
**para** no perder mis datos aunque el calendario no se actualice en ese momento.

**Criterios de aceptación**
- **Given** que tengo Google Calendar conectado,
  **When** creo o modifico una tarea y la API de Google devuelve un error o no está disponible,
  **Then** la tarea se guarda correctamente en FlowSync y la sincronización se reintenta más tarde.
- **Given** que la sincronización falla al crear, actualizar o eliminar un evento,
  **When** el sistema reintenta la operación y tiene éxito,
  **Then** el estado del evento en Google Calendar queda alineado con el estado de la tarea en FlowSync. **(asumido)**
- **Given** que la sincronización con Google falla,
  **When** el usuario consulta su tarea en FlowSync,
  **Then** la tarea muestra el estado correcto en FlowSync independientemente del fallo de sincronización. **(asumido)**
