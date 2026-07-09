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