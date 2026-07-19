# Informe de Pruebas de Sistema — Automatizadas con Playwright

## 1. Objetivo

Implementar y automatizar pruebas de sistema (E2E) para el Sistema de Rehabilitación ACV, cubriendo los atributos de calidad seleccionados por el equipo: **Usabilidad** y **Seguridad**, sobre el entorno QA desplegado del proyecto.

---

## 2. Alcance

### 2.1 Atributos de calidad evaluados

| Atributo | Enfoque | Herramienta |
|---|---|---|
| **Usabilidad** | Flujos completos de usuario de principio a fin (E2E) | Playwright (UI) |
| **Seguridad** | Protección de rutas, control de roles, tokens JWT | Playwright (API, sin UI) |

### 2.2 Escenarios de usabilidad incluidos

| Archivo | Escenario | Casos |
|---|---|---|
| `auth.spec.ts` | Autenticación (login, diferenciación de rol, credenciales inválidas) | PS-AUTH-001, PS-AUTH-002 |
| `users.spec.ts` | Gestión de usuarios (listar, crear, editar, activar/desactivar) | PS-USR-001 a PS-USR-005 |
| `admin-dashboard.spec.ts` | Dashboard de administración (Superadmin) | PS-ADM-001 a PS-ADM-003 |
| `specialist-dashboard.spec.ts` | Dashboard del especialista | PS-ESP-001 a PS-ESP-003 |
| `patients.spec.ts` | Gestión de pacientes (crear, buscar, editar, archivar, ficha, evolución) | PS-PAC-001 a PS-PAC-007 |

### 2.3 Escenarios de seguridad incluidos

| Archivo | Caso | Descripción |
|---|---|---|
| `security.spec.ts` | SEC-001 | Acceso a ruta protegida sin token → `401` |
| `security.spec.ts` | SEC-002 | Especialista intenta crear usuarios (acción admin-only) → `403` |
| `security.spec.ts` | SEC-003 | Especialista intenta acceder a paciente de otro especialista → `403` |

### 2.4 Escenarios fuera del alcance formal de este hito

Por restricciones de tiempo del hito, los siguientes grupos de pruebas —heredados y adaptados del trabajo de pruebas de aceptación del equipo— quedaron implementados pero **no estabilizados** al 100%, y se movieron a `tests/archived/` para no formar parte de la ejecución del entregable:

- **Log de Trazabilidad** (`traceability-logs.spec.ts`)
- **Consentimiento Informado** (`informed-consent.spec.ts`)
- **Configuración y Control de Sesión** (`session-config.spec.ts`)

Estos archivos quedan disponibles en el repositorio como base para trabajo futuro, pero no se ejecutan como parte de `npm test` ni se reportan como resultados formales del Hito 3.

### 2.5 Exclusión permanente: Unity/Kinect

El módulo de Unity/Kinect (lanzamiento del juego terapéutico, resultados de sesión con datos del sensor, generación de reportes PDF con métricas clínicas) **no está desplegado** en el entorno QA y el equipo no dispone del hardware Kinect para pruebas. En consecuencia:

- Ningún escenario formal depende de datos Kinect reales.
- Los casos que sí lo requerían en el spec original (grupos RES y REP) quedan en `tests/archived/` con guardas (`test.skip` condicional a una variable de entorno inexistente en CI), documentados como no ejecutables en este entorno.
- Donde un flujo de usabilidad toca el borde de esta limitación (por ejemplo, la sección "Evolución" de la ficha de un paciente sin sesiones), la prueba valida el **estado vacío correcto de la interfaz**, no datos que no pueden existir.

---

## 3. Entorno de pruebas

| Componente | Valor |
|---|---|
| Frontend QA | `https://rehab-frontend-qa.vercel.app` |
| Backend/API QA | `https://rehab-backend-qa.onrender.com/api/v1` |
| Documentación API (Swagger) | `https://rehab-backend-qa.onrender.com/docs` |
| Usuario superadmin | `admin@local.test` |
| Usuarios especialista | Generados dinámicamente en cada corrida (ver sección 4.2) |

---

## 4. Herramientas y arquitectura de la suite

### 4.1 Stack

