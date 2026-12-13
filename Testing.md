# Testing — FlorApp Móvil & Backend

## 1. Alcance y Entorno de Pruebas
Esta documentación registra las pruebas funcionales, de seguridad y de validación ejecutadas sobre el proyecto **FlorApp**, enfocadas en los controles de autenticación, autorización, integridad de datos y seguridad de endpoints hasta la tarea **B8**.

* **Aplicación Móvil:** Android (Java) compilada localmente.
* **Backend / API:** Django REST Framework desplegado en `https://ericheredia.pythonanywhere.com` y entorno local de desarrollo.
* **Herramientas utilizadas:** Postman, ejecución manual en dispositivo/emulador Android y revisión de registros de auditoría (`security.log`).

---

## 2. Pruebas de Ciberseguridad y Control de Acceso (hasta B8)
Se verificaron los mecanismos de protección de rutas, gestión de secretos (`JWT_SECRET` separado de `SECRET_KEY`), manejo de tokens JWT y registro de eventos de seguridad:

# Pruebas y Validación — FlorApp (Backend / API)

## Entorno y alcance de pruebas
* **Entorno evaluado:** Backend desplegado en `carlosb.pythonanywhere.com` (clon local en `C:\ProyectosISPC\moduloweb`).
* **Alcance de esta etapa:** Validación de endpoints principales y control de acceso/autenticación mediante ejecución de colección en **Newman** y pruebas puntuales en **Postman**, junto con revisión de registro de eventos en `security.log`.
* **Pruebas automatizadas unitarias en Django:** Los archivos `tests.py` de los módulos del backend se encuentran con su estructura inicial sin casos unitarios implementados.

## Ejecución automatizada con Newman
* **Colección ejecutada:** `Testing APIs FlorApp` (1 iteración, 8 requests ejecutadas, `failed: 0` a nivel de ejecución de Newman, duración total `3.2s`, tiempo promedio de respuesta `342ms`, sin scripts ni assertions automatizadas).
* **Evidencia / Capturas (Google Drive):** [Enlace a carpeta o capturas de ejecución Newman en Drive]

### Detalle de endpoints probados
* `POST /api/token/` -> `200 OK` (autenticación y emisión de tokens `access` / `refresh`).
* `POST /api/token/refresh/` -> `200 OK` al probar con token `refresh` vigente en el body; `400 Bad Request` / `401 Unauthorized` al probar con token vencido o no válido.
* `GET /api/flora/especies/mis-especies/?usuario_id=2` -> `200 OK` (consulta de especies asociada al parámetro indicado).
* `GET /api/usuarios/` -> `401 Unauthorized` sin autorización válida (control de acceso activo).
* `GET /api/flora/especies/mis-especies/` -> `401 Unauthorized` sin autorización válida.
* `DELETE /api/flora/imagenes/10/` -> `401 Unauthorized` sin autorización válida.
* `POST /api/flora/imagenes/subir/` -> `404 Not Found` en el estado actual del entorno probado.

## Registro de seguridad (`security.log`)
* Se verificó la existencia de `security.log` en el backend, registrando intentos de acceso denegado por login fallido.
* Por buenas prácticas de privacidad y seguridad, en la documentación se describe el comportamiento del log sin exponer contraseñas, tokens ni datos sensibles.
<img width="1474" height="632" alt="security_log" src="https://github.com/user-attachments/assets/a1b87aae-c09f-472a-9951-a9911bf3c55b" />

* **Evidencia / Capturas (Google Drive):** [Enlace a captura de `security.log` en Drive]

## Observaciones y pendientes
* Revisar en el entorno desplegado las causas de `404` en `/api/flora/imagenes/subir/` y `400` en `/api/token/refresh/` según los parámetros/rutas vigentes.
* Incorporar assertions en Postman/Newman y casos en `tests.py` en futuras iteraciones.

---

<img width="1045" height="575" alt="newman-testing-apis" src="https://github.com/user-attachments/assets/84c1f7f8-475b-4988-9406-973d8ff19e1d" />
<img width="702" height="437" alt="newman-testing-apis-0" src="https://github.com/user-attachments/assets/ad085cdf-36ce-43a6-ad89-a21ef380538f" />
