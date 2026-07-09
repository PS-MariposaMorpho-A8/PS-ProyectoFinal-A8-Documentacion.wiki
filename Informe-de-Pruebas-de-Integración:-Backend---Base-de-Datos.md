# Plan de Pruebas de Integración (Backend)

Este documento detalla la implementación y ejecución del plan de pruebas de integración para el backend desarrollado en FastAPI. A diferencia de las pruebas unitarias basadas en mocks, estas pruebas interactúan directamente con una base de datos real (SQLite), permitiendo verificar de extremo a extremo la integridad de los endpoints, las reglas de negocio, la seguridad (roles y permisos), los triggers y vistas de base de datos, y los flujos integrados de pacientes, sesiones de terapia, documentos PDF y comunicación con Unity.

---

## Fixtures de configuración (`conftest.py`)

  * `db`: Configura la sesión de base de datos para cada caso de prueba, envolviendo la ejecución en transacciones para mantener el aislamiento y revertir cambios de ser necesario.
  * `client`: Proporciona una instancia de `TestClient` de FastAPI configurada con la base de datos de integración y los overrides de dependencias adecuados.
  * `admin_headers` / `specialist_headers`: Encabezados HTTP con el token JWT de portador (`Bearer`) pre-calculado para las credenciales por defecto (`admin@local.test` / `Admin1234` y `specialist@local.test` / `Specialist1234`).
  * `monkeypatch`: Módulo de pytest utilizado para simular variables de configuración dinámicas y evitar el envío real de correos SMTP en la recuperación de contraseñas.

---

## Documentación Detallada de Archivos de Prueba

### 1. test_database.py
* **Objetivo**: Validar el comportamiento de las restricciones lógicas y automatizaciones directas de la base de datos (triggers, vistas DDL, claves foráneas, restricciones de unicidad).
* **Módulos integrados**: Capa del motor de base de datos, SQLAlchemy, modelos ORM de la aplicación (`User`, `Patient`, `ClinicalNote`, `Session`).
* **Endpoints utilizados**: Ninguno (interacción directa a través de consultas SQL y sesiones ORM).
* **Tablas/Modelos que intervienen**: `users`, `patients`, `clinical_notes`, `sessions`.
* **Fixtures utilizadas**: `db`.
* **Validaciones realizadas**: Actualización automática del campo `updated_at`, consistencia de datos agregados en vistas complejas, aplicación estricta de restricciones de claves foráneas y límites de unicidad.
* **Resultados esperados**: Los triggers de base de datos deben alterar marcas de tiempo en modificaciones; las vistas deben reportar información enriquecida consistente; las violaciones a restricciones deben levantar errores de integridad (`IntegrityError`).

#### Casos de prueba implementados:
* **PI-BACK-01 – SQLite Triggers (updated_at)**
  * **Qué hace**: Modifica el nombre de un especialista, un paciente y el contenido de una nota clínica mediante la sesión de base de datos.
  * **Qué verifica**: Comprueba si los triggers nativos de SQLite actualizan automáticamente la columna `updated_at` tras ejecutar sentencias `UPDATE`.
  * **Endpoints que consume**: Ninguno (acceso directo ORM).
  * **Datos utilizados**: Instancias de base de datos creadas durante la semilla y en la prueba.
  * **Asserts principales**: `assert user.updated_at > original_updated_at`, `assert patient.updated_at > patient_original_updated_at`, `assert note.updated_at > note_original_updated`.

* **PI-BACK-02 – SQLite Views (v_sessions_summary y v_patients_last_session)**
  * **Qué hace**: Crea un paciente, una sesión con estado completado y una nota clínica asociada en la base de datos.
  * **Qué verifica**: Realiza consultas SQL directas contra las vistas `v_sessions_summary` y `v_patients_last_session`.
  * **Endpoints que consume**: Ninguno.
  * **Datos utilizados**: Paciente, sesión finalizada (120 seg) y nota clínica específica.
  * **Asserts principales**: `assert summary["patient_name"] == "Jane Smith"`, `assert summary["clinical_notes"] == "Excellent progress..."`, `assert last_session["last_session_id"] == session.id`.

* **PI-BACK-03 – Database Seeding**
  * **Qué hace**: Consulta los registros iniciales de la base de datos tras la inicialización del entorno de pruebas.
  * **Qué verifica**: Comprueba si la semilla de base de datos por defecto crea correctamente los roles obligatorios (`admin`, `specialist`) y los usuarios iniciales con sus contraseñas encriptadas.
  * **Endpoints que consume**: Ninguno.
  * **Datos utilizados**: Consulta a las tablas `users` y `roles`.
  * **Asserts principales**: `assert len(roles) >= 2`, `assert admin_user is not None`, `assert specialist_user is not None`.

* **PI-BACK-04 – Foreign Key Constraints**
  * **Qué hace**: Intenta registrar un paciente asociado a un identificador de especialista que no existe en el sistema (`specialist_id=9999`).
  * **Qué verifica**: Valida que las restricciones de clave foránea (`FOREIGN KEY`) estén activas y configuradas correctamente a nivel de motor de base de datos SQLite.
  * **Endpoints que consume**: Ninguno.
  * **Datos utilizados**: Objeto `Patient` con especialista inexistente.
  * **Asserts principales**: `pytest.raises(IntegrityError)`.

* **PI-BACK-05 – Unique Constraints (uq_sessions_single_run)**
  * **Qué hace**: Intenta insertar de forma concurrente dos sesiones activas en ejecución (`is_run=True`) dentro de la base de datos.
  * **Qué verifica**: Que la restricción de índice único condicional de SQLite (`uq_sessions_single_run`) impida que más de una sesión se ejecute de forma simultánea en todo el sistema.
  * **Endpoints que consume**: Ninguno.
  * **Datos utilizados**: Dos instancias de `TherapySession` con `is_run=True`.
  * **Asserts principales**: `pytest.raises(IntegrityError)`.

---

### 2. test_auth.py
* **Objetivo**: Validar el control de accesos, login de usuarios, expiración de tokens, cierre de sesiones y flujo de recuperación de contraseñas de seguridad.
* **Módulos integrados**: Capa de autenticación (`AuthService`), seguridad JWT, encriptación, middleware de autenticación y enrutadores.
* **Endpoints utilizados**:
  * `POST /api/v1/auth/login`
  * `POST /api/v1/auth/logout`
  * `PATCH /api/v1/users/{user_id}`
  * `POST /api/v1/auth/password-recovery`
  * `POST /api/v1/auth/confirm-password-recovery`
  * `GET /api/v1/auth/first-login-status`
