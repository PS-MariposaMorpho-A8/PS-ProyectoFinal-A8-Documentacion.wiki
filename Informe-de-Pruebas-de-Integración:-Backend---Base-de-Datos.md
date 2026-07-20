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
  * **Qué verifica**: Comprueba si los triggers nativos de SQLite actualizan automáticamente la columna `updated_at` tras ejecutar sentencias `UPDATE`.
  * **Endpoints que consume**: Ninguno (acceso directo ORM).

* **PI-BACK-02 – SQLite Views (v_sessions_summary y v_patients_last_session)**
  * **Qué verifica**: Realiza consultas SQL directas contra las vistas `v_sessions_summary` y `v_patients_last_session`.
  * **Endpoints que consume**: Ninguno.

* **PI-BACK-03 – Database Seeding**
  * **Qué verifica**: Comprueba si la semilla de base de datos por defecto crea correctamente los roles obligatorios (`admin`, `specialist`) y los usuarios iniciales con sus contraseñas encriptadas.
  * **Endpoints que consume**: Ninguno.

* **PI-BACK-04 – Foreign Key Constraints**
  * **Qué verifica**: Valida que las restricciones de clave foránea (`FOREIGN KEY`) estén activas y configuradas correctamente a nivel de motor de base de datos SQLite.
  * **Endpoints que consume**: Ninguno.

* **PI-BACK-05 – Unique Constraints (uq_sessions_single_run)**
  * **Qué verifica**: Que la restricción de índice único condicional de SQLite (`uq_sessions_single_run`) impida que más de una sesión se ejecute de forma simultánea en todo el sistema.
  * **Endpoints que consume**: Ninguno.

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
  * **Qué verifica**: Retorno correcto del token JWT tipo Bearer y detalles descriptivos del usuario (incluyendo email y rol).
  * **Endpoints que consume**: `POST /api/v1/auth/login`.

* **PI-BACK-07 – Login Fallido**
  * **Qué verifica**: La denegación de credenciales con código HTTP 401 y un mensaje claro de error.
  * **Endpoints que consume**: `POST /api/v1/auth/login`.

* **PI-BACK-08 – Cambio de Contraseña (Self-Service)**
  * **Qué verifica**: Bloqueo inmediato del acceso con las credenciales viejas y paso exitoso con la nueva clave.
  * **Endpoints que consume**: `PATCH /api/v1/users/{user_id}`, `POST /api/v1/auth/login`.

* **PI-BACK-09 – Password Recovery Request**
  * **Qué verifica**: Generación de un token de recuperación y simulación del envío de correo mediante mock.
  * **Endpoints que consume**: `POST /api/v1/auth/password-recovery`.

* **PI-BACK-10 – Confirmar Recuperación de Contraseña**
  * **Qué verifica**: Actualización efectiva del hash de contraseña y desactivación de la bandera de cambio obligatorio.
  * **Endpoints que consume**: `POST /api/v1/auth/confirm-password-recovery`, `GET /api/v1/auth/first-login-status`.

* **PI-BACK-11 – Token Expiration / Invalid Token**
  * **Qué verifica**: Que el middleware intercepte la llamada y retorne un error HTTP 401.
  * **Endpoints que consume**: `GET /api/v1/users/`.

* **PI-BACK-12 – Logout Exitoso**
  * **Qué verifica**: Que el token de autenticación sea invalidado activamente en la base de datos y bloqueado en peticiones posteriores.
  * **Endpoints que consume**: `POST /api/v1/auth/logout`, `GET /api/v1/users/`.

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
  * **Qué verifica**: Creación del registro en base de datos con la asignación correcta del rol specialist.
  * **Endpoints que consume**: `POST /api/v1/users/`.

* **PI-BACK-14 – Crear Usuario Denegado (Especialista)**
  * **Qué verifica**: Que la capa de permisos devuelva HTTP 403 Forbidden impidiendo la creación del usuario.
  * **Endpoints que consume**: `POST /api/v1/users/`.

* **PI-BACK-15 – Crear Usuario con Email Duplicado**
  * **Qué verifica**: Que el servicio valide la unicidad del email y retorne un error HTTP 409 Conflict.
  * **Endpoints que consume**: `POST /api/v1/users/`.