- **Playwright Test** (`@playwright/test` ^1.57.0) + TypeScript
- Node.js 20+, navegador Chromium
- `dotenv` (^17.4.2) para variables de entorno locales

### 4.2 Estructura de carpetas

Las pruebas de sistema viven en el repositorio de backend, en una carpeta independiente:
- tests-system/
  - .auth/ (generado en runtime, no versionado)
  - .env.example
  - global-setup.ts
  - package.json
  - playwright.config.ts
  - tests/
    - helpers.ts
    - auth.spec.ts
    - users.spec.ts
    - admin-dashboard.spec.ts
    - specialist-dashboard.spec.ts
    - patients.spec.ts
    - security.spec.ts
    - archived/
      - traceability-logs.spec.ts
      - informed-consent.spec.ts
      - session-config.spec.ts
      - extra-coverage.spec.ts


### 4.3 Datos de prueba: usuarios efímeros vía API

En lugar de depender de credenciales fijas o datos semilla, la suite crea sus propios datos de prueba en cada ejecución:

- `global-setup.ts` corre antes de la suite y, usando las credenciales del superadmin, crea un **especialista de prueba** vía `POST /api/v1/users/` con email único (timestamp).
- Como todo usuario nuevo se crea con `must_change_password: true` (regla del backend), `global-setup.ts` también realiza el cambio de contraseña obligatorio vía `POST /api/v1/auth/change-password` **antes** de que arranque cualquier test de UI. Esto evita que aparezca el modal bloqueante de "primer ingreso" a mitad de un flujo de Playwright.
- Las credenciales finales (post-cambio) se guardan en `tests-system/.auth/specialist-credentials.json` (no versionado) y los specs las leen desde ahí.
- `security.spec.ts` crea sus propios especialistas y pacientes efímeros directamente vía API para los casos de control de acceso (ver sección 6.2).

Este enfoque hace que la suite sea autosuficiente: no depende de que existan datos previos en el entorno QA, y cada corrida es independiente de las anteriores.

### 4.4 Configuración relevante de Playwright

```typescript
export default defineConfig({
  testDir: './tests',
  globalSetup: './global-setup.ts',
  timeout: 60_000,
  workers: 1,
  retries: process.env.CI ? 1 : 0,
  reporter: [['html', { open: 'never' }], ['list']],
  use: {
    baseURL: process.env.BASE_URL || 'https://rehab-frontend-qa.vercel.app',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
})
```

**Nota sobre `workers: 1`:** el entorno QA es un backend compartido, con estado, desplegado en un plan gratuito de Render. Ejecutar múltiples navegadores en paralelo contra él generó timeouts masivos y procesos colgados durante el desarrollo de la suite (ver hallazgo en sección 6.3). Correr en serie es más lento pero confiable, y es la decisión correcta para un entorno de estas características.

---

## 5. Resultados de ejecución

**Última ejecución local exitosa: 21 passed, 1 skipped (22 pruebas totales).**

| Archivo | Casos | Resultado |
|---|---|---|
| `auth.spec.ts` | PS-AUTH-001, PS-AUTH-002 | ✅ 2/2 |
| `users.spec.ts` | PS-USR-001, 002, 004, 005 | ✅ 4/4 |
| `users.spec.ts` | PS-USR-003 | ⏭️ Skipped (bug de aplicación, ver sección 6.1) |
| `admin-dashboard.spec.ts` | PS-ADM-001 a 003 | ✅ 3/3 |
| `specialist-dashboard.spec.ts` | PS-ESP-001 a 003 | ✅ 3/3 |
| `patients.spec.ts` | PS-PAC-001 a 007 | ✅ 7/7 |
| `security.spec.ts` | SEC-001 a 003 | ✅ 3/3 |

<img width="1342" height="500" alt="Captura de pantalla 2026-07-19 155227" src="https://github.com/user-attachments/assets/e2adb853-7075-4b0f-9607-9d36aad17ad1" />

**Ejecución automatizada en CI:** la suite corre además en cada push a `main` mediante GitHub Actions (job `system-tests`), con el mismo resultado (21 passed, 1 skipped). Corrida de referencia:

`https://github.com/gabrielaborda/PS-ProyectoFinal-A8-Backend/actions/runs/29703930165/job/88237626162`

Duración: 1m 49s.