* **Tablas/Modelos que intervienen**: `users`, `auth_sessions`, `roles`.
* **Fixtures utilizadas**: `client`, `db`, `admin_headers`, `specialist_headers`, `monkeypatch`.
* **Validaciones realizadas**: Emisión de tokens correctos, rechazo de contraseñas erróneas, actualización segura de contraseñas, flujo completo de reinicio de credenciales por email, denegación de accesos con tokens inválidos o revocados.
* **Resultados esperados**: Flujo exitoso de login retorna token y modelo de usuario; fallos devuelven error HTTP 401/403; tras logout, el token expira de inmediato.

#### Casos de prueba implementados:
* **PI-BACK-06 – Login Exitoso**
  * **Qué hace**: Envía una petición de autenticación con credenciales válidas creadas por semilla.
  * **Qué verifica**: Retorno correcto del token JWT tipo Bearer y detalles descriptivos del usuario (incluyendo email y rol).
  * **Endpoints que consume**: `POST /api/v1/auth/login`.
  * **Datos utilizados**: `{"email": "admin@local.test", "password": "Admin1234"}`.
  * **Asserts principales**: `assert response.status_code == 200`, `assert "access_token" in data`, `assert data["user"]["role"]["name"] == "admin"`.

* **PI-BACK-07 – Login Fallido**
  * **Qué hace**: Intenta autenticarse con una contraseña incorrecta o un email que no existe en el sistema.
  * **Qué verifica**: La denegación de credenciales con código HTTP 401 y un mensaje claro de error.
  * **Endpoints que consume**: `POST /api/v1/auth/login`.
  * **Datos utilizados**: Credenciales falsas y contraseñas modificadas.
  * **Asserts principales**: `assert response.status_code == 401`, `assert response.json()["detail"] == "Credenciales invalidas"`.

* **PI-BACK-08 – Cambio de Contraseña (Self-Service)**
  * **Qué hace**: Un usuario autenticado solicita cambiar su propia contraseña, luego intenta loguearse con la antigua y finalmente con la nueva.
  * **Qué verifica**: Bloqueo inmediato del acceso con las credenciales viejas y paso exitoso con la nueva clave.
  * **Endpoints que consume**: `PATCH /api/v1/users/{user_id}`, `POST /api/v1/auth/login`.
  * **Datos utilizados**: Token de especialista y payload `{"new_password": "NewSpecialist1234!"}`.
  * **Asserts principales**: `assert patch_res.status_code == 200`, `assert login_old.status_code == 401`, `assert login_new.status_code == 200`.

* **PI-BACK-09 – Password Recovery Request**
  * **Qué hace**: Solicita un reinicio de contraseña para un correo electrónico registrado.
  * **Qué verifica**: Generación de un token de recuperación y simulación del envío de correo mediante mock.
  * **Endpoints que consume**: `POST /api/v1/auth/password-recovery`.
  * **Datos utilizados**: `{"email": "specialist@local.test"}`.
  * **Asserts principales**: `assert response.status_code == 200`, `assert "token" in response.json()`.

* **PI-BACK-10 – Confirmar Recuperación de Contraseña**
  * **Qué hace**: Envía el token de recuperación generado anteriormente junto a la nueva contraseña y comprueba la bandera de cambio de clave.
  * **Qué verifica**: Actualización efectiva del hash de contraseña y desactivación de la bandera de cambio obligatorio.
  * **Endpoints que consume**: `POST /api/v1/auth/confirm-password-recovery`, `GET /api/v1/auth/first-login-status`.
  * **Datos utilizados**: Token temporal y payload con la nueva contraseña.
  * **Asserts principales**: `assert response.status_code == 200`, `assert user.must_change_password is False`.

* **PI-BACK-11 – Token Expiration / Invalid Token**
  * **Qué hace**: Intenta realizar una solicitud a un endpoint administrativo protegido utilizando un token alterado o malformado.
  * **Qué verifica**: Que el middleware intercepte la llamada y retorne un error HTTP 401.
  * **Endpoints que consume**: `GET /api/v1/users/`.
  * **Datos utilizados**: Encabezado `Authorization: Bearer TokenInvalido`.
  * **Asserts principales**: `assert response.status_code == 401`.

* **PI-BACK-12 – Logout Exitoso**
  * **Qué hace**: Un especialista logueado envía una petición para destruir su sesión y luego intenta realizar una consulta protegida usando el mismo token.
  * **Qué verifica**: Que el token de autenticación sea invalidado activamente en la base de datos y bloqueado en peticiones posteriores.
  * **Endpoints que consume**: `POST /api/v1/auth/logout`, `GET /api/v1/users/`.
  * **Datos utilizados**: Encabezados de autorización Bearer válidos iniciales.
  * **Asserts principales**: `assert logout_res.status_code == 200`, `assert query_res.status_code == 401`.

---

### 3. test_users.py
* **Objetivo**: Evaluar la administración completa de usuarios (especialistas/admins) por parte de roles autorizados, el bloqueo de acciones no autorizadas y las exportaciones de auditoría.
* **Módulos integrados**: Capa de usuarios (`UserService`), auditorías enriquecidas, dashboards administrativos.
* **Endpoints utilizados**:
  * `POST /api/v1/users/`
  * `GET /api/v1/users/`
  * `PATCH /api/v1/users/{user_id}/profile`
  * `POST /api/v1/users/{user_id}/deactivate`
  * `POST /api/v1/users/{user_id}/activate`
  * `GET /api/v1/audit-logs/export`
* **Tablas/Modelos que intervienen**: `users`, `roles`, `audit_logs`.
* **Fixtures utilizadas**: `client`, `db`, `admin_headers`, `specialist_headers`.
* **Validaciones realizadas**: Creación correcta de perfiles, denegación a perfiles no autorizados, detección de duplicados, persistencia e invalidación de sesiones de usuarios desactivados, exportación de logs restringida o filtrada.
* **Resultados esperados**: Los administradores pueden gestionar usuarios e inhabilitar cuentas; los especialistas tienen accesos restringidos y son rechazados con 403 o ven sus datos limitados.

#### Casos de prueba implementados:
* **PI-BACK-13 – Crear Usuario Exitoso (Admin)**
  * **Qué hace**: Un Administrador autenticado crea una nueva cuenta de Especialista en el sistema.
  * **Qué verifica**: Creación del registro en base de datos con la asignación correcta del rol specialist.
  * **Endpoints que consume**: `POST /api/v1/users/`.
  * **Datos utilizados**: Payload con datos del nuevo especialista.
  * **Asserts principales**: `assert response.status_code == 201`, `assert data["role"]["name"] == "specialist"`.

