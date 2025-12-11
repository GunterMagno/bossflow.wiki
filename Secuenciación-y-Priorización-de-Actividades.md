# Secuenciación y Priorización de Actividades

## Introducción

La secuenciación y priorización de actividades es esencial en un proyecto Scrum para garantizar que el equipo trabaje en las tareas más críticas primero. Permite identificar qué tareas bloquean a otras, evita desperdiciar esfuerzo en funcionalidades de menor importancia y mantiene al equipo alineado hacia los objetivos del sprint. Sin una priorización clara, el equipo pierde dirección y puede invertir tiempo en tareas que no aporten valor inmediato al producto.

---

## Dependencias

La siguiente tabla es un **ejemplo representativo** de las dependencias más relevantes identificadas durante el desarrollo de BossFlow:

| Tarea | Descripción | Depende de | Por qué |
|-------|-----------|-----------|---------|
| Configuración del Proyecto | Setup de frontend, backend, base de datos y comunicación entre capas | - | Es la base técnica necesaria antes de implementar cualquier funcionalidad |
| Autenticación (Login/Register) | Sistema de registro e inicio de sesión con JWT | Configuración del Proyecto | Bloquea el acceso a todas las funcionalidades protegidas de la aplicación |
| Gestión de Perfil | Visualizar y editar datos del usuario | Autenticación | Necesita un usuario autenticado para funcionar |
| CRUD de Diagramas | Crear, leer, actualizar y eliminar diagramas | Autenticación | Los diagramas necesitan estar asociados a un usuario autenticado |
| Edición de Nodos | Mover, editar y gestionar tipos de nodos en el editor | CRUD de Diagramas | Un diagrama debe existir antes de poder editarlo |
| Conexión de Nodos | Conectar nodos con flechas para representar flujos | Edición de Nodos | Los nodos deben existir antes de conectarlos |
| Dashboard | Listar, buscar y gestionar diagramas del usuario | CRUD de Diagramas | Necesita que los diagramas ya puedan crearse y editarse |
| Diagramas Públicos | Compartir diagramas públicamente | Dashboard | Depende de que exista primero la gestión de diagramas |
| Exportación de Diagramas | Exportar diagramas como JSON o imágenes | CRUD de Diagramas | Los diagramas deben poder editarse completamente antes de exportarse |

---

## Criterio de Priorización

En BossFlow utilizamos un **sistema de priorización numérico por persona y por sprint**. Cada miembro del equipo asigna números (1, 2, 3, 4...) a sus propias tareas, donde:

- **Prioridad 1**: Tarea más urgente que debe completarse primero. Generalmente son tareas que bloquean a otros o son base del sistema.
- **Prioridad 2, 3, 4...**: Tareas subsecuentes ordenadas por importancia decreciente.

**¿Cómo se decide qué va primero?** La prioridad se asigna considerando:

- Si la tarea bloquea a otros compañeros del equipo
- Si es una dependencia técnica de otras tareas
- El impacto en el producto final
- Los requisitos del cliente o Product Owner
- La complejidad técnica versus el valor que aporta

**Nota importante**: La prioridad es **individual por persona**. Cada desarrollador tiene una prioridad en sus tareas según sus responsabilidades y dependencias con sus propias tareas o tareas de compañeros. Si un compañero tiene una tarea que depende de una de las tuyas, tu tarea debe tener una prioridad alta para no bloquear su trabajo. El equipo nunca debe esperar innecesariamente a causa de tareas de baja prioridad que bloquean a otros.

---

## Orden del Product Backlog

El Product Backlog de BossFlow se ordena automáticamente según el campo **Prioridad** en GitHub Projects. Cada tarea tiene asignado un número (1, 2, 3, 4...) que determina su posición en la cola de desarrollo. El tablero de GitHub Projects es la **referencia oficial y única** del orden del backlog; cualquier cambio de prioridad se refleja inmediatamente ahí y el equipo debe consultar ese tablero diariamente para saber qué tarea debe ejecutarse siguiente. No mantener una lista estática aquí permite que el backlog sea dinámico y responda rápidamente a cambios en los requisitos o en las dependencias del proyecto.

---

## Flujo de Trabajo

El tablero de BossFlow tiene cinco columnas que representan el ciclo de vida de cada tarea:

**Backlog**: En esta columna se encuentran todas las tareas que han sido identificadas y priorizadas pero aún no se han iniciado. Una tarea puede permanecer aquí durante varios sprints. Para que una tarea pase de Backlog a To Do, debe ser asignada a un miembro del equipo y debe estar lista para comenzar en el siguiente ciclo de trabajo.

**To Do**: Aquí están las tareas que están asignadas y planificadas para el sprint actual, pero el desarrollo aún no ha comenzado. Antes de mover una tarea a esta columna, debe tener un responsable claro y todos los criterios de aceptación bien definidos. Para avanzar a In Progress, el desarrollador debe comenzar el trabajo activo en la tarea.

**In Progress**: Las tareas en esta columna están siendo desarrolladas activamente. Solo deben estar aquí si hay trabajo real siendo realizado en ese momento. Para mover una tarea a In Review, el código debe estar funcional, testeado localmente y listo para ser revisado por otro miembro del equipo.

**In Review**: Las tareas llegan aquí cuando se abre un Pull Request y se solicita revisión de código. No debe haber tareas en esta columna sin un PR asociado. Para que una tarea avance a Done, debe ser aprobada por al menos un revisor, todos los comentarios de review deben estar resueltos y no debe haber conflictos con la rama principal.

**Done**: Esta es la columna final. Una tarea solo llega aquí cuando el código ha sido mergeado a la rama principal y está validado. Representa trabajo completado y listo para producción.

---

## Buenas Prácticas del Equipo

### 1. Seleccionar la Siguiente Tarea

Cuando terminas una tarea, selecciona la siguiente en este orden de prioridad:

- Si hay una tarea asignada a ti en "To Do", muévela a "In Progress" inmediatamente.
- Si hay tareas de prioridad 1 sin asignar, asúmelas.
- Si hay tareas que bloquean a compañeros del equipo, tómalas aunque no sean tu prioridad.
- Finalmente, toma la siguiente tarea en orden de prioridad de tu backlog.

### 2. Gestión de Bloqueos

Si una tarea está bloqueada (esperando que otro compañero termine algo), comunícalo inmediatamente al equipo. No esperes dos días para avisar. Marca claramente en la descripción de la tarea quién tiene la dependencia y qué necesitas que haga. Si una tarea bloquea a múltiples compañeros, sube su prioridad para que se complete lo antes posible. Nunca dejes una tarea bloqueada sin intentar resolverla: pide ayuda al equipo.

### 3. Mantener Actualizada la Prioridad

Las prioridades pueden cambiar durante el sprint. Si emergen nuevos requisitos o bugs críticos, el equipo puede reordenar el backlog. Sin embargo, los cambios deben ser documentados y comunicados. Si necesitas cambiar la prioridad de una tarea asignada a ti, avísale al equipo. Si quieres cambiar la prioridad de una tarea de otro, consensúalo con esa persona primero.

### 4. Limitar Trabajo Simultaneo

No trabajes en más de 2-3 tareas simultaneamente. Una tarea puede estar en "In Progress" mientras otra está en "In Review" esperando aprobación, pero no debes tener 5 tareas a medio hacer. Termina lo que iniciaste antes de asumir nuevas responsabilidades; esto garantiza mejor calidad y ritmo constante del equipo.

### 5. Definición de Listo para Revisar

Antes de mover una tarea a "In Review", asegúrate de que:

- El código está escrito, testeado localmente y sin errores.
- Abriste un Pull Request con una descripción clara (qué cambia, por qué, cómo testear).
- No hay console.logs o código comentado innecesario.
- Documentaste cambios en la documentación de la API si corresponde.

### 6. Protocol de Code Review

Como revisor, tienes 24 horas para revisar un PR. No dejes PRs en limbo. Como autor, responde el feedback dentro de 24 horas. Si hay desacuerdo técnico, resuelvo de manera conjunta lo antes posible, no en comentarios. Para cambios que afecten múltiples áreas, pide 2 revisiones. Para cambios menores, 1 revisión es suficiente.

### 7. Comunicación Clara

Documenta cambios de prioridad en la descripción de la tarea. Avisalo al equipo, no dejes a los compañeros adivinando qué está pasando. Si encuentras un bloqueo, cuéntalo inmediatamente. Si terminas temprano, pregunta qué necesita el equipo. La comunicación es la clave para que un equipo Scrum funcione bien.

---

**Última actualización**: Diciembre 11, 2025c