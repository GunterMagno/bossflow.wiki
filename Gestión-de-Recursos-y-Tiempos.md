# Recursos y Tiempos

## Perfiles a repartir

Estos son los perfiles habituales que se usan en el proyecto y las responsabilidades que debe asumir cada uno.

**Desarrollador Frontend**:
	- Desarrollar componentes React, estilos y comportamiento de la UI.
	- Implementar responsive y accesibilidad básica.
	- Integrar con APIs del backend y adaptar serialización/parseo de datos.
	- Escribir y mantener tests de componentes.

**Desarrollador Backend**:
	- Diseñar y mantener APIs, la lógica de negocio y el acceso a la base de datos.
	- Implementar validaciones en el servidor.
	- Asegurar la integridad de datos, el rendimiento y la seguridad básica.
	- Escribir tests unitarios y de integración para los endpoints.

**Desarrollador Full Stack**:
	- Trabajar en tareas que requieren cambios en ambas capas (frontend y backend).
	- Coordinar contratos JSON entre cliente y servidor y validar las integraciones.
	- Desplegar cambios de las dos capas y corregir los errores que afecten a todas las capas.

**DevOps**:
	- Configurar pipelines de CI y CD con GitHub Actions y Docker para el despliegue.
	- Gestionar entornos de staging y producción, también variables y secretos.
	- Automatizar builds y la publicación de la documentación.

**QA y Testing**:
	- Definir e implementar pruebas de todo tipo: unitarias, de integración y end-to-end.
	- Garantizar la calidad final del proyecto.

**Diseñador UI/UX**:
	- Definir estilos globales, paleta de color, tipografías y la guía visual de la aplicación.
	- Diseñar la estructura de pantallas y los flujos de usuario (wireframes y prototipos).
	- Proveer assets y especificaciones (exportables) para el desarrollo.
	- Revisar accesibilidad y la experiencia general del editor y sus componentes.

**Product Owner**:
	- Priorizar el backlog, definir criterios de aceptación y validar funcionalidades.
	- Formalizar requisitos y resolver dudas funcionales del equipo.

**Scrum Master**:
	- Vigilar el equilibrio de trabajo y la capacidad del equipo durante el sprint.
	- Facilitar sesiones de Planning Poker, eliminar impedimentos y coordinar las revisiones.

## Planificación de esfuerzos

Se planificaron 6 sprints de 1 semana cada uno. Fechas y objetivos principales:

- Sprint 1: 31 Oct - 6 Nov 2024 — Setup y arquitectura base
- Sprint 2: 7 Nov - 13 Nov 2024 — Autenticación y gestión de usuarios
- Sprint 3: 14 Nov - 20 Nov 2024 — CRUD de diagramas
- Sprint 4: 21 Nov - 27 Nov 2024 — Editor visual y funcionalidades avanzadas
- Sprint 5: 28 Nov - 4 Dic 2024 — Funcionalidades avanzadas y testing
- Sprint 6: 5 Dic - 12 Dic 2024 — Documentación y cierre

Para calcular la velocidad del equipo en cada sprint:

- Al finalizar cada sprint se sumaron las horas estimadas de las tareas completadas.
- La suma resultante es la velocidad del equipo para esa semana.
- Para el siguiente sprint se planifica el trabajo a la velocidad media de las últimas semanas.

En caso de contratiempos en el desarrollo se dejó 5-10 horas para posibles errores graves. Para ello, se identificaron las tareas con mayor probabilidad de retraso y en esos sprints se reservó un buffer del 10-20% planificado en caso de contratiempos. Para evitar esto se dividieron las tareas entre los miembros del equipo.


## Gestión de esfuerzos

Para reducir la sobrecarga de tareas, en los sprint planning decidimos dividir las tareas más pequeñas para que uno no tuviera que implementar algo demasiado grande. Por ejemplo para el editor de diagramas:

- Alejandro se encargó de definir el modelo del diagrama y los endpoints del CRUD de los diagramas en el backend.
- Daniel se encargó de definir la estructura del editor e implementar el funcionamiento principal del canvas y de definir algunas funciones secundarias, aplicando los endpoints definidos.
- Jesús se encargó de hacer las funcionalidades secundarias del editor, también aplicando los endpoints definidos anteriormente.

## Gestión de recursos humanos

En el proyecto tuvimos que rotar los roles del equipo, está definida en `docs/recursos.md` y en la wiki. 

- Cada sprint un miembro asume `Product Owner`, otro `Scrum Master` y otro `Developer`, rotando conforme a la tabla prevista.
- Tabla de rotaciones (resumen):

| Sprint | Fechas | Product Owner | Scrum Master | Developer |
|--------|--------|---------------|--------------|-----------|
| Sprint 1 | 31 Oct - 6 Nov | Jesús | Alejandro | Daniel |
| Sprint 2 | 7 Nov - 13 Nov | Daniel | Jesús | Alejandro |
| Sprint 3 | 14 Nov - 20 Nov | Alejandro | Daniel | Jesús |
| Sprint 4 | 21 Nov - 27 Nov | Jesús | Alejandro | Daniel |
| Sprint 5 | 28 Nov - 4 Dic | Daniel | Jesús | Alejandro |
| Sprint 6 | 5 Dic - 12 Dic | Alejandro | Daniel | Jesús |

## Gestión de recursos materiales

- **Git:** Control de versiones local y colaboración (historial, branches, PRs) para coordinar cambios entre miembros.
- **GitHub:** Repositorios remotos, Pull Requests, Issues y Actions (CI/CD) para despliegues y revisión de código.
- **VS Code:** Entorno de desarrollo principal, extensiones útiles (ESLint, Prettier, Docker) y debugging.
- **React (Vite):** Framework y bundler para el frontend; desarrollo local rápido y build de producción.
- **React Flow:** Biblioteca para el editor visual de diagramas (nodos, edges, layout y serialización en frontend).
- **Vite:** Herramienta de bundling y dev server usada por el frontend (rápida y moderna).
- **Node.js / npm:** Plataforma y gestor de paquetes para el backend y scripts de desarrollo/build.
- **MongoDB:** Base de datos NoSQL (dockerizada en VPS) para usuarios, diagramas y metadatos.
- **Docker & Docker Compose:** Contenerización de servicios, orquestación local y en VPS (stack reproducible).
- **Nginx:** Proxy reverso y servidor estático en producción; gestiona TLS y ruteo hacia el backend.
- **IONOS (VPS):** Infraestructura de hosting donde corren los contenedores y se mantienen volúmenes persistentes.