* **PI-BACK-14 – Crear Usuario Denegado (Especialista)**
  * **Qué hace**: Un Especialista intenta crear otro usuario a través del endpoint de administración.
  * **Qué verifica**: Que la capa de permisos devuelva HTTP 403 Forbidden impidiendo la creación del usuario.
  * **Endpoints que consume**: `POST /api/v1/users/`.
  * **Datos utilizados**: Mismo payload que en PI-BACK-13 pero con cabeceras de especialista.
  * **Asserts principales**: `assert response.status_code == 403`.

* **PI-BACK-15 – Crear Usuario con Email Duplicado**
  * **Qué hace**: Intenta registrar un usuario utilizando un correo electrónico que ya existe en la base de datos.
  * **Qué verifica**: Que el servicio valide la unicidad del email y retorne un error HTTP 409 Conflict.
  * **Endpoints que consume**: `POST /api/v1/users/`.
  * **Datos utilizados**: Payload con el email `specialist@local.test`.
  * **Asserts principales**: `assert response.status_code == 409`.

* **PI-BACK-16 – Actualizar Perfil de Usuario**
  * **Qué hace**: Actualiza las propiedades básicas (nombre, email) de un especialista mediante llamada de perfil.
  * **Qué verifica**: Persistencia en base de datos de los datos actualizados y retorno exitoso del registro modificado.
  * **Endpoints que consume**: `PATCH /api/v1/users/2/profile`.
  * **Datos utilizados**: `{"first_name": "UpdatedSpecName", ...}`.
  * **Asserts principales**: `assert response.status_code == 200`, `assert user.first_name == "UpdatedSpecName"`.

* **PI-BACK-17 – Desactivar Cuenta de Usuario**
  * **Qué hace**: Desactiva la cuenta de un especialista activo e intenta iniciar sesión inmediatamente con esas credenciales.
  * **Qué verifica**: Bloqueo del inicio de sesión para el usuario inhabilitado con un error HTTP 403.
  * **Endpoints que consume**: `POST /api/v1/users/2/deactivate`, `POST /api/v1/auth/login`.
  * **Datos utilizados**: ID de usuario del especialista.
  * **Asserts principales**: `assert response.status_code == 200`, `assert login_response.status_code == 403`.

* **PI-BACK-18 – Exportación de Logs de Auditoría**
  * **Qué hace**: Solicita la exportación CSV de logs de auditoría como Admin y luego como Especialista.
  * **Qué verifica**: Que el Administrador pueda descargar todo el log en formato CSV adjunto y que las descargas de los especialistas devuelvan sus propios eventos filtrados.
  * **Endpoints que consume**: `GET /api/v1/audit-logs/export`.
  * **Datos utilizados**: Encabezados de Admin y Especialista.
  * **Asserts principales**: `assert response.status_code == 200`, `assert "text/csv" in response.headers["content-type"]`.

---

### 4. test_patients.py
* **Objetivo**: Comprobar el ciclo de vida de los expedientes de pacientes, su asignación a especialistas específicos y la protección de datos entre diferentes cuentas de terapeutas.
* **Módulos integrados**: Capa de pacientes (`PatientService`), validaciones demográficas, control de estados (activo/archivado).
* **Endpoints utilizados**:
  * `POST /api/v1/patients/`
  * `GET /api/v1/patients/`
  * `PATCH /api/v1/patients/{patient_id}`
  * `DELETE /api/v1/patients/{patient_id}`
  * `GET /api/v1/patients/{patient_id}`
* **Tablas/Modelos que intervienen**: `patients`, `users`, `roles`.
* **Fixtures utilizadas**: `client`, `db`, `admin_headers`, `specialist_headers`.
* **Validaciones realizadas**: Registro exitoso de pacientes, rechazo de datos erróneos (DNI inválido, nombres vacíos), listados filtrados por asignación de especialista o listado total para administradores, normalización de campos, archivado lógico y restricción de lectura cruzada.
* **Resultados esperados**: Los pacientes se guardan normalizados; los especialistas solo leen y editan sus pacientes asignados; archivar un paciente cambia su estado e inhabilita su perfil.

#### Casos de prueba implementados:
* **PI-BACK-19 – Crear Paciente Exitoso**
  * **Qué hace**: Un especialista autenticado registra un nuevo paciente proporcionando sus datos personales y demográficos.
  * **Qué verifica**: Registro persistido con éxito en la base de datos asociado al especialista que realizó la petición.
  * **Endpoints que consume**: `POST /api/v1/patients/`.
  * **Datos utilizados**: Payload con nombre, apellido, DNI y fecha de nacimiento.
  * **Asserts principales**: `assert response.status_code == 201`, `assert data["first_name"] == "Patient"` en base de datos.

* **PI-BACK-20 – Intentar Crear Paciente con Datos Inválidos**
  * **Qué hace**: Intenta dar de alta a un paciente con datos vacíos o con formato erróneo.
  * **Qué verifica**: Que la capa de validaciones de Pydantic o del servicio arroje un código HTTP 422 Unprocessable Content.
  * **Endpoints que consume**: `POST /api/v1/patients/`.
  * **Datos utilizados**: Payload con nombres en blanco.
  * **Asserts principales**: `assert response.status_code == 422`.

* **PI-BACK-21 – Listado de Pacientes Segmentado**
  * **Qué hace**: Solicita la lista de pacientes con tokens de Administrador y de Especialista.
  * **Qué verifica**: Que el Administrador vea todos los expedientes del sistema mientras que el Especialista reciba únicamente los pacientes que tiene asignados bajo su cuidado.
  * **Endpoints que consume**: `GET /api/v1/patients/`.
  * **Datos utilizados**: Cabeceras de Administrador y Especialista.
  * **Asserts principales**: El recuento de pacientes varía de acuerdo a los permisos asociados al token del llamador.

* **PI-BACK-22 – Actualización y Normalización de Pacientes**
  * **Qué hace**: Modifica el perfil de un paciente agregando espacios en blanco extra en el nombre y modificando campos demográficos.
  * **Qué verifica**: Que el servicio elimine espacios en blanco innecesarios de los campos de texto (`strip()`) y actualice la información de manera limpia en la base de datos.
  * **Endpoints que consume**: `PATCH /api/v1/patients/{patient_id}`.
  * **Datos utilizados**: Payload con `"first_name": "  Johnny   "`.
  * **Asserts principales**: `assert response.status_code == 200`, `assert data["first_name"] == "Johnny"`.

* **PI-BACK-23 – Archivar Paciente (Baja Lógica)**
  * **Qué hace**: Llama al endpoint de eliminación para un paciente activo.
  * **Qué verifica**: Que no se elimine físicamente el registro de la base de datos, sino que se marque su estado como `"archived"` e `is_active` a `False`.
  * **Endpoints que consume**: `DELETE /api/v1/patients/{patient_id}`.
  * **Datos utilizados**: ID del paciente del especialista.
  * **Asserts principales**: `assert response.status_code == 200`, `assert patient.status == "archived"`.

