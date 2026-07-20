# Plan de Pruebas de Integración (Backend)

Este documento detalla la implementación y ejecución del plan de pruebas de integración para el backend desarrollado en FastAPI. A diferencia de las pruebas unitarias basadas en mocks, estas pruebas interactúan directamente con una base de datos real (SQLite), permitiendo verificar de extremo a extremo la integridad de los endpoints, las reglas de negocio, la seguridad (roles y permisos), los triggers y vistas de base de datos, y los flujos integrados de pacientes, sesiones de terapia, documentos PDF y comunicación con Unity.

---

## Fixtures de configuración (`conftest.py`)

  * `db`: Configura la sesión de base de datos para cada caso de prueba, envolviendo la ejecución en transacciones para mantener el aislamiento y revertir cambios de ser necesario.
  * `client`: Proporciona una instancia de `TestClient` de FastAPI configurada con la base de datos de integración y los overrides de dependencias adecuados.
  * `admin_headers` / `specialist_headers`: Encabezados HTTP con el token JWT de portador (`Bearer`) pre-calculado para las credenciales por defecto (`admin@local.test` / `Admin1234` y `specialist@local.test` / `Specialist1234`).
  * `monkeypatch`: Módulo de pytest utilizado para simular variables de configuración dinámicas y evitar el envío real de correos SMTP en la recuperación de contraseñas.

---


## Resumen de módulos

| Módulo | Casos |
|---|---:|
| Base de datos | 5 |
| Autenticación | 7 |
| Usuarios | 6 |
| Pacientes | 6 |
| Sesiones | 6 |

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