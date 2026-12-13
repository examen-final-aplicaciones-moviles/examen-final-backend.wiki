## Fecha del Sprint 1: 07 al 11 de mayo de 2026

## Sprint Planning
- **Horario:** 16:00 a 18:00 
- **Día:** Martes 05/05
- **Duración:** 2 hora 
- **Formato:** virtual por Meet.

## Participantes
- BALBASTRO Carlos Eduardo  
- BENTIVOGLIO Ignacio Martín  
- BOSQUE Ruben Dario  
- FERNANDEZ Kiara  
- HEREDIA Eric Victor Hugo  
- LORENZATI María Florencia 

### Resumen de la reunión
## Actividades realizadas

- Revisión del feedback de docentes sobre la Evidencia 1 y definición de correcciones prioritarias, análisis y distribución de requisitos para nueva evidencia.

### 1. Revisión de la consigna:
- Se definió alcance de MVP a una página informativa con fichas sobre especies de plantas nativas de Córdoba. Los juegos y demás funcionalidades están planeadas para etapas posteriores.

### 2. División de tareas:
- Rehacer el modelo inicial y el endpoint de prueba con APIView: **Florencia** e **Ignacio**
- Trabajar en el dashboard de Administrador y Docente (UML): **Dario** y **Carlos**
- Trabajar en unificar los estilos visuales ya realizados de la página (home / quienes somos / contacto): **Florencia** - **Ignacio**
- Implementar formularios reactivos: **Kiara** y **Dario**
- Crear endpoints para operaciones CRUD: **Eric**
- Crear modelos según DER: **Eric**
- Optimizar imágenes recolectadas y convertirlas a .webp: **Carlos**
- Creación y redacción de Wiki: **Florencia** e **Ignacio**
- Criterios de aceptación a requerimientos no funcionales: **Eric** - **Ignacio** -  **Florencia** 
- Revisar y rehacer los Requisitos Funcionales (RF) y No Funcionales (RNF): **Eric** - **Florencia** - **Ignacio**
- DER y ML: **Todos**
- Redactar documento desde guía modelo: **Todos**
- Cargar la Historias de Usuarios en la sección Issues: **Dario** 



## Sprint Backlog
### Tareas Sprint 1
- Aplicar data binding y control de flujo
- Definir componentes principales de la aplicación
- Sistema de ruteo centralizado
- Implementar al menos 1 formulario reactivo
- Creación de Dashboards
- Diagrama Entidad Relación y Modelo Relacional
- Script Base de Datos
- Crear endpoints para operaciones CRUD
- Códigos de http (200, 201, 204, 400, 404)
- Redactar documento con **Guia modelo**


## REGISTRO DE DAILYS

### Ignacio Martín Bentivoglio

| Día / Fecha        | Tarea                                                                 |
|--------------------|----------------------------------------------------------------------|
| 27/04 - 28/04      | Análisis de sitios de flora nativa (UX/UI, contenido). Ejemplo: *Guía de Plantas Nativas - LA NACIÓN*. |
| 01/05              | Colaboración en la redacción de textos educativos adaptados a niños. |
| 03/05              | Diseño de logotipo: boceto inicial y presentación de marca. |
| 05/05              | Reunión con el equipo. |
| 06/05              | **Backend - corrección Ev.1**: Rehacer modelo inicial y endpoint de prueba con APIView y Response de DRF. <br> Corrección de evidencia anterior (clase especie + clase categoría + objeto). <br> Creación de serializadores basados en modelos. <br> Reemplazo de `render` y `@api_view` por clase APIView en Especie. |
| 07/05              | **Wiki**: <br> Sprint 0: creación de plantilla para sprints. <br> Sprint 1: documentación (fecha, sprint planning, resumen de reunión, actividades, backlog, tareas). <br> Documentación Actividad 3: elevator pitch, alcance del proyecto, fases futuras. |
| 08/05              | **feature/style**: renovación de estilo en navbar. |
| 09/05              | **feature/style**: <br> Creación de rama `feature/style` para unificación de estilos. <br> Modificación visual de Login y página “En proceso”. <br> Unificación de estilos en todas las páginas. <br> **feature/galeriafichas**: rama creada desde `develop` para galería de fichas. <br> Creación de **componente** galería fichas y ruteo. <br> Documentación Actividad 3: requerimientos funcionales y no funcionales. |
| 10/05              | **feature/galeriafichas**: <br> Funcionalidad en cards: al hacer clic muestran información. <br> Merge branch `develop` → `feature/galeriafichas`. <br> **docs**: subida de diagrama de clases. <br> Creación en wiki de sección “Ceremonias de Scrum”. <br> Se modifican Historias de Usuario cargadas en Issues y project Kanban. |
| 12/05              | **feature/galeriafichas**: <br> Funcionalidad en cards: al hacer clic muestran información. <br> Merge branch `develop` → `feature/modelcrud`. <br> Feat: Se arma crud con apiview y configura las rutas de la app de **especies** <br> Se crean las clases <br> Se configuran respuestas HTTP <br> Se configuran rutas. |