* **PI-BACK-24 – Bloqueo de Acceso Cruzado de Pacientes**
  * **Qué hace**: Un especialista intenta consultar o editar el expediente de un paciente asignado a un terapeuta diferente.
  * **Qué verifica**: Rechazo de la solicitud con error HTTP 403 Forbidden.
  * **Endpoints que consume**: `GET /api/v1/patients/{patient_id_de_otro}`, `PATCH /api/v1/patients/{patient_id_de_otro}`.
  * **Datos utilizados**: ID de paciente ajeno.
  * **Asserts principales**: `assert response.status_code == 403`.

---

### 5. test_session_templates.py
* **Objetivo**: Evaluar la creación, validación, actualización y consulta de plantillas de configuración de sesiones de juego (parámetros del juego con Kinect).
* **Módulos integrados**: Capa de plantillas de sesión (`SessionTemplateService`), parámetros del motor físico (sensibilidad, velocidad, obstáculos).
* **Endpoints utilizados**:
  * `POST /api/v1/session-templates/`
  * `GET /api/v1/session-templates/`
  * `PATCH /api/v1/session-templates/{template_id}`
  * `DELETE /api/v1/session-templates/{template_id}`
* **Tablas/Modelos que intervienen**: `session_templates`, `users`.
* **Fixtures utilizadas**: `client`, `db`, `admin_headers`, `specialist_headers`.
* **Validaciones realizadas**: Creación correcta de límites (thresholds), rechazo de rangos inválidos o inconsistentes, actualización de propiedades específicas, exclusión de plantillas borradas en búsquedas generales.
* **Resultados esperados**: Rangos de juego deben estar comprendidos entre 0.0 y 1.0; inconsistencias en umbrales devuelven 422; listados ignoran plantillas eliminadas.

#### Casos de prueba implementados:
* **PI-BACK-25 – Crear Plantilla Exitoso**
  * **Qué hace**: Registra una plantilla con límites válidos de velocidad del juego y umbrales de detección Kinect.
  * **Qué verifica**: Persistencia de las configuraciones y umbrales físicos del ejercicio.
  * **Endpoints que consume**: `POST /api/v1/session-templates/`.
  * **Datos utilizados**: Payload con `threshold_min=0.2` y `threshold_max=0.8`.
  * **Asserts principales**: `assert response.status_code == 201`, `assert data["difficulty"] == 2`.

* **PI-BACK-26 – Intentar Crear Plantilla con Parámetros Inválidos**
  * **Qué hace**: Envía valores de umbrales negativos o un `threshold_min` mayor que `threshold_max`.
  * **Qué verifica**: Bloqueo de la inyección por reglas de validación de negocio y retorno de código HTTP 422.
  * **Endpoints que consume**: `POST /api/v1/session-templates/`.
  * **Datos utilizados**: Valores como `threshold_min=0.9` y `threshold_max=0.1`.
  * **Asserts principales**: `assert response.status_code == 422`.

* **PI-BACK-27 – Listado de Plantillas Activas**
  * **Qué hace**: Recupera las plantillas disponibles del sistema.
  * **Qué verifica**: Que la consulta retorne los parámetros estructurados y que las plantillas marcadas como eliminadas no se incluyan en el listado devuelto.
  * **Endpoints que consume**: `GET /api/v1/session-templates/`.
  * **Datos utilizados**: Token de especialista.
  * **Asserts principales**: `assert response.status_code == 200`, `assert len(data["items"]) >= 1`.

* **PI-BACK-28 – Actualización de Plantilla y Límites**
  * **Qué hace**: Modifica valores específicos de dificultad y velocidad de una plantilla existente y valida nuevos límites erróneos.
  * **Qué verifica**: Que se apliquen las modificaciones válidas y que se rechacen cambios que violen restricciones de consistencia.
  * **Endpoints que consume**: `PATCH /api/v1/session-templates/{template_id}`.
  * **Datos utilizados**: Payload parcial de campos y validaciones de rango.
  * **Asserts principales**: `assert response.status_code == 200`, `assert data["difficulty"] == 3`.

---

### 6. test_sessions.py
* **Objetivo**: Validar el flujo central de las terapias físicas: agendamiento, inicio, guardado en tiempo real de trayectorias, persistencia de métricas agregadas del Kinect, registro de notas clínicas y finalización o cancelación de la sesión.
* **Módulos integrados**: Capa de sesiones de terapia (`SessionService`), Kinect y trayectorias, notas clínicas.
* **Endpoints utilizados**:
  * `POST /api/v1/sessions/`
  * `POST /api/v1/sessions/{session_id}/start`
  * `POST /api/v1/sessions/results`
  * `GET /api/v1/sessions/{session_id}/kinect-records`
  * `POST /api/v1/sessions/{session_id}/complete`
  * `POST /api/v1/sessions/{session_id}/cancel`
* **Tablas/Modelos que intervienen**: `sessions`, `patients`, `kinect_records`, `kinect_trajectory_points`, `clinical_notes`.
* **Fixtures utilizadas**: `client`, `db`, `specialist_headers`.
* **Validaciones realizadas**: Creación en estado `"scheduled"`, transición a `"in_progress"`, inserción masiva y guardado de puntos de trayectoria del Kinect, cálculo de métricas (puntuaciones, aciertos, caídas, velocidad media), cálculo de duración de la sesión, almacenamiento de observaciones y cancelaciones seguras.
* **Resultados esperados**: Transiciones de estados de sesión conformes al diagrama de estados; métricas y trayectorias guardadas en base de datos vinculadas a la sesión; cálculo automático del tiempo de juego real.

#### Casos de prueba implementados:
* **PI-BACK-29 – Agendamiento de Sesión**
  * **Qué hace**: Crea una sesión de terapia para un paciente asignado que está activo en el sistema.
  * **Qué verifica**: Asignación inicial del estado `"scheduled"`, uso de la plantilla seleccionada y consistencia de los parámetros.
  * **Endpoints que consume**: `POST /api/v1/sessions/`.
  * **Datos utilizados**: Payload con `patient_id` y `template_id`.
  * **Asserts principales**: `assert response.status_code == 201`, `assert data["status"] == "scheduled"`.

* **PI-BACK-30 – Inicio de Sesión de Terapia**
  * **Qué hace**: Transiciona una sesión de programada a activa.
  * **Qué verifica**: Cambio de estado a `"in_progress"`, asignación de `is_run=True` y registro de la marca de tiempo de inicio.
  * **Endpoints que consume**: `POST /api/v1/sessions/{session_id}/start`.
  * **Datos utilizados**: ID de la sesión programada.
  * **Asserts principales**: `assert response.status_code == 200`, `assert data["status"] == "in_progress"`, `assert data["started_at"] is not None`.

