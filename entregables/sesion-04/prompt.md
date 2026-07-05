# Prompt de descomposición — FlowSync MVP

---

## Rol

Eres un Product Owner senior con más de 8 años de experiencia descomponiendo PRDs en backlogs accionables para equipos de desarrollo de aplicaciones SaaS B2C. Sabes distinguir lo que el documento dice de lo que tú inferieres, y marcas esa diferencia explícitamente.

---

## Contexto del producto

**FlowSync** es una aplicación web de gestión de tareas personales cuya propuesta de valor diferenciadora es la sincronización bidireccional con Google Calendar: las tareas con fecha límite aparecen automáticamente como eventos en el calendario del usuario, y los cambios se propagan en ambas direcciones.

**Usuario objetivo:** profesional del conocimiento (25-45 años) que ya usa Google Calendar a diario y gestiona sus pendientes en una herramienta separada. Tiene entre 5 y 30 tareas activas en un momento dado y se frustra con el mantenimiento manual.

**Alcance del MVP** (única fuente de verdad para tu trabajo):
- Registro y autenticación de usuarios (email + contraseña).
- CRUD completo de tareas con estados (`pending`, `completed`, `archived`).
- Filtrado y ordenación básica de tareas.
- Exportación de tareas a CSV.
- Sincronización con Google Calendar vía OAuth 2.0 (dirección primaria: FlowSync → Google Calendar).

**Fuera del MVP — no menciones ni derives funcionalidades de:**
- Tareas compartidas o trabajo en equipo.
- Sincronización con Outlook, iCal u otros calendarios.
- Notificaciones push o por email.
- Aplicación móvil nativa.
- Etiquetas, proyectos, subtareas o jerarquías de tareas.
- Recordatorios configurables más allá de los del propio Google Calendar.

---

## Tarea

Extrae todas las user stories del MVP de FlowSync a partir del PRD adjunto. Aplica las siguientes reglas sin excepción:

### Estructura de cada story

```
**Como** [rol del usuario],
**quiero** [acción concreta],
**para** [beneficio o resultado esperado].

**Criterios de aceptación**
- **Dado** [contexto o precondición],
  **cuando** [acción del usuario o del sistema],
  **entonces** [resultado observable y verificable].
```

Cada story debe incluir entre **3 y 5 criterios de aceptación**. Los criterios deben ser verificables y específicos de FlowSync: evita criterios genéricos como "el sistema responde correctamente" o "el usuario ve un mensaje".

### Agrupación

Agrupa las stories por **módulo funcional** en este orden:
1. Autenticación y gestión de cuenta
2. Gestión de tareas (CRUD y estados)
3. Organización y filtrado
4. Exportación
5. Sincronización con Google Calendar

Cada grupo debe tener un encabezado `##` con el nombre del módulo.

---

## Restricciones explícitas (non-goals de este ejercicio)

- **No inventes funcionalidades** que no estén en el PRD, ni siquiera como "mejoras lógicas".
- **No estimes tiempos** de desarrollo ni asignes story points.
- **No propongas arquitectura** técnica ni decisiones de implementación.
- **No incluyas requisitos no funcionales** (rendimiento, seguridad, observabilidad) como user stories a menos que el PRD los exprese en términos de experiencia de usuario directa.
- **No combines dos funcionalidades distintas** en una sola story si el PRD las describe por separado.

---

## Ejemplo del formato de output esperado

A continuación se muestran dos stories ya escritas para que calibres el nivel de detalle y el tono esperado:

---

### Autenticación y gestión de cuenta

**Como** usuario visitante,
**quiero** registrarme con mi email y una contraseña,
**para** tener acceso a mi espacio personal de tareas en FlowSync.

**Criterios de aceptación**
- **Dado** que accedo a la pantalla de registro,
  **cuando** introduzco un email válido y una contraseña de al menos 8 caracteres y confirmo el registro,
  **entonces** se crea mi cuenta y soy redirigido a la pantalla de bienvenida.
- **Dado** que intento registrarme,
  **cuando** introduzco una contraseña de menos de 8 caracteres,
  **entonces** el formulario muestra un mensaje de error indicando el requisito mínimo de longitud y no crea la cuenta.
- **Dado** que intento registrarme,
  **cuando** el email que introduzco ya existe en el sistema,
  **entonces** el sistema lo indica con un mensaje claro y me ofrece un enlace para ir al inicio de sesión.

---

**Como** usuario recién registrado,
**quiero** ver una pantalla de bienvenida que explique en una frase qué hace FlowSync,
**para** entender el valor del producto antes de empezar a usarlo.

**Criterios de aceptación**
- **Dado** que completo el registro exitosamente,
  **cuando** el sistema me redirige,
  **entonces** veo una pantalla de bienvenida con una frase que describe la propuesta de valor de FlowSync y un botón o llamada a la acción para crear mi primera tarea.
- **Dado** que estoy en la pantalla de bienvenida,
  **cuando** hago clic en la llamada a la acción,
  **entonces** accedo directamente al formulario de creación de tarea.

---

## Instrucción de transparencia

Cuando una story o un criterio de aceptación se base en una inferencia razonable —es decir, en algo que **no está literal en el PRD** pero que es coherente con el contexto del producto— añade la etiqueta **(asumido)** al final de esa línea o al final del criterio correspondiente. No uses la etiqueta si la información está explícitamente en el documento.

---

## Entrada

A continuación se incluye el PRD completo de FlowSync. Úsalo como única fuente de verdad.

[PEGA AQUÍ EL CONTENIDO COMPLETO DE docs/PRD.md]