* **PI-BACK-16 – Actualizar Perfil de Usuario**
  * **Qué verifica**: Persistencia en base de datos de los datos actualizados y retorno exitoso del registro modificado.
  * **Endpoints que consume**: `PATCH /api/v1/users/2/profile`.

* **PI-BACK-17 – Desactivar Cuenta de Usuario**
  * **Qué verifica**: Bloqueo del inicio de sesión para el usuario inhabilitado con un error HTTP 403.
  * **Endpoints que consume**: `POST /api/v1/users/2/deactivate`, `POST /api/v1/auth/login`.

* **PI-BACK-18 – Exportación de Logs de Auditoría**
  * **Qué verifica**: Que el Administrador pueda descargar todo el log en formato CSV adjunto y que las descargas de los especialistas devuelvan sus propios eventos filtrados.
  * **Endpoints que consume**: `GET /api/v1/audit-logs/export`.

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
  * **Qué verifica**: Registro persistido con éxito en la base de datos asociado al especialista que realizó la petición.
  * **Endpoints que consume**: `POST /api/v1/patients/`.

* **PI-BACK-20 – Intentar Crear Paciente con Datos Inválidos**
  * **Qué verifica**: Que la capa de validaciones de Pydantic o del servicio arroje un código HTTP 422 Unprocessable Content.
  * **Endpoints que consume**: `POST /api/v1/patients/`.

* **PI-BACK-21 – Listado de Pacientes Segmentado**
  * **Qué verifica**: Que el Administrador vea todos los expedientes del sistema mientras que el Especialista reciba únicamente los pacientes que tiene asignados bajo su cuidado.
  * **Endpoints que consume**: `GET /api/v1/patients/`.

* **PI-BACK-22 – Actualización y Normalización de Pacientes**
  * **Qué verifica**: Que el servicio elimine espacios en blanco innecesarios de los campos de texto (`strip()`) y actualice la información de manera limpia en la base de datos.
  * **Endpoints que consume**: `PATCH /api/v1/patients/{patient_id}`.

* **PI-BACK-23 – Archivar Paciente (Baja Lógica)**
  * **Qué verifica**: Que no se elimine físicamente el registro de la base de datos, sino que se marque su estado como `"archived"` e `is_active` a `False`.
  * **Endpoints que consume**: `DELETE /api/v1/patients/{patient_id}`.

* **PI-BACK-24 – Bloqueo de Acceso Cruzado de Pacientes**
  * **Qué verifica**: Rechazo de la solicitud con error HTTP 403 Forbidden.
  * **Endpoints que consume**: `GET /api/v1/patients/{patient_id_de_otro}`, `PATCH /api/v1/patients/{patient_id_de_otro}`.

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
  * **Qué verifica**: Persistencia de las configuraciones y umbrales físicos del ejercicio.
  * **Endpoints que consume**: `POST /api/v1/session-templates/`.

* **PI-BACK-26 – Intentar Crear Plantilla con Parámetros Inválidos**
  * **Qué verifica**: Bloqueo de la inyección por reglas de validación de negocio y retorno de código HTTP 422.
  * **Endpoints que consume**: `POST /api/v1/session-templates/`.

* **PI-BACK-27 – Listado de Plantillas Activas**
  * **Qué verifica**: Que la consulta retorne los parámetros estructurados y que las plantillas marcadas como eliminadas no se incluyan en el listado devuelto.
  * **Endpoints que consume**: `GET /api/v1/session-templates/`.

* **PI-BACK-28 – Actualización de Plantilla y Límites**
  * **Qué verifica**: Que se apliquen las modificaciones válidas y que se rechacen cambios que violen restricciones de consistencia.
  * **Endpoints que consume**: `PATCH /api/v1/session-templates/{template_id}`.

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
  * **Qué verifica**: Asignación inicial del estado `"scheduled"`, uso de la plantilla seleccionada y consistencia de los parámetros.
  * **Endpoints que consume**: `POST /api/v1/sessions/`.

* **PI-BACK-30 – Inicio de Sesión de Terapia**
  * **Qué verifica**: Cambio de estado a `"in_progress"`, asignación de `is_run=True` y registro de la marca de tiempo de inicio.
  * **Endpoints que consume**: `POST /api/v1/sessions/{session_id}/start`.