### Florencia Lorenzati

| Día / Fecha        | Tarea                                                                 |
|--------------------|----------------------------------------------------------------------|
| 22/04 - 24/04      | Se recolectaron imágenes de árboles nativos con licencia CC0 en drive compartido de recursos. |
| 24/04 - 26/04      | Búsqueda de información principal y bibliografía sobre plantas nativas y flora autóctona. |
| 27/04 - 28/04      | Análisis de sitios de flora nativa (UX/UI, contenido, etc). Se crea plantilla para analizar sitios. Investigué Kahoot!. |
| 01/05              | Colaboración en redacción de textos educativos adaptados a niños. Creación de plantilla para recolectar información de especie. Definición de wireframes iniciales y diseño en Figma. |
| 05/05              | Reunión con el equipo. |
| 06/05              | **Backend - corrección Ev.1**: Rehacer modelo inicial y endpoint de prueba con APIView y Response de DRF. <br> Creación de rama `fix/modelo-clases-endpoint-apiview`. <br> Corrección modelo de clases especie, adición de `categoriaespecie`, ruta `especies`, modificación objeto especie en JSON y carga de datos iniciales. |
| 07/05              | Creación de la wiki: Home (Bienvenida, profesores, equipo, uso básico). Documentación Actividad 3: Carátula, contexto, problema, pain points, justificación, alcance (in-scope / out-scope / responsabilidades). |
| 09/05              | Unificación de variables globales (colores, tipografías, botones). Modificación estilo visual de Home. Documentación Actividad 3: pulido de requerimientos funcionales y no funcionales. |
| 10/05              | `feature/style`: maquetado de galería de fichas. <br> Se agrega carpeta `assets` dentro de `src` con fotos de plantas. <br> Modificación estilo de sidebar en dashboard, corrección de `approutes`, modificación botón header para redirigir a galería de fichas. <br> Creación de rama `docs` y subida del diagrama entidad-relación. <br> Colaboración en redacción de ceremonias y documentación del proyecto. <br> Creación pestaña documentación y enlaces en wiki. <br> Documentación Actividad 3: índice y bibliografía. |
| 11/05              | Colaboración en documentación del proyecto: pulido de criterios de aceptación. En wiki: requerimientos funcionales y no funcionales, historias de usuario con criterios de aceptación. Revisión general del proyecto. |
| 12/05              | Se modifica nombre de carpeta de imágenes a `public` y se cambian rutas. feat: se arma crud con apiview y configura las rutas de la app de fichas. Se crea la rama feature/formulariohome y se realiza formulario reactivo en la sección Home.|
| 13/05              | Se modifica nombre de carpeta de imágenes a `public` y se cambian rutas. feat: se arma crud con apiview y configura las rutas de la app de fichas. Se crea la rama feature/formulariohome y se realiza formulario reactivo en la sección Home.|


### Carlos Balbastro

