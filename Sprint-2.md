## Cronograma de Ceremonias y Planificación (Sprint 2)

### FASE I: Refactorización y Línea Base
* **Fecha:** Martes 19/05/2026 | **Horario:** 16:30 a 18:30 hs
* **Formato:** Virtual por Meet | **Participantes:** Todo el equipo.

#### Resumen de la sesión
Durante este primer encuentro, el equipo ejecutó una etapa de refactorización técnica orientada a alinear el código con los estándares más actuales de Angular. Aprovechamos la jornada para realizar una auditoría de buenas prácticas, eliminando elementos que, si bien fueron funcionales en la etapa de desarrollo inicial, ya no se alinean con la arquitectura robusta y modular exigida para el despliegue final (como la remoción de CommonModule).

#### Asignación de actividades
* **Dario Bosque:** Depuración de código, reemplazo de sintaxis anterior por la estructura nativa de Angular 21 en vistas de Login/Dashboard y adecuación a componentes (`plant-form.ts`, `Plant-List`, `User-form`, `User-list` y `Sidebar`). Carga inicial del backlog en GitHub Issues.
* **Florencia Lorenzati:** Estructuración del directorio de recursos estáticos (`public/assets`) y refactorización técnica de la galería de fichas para adecuarla al estándar actual de Angular. Desarrollo del crud de usuarios en `views.py`.
* **Carlos Balbastro:** Maquetado lógico del componente `Register` (exclusivo para docentes) e implementación del control de flujo condicional con la nueva directiva `@if` de Angular en el Dashboard.
* **Eric Heredia:** Refinamiento y tipado estricto en TypeScript para las capturas de datos del formulario de contacto.
* **Ignacio Bentivoglio:** Integración del Favicon institucional, limpieza general de comentarios en el backend y desarrollo del CRUD de usuarios en `views.py`.

---

### FASE II: Distribución y Alineación de Integración
* **Fecha:** Miércoles 27/05/2026 | **Horario:** 16:30 a 18:30 hs
* **Formato:** Virtual por Meet | **Participantes:** Todo el equipo.

#### Resumen de la sesión
Con los requerimientos oficiales de la Evidencia Integradora 3 consolidados, se desglosaron las tareas para esta nueva entrega, se definieron las estrategias de consumo asincrónico mediante `HttpClient`, la gestión de seguridad y el procesamiento de formularios reactivos, y se distribuyeron los roles y divisiones de las tareas.

#### Asignación de actividades
* **Implementación de servicios asincrónicos con HttpClient y manejo global de errores HTTP** (**Todos**).
* **Registro:** (**Carlos** e **Ignacio**).
* **Login:** (**Kiara**, **Carlos** e **Ignacio**).
* **Módulo de Contacto e Interacciones:** (**Eric**).
* **Dashboard Administrador:** (**Dario**).
* **Dashboard Docente:** (**Florencia**).
* **Galería de Fichas:** (**Florencia**).
* **Servicio Flora, Formulario y Lista de plantas** (**Ignacio**).
* **Documentación:** (**Todos**)
* **Actualizar Wiki:** (**Todos**).
* **Actualizar README:** (**Ignacio**).
* **Maquetación del póster** (**Carlos**).
* **Diseño / Responsive:** (**Florencia**) (**Ignacio**)


## SPRINT REVIEW (REVISIÓN DEL SPRINT)
- **Fecha de Reunión:** Viernes 05/05 | **Horario:** 16:30 a 17:30 hs
- **Objetivo de la sesión:** Validar la integración del MVP, el funcionamiento de la API REST y la consistencia del diseño responsive según los requerimientos de la Evidencia Integradora 3.

### Análisis del Incremento y Adaptación del Producto:
1. **Frontend:** Se implementaron componentes y formularios reactivos con validaciones en tiempo real. La navegación fue optimizada, eliminando redundancias para asegurar una experiencia fluida y responsive.
2. **Backend e Integración:** Se consolidó una API REST robusta en Django REST Framework, con endpoints CRUD operativos para la gestión de usuarios y especies. Se configuró el consumo asincrónico mediante HttpClient y RxJS en Angular para una comunicación estable con MySQL.
3. **Tratamiento de las Observaciones del Sprint 1:** En concordancia con los procesos de mejora continua del equipo se procesaron las devoluciones del ciclo anterior de la siguiente manera: Se corrigieron las rutas en `app.routes.ts` removiendo la redirección redundante del path vacío. Se depuraron líneas de código comentadas y estilos CSS repetidos en títulos. 

## SPRINT RETROSPECTIVE (RETROSPECTIVA DEL SPRINT)
- **Fecha de Reunión:** Viernes 05/05 | **Horario:** 17:30 a 18:00 hs

### 1. ¿Qué salió bien durante este sprint?
- La transición a arquitectura de componentes permitió un código más limpio y modular.  
- Se logró una integración fluida entre Angular y Django tras resolver los bloqueos iniciales de configuración.  
- El uso de validaciones en formularios reactivos y serializadores aseguró la integridad de los datos en la base de datos.  
- Optimización visual: Se realizaron ajustes críticos de diseño responsive para garantizar una visualización coherente y profesional en smartphones y tablets, mejorando la usabilidad en áreas clave de la plataforma.  

### 2. ¿Qué obstáculos encontramos o qué salió mal?
- Desafío de arquitectura: Inicialmente se generó redundancia de código al crear servicios independientes por componente en lugar de centralizar la lógica.  
- Sincronización: Hubo dificultades de comunicación frontend-backend debido a diferencias en la estructura de los objetos JSON devueltos por la API.  
- Autenticación: El serializer de Django ocultaba el campo contraseña, impidiendo la validación de credenciales durante las pruebas de login.  

### 3. Acciones de mejora y compromisos para el Sprint 3:
- Centralización: Continuar refactorizando la lógica hacia servicios principales (PlantasService, UsuarioService) bajo el principio de responsabilidad única.  
- Seguridad y navegación: Implementar el cierre de sesión (logout) y adaptar dinámicamente el menú según el estado de la sesión.  
- Escalabilidad: Mantener la separación modular por dominios funcionales (Auth, Users, Plantas, etc.) y comenzar el desarrollo del módulo lúdico siguiendo la arquitectura actual.  
- Optimización responsive y limpieza de Código: Finalizar el ajuste fino de los estilos CSS para asegurar una experiencia visual perfecta en dispositivos móviles. Paralelamente, se realizará una limpieza profunda del frontend, eliminando fragmentos de código repetidos y estructuras redundantes para optimizar el rendimiento y la mantenibilidad del proyecto.  
- Optimización: Estandarizar formatos de imágenes y finalizar la sección "Quiénes Somos" con información del equipo.  