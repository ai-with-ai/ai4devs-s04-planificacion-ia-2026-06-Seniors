# Análisis de gaps — Story "Crear tarea" (Módulo 2)

> Story analizada: **Como** usuario autenticado, **quiero** crear una tarea indicando al menos un título, **para** registrar un nuevo pendiente en FlowSync.

---

## Edge cases no cubiertos

1. **Título con solo espacios en blanco** — `"   "` técnicamente no es vacío pero semánticamente sí. El criterio 3 no lo cubre; un validador naive lo aceptaría.
2. **Longitud máxima del título y la descripción** — no hay límite definido. Sin él, no se puede escribir la validación ni el test correspondiente.
3. **Fecha límite en el pasado** — el PRD no la prohíbe, pero ¿es válido crear una tarea con fecha límite ayer? Afecta directamente a la ordenación "por relevancia para hoy" del módulo 3 y al evento que se crearía en Google Calendar.
4. **Granularidad de la fecha límite** — ¿es solo fecha (`2026-07-10`) o fecha + hora? El PRD no lo especifica, pero tiene impacto directo en qué evento se crea en Google Calendar (todo el día vs. franja horaria). El PRD §7 llama esto "riesgo conocido".

---

## Redundancia interna

5. **Criterios 1 y 4 describen el mismo escenario** — ambos cubren "crear con solo título". El criterio 4 no añade cobertura nueva; ocupa un slot que podría usarse para un caso distinto.

---

## Escenarios faltantes

6. **Cancelar la creación a mitad** — no hay criterio para el flujo de abandono (el usuario abre el formulario y no confirma). ¿Se descarta todo? ¿Hay confirmación?
7. **Caracteres especiales o emoji en el título** — relevante para el escape en CSV (módulo 4) y para el título del evento en Google Calendar (módulo 5).

---

## Dependencias y riesgos no mencionados

8. **Acoplamiento con módulo 5** — crear una tarea con fecha límite dispara una operación de sincronización con Google Calendar si la cuenta está conectada. Esta story no menciona ese efecto lateral ni su posible fallo. El módulo 5 lo cubre por separado, pero no hay trazabilidad entre ambos.
9. **Zona horaria** — si la fecha límite es solo fecha, el sistema debe decidir en qué zona horaria interpretarla para crear el evento de calendario. Esta decisión no está en ninguna story y es uno de los riesgos explícitos del PRD (§7).
10. **Estado de sesión durante el relleno del formulario** — si el token expira mientras el usuario escribe, ¿qué ocurre con los datos introducidos? El PRD no define duración de sesión.
