# Testing — FlorApp Móvil & Backend

## 1. Alcance y Entorno de Pruebas
Esta documentación registra las pruebas funcionales, de seguridad y de validación ejecutadas sobre el proyecto **FlorApp**, enfocadas en los controles de autenticación, autorización, integridad de datos y seguridad de endpoints hasta la tarea **B8**.

* **Aplicación Móvil:** Android (Java) compilada localmente.
* **Backend / API:** Django REST Framework desplegado en `https://ericheredia.pythonanywhere.com` y entorno local de desarrollo.
* **Herramientas utilizadas:** Postman, ejecución manual en dispositivo/emulador Android y revisión de registros de auditoría (`security.log`).

---

## 2. Pruebas de Ciberseguridad y Control de Acceso (hasta B8)
Se verificaron los mecanismos de protección de rutas, gestión de secretos (`JWT_SECRET` separado de `SECRET_KEY`), manejo de tokens JWT y registro de eventos de seguridad:

* **Seguridad de transporte (HTTPS — CP-68):** Verificación de comunicación cifrada hacia el backend desplegado. **Estado:** Pasó.
* **Bloqueo de acceso sin autenticación (CP-58):** Petición `POST` al endpoint protegido `/api/flora/imagenes/subir/` sin token (`No Auth`). El servidor rechaza la solicitud devolviendo `401 Unauthorized`. **Estado:** Pasó.
* **Validación y pruebas de seguridad de endpoints (B7 / B8):** Comprobación de respuestas ante intentos de acceso no autorizado, aislamiento de variables sensibles mediante `.env` (sin exposición de claves en el repositorio) y generación de registros ante intentos fallidos de inicio de sesión en `security.log`. **Estado:** Pasó.

---