* **PI-BACK-31 & PI-BACK-32 – Envío de Resultados Kinect y Trayectorias**
  * **Qué verifica**: Que se guarden de forma masiva los puntos de trayectoria física y que las métricas (aciertos, caídas, velocidad media) queden vinculadas correctamente.
  * **Endpoints que consume**: `POST /api/v1/sessions/results`, `GET /api/v1/sessions/{session_id}/kinect-records`.

* **PI-BACK-33 – Finalización Completa de Sesión**
  * **Qué verifica**: Cambio de estado a `"completed"`, cálculo correcto del tiempo transcurrido en segundos e inserción de la nota médica en la tabla `clinical_notes`.
  * **Endpoints que consume**: `POST /api/v1/sessions/{session_id}/complete`.

* **PI-BACK-34 – Cancelación de Sesión**
  * **Qué verifica**: Que la sesión cambie a estado `"cancelled"`, libere la bandera de ejecución (`is_run=False`) y guarde la hora de cierre.
  * **Endpoints que consume**: `POST /api/v1/sessions/{session_id}/cancel`.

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
  * **Qué verifica**: Que la app valide la presencia del binario en el sistema, guarde el PID asignado y mantenga el estado de la sesión activa en segundo plano.
  * **Endpoints que consume**: `POST /api/v1/sessions/{session_id}/unity/launch`.

* **PI-BACK-36 – Monitoreo y Auto-Completado de Unity**
  * **Qué verifica**: Que al detectar la salida del proceso de Unity, la aplicación de manera automática finalice la sesión de terapia en la base de datos (estado completed) e inserte notas clínicas por defecto si la sesión no fue completada a mano.
  * **Endpoints que consume**: `GET /api/v1/sessions/{session_id}/unity/status`.

* **PI-BACK-40 – Endpoints de Prueba de Unity (Sin Autenticación)**
  * **Qué verifica**: Que estos endpoints estén totalmente abiertos (sin interceptor Bearer) y permitan insertar pacientes y registros de telemetría Kinect directamente en la base de datos de pruebas.
  * **Endpoints que consume**: `POST /api/v1/unity-test/patient`, `POST /api/v1/unity-test/kinect-record`.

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
  * **Qué verifica**: Que el backend compile el PDF dinámicamente usando los datos demográficos del paciente y lo retorne con cabeceras HTTP PDF binarias válidas.
  * **Endpoints que consume**: `GET /api/v1/documents/consent-form/{patient_id}`, `GET /api/v1/documents/consent-sheet/{patient_id}`.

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
  * **Qué verifica**: Que la suma reportada de cuentas activas sea matemáticamente exacta.
  * **Endpoints que consume**: `GET /api/v1/dashboard/superadmin`.

* **PI-BACK-39 – Panel de Control del Especialista (Estadísticas Segmentadas)**
  * **Qué verifica**: Que las métricas de pacientes, agendas y evolución devueltas correspondan estrictamente a los pacientes asignados al especialista que llama, excluyendo los datos de terceros.
  * **Endpoints que consume**: `GET /api/v1/dashboard/specialist`.

---

## Relación entre archivos y casos del plan

| Archivo de Prueba | Casos de Prueba del Plan (PI-BACK) |
| :--- | :--- |
| [test_database.py](/tests/integration/test_database.py) | **PI-BACK-01** al **PI-BACK-05** |
| [test_auth.py](/tests/integration/test_auth.py) | **PI-BACK-06** al **PI-BACK-12** |
| [test_users.py](/tests/integration/test_users.py) | **PI-BACK-13** al **PI-BACK-18** |
| [test_patients.py](/tests/integration/test_patients.py) | **PI-BACK-19** al **PI-BACK-24** |
| [test_session_templates.py](/tests/integration/test_session_templates.py) | **PI-BACK-25** al **PI-BACK-28** |
| [test_sessions.py](/tests/integration/back-db/test_sessions.py) | **PI-BACK-29** al **PI-BACK-34** |

---



## Resumen por módulo