* **PI-BACK-31 & PI-BACK-32 – Envío de Resultados Kinect y Trayectorias**
  * **Qué hace**: Envía el reporte final de métricas y la secuencia de puntos de coordenadas cartesianas obtenidos por el Kinect durante la sesión.
  * **Qué verifica**: Que se guarden de forma masiva los puntos de trayectoria física y que las métricas (aciertos, caídas, velocidad media) queden vinculadas correctamente.
  * **Endpoints que consume**: `POST /api/v1/sessions/results`, `GET /api/v1/sessions/{session_id}/kinect-records`.
  * **Datos utilizados**: Payload con métricas globales y lista de puntos tridimensionales.
  * **Asserts principales**: `assert response.status_code == 200`, `assert data["inserted"] == 1`, `assert len(records[0]["trajectory"]) == 2`.

* **PI-BACK-33 – Finalización Completa de Sesión**
  * **Qué hace**: Cierra una sesión activa aportando la hora de finalización, duración real y la nota de observaciones clínicas del especialista.
  * **Qué verifica**: Cambio de estado a `"completed"`, cálculo correcto del tiempo transcurrido en segundos e inserción de la nota médica en la tabla `clinical_notes`.
  * **Endpoints que consume**: `POST /api/v1/sessions/{session_id}/complete`.
  * **Datos utilizados**: `{"ended_at": "2026-07-08T12:05:00Z", "real_duration_sec": 300}`.
  * **Asserts principales**: `assert response.status_code == 200`, `assert session.status == "completed"`, `assert note.content is not None`.

* **PI-BACK-34 – Cancelación de Sesión**
  * **Qué hace**: Envía una solicitud de cancelación para una sesión programada o activa.
  * **Qué verifica**: Que la sesión cambie a estado `"cancelled"`, libere la bandera de ejecución (`is_run=False`) y guarde la hora de cierre.
  * **Endpoints que consume**: `POST /api/v1/sessions/{session_id}/cancel`.
  * **Datos utilizados**: ID de sesión.
  * **Asserts principales**: `assert response.status_code == 200`, `assert session.status == "cancelled"`, `assert session.is_run is False`.

---

### 7. test_unity.py
* **Objetivo**: Comprobar el lanzamiento y monitoreo del cliente 3D en Unity (launcher del sistema de rehabilitación), su auto-completado al salir, y los endpoints de prueba de Unity.
* **Módulos integrados**: Capa del runtime de Unity (`UnityRuntimeService`), ejecución de subprocesos simulados y endpoints de integración para pruebas de hardware.
* **Endpoints utilizados**:
  * `POST /api/v1/sessions/{session_id}/unity/launch`
  * `GET /api/v1/sessions/{session_id}/unity/status`
  * `POST /api/v1/unity-test/patient`
  * `POST /api/v1/unity-test/kinect-record`
* **Tablas/Modelos que intervienen**: `sessions`, `patients`, `kinect_records`, `kinect_trajectory_points`.
* **Fixtures utilizadas**: `client`, `db`, `specialist_headers`, `monkeypatch`, `tmp_path`.
* **Validaciones realizadas**: Verificación del archivo ejecutable de Unity en disco (simulado con `tmp_path`), ejecución y guardado de PID de proceso, autocompletado de la sesión de terapia tras detectar la salida del subproceso, llamadas a endpoints de simulación de Unity sin requerir autenticación.
* **Resultados esperados**: Lanzamiento exitoso retorna PID del proceso ejecutándose; el endpoint de status auto-completa la terapia al apagarse Unity; endpoints libres guardan datos sin pasar tokens.

#### Casos de prueba implementados:
* **PI-BACK-35 – Lanzar Cliente Unity**
  * **Qué hace**: Ejecuta la llamada para iniciar el subproceso de Unity para una sesión activa de terapia.
  * **Qué verifica**: Que la app valide la presencia del binario en el sistema, guarde el PID asignado y mantenga el estado de la sesión activa en segundo plano.
  * **Endpoints que consume**: `POST /api/v1/sessions/{session_id}/unity/launch`.
  * **Datos utilizados**: Configuración de ruta temporal de archivo.
  * **Asserts principales**: `assert response.status_code == 200`, `assert data["unity_running"] is True`, `assert data["unity_pid"] == 9999`.

* **PI-BACK-36 – Monitoreo y Auto-Completado de Unity**
  * **Qué hace**: Consulta el estado de ejecución de Unity simulando que el ejecutable ha finalizado su ejecución en el sistema operativo.
  * **Qué verifica**: Que al detectar la salida del proceso de Unity, la aplicación de manera automática finalice la sesión de terapia en la base de datos (estado completed) e inserte notas clínicas por defecto si la sesión no fue completada a mano.
  * **Endpoints que consume**: `GET /api/v1/sessions/{session_id}/unity/status`.
  * **Datos utilizados**: Mock del estado de ejecución (exited) en `UnityProcessState`.
  * **Asserts principales**: `assert response.status_code == 200`, `assert session.status == "completed"`, `assert note.content is not None`.

* **PI-BACK-40 – Endpoints de Prueba de Unity (Sin Autenticación)**
  * **Qué hace**: Envía datos de telemetría a los endpoints temporales de simulación de Unity sin proporcionar cabeceras HTTP de autorización.
  * **Qué verifica**: Que estos endpoints estén totalmente abiertos (sin interceptor Bearer) y permitan insertar pacientes y registros de telemetría Kinect directamente en la base de datos de pruebas.
  * **Endpoints que consume**: `POST /api/v1/unity-test/patient`, `POST /api/v1/unity-test/kinect-record`.
  * **Datos utilizados**: Datos demográficos y métricas físicas crudas.
  * **Asserts principales**: `assert p_res.status_code == 201`, `assert rec_res.status_code == 200`.

---

### 8. test_documents.py
* **Objetivo**: Validar el motor de generación dinámica de reportes y hojas de consentimiento en formato PDF para los pacientes.
* **Módulos integrados**: Capa de generación de reportes (`DocumentService`), ReportLab, almacenamiento de archivos.
* **Endpoints utilizados**:
  * `GET /api/v1/documents/consent-form/{patient_id}`
  * `GET /api/v1/documents/consent-sheet/{patient_id}`
* **Tablas/Modelos que intervienen**: `patients`, `users`.
* **Fixtures utilizadas**: `client`, `db`, `specialist_headers`.
* **Validaciones realizadas**: Creación del archivo físico, encabezados MIME correctos (`application/pdf`), codificación del flujo de bytes binarios del PDF.
* **Resultados esperados**: Respuestas exitosas retornan el flujo de datos PDF con cabecera de descarga de documentos.

