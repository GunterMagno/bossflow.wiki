# Actas de reuniones

## Daily Scrums: Impedimentos significativos

**Sprint 1:** Durante la semana inicial los impedimentos más significativos fueron la configuración del entorno de desarrollo (conexión y permisos de MongoDB local y ajustes de Docker), la curva de aprendizaje de herramientas nuevas para algunos miembros y pequeñas incompatibilidades entre dependencias que retrasaron la integración inicial backend-frontend.

**Sprint 2:** Los mayores bloqueos vinieron de la integración del sistema de autenticación (manejo de JWT y almacenamiento seguro en el cliente), problemas menores de CORS y validación de datos que provocaron iteraciones adicionales en las rutas protegidas.

**Sprint 3:** Se detectaron impedimentos relacionados con la integración de React Flow (documentación y ejemplos insuficientes para el caso de uso), ajustes en el esquema de datos para guardar diagramas y algunos errores en los endpoints CRUD que requirieron correcciones consecutivas.

**Sprint 4:** Las dificultades principales fueron técnicas en el editor (drag & drop y conexiones entre nodos), comportamiento inconsistente al guardar/actualizar diagramas y optimización de consultas que afectaron el rendimiento en datasets mayores.

**Sprint 5:** Los impedimentos destacables incluyeron la gestión de subida y renderizado de imágenes (formatos y almacenamiento), ajustes necesarios para la exportación/importación en distintos formatos y problemas de build/despliegue que retrasaron la puesta en producción.

**Sprint 6:** Los bloqueos finales fueron de tiempo y coordinación para preparar la documentación y el material de entrega, además de resolver los últimos bugs críticos identificados en pruebas.

## Sprint Reviews

**Sprint 1:** Se completó el setup del repositorio y la arquitectura base (estructura MERN), se configuró el entorno de desarrollo, se dejó operativa la conexión básica con la base de datos y se creó la ruta de salud `/api/health`; además se documentó el proceso de setup.

**Sprint 2:** Se implementó el sistema de autenticación con JWT incluyendo registro y login, middleware de autenticación y rutas protegidas; en frontend se añadieron componentes de Login/Registro, Context API para auth y navegación básica protegida.

**Sprint 3:** Se desarrolló el CRUD de diagramas con endpoints para crear, listar, obtener y eliminar, se añadió la página de Dashboard, el listado de diagramas y la navegación hacia un editor básico integrado con React Flow.

**Sprint 4:** Se completó el editor visual con nodos personalizados, drag & drop y conexiones entre nodos; se implementaron endpoints de guardado/carga (incluyendo PUT para actualizar diagramas) y se documentó la estructura de datos.

**Sprint 5:** Se añadió soporte para imágenes en nodos con endpoints de subida, sistema de plantillas, funcionalidades de exportación/importación (JSON y mejoras para PDF/PNG) y se preparó el build y despliegue del frontend en producción.

**Sprint 6:** Se finalizó la documentación técnica y de usuario, se preparó la presentación y el vídeo demo, se corrigieron los últimos bugs críticos y se hizo la retrospectiva y entrega final del proyecto.

## Sprint Retrospectives: ¿Qué funcionó bien? ¿Qué mejorar?

**Sprint 1:**
- ¿Qué funcionó?: Buena coordinación inicial, estructura de repositorios clara y tareas de aprendizaje bien repartidas.
- ¿Qué mejorar?: Planificación de dependencias y versiones, pruebas iniciales del entorno más sistemáticas.

**Sprint 2:**
- ¿Qué funcionó?: Autenticación implementada y rutas protegidas funcionando, comunicación entre frontend y backend establecida.
- ¿Qué mejorar?: Testeo automatizado de rutas de auth y manejo más temprano de casos de error (tokens expirados, refresh).

**Sprint 3:**
- ¿Qué funcionó?: CRUD de diagramas funcional y Dashboard usable; integración básica con React Flow lista.
- ¿Qué mejorar?: Aumentar la cobertura de tests para endpoints y validaciones más estrictas en el backend.

**Sprint 4:**
- ¿Qué funcionó?: Editor con funcionalidades clave (nodos personalizados, conexiones) y guardado/carga operativo.
- ¿Qué mejorar?: Optimizar el rendimiento y hacer mejoras en la UX del editor.

**Sprint 5:**
- ¿Qué funcionó?: Soporte de imágenes y exportación/importación añadidos; despliegue preparado y documentación parcial completada.
- ¿Qué mejorar?: Pipeline de CI/CD más robusto para builds y despliegues, y manejo más consistente de formatos de imagen y tamaños.

**Sprint 6:**
- ¿Qué funcionó?: Documentación y material de entrega completos; equipo alineado para la entrega final.
- ¿Qué mejorar?: Reservar más tiempo para pruebas de aceptación final y automatizar pasos repetitivos de release.