| Día / Fecha   | Tarea |
|----------------|--------|
| 22/04 - 24/04 | Investigación de especies autóctonas y exóticas de Córdoba. Recolección y organización de recursos visuales para el proyecto. |
| 24/04 - 26/04 | Búsqueda de información y referencias sobre flora nativa y especies exóticas para contenido educativo de la plataforma. |
| 27/04 - 28/04 | Análisis de sitios de flora nativa (UX/UI, contenido y estructura). Investigación de referencias visuales y experiencia orientada a niños. |
| 01/05 | Colaboración en definición de identidad visual junto a Dario Bosque: selección de paleta de colores, tipografías y estilo visual lúdico/dinámico para público de 10 a 14 años. |
| 05/05 | Reunión con el equipo para organización de tareas y revisión de avances del sprint. |
| 06/05 | Implementación y revisión de códigos de respuesta HTTP en backend (200, 201, 204, 400 y 404). Colaboración en revisión de endpoints y estructura API con Django REST Framework. |
| 07/05 | Colaboración en documentación de Actividad 3: revisión de requerimientos funcionales y no funcionales. Participación en organización de documentación y diagramas del proyecto. |
| 09/05 | Optimización de imágenes del proyecto y conversión a formato `.webp` para mejorar rendimiento y carga de recursos visuales. |
| 10/05 | Trabajo en dashboard administrador (rol docente). Ajustes visuales e integración de contenido y assets en frontend. Colaboración en maquetación de componentes Angular y control de flujo sin hardcodeo. |
| 11/05 | Revisión general del proyecto y colaboración en documentación: criterios de aceptación, requerimientos funcionales y no funcionales. Participación en preparación de demo funcional. |
| 12/05 | Integración de assets optimizados en frontend. Ajustes en rutas y estructura de recursos visuales. Colaboración en pruebas generales de navegación, interfaz y experiencia de usuario. |


### Ruben Dario Bosque

| Día / Fecha   | Tarea |
|----------------|--------|
| 22/04 - 24/04 | Investigación de referencias visuales y estilos gráficos orientados a plataformas educativas para niños. |
| 24/04 - 26/04 | Colaboración en búsqueda de recursos gráficos y análisis de identidad visual para la plataforma. |
| 27/04 - 28/04 | Participación en análisis de sitios de flora nativa (UX/UI, contenido y experiencia visual). |
| 01/05 | Co-coordinación de identidad visual junto a Carlos Balbastro: definición de paleta de colores, tipografías y estilo visual lúdico/dinámico para público de 10 a 14 años. |
| 05/05 | Reunión con el equipo para revisión de avances y organización de tareas del sprint. |
| 06/05 | Colaboración en documentación general del proyecto y organización de tareas relacionadas al dashboard administrador. |
| 07/05 | Redacción y revisión de textos educativos y fichas de especies para adaptar el contenido a un público infantil. |
| 09/05 | Implementación de formulario reactivo en Angular con validaciones (campos requeridos, longitud mínima/máxima y formatos). |
| 10/05 | Trabajo en dashboard administrador junto a Carlos Balbastro. Ajustes visuales e integración de componentes en frontend Angular. |
| 11/05 | Participación en revisión de interfaz y experiencia de usuario. Ajustes visuales y validación de navegación e interacción. |
| 12/05 | Colaboración en documentación final del proyecto y pruebas generales de funcionamiento de frontend y formularios. |
| 12/05 | Creación de tablero Kanban, adaptación de Historias de usuarios a las issues. Creacion de etiquetas para prioridades |



### Eric Victor Hugo Heredia

| Día / Fecha   | Tarea |
|----------------|--------|
| 22/04 - 24/04 | Investigación de referencias para diseño del logotipo e identidad visual del proyecto. |
| 24/04 - 26/04 | Documentación del flujo de integración del repositorio (`develop → test/review → main`) y reglas de eliminación de ramas. |
| 27/04 - 28/04 | Participación en análisis de sitios de flora nativa (UX/UI, contenido y funcionalidades educativas). |
| 01/05 | Colaboración en revisión y redacción de requerimientos funcionales (RF) y no funcionales (RNF). |
| 05/05 | Reunión con el equipo para organización de tareas y seguimiento de avances del sprint. |
| 06/05 | Creación de modelos Django según el DER acordado. Implementación de serializadores y configuración inicial de endpoints CRUD con Django REST Framework. |
| 07/05 | Redacción de Historias de Usuario con criterios de aceptación. Carga de historias como Issues en GitHub. |
| 09/05 | Configuración de rutas locales del backend y ajustes de estructura API. Revisión de funcionamiento de endpoints y respuestas. |
| 10/05 | Implementación de formulario reactivo en Angular para la Home con validaciones de campos requeridos, longitud mínima/máxima y formatos. |
| 11/05 | Colaboración en documentación técnica y revisión general del proyecto: RF, RNF, criterios de aceptación y diagramas. |
| 12/05 | Ajustes y pruebas generales de backend y frontend. Validación de navegación, integración de funcionalidades y revisión final de documentación.|