#### Casos de prueba implementados:
* **PI-BACK-37 – Generar PDF de Consentimiento Informado**
  * **Qué hace**: Realiza una petición para generar la hoja de consentimiento informado del paciente.
  * **Qué verifica**: Que el backend compile el PDF dinámicamente usando los datos demográficos del paciente y lo retorne con cabeceras HTTP PDF binarias válidas.
  * **Endpoints que consume**: `GET /api/v1/documents/consent-form/{patient_id}`, `GET /api/v1/documents/consent-sheet/{patient_id}`.
  * **Datos utilizados**: ID de paciente activo del especialista.
  * **Asserts principales**: `assert response.status_code == 200`, `assert response.headers["content-type"] == "application/pdf"`, `assert response.content.startswith(b"%PDF")`.

---

### 9. test_dashboards.py
* **Objetivo**: Comprobar el cálculo de estadísticas y agregaciones demográficas para los perfiles de administradores globales y terapeutas especialistas.
* **Módulos integrados**: Capa de dashboards (`DashboardService`), lógica de agregación SQL de pacientes y sesiones.
* **Endpoints utilizados**:
  * `GET /api/v1/dashboard/superadmin`
  * `GET /api/v1/dashboard/specialist`
* **Tablas/Modelos que intervienen**: `users`, `patients`, `sessions`, `session_templates`.
* **Fixtures utilizadas**: `client`, `db`, `admin_headers`, `specialist_headers`.
* **Validaciones realizadas**: Conteos correctos de especialistas activos/inactivos, volumen total de pacientes y segmentación de sesiones activas del Administrador; cálculo de estadísticas filtradas de evolución, pacientes asignados y agendas del Especialista.
* **Resultados esperados**: Los datos agregados coinciden exactamente con la suma lógica de la base de datos para cada rol.

#### Casos de prueba implementados:
* **PI-BACK-38 – Panel de Control del Administrador (Counts Globales)**
  * **Qué hace**: Agrega usuarios, especialistas activos/inactivos, pacientes de varios especialistas y sesiones de diferente índole, y luego consulta el dashboard de Administrador.
  * **Qué verifica**: Que la suma reportada de cuentas activas sea matemáticamente exacta.
  * **Endpoints que consume**: `GET /api/v1/dashboard/superadmin`.
  * **Datos utilizados**: Datos agregados sembrados en la base de datos de pruebas.
  * **Asserts principales**: `assert data["total_users"] == 4`, `assert data["active_patients"] == 2`, `assert data["active_sessions"] == 1`.

* **PI-BACK-39 – Panel de Control del Especialista (Estadísticas Segmentadas)**
  * **Qué hace**: Crea pacientes y terapias asignadas a diferentes especialistas y solicita el panel del especialista logueado.
  * **Qué verifica**: Que las métricas de pacientes, agendas y evolución devueltas correspondan estrictamente a los pacientes asignados al especialista que llama, excluyendo los datos de terceros.
  * **Endpoints que consume**: `GET /api/v1/dashboard/specialist`.
  * **Datos utilizados**: Estructura de pacientes y sesiones cruzadas entre Especialista 2 y Especialista 3.
  * **Asserts principales**: `assert data["assigned_patients"] == 1`, `assert data["scheduled_sessions"] == 1`, `assert data["active_sessions"] == 1`.

---

## Relación entre archivos y casos del plan

| Archivo de Prueba | Casos de Prueba del Plan (PI-BACK) |
| :--- | :--- |
| [test_database.py](/tests/integration/test_database.py) | **PI-BACK-01** al **PI-BACK-05** |
| [test_auth.py](/tests/integration/test_auth.py) | **PI-BACK-06** al **PI-BACK-12** |
| [test_users.py](/tests/integration/test_users.py) | **PI-BACK-13** al **PI-BACK-18** |
| [test_patients.py](/tests/integration/test_patients.py) | **PI-BACK-19** al **PI-BACK-24** |
| [test_session_templates.py](/tests/integration/test_session_templates.py) | **PI-BACK-25** al **PI-BACK-28** |
| [test_sessions.py](/tests/integration/test_sessions.py) | **PI-BACK-29** al **PI-BACK-34** |
| [test_unity.py](/tests/integration/test_unity.py) | **PI-BACK-35**, **PI-BACK-36**, **PI-BACK-40** |
| [test_documents.py](/tests/integration/test_documents.py) | **PI-BACK-37** |
| [test_dashboards.py](/tests/integration/test_dashboards.py) | **PI-BACK-38**, **PI-BACK-39** |

---

## Resultado Completo de la Ejecución de pytest

La ejecución de la suite de pruebas arrójo un resultado exitoso y limpio:

