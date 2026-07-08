*Ronald
En esta página generaremos un plan de pruebas de aceptación en base a los requisitos funcionales previamente establecidos.
Esto según los distintos módulos.

## Índice de Módulos

1. Autenticación (AUTH)
2. Gestión de Usuarios (USR) — Superadmin
3. Dashboard de Administración (ADM) — Superadmin
4. Log de Trazabilidad (LOG)
5. Dashboard del Especialista (ESP)
6. Gestión de Pacientes (PAC)
7. Consentimiento Informado (CONS)
8. Configuración y Control de Sesión de Rehabilitación (SES)
9. Resultados de Sesión — Kinect (RES)
10. Historial de Sesiones (HIST)
11. Generación de Reporte PDF (REP)
12. Mi Cuenta (CTA)

## 1. Autenticación (AUTH)

### PA-AUTH-01 — Inicio de sesión con diferenciación de rol

| Campo | Detalle |
|---|---|
| **ID** | TC-AUTH-01 |
| **Descripción** | Verificar que un Superadmin o Especialista puede iniciar sesión con credenciales válidas y es redirigido al dashboard correspondiente según su rol. |
| **Precondiciones** | Existe una cuenta activa registrada en el sistema. El usuario se encuentra en la pantalla de inicio de sesión. |
| **Pasos** | 1. Abrir la pantalla de login. 2. Ingresar un correo válido. 3. Ingresar la contraseña correcta. 4. Presionar **Iniciar sesión**. |
| **Datos de entrada** | Email y contraseña válidos de un usuario con rol **Superadmin** o **Especialista**. |
| **Resultado esperado** | El sistema autentica al usuario, crea la sesión, registra el inicio de sesión en la trazabilidad y redirige al dashboard correspondiente al rol del usuario. No permite acceder a rutas de otro rol. |

---

### PA-AUTH-02 — Manejo de error: credenciales inválidas

| Campo | Detalle |
|---|---|
| **ID** | TC-AUTH-02 |
| **Descripción** | Verificar que el sistema rechaza credenciales incorrectas mostrando un mensaje genérico. |
| **Precondiciones** | El usuario se encuentra en la pantalla de inicio de sesión. |
| **Pasos** | 1. Ingresar un correo y/o contraseña incorrectos. 2. Presionar **Iniciar sesión**. |
| **Datos de entrada** | Correo o contraseña inválidos. |
| **Resultado esperado** | El sistema muestra el mensaje **"Credenciales inválidas"**, no crea la sesión, no revela si el correo existe y registra el intento fallido en el log de trazabilidad. |

---

## PA-AUTH-003 — Manejo de error: cuenta inactiva

| Campo | Detalle |
|---|---|
| **ID** | TC-AUTH-03 |
| **Descripción** | Verificar que una cuenta inactiva no puede iniciar sesión aunque las credenciales sean correctas. |
| **Precondiciones** | Existe una cuenta registrada marcada como inactiva. |
| **Pasos** | 1. Abrir la pantalla de login. 2. Ingresar el correo de la cuenta inactiva. 3. Ingresar la contraseña correcta. 4. Presionar **Iniciar sesión**. |
| **Datos de entrada** | Correo y contraseña válidos de una cuenta inactiva. |
| **Resultado esperado** | El sistema muestra el mensaje **"Cuenta inactiva. Contacte al administrador"**, no crea la sesión y registra el intento en el log de trazabilidad. |

---

## PA-AUTH-004 — Recuperar contraseña

| Campo | Detalle |
|---|---|
| **ID** | TC-AUTH-04 |
| **Descripción** | Verificar que el sistema procesa correctamente la solicitud de recuperación de contraseña. |
| **Precondiciones** | El usuario posee una cuenta registrada en el sistema. |
| **Pasos** | 1. Seleccionar **¿Olvidó su contraseña?**. 2. Ingresar un correo electrónico. 3. Presionar **Enviar**. |
| **Datos de entrada** | Correo registrado en el sistema. |
| **Resultado esperado** | El sistema envía un enlace único de recuperación con tiempo de vigencia limitado, registra la solicitud en la trazabilidad y, si el correo no existe, muestra un mensaje neutro sin revelar información. |

---

## PA-AUTH-005 — Cambiar contraseña desde enlace de recuperación

| Campo | Detalle |
|---|---|
| **ID** | TC-AUTH-05 |
| **Descripción** | Verificar que el usuario puede cambiar su contraseña mediante un enlace de recuperación válido. |
| **Precondiciones** | El usuario dispone de un enlace de recuperación válido y no expirado. |
| **Pasos** | 1. Abrir el enlace recibido por correo. 2. Ingresar una nueva contraseña. 3. Confirmar la contraseña. 4. Presionar **Guardar**. |
| **Datos de entrada** | Nueva contraseña válida y confirmación idéntica. |
| **Resultado esperado** | El sistema actualiza la contraseña, invalida el enlace de recuperación, registra el cambio en la trazabilidad, muestra un mensaje de éxito y redirige al usuario a la pantalla de inicio de sesión. |
---


## 2. Gestión de Usuarios (USR) — Superadmin
## 3. Dashboard de Administración (ADM) — Superadmin
## 4. Log de Trazabilidad (LOG)
## 5. Dashboard del Especialista (ESP)
## 6. Gestión de Pacientes (PAC)
## 7. Consentimiento Informado (CONS)
## 8. Configuración y Control de Sesión de Rehabilitación (SES)
## 9. Resultados de Sesión — Kinect (RES)
## 10. Historial de Sesiones (HIST)
## 11. Generación de Reporte PDF (REP)
## 12. Mi Cuenta (CTA)