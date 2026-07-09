# Plan de Pruebas de Integración (Backend)

Resumen de las pruebas de integración implementadas.

## test_database.py

**PI-BACK-01**
Verifica la actualización automática del campo `updated_at` mediante los triggers de SQLite tras modificar registros. Se valida que la marca de tiempo cambie correctamente.

**PI-BACK-02**
Comprueba las vistas `v_sessions_summary` y `v_patients_last_session` consultando información consolidada. Se valida la consistencia de los datos retornados.

**PI-BACK-03**
Verifica la carga inicial de la base de datos y la creación de roles y usuarios por defecto. Se valida la existencia de administrador y especialista.

**PI-BACK-04**
Comprueba las restricciones de claves foráneas al registrar referencias inexistentes. Se valida que SQLite genere un error de integridad.

**PI-BACK-05**
Verifica la restricción que impide más de una sesión activa simultáneamente. Se valida el rechazo mediante `IntegrityError`.

## test_auth.py

**PI-BACK-06**
Verifica que un usuario con credenciales válidas pueda autenticarse mediante `POST /api/v1/auth/login`, obteniendo un token JWT y la información del usuario. Se valida el código 200, el token y el rol asignado.

**PI-BACK-07**
Comprueba que credenciales inválidas sean rechazadas por `POST /api/v1/auth/login`. Se valida la respuesta 401 y el mensaje de error.

**PI-BACK-08**
Verifica el cambio de contraseña mediante `PATCH /api/v1/users/{user_id}` y un nuevo inicio de sesión. Se valida que la contraseña anterior deje de funcionar.

**PI-BACK-09**
Comprueba la solicitud de recuperación de contraseña mediante `POST /api/v1/auth/password-recovery`. Se valida la generación del token.

**PI-BACK-10**
Verifica la confirmación de recuperación mediante `POST /api/v1/auth/confirm-password-recovery`. Se valida la actualización de la contraseña.

**PI-BACK-11**
Comprueba que un token inválido sea rechazado al acceder a recursos protegidos. Se valida HTTP 401.

**PI-BACK-12**
Verifica el cierre de sesión mediante `POST /api/v1/auth/logout`. Se comprueba que el token quede invalidado.

## test_users.py

**PI-BACK-13**
Verifica la creación de usuarios por un administrador. Se valida HTTP 201 y el rol asignado.

**PI-BACK-14**
Comprueba que un especialista no pueda crear usuarios. Se valida HTTP 403.

**PI-BACK-15**
Verifica que no se permitan correos duplicados. Se valida HTTP 409.

**PI-BACK-16**
Comprueba la actualización del perfil de usuario. Se valida la persistencia de los cambios.

**PI-BACK-17**
Verifica la desactivación de una cuenta y el bloqueo del acceso posterior.

**PI-BACK-18**
Comprueba la exportación de auditoría y los permisos según el rol.

## test_patients.py

**PI-BACK-19**
Verifica el registro correcto de un paciente mediante el endpoint correspondiente.

**PI-BACK-20**
Comprueba las validaciones para datos inválidos de pacientes. Se valida HTTP 422.

**PI-BACK-21**
Verifica que el listado de pacientes respete los permisos de cada rol.

**PI-BACK-22**
Comprueba la actualización y normalización de datos del paciente.

**PI-BACK-23**
Verifica el archivado lógico del paciente sin eliminar el registro.

**PI-BACK-24**
Comprueba que un especialista no pueda acceder a pacientes ajenos.

## test_session_templates.py

**PI-BACK-25**
Verifica la creación de una plantilla de sesión válida.

**PI-BACK-26**
Comprueba la validación de parámetros inválidos en plantillas.

**PI-BACK-27**
Verifica el listado de plantillas activas.

**PI-BACK-28**
Comprueba la actualización de una plantilla existente.

## test_sessions.py

**PI-BACK-29**
Verifica el agendamiento de una sesión de terapia.

**PI-BACK-30**
Comprueba el inicio de una sesión y el cambio de estado.

**PI-BACK-31**
Verifica el registro de resultados enviados por Kinect.

**PI-BACK-32**
Comprueba el almacenamiento de trayectorias de movimiento de Kinect.

**PI-BACK-33**
Verifica la finalización correcta de una sesión y el registro de notas.

**PI-BACK-34**
Comprueba la cancelación de una sesión y la actualización de su estado.

## test_unity.py

**PI-BACK-35**
Verifica el lanzamiento del cliente Unity y el registro del proceso.

**PI-BACK-36**
Comprueba el monitoreo del proceso Unity y el autocompletado de la sesión.

## test_documents.py

**PI-BACK-37**
Verifica la generación correcta de documentos PDF de consentimiento.

## test_dashboards.py

**PI-BACK-38**
Comprueba el cálculo de estadísticas del dashboard del administrador.

**PI-BACK-39**
Verifica las estadísticas filtradas del dashboard del especialista.

## test_unity.py

**PI-BACK-40**
Comprueba los endpoints públicos de prueba de Unity y el registro de datos sin autenticación.

## Relación entre archivos y casos

| Archivo | Casos |
|---|---|
| test_database.py | PI-BACK-01 al PI-BACK-05 |
| test_auth.py | PI-BACK-06 al PI-BACK-12 |
| test_users.py | PI-BACK-13 al PI-BACK-18 |
| test_patients.py | PI-BACK-19 al PI-BACK-24 |
| test_session_templates.py | PI-BACK-25 al PI-BACK-28 |
| test_sessions.py | PI-BACK-29 al PI-BACK-34 |
| test_unity.py | PI-BACK-35, PI-BACK-36 y PI-BACK-40 |
| test_documents.py | PI-BACK-37 |
| test_dashboards.py | PI-BACK-38 y PI-BACK-39 |

## Resultado

- 39 pruebas ejecutadas.
- 39 pruebas aprobadas.
- Cobertura global: **76%**.

## Conclusión

La suite valida correctamente la integración entre la API, la base de datos, la autenticación, la gestión de pacientes, las sesiones, Unity, los dashboards y la generación de documentos, siendo adecuada para procesos de integración continua.
