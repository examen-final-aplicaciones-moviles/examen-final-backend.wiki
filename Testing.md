# Testing — FlorApp Móvil & Backend

## 1. Alcance y Entorno de Pruebas
Esta documentación registra las pruebas funcionales, de seguridad y de validación ejecutadas sobre el proyecto **FlorApp**, enfocadas en los controles de autenticación, autorización, integridad de datos y seguridad de endpoints hasta la tarea **B8**.

- **Aplicación Móvil:** Android (Java) compilada localmente y probada de forma manual en dispositivo/emulador.
- **Backend / API:** Django REST Framework (clon local en `C:\ProyectosISPC\moduloweb` y entorno desplegado en `carlosb.pythonanywhere.com`, dentro del ecosistema del proyecto).
- **Herramientas utilizadas:** Postman, **Newman** (ejecución desde línea de comandos), pruebas manuales en Android y revisión de registros de auditoría (`security.log`).
- **Pruebas automatizadas unitarias en Django:** Los archivos `tests.py` de los módulos del backend conservan su estructura inicial sin casos unitarios implementados.

---

## 2. Pruebas de Ciberseguridad y Control de Acceso (hasta B8)
Se verificaron los mecanismos de protección de rutas, separación de secretos (`JWT_SECRET` separado de `SECRET_KEY`), manejo de tokens JWT y registro de eventos de seguridad.

### Registro de seguridad (`security.log`)
- Se verificó la existencia de `security.log` en el backend, registrando intentos de acceso denegado por login fallido.
- Por buenas prácticas de privacidad y seguridad, en la documentación se describe el comportamiento del registro sin exponer contraseñas, tokens ni datos sensibles.

<img width="1474" alt="security_log" src="https://github.com/user-attachments/assets/a1b87aae-c09f-472a-9951-a9911bf3c55b" />

---

## 3. Ejecución Automatizada con Newman y Postman
- **Colección ejecutada:** `Testing APIs FlorApp` sobre `https://carlosb.pythonanywhere.com` (1 iteración, 8 requests ejecutadas, `failed: 0` a nivel de ejecución de Newman, duración total `3.2s`, tiempo promedio de respuesta `342ms`, sin scripts ni assertions automatizadas).

### Detalle de endpoints probados
- `POST /api/token/` -> `200 OK` (autenticación y emisión de tokens `access` y `refresh`).
- `POST /api/token/refresh/` -> `200 OK` al enviar un token `refresh` vigente en el body; `400 Bad Request` / `401 Unauthorized` al probar con token vencido o no válido.
- `GET /api/flora/especies/mis-especies/?usuario_id=2` -> `200 OK` (consulta de especies filtrada por `usuario_id`).
- `GET /api/usuarios/` -> `401 Unauthorized` sin autorización válida (control de acceso activo).
- `GET /api/flora/especies/mis-especies/` -> `401 Unauthorized` sin autorización válida.
- `DELETE /api/flora/imagenes/10/` -> `401 Unauthorized` sin autorización válida.
- `POST /api/flora/imagenes/subir/` -> `404 Not Found` en el estado actual del entorno probado.

<img width="1045" height="575" alt="newman-testing-apis" src="https://github.com/user-attachments/assets/84c1f7f8-475b-4988-9406-973d8ff19e1d" />
<img width="702" height="437" alt="newman-testing-apis-0" src="https://github.com/user-attachments/assets/ad085cdf-36ce-43a6-ad89-a21ef380538f" />

---

## 4. Observaciones y Pendientes
- Revisar en el entorno desplegado las causas de `404` en `/api/flora/imagenes/subir/` y `400` en `/api/token/refresh/` según las rutas y parámetros vigentes.
- Incorporar assertions automatizadas en Postman/Newman y casos unitarios en `tests.py` en futuras iteraciones.