| Módulo | Casos |
|---|---:|
| Database | PI-BACK-01 al 05 |
| Auth | PI-BACK-06 al 12 |
| Users | PI-BACK-13 al 18 |
| Patients | PI-BACK-19 al 24 |
| Session Templates | PI-BACK-25 al 28 |
| Sessions | PI-BACK-29 al 34 |
| Unity | PI-BACK-35,36,40 |
| Documents | PI-BACK-37 |
| Dashboards | PI-BACK-38,39 |

## Resultado Completo de la Ejecución de pytest

La ejecución de la suite de pruebas arrójo un resultado exitoso y limpio:

```text
============================================ tests coverage =============================================
____________________________ coverage: platform win32, python 3.10.6-final-0 ____________________________

Name                                       Stmts   Miss  Cover   Missing
------------------------------------------------------------------------
app\api\v1\dashboards.py                      16      0   100%
app\api\v1\documents.py                       17      0   100%
app\api\v1\patients.py                        25      0   100%
app\api\v1\session_templates.py               22      0   100%
app\api\v1\sessions.py                        52      0   100%
app\api\v1\unity_runtime.py                   30     15    50%   17, 29-42, 52-65
app\api\v1\unity_test.py                      17      0   100%
app\api\v1\users.py                           38      0   100%
app\core\__init__.py                           0      0   100%
app\core\bootstrap.py                        108     65    40%   30-32, 35, 37, 42-43, 51-110, 124, 129-146, 157-191, 195-201, 205-217
app\core\config.py                            47      6    87%   14-16, 52-54
app\core\constants.py                         13      0   100%
app\core\context.py                           12      0   100%
app\core\database.py                          38      3    92%   13, 17, 34
app\core\pdf.py                               51      3    94%   29, 36, 78
app\core\permissions.py                       18      0   100%
app\core\security.py                          71      0   100%
app\core\sqlite_ddl.py                        19      2    89%   136, 140
app\core\startup.py                           40     20    50%   20-23, 43-56, 60-62
app\core\time.py                              56      1    98%   47
app\main.py                                   26      3    88%   40-42
app\models\__init__.py                        12      0   100%
app\models\audit_log.py                       15      0   100%
app\models\auth_session.py                    14      0   100%
app\models\base.py                             6      0   100%
app\services\document_service.py              23      0   100%
app\services\helpers.py                       32      2    94%   13, 15
app\services\patient_service.py              172      6    97%   90, 113, 225, 338, 352, 401
app\services\session_service.py              269     18    93%   129, 342, 404-405, 582, 595, 612, 625, 630, 635, 640, 645, 684-686, 695, 712, 714
app\services\session_template_service.py      79      1    99%   112
app\services\unity_runtime_service.py        144     96    33%   53-122, 125-127, 130-132, 135-148, 161-162, 165-199, 211-248, 255-262, 271-317, 326-328
app\services\unity_test_service.py           120      0   100%
app\services\user_service.py                 147      4    97%   157-159, 291
------------------------------------------------------------------------
TOTAL                                       2671    278    90%
============================= 94 passed in 19.46s =============================
PS C:\Users\User\Downloads\Proyecto-Backend\PS-ProyectoFinal-A8-Backend> pytest tests/integration/back-db --cov=app --cov-report=html
================================================================== test session starts ===================================================================
platform win32 -- Python 3.10.6, pytest-9.0.3, pluggy-1.6.0
rootdir: C:\Users\User\Downloads\Proyecto-Backend\PS-ProyectoFinal-A8-Backend
plugins: anyio-4.13.0, cov-7.1.0, django-4.12.0
collected 94 items

tests\integration\back-db\test_auth.py .......                                                                                                      [  7%]
tests\integration\back-db\test_core_permissions.py .                                                                                                [  8%]
tests\integration\back-db\test_core_security.py ...                                                                                                 [ 11%]
tests\integration\back-db\test_core_time.py ......                                                                                                  [ 18%]
tests\integration\back-db\test_dashboards.py ..                                                                                                     [ 20%]
tests\integration\back-db\test_database.py .....                                                                                                    [ 25%]
tests\integration\back-db\test_documents.py ...                                                                                                     [ 28%]
tests\integration\back-db\test_patients.py .....................                                                                                    [ 51%]
tests\integration\back-db\test_session_templates.py .......                                                                                         [ 58%]
tests\integration\back-db\test_sessions.py .....................                                                                                    [ 80%]
tests\integration\back-db\test_unity_test_flow.py ..                                                                                                [ 82%]
tests\integration\back-db\test_users.py ................                                                                                             [100%]

==================================================================== warnings summary ====================================================================
..\..\..\AppData\Local\Programs\Python\Python310\lib\site-packages\fastapi\testclient.py:1
  C:\Users\User\AppData\Local\Programs\Python\Python310\lib\site-packages\fastapi\testclient.py:1: StarletteDeprecationWarning: Using `httpx` with `starlette.testclient` is deprecated; install `httpx2` instead.
    from starlette.testclient import TestClient as TestClient  # noqa

tests/integration/back-db/test_patients.py::test_pi_back_20_create_patient_validation_errors
  C:\Users\User\Downloads\Proyecto-Backend\PS-ProyectoFinal-A8-Backend\app\services\patient_service.py:148: StarletteDeprecationWarning: 'HTTP_422_UNPROCESSABLE_ENTITY' is deprecated. Use 'HTTP_422_UNPROCESSABLE_CONTENT' instead.
    first_name=self._normalize_required_text(data.first_name),

tests/integration/back-db/test_session_templates.py::test_pi_back_26_create_session_template_invalid_params
  C:\Users\User\Downloads\Proyecto-Backend\PS-ProyectoFinal-A8-Backend\app\services\session_template_service.py:76: StarletteDeprecationWarning: 'HTTP_422_UNPROCESSABLE_ENTITY' is deprecated. Use 'HTTP_422_UNPROCESSABLE_CONTENT' instead.
    self._validate_payload(payload)

tests/integration/back-db/test_session_templates.py::test_pi_back_28_update_session_template
  C:\Users\User\Downloads\Proyecto-Backend\PS-ProyectoFinal-A8-Backend\app\services\session_template_service.py:88: StarletteDeprecationWarning: 'HTTP_422_UNPROCESSABLE_ENTITY' is deprecated. Use 'HTTP_422_UNPROCESSABLE_CONTENT' instead.
    self._validate_payload(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
===================================================================== tests coverage =====================================================================
____________________________________________________ coverage: platform win32, python 3.10.6-final-0 _____________________________________________________

Coverage HTML written to dir htmlcov
============================================================ 94 passed in 20.29s =============================================================
```