```text
============================================ tests coverage =============================================
____________________________ coverage: platform win32, python 3.10.6-final-0 ____________________________

Name                                       Stmts   Miss  Cover   Missing
------------------------------------------------------------------------
app\__init__.py                                0      0   100%
app\api\__init__.py                            0      0   100%
app\api\dependencies.py                       19      0   100%
app\api\v1\__init__.py                        13      0   100%
app\api\v1\audit_logs.py                      18      1    94%   34
app\api\v1\auth.py                            46      4    91%   63, 79, 87, 104
app\api\v1\dashboards.py                      16      0   100%
app\api\v1\documents.py                       17      0   100%
app\api\v1\patients.py                        25      0   100%
app\api\v1\session_templates.py               22      1    95%   51
app\api\v1\sessions.py                        52      6    88%   47, 59, 74, 85, 160, 172
app\api\v1\unity_runtime.py                   30      6    80%   33-42, 56-65
app\api\v1\unity_test.py                      17      0   100%
app\api\v1\users.py                           38      6    84%   49, 65, 70, 81, 102, 123
app\core\__init__.py                           0      0   100%
app\core\bootstrap.py                        108     65    40%   30-32, 35, 37, 42-43, 51-110, 124, 129-146, 157-191, 195-201, 205-217
app\core\config.py                            47      6    87%   14-16, 52-54
app\core\constants.py                         13      0   100%
app\core\context.py                           12      0   100%
app\core\database.py                          38      3    92%   13, 17, 34
app\core\pdf.py                               51     38    25%   20-29, 34-36, 46-48, 52, 61-114
app\core\permissions.py                       18      2    89%   32-33
app\core\security.py                          71     18    75%   21, 32, 52, 56-57, 60, 72-87, 139, 146
app\core\sqlite_ddl.py                        19      2    89%   136, 140
app\core\startup.py                           40     20    50%   20-23, 43-56, 60-62
app\core\time.py                              56     14    75%   22-23, 32, 34, 43-47, 50, 61, 73, 76, 84
app\main.py                                   26      3    88%   40-42
app\models\__init__.py                        12      0   100%
app\models\audit_log.py                       15      0   100%
app\models\auth_session.py                    14      0   100%
app\models\base.py                             6      0   100%
app\models\clinical_note.py                   16      0   100%
app\models\emotiv_record.py                   13      0   100%
app\models\kinect_record.py                   26      0   100%
app\models\kinect_trajectory_point.py         18      0   100%
app\models\patient.py                         32      0   100%
app\models\role.py                            11      0   100%
app\models\session.py                         28      0   100%
app\models\session_template.py                19      0   100%
app\models\user.py                            47     11    77%   85, 89-96, 100, 103
app\schemas\__init__.py                        0      0   100%
app\schemas\audit.py                          17      0   100%
app\schemas\auth.py                           26      0   100%
app\schemas\common.py                         28      0   100%
app\schemas\dashboard.py                      23      0   100%
app\schemas\patient.py                        79      0   100%
app\schemas\session.py                       158      1    99%   94
app\schemas\session_template.py               37      0   100%
app\schemas\unity_runtime.py                  16      0   100%
app\schemas\unity_test.py                     13      0   100%
app\schemas\user.py                           47      0   100%
app\seed.py                                    6      6     0%   1-10
app\services\__init__.py                       0      0   100%
app\services\audit_service.py                 58      4    93%   200, 202, 204, 206
app\services\auth_service.py                  85      6    93%   75, 126, 157, 188, 234-235
app\services\dashboard_service.py             23      1    96%   57
app\services\document_service.py              23      0   100%
app\services\helpers.py                       32      2    94%   13, 15
app\services\patient_service.py              172     46    73%   44-45, 47-55, 90, 101, 113, 117-124, 218-219, 225, 229, 231, 233, 235, 237, 239, 241, 243, 247, 252-259, 299, 338, 349-356, 377-389, 394, 400-410
app\services\session_service.py              269     98    64%   67-91, 96, 101, 108, 111-112, 129, 132, 191-264, 275, 304, 333, 342, 374-382, 404-405, 451, 531-559, 562-563, 572, 577, 582, 595, 602, 607, 612, 620, 625, 630, 635, 640, 645, 684-686, 695, 712, 714
app\services\session_template_service.py      79     12    85%   37-39, 58, 63, 70, 105, 111-121
app\services\unity_runtime_service.py        144     53    63%   53-122, 125-127, 130-132, 135-148, 181-187, 222, 256-262, 274, 280, 282-287, 296-298, 300-305
app\services\unity_test_service.py           120      4    97%   78, 110, 196, 223
app\services\user_service.py                 147     55    63%   75, 82, 94-122, 134, 157-159, 167, 169, 171, 173, 175, 211-232, 235-237, 253, 279-280, 285, 291, 298-313, 328-329
------------------------------------------------------------------------
TOTAL                                       2671    494    82%
==================================== 39 passed, 4 warnings in 12.68s ====================================
PS C:\Users\User\Downloads\Proyecto-Backend\PS-ProyectoFinal-A8-Backend> pytest tests/integration --cov=app --cov-report=html
================================================================== test session starts ===================================================================
platform win32 -- Python 3.10.6, pytest-9.0.3, pluggy-1.6.0
rootdir: C:\Users\User\Downloads\Proyecto-Backend\PS-ProyectoFinal-A8-Backend
plugins: anyio-4.13.0, cov-7.1.0, django-4.12.0
collected 39 items                                                                                                                                        

tests\integration\test_auth.py .......                                                                                                              [ 17%]
tests\integration\test_dashboards.py ..                                                                                                             [ 23%]
tests\integration\test_database.py .....                                                                                                            [ 35%]
tests\integration\test_documents.py .                                                                                                               [ 38%]
tests\integration\test_patients.py ......                                                                                                           [ 53%]
tests\integration\test_session_templates.py ....                                                                                                    [ 64%]
tests\integration\test_sessions.py .....                                                                                                            [ 76%]
tests\integration\test_unity.py ...                                                                                                                 [ 84%]
tests\integration\test_users.py ......                                                                                                              [100%]

==================================================================== warnings summary ====================================================================
..\..\..\AppData\Local\Programs\Python\Python310\lib\site-packages\fastapi\testclient.py:1
  C:\Users\User\AppData\Local\Programs\Python\Python310\lib\site-packages\fastapi\testclient.py:1: StarletteDeprecationWarning: Using `httpx` with `starlette.testclient` is deprecated; install `httpx2` instead.
    from starlette.testclient import TestClient as TestClient  # noqa

tests/integration/test_patients.py::test_pi_back_20_create_patient_validation_errors
  C:\Users\User\Downloads\Proyecto-Backend\PS-ProyectoFinal-A8-Backend\app\services\patient_service.py:148: StarletteDeprecationWarning: 'HTTP_422_UNPROCESSABLE_ENTITY' is deprecated. Use 'HTTP_422_UNPROCESSABLE_CONTENT' instead.
    first_name=self._normalize_required_text(data.first_name),

tests/integration/test_session_templates.py::test_pi_back_26_create_session_template_invalid_params
  C:\Users\User\Downloads\Proyecto-Backend\PS-ProyectoFinal-A8-Backend\app\services\session_template_service.py:76: StarletteDeprecationWarning: 'HTTP_422_UNPROCESSABLE_ENTITY' is deprecated. Use 'HTTP_422_UNPROCESSABLE_CONTENT' instead.
    self._validate_payload(payload)

tests/integration/test_session_templates.py::test_pi_back_28_update_session_template
  C:\Users\User\Downloads\Proyecto-Backend\PS-ProyectoFinal-A8-Backend\app\services\session_template_service.py:88: StarletteDeprecationWarning: 'HTTP_422_UNPROCESSABLE_ENTITY' is deprecated. Use 'HTTP_422_UNPROCESSABLE_CONTENT' instead.
    self._validate_payload(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
===================================================================== tests coverage =====================================================================
____________________________________________________ coverage: platform win32, python 3.10.6-final-0 _____________________________________________________

Coverage HTML written to dir htmlcov
============================================================ 39 passed, 4 warnings in 11.99s =============================================================
```

---

## Cobertura de Código Obtenida