---

## 6. Hallazgos relevantes

### 6.1 Bug de aplicación: `PS-USR-003` — endpoint incorrecto al editar usuarios

**Estado:** Documentado y omitido (`test.skip`) con motivo explícito en el código.

**Descripción:** Al editar los datos de un especialista desde el panel de administración, el frontend envía la petición a: `PATCH /api/v1/users/{id}`

Este endpoint responde `422 Unprocessable Content`, porque según el Swagger de la API, `PATCH /api/v1/users/{id}` corresponde a **actualización de contraseña** (`Update User Password`) y exige el campo `new_password`, que el formulario de edición de datos generales no envía.

El endpoint correcto para actualizar los datos de perfil de un especialista es: `PATCH /api/v1/users/{id}/profile` 

**Conclusión:** Este es un defecto real de integración frontend-backend (consumo de un endpoint equivocado), no un problema de la prueba. Es, en sí mismo, el resultado más valioso obtenido por esta suite de pruebas de sistema: una prueba automatizada de usabilidad detectó un bug funcional que bloquea por completo la edición de usuarios desde la interfaz.

**Recomendación:** Corregir en el frontend la llamada de `PATCH /api/v1/users/{id}` a `PATCH /api/v1/users/{id}/profile` en el flujo de edición de especialistas.

### 6.2 Diseño de `security.spec.ts`: pruebas a nivel API

A diferencia de los escenarios de usabilidad (que interactúan con la UI), las pruebas de seguridad se implementaron como llamadas HTTP directas contra la API, usando el `request` fixture de Playwright. Esto permite verificar con precisión los códigos de estado HTTP y el contenido de las respuestas de error, sin depender de cómo la UI los presenta visualmente.

Cada caso de seguridad genera sus propios datos efímeros (especialistas y, en el caso de SEC-003, un paciente) para no depender de estado preexistente en el entorno QA:

- **SEC-001:** petición `GET /api/v1/patients/` sin header `Authorization` → se espera `401`.
- **SEC-002:** un especialista de prueba (creado vía API) intenta `POST /api/v1/users/` → se espera `403` con mensaje `"Esta acción requiere rol admin"`.
- **SEC-003:** dos especialistas de prueba distintos; el especialista A crea un paciente; el especialista B intenta `GET /api/v1/patients/{id}` sobre ese paciente → se espera `403` con mensaje `"No tienes acceso a este paciente"`.

Los tres casos confirman que la API implementa correctamente el control de acceso por rol y por propiedad de recurso (ownership), incluso cuando la UI no expone directamente esa ruta al usuario.

### 6.3 Hallazgo de proceso: concurrencia contra backend compartido

Durante el desarrollo se detectó que ejecutar la suite con el paralelismo por defecto de Playwright (8 workers) contra el backend QA compartido causaba timeouts extremos y procesos colgados, por saturación del entorno remoto. La suite se configuró con `workers: 1` para garantizar ejecuciones confiables, a costa de mayor tiempo total de ejecución. Esta es una consideración de diseño relevante para cualquier suite de pruebas de sistema que corra contra un entorno compartido y con estado.

---

## 7. Automatización e integración continua

La suite de pruebas de sistema está integrada al pipeline de CI del repositorio de backend (`ci.yml`, GitHub Actions), como un job independiente (`system-tests`) que se ejecuta automáticamente en cada `push` y `pull request` a la rama `main`.

**Configuración del job:**

- Instala Node.js 20 y las dependencias de `tests-system/`.
- Instala el navegador Chromium requerido por Playwright.
- Ejecuta `npm test` contra el entorno QA desplegado, usando credenciales y URLs almacenadas como **GitHub Secrets** (`QA_FRONTEND_URL`, `QA_API_BASE_URL`, `QA_SUPERADMIN_EMAIL`, `QA_SUPERADMIN_PASSWORD`), nunca expuestas en texto plano en el repositorio.
- Sube el reporte HTML de Playwright como artifact descargable de la corrida (`system-tests-report`, retención de 7 días).
- Depende del job `unit-tests` (`needs: unit-tests`), de forma que no se ejecuta contra el entorno QA remoto si las pruebas unitarias básicas ya fallaron, ahorrando minutos de CI.