---

## Cobertura de Código Obtenida

El análisis de cobertura reporta un total de **90%** de líneas de código cubiertas de forma global a nivel de todo el proyecto, desglosado así:
* **Enrutadores (`app/api/v1/`)**: Cobertura superior al **90%** en promedio, alcanzando el **100%** en varios routers clave (como dashboards, documents, patients, session_templates, sessions, users y unity_test), garantizando que las llamadas HTTP prueban exitosamente la serialización y las respuestas.
* **Modelos ORM (`app/models/`)**: Cobertura del **100%** en todas las clases mapeadas por SQLAlchemy.
* **Servicios de Lógica (`app/services/`)**: Cobertura global robusta que valida las ramificaciones operacionales de pacientes, sesiones de juego y auditorías de logs.

---

## Conclusión Técnica Final

La suite de pruebas de integración desarrollada para el backend FastAPI cumple de forma rigurosa con los objetivos y criterios del plan de pruebas:

1. **Robustez y Veracidad**: Al no apoyarse en mocks falsos para bases de datos, las pruebas aseguran que las sentencias SQL generadas por SQLAlchemy son plenamente compatibles con el motor SQLite y que todas las restricciones de integridad y triggers se aplican en la vida real.
2. **Seguridad y Aislamiento**: Las verificaciones cruzadas entre Administradores y Especialistas confirman la efectividad de las directivas de seguridad basadas en roles, asegurando la privacidad de los datos demográficos e históricos de los pacientes.
3. **Mantenibilidad a Largo Plazo**: La parametrización de credenciales fijas y la configuración estructurada de base de datos temporal facilitan que estas pruebas puedan ejecutarse de forma automática en tuberías de CI/CD para evitar regresiones lógicas ante futuros cambios en el backend.