### Kiara Fernandez

Día / Fecha | Tarea |
----------------| ---------|
22/04 - 24/04 | Configuración inicial del entorno de trabajo. Instalación de herramientas necesarias y organización del repositorio en GitHub.|
24/04 - 26/04 | Investigación sobre estructura frontend/backend y organización del proyecto. Análisis de componentes, rutas y funcionamiento general en Angular.|
27/04 - 28/04 | Creación y configuración de ramas develop y feature/login. Resolución de conflictos y práctica de integración de cambios mediante merge y pull requests.|
01/05 | Desarrollo inicial del formulario de inicio de sesión en Angular. Maquetado y pruebas de navegación entre componentes.|
03/05 | Desarrollo y diseño de la barra de navegación del sitio. Implementación de enlaces de navegación y adaptación de estilos visuales.|
05/05 | Reunión con el equipo y organización de tareas del proyecto.|
07/05 | Configuración y prueba de base de datos en MySQL Workbench. Creación y ejecución de scripts SQL relacionados al proyecto.|
09/05 | Modificación y mejora de estilos visuales en componentes Angular. Corrección de rutas y organización de carpetas del proyecto.|
10/05 | Trabajo con GitHub: commits, push y sincronización de ramas. Integración de cambios en develop y resolución de conflictos de merge.|
11/05 | Revisión general del proyecto y pruebas de funcionamiento de componentes frontend. Colaboración en verificación de navegación y estructura visual.|
12/05 | Desarrollo de operaciones CRUD para ImagenEspecie utilizando ModelViewSet y métodos HTTP (GET, POST, PUT, DELETE) en Django REST Framework. |


## SPRINT REVIEW (REVISIÓN DEL SPRINT)
- **Objetivo de la sesión:** Validar el incremento funcional inicial (MVP), verificar el cumplimiento de los requerimientos técnicos y ajustar la arquitectura ante el feedback recibido.

### Análisis del Incremento y Adaptación del Producto:
1. **Frontend:** Se implementó el sistema de ruteo centralizado, la estructura base de los dashboards y los primeros formularios reactivos con validaciones básicas de cliente.
2. **Backend e integración:** Se establecieron los endpoints CRUD fundamentales mediante `APIView` y se configuraron las respuestas HTTP estándar (200, 201, 204, 400, 404), garantizando la integridad entre los modelos de Django y la API REST.

## SPRINT RETROSPECTIVE (RETROSPECTIVA DEL SPRINT)
### 1. ¿Qué salió bien durante este sprint?
* Establecimiento exitoso del flujo de trabajo en Git, utilizando ramas `main` y `develop` para el trabajo colaborativo.
* Implementación funcional de formularios reactivos validados.
* Configuración efectiva de la comunicación cliente-servidor mediante Django REST Framework, cumpliendo con los códigos de estado HTTP requeridos.

### 2. ¿Qué obstáculos encontramos o qué salió mal?
* **Arquitectura de carpetas:** La organización inicial fue demasiado plana, requiriendo una refactorización hacia una estructura modular por funcionalidad.
* **Patrones de diseño:** Se detectó el uso de sintaxis y componentes heredados de versiones anteriores de Angular, los cuales necesitan actualización urgente en un proximo sprint a los estándares de la versión 21.

### 3. Acciones de mejora y compromisos para el Sprint 2:
* **Modularización:** Adoptar una estructura de carpetas por funcionalidad (ej. `Authentication`, `Dashboard`) para mejorar la escalabilidad.
* **Refactorización:** Migrar componentes al esquema *Standalone* de Angular 21 y eliminar dependencias obsoletas como `CommonModule`.
* **Auditoría de código:** Eliminar sistemáticamente código comentado y centralizar recursos visuales en la carpeta local `public`.
