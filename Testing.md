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

## 3. Pruebas Funcionales y de Validación Ejecutadas
* **Persistencia de selección en edición de fichas (CP-46):** Modificación de descripción en una ficha existente con categoría *Arbusto* sin alterar el selector; al guardar y reabrir, la categoría conserva su valor sin reiniciarse. **Estado:** Pasó.
* **Validación de valores límite en Perfil (CP-49):**
  * Ingreso de `1` carácter (`"A"`) en el campo Nombre: la app bloquea el guardado y muestra error de validación.
  * Ingreso de `3` caracteres (`"Ana"`): la app acepta el cambio y confirma la actualización exitosa.
  * **Estado:** Pasó.
* **Prevención de envío duplicado en Contacto (CP-52):** Ejecución de doble toque rápido sobre el botón *Enviar* con datos válidos desde la app móvil (con evidencia de captura). *Observación:* Pendiente de corroborar en la tabla de base de datos remota (MySQL en PythonAnywhere) que se haya persistido un único registro.

---

## 4. Estado de Pendientes y Automatización
* **Casos pendientes / fuera de alcance actual:**
  * **CP-60** (subida de imagen desde galería con rol administrador): pendiente de ejecución.
  * **CP-39** (Matriz de Trazabilidad): marcada como *Falló* de forma preliminar por existir requisitos funcionales aún sin caso de prueba vinculado en la matriz.
* **Pruebas automatizadas (Postman/Newman, JUnit, Espresso):**
  * Colección de Postman disponible para validación de endpoints de API; ejecución automatizada con Newman y pruebas unitarias/UI en Android (`./gradlew test` / `./gradlew connectedAndroidTest`) documentadas para ejecución sobre el entorno configurado.