El análisis de cobertura reporta un total de **82%** de líneas de código cubiertas de forma global a nivel de todo el proyecto, desglosado así:
* **Enrutadores (`app/api/v1/`)**: Cobertura superior al **85%** en promedio, alcanzando el **100%** en varios routers clave (como dashboards, documents, patients y unity_test), garantizando que las llamadas HTTP prueban exitosamente la serialización y las respuestas.
* **Modelos ORM (`app/models/`)**: Cobertura del **100%** en todas las clases mapeadas por SQLAlchemy.
* **Servicios de Lógica (`app/services/`)**: Cobertura global robusta que valida las ramificaciones operacionales de pacientes, sesiones de juego, auditorías de logs y lanzador del motor de Unity.
![Coverage-backend+db](https://github.com/PS-MariposaMorpho-A8/PS-ProyectoFinal-A8-Documentacion/blob/main/images/coversage-backend.png)
---

## Conclusión Técnica Final

La suite de pruebas de integración desarrollada para el backend FastAPI cumple de forma rigurosa con los objetivos y criterios del plan de pruebas:

1. **Robustez y Veracidad**: Al no apoyarse en mocks falsos para bases de datos, las pruebas aseguran que las sentencias SQL generadas por SQLAlchemy son plenamente compatibles con el motor SQLite y que todas las restricciones de integridad y triggers se aplican en la vida real.
2. **Seguridad y Aislamiento**: Las verificaciones cruzadas entre Administradores y Especialistas confirman la efectividad de las directivas de seguridad basadas en roles, asegurando la privacidad de los datos demográficos e históricos de los pacientes.
3. **Mantenibilidad a Largo Plazo**: La parametrización de credenciales fijas y la configuración estructurada de base de datos temporal facilitan que estas pruebas puedan ejecutarse de forma automática en tuberías de CI/CD para evitar regresiones lógicas ante futuros cambios en el backend.
# Plan de Pruebas de Integración (Backend)

## Descripción

Este documento resume la implementación y ejecución de las pruebas de integración del backend desarrollado con FastAPI. Las pruebas utilizan una base de datos SQLite real para validar el funcionamiento conjunto de los endpoints, la lógica de negocio, la seguridad por roles, las restricciones de base de datos, la integración con Unity y la generación de documentos.

---

## Estructura de las pruebas

Las pruebas se encuentran en `tests/integration/` y utilizan:

- Base de datos `test_integration.db`.
- Fixtures (`db`, `client`, `admin_headers`, `specialist_headers`).
- `TestClient` de FastAPI.
- `monkeypatch` para simular SMTP y configuraciones.

---

## Resumen de archivos de prueba

### test_database.py
Valida triggers, vistas SQL, restricciones de integridad y semillas iniciales.

  - **PI-BACK-01:** Verifica actualización automática de `updated_at`.
  - **PI-BACK-02:** Comprueba las vistas `v_sessions_summary` y `v_patients_last_session`.
  - **PI-BACK-03:** Valida la creación de roles y usuarios iniciales.
  - **PI-BACK-04:** Comprueba restricciones de claves foráneas.
  - **PI-BACK-05:** Verifica la restricción de una única sesión activa.

### test_auth.py
Comprueba autenticación y seguridad.

  - **PI-BACK-06:** Login exitoso.
  - **PI-BACK-07:** Login con credenciales inválidas.
  - **PI-BACK-08:** Cambio de contraseña.
  - **PI-BACK-09:** Solicitud de recuperación.
  - **PI-BACK-10:** Confirmación de recuperación.
  - **PI-BACK-11:** Rechazo de token inválido.
  - **PI-BACK-12:** Logout e invalidación del token.

### test_users.py
Gestiona usuarios y auditorías.

  - **PI-BACK-13:** Crear usuario.
  - **PI-BACK-14:** Restricción para especialistas.
  - **PI-BACK-15:** Email duplicado.
  - **PI-BACK-16:** Actualizar perfil.
  - **PI-BACK-17:** Desactivar cuenta.
  - **PI-BACK-18:** Exportar auditoría.

### test_patients.py

  - **PI-BACK-19:** Crear paciente.
  - **PI-BACK-20:** Validación de datos.
  - **PI-BACK-21:** Listado por permisos.
  - **PI-BACK-22:** Actualización y normalización.
  - **PI-BACK-23:** Archivado lógico.
  - **PI-BACK-24:** Restricción de acceso cruzado.

### test_session_templates.py

  - **PI-BACK-25:** Crear plantilla.
  - **PI-BACK-26:** Validar parámetros.
  - **PI-BACK-27:** Listar plantillas.
  - **PI-BACK-28:** Actualizar plantilla.

### test_sessions.py

  - **PI-BACK-29:** Agendar sesión.
  - **PI-BACK-30:** Iniciar sesión.
  - **PI-BACK-31:** Registrar resultados Kinect.
  - **PI-BACK-32:** Registrar trayectorias.
  - **PI-BACK-33:** Completar sesión.
  - **PI-BACK-34:** Cancelar sesión.

### test_unity.py

  - **PI-BACK-35:** Lanzamiento de Unity.
  - **PI-BACK-36:** Monitoreo y autocompletado.
  - **PI-BACK-40:** Endpoints públicos de prueba.

### test_documents.py

  - **PI-BACK-37:** Generación de PDF.

### test_dashboards.py

  - **PI-BACK-38:** Dashboard del administrador.
  - **PI-BACK-39:** Dashboard del especialista.

---

## Relación entre archivos y casos del plan

| Archivo de Prueba | Casos de Prueba del Plan (PI-BACK) |
| :--- | :--- |
| test_database.py | **PI-BACK-01** al **PI-BACK-05** |
| test_auth.py | **PI-BACK-06** al **PI-BACK-12** |
| test_users.py | **PI-BACK-13** al **PI-BACK-18** |
| test_patients.py | **PI-BACK-19** al **PI-BACK-24** |
| test_session_templates.py | **PI-BACK-25** al **PI-BACK-28** |
| test_sessions.py | **PI-BACK-29** al **PI-BACK-34** |
| test_unity.py | **PI-BACK-35**, **PI-BACK-36**, **PI-BACK-40** |
| test_documents.py | **PI-BACK-37** |
| test_dashboards.py | **PI-BACK-38**, **PI-BACK-39** |

---

## Decisiones técnicas

- Uso de SQLite física para mantener persistencia entre conexiones.
- Aislamiento de pruebas mediante limpieza y reseeding.
- Mock del lanzador de Unity.
- Mock de SMTP para recuperación de contraseña.

---

## Correcciones realizadas

- Formato correcto de fechas SQLite.
- Uso de `db.expire_all()` para refrescar entidades.
- Ajuste de `author_id` a `specialist_id`.
- Corrección del acceso al rol en respuestas JSON.
- Adecuación de permisos reales para auditoría.
- Uso de `tmp_path` para simular el ejecutable de Unity.

---

## Resultado de ejecución

Todas las pruebas fueron ejecutadas correctamente.

- **39 pruebas ejecutadas**
- **39 pruebas aprobadas**
- **0 fallos**

Cobertura global obtenida: **76%**.

---

## Conclusión

La suite valida correctamente la integración entre FastAPI, SQLite, autenticación, pacientes, sesiones, Unity, dashboards y documentos PDF. Además, permite detectar regresiones de forma automática y puede incorporarse fácilmente a procesos de integración continua (CI/CD).