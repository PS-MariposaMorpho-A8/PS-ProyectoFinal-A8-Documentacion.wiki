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
| **ID** | PA-AUTH-01 |
| **Descripción** | Verificar que un Superadmin o Especialista puede iniciar sesión con credenciales válidas y es redirigido al dashboard correspondiente según su rol. |
| **Precondiciones** | Existe una cuenta activa registrada en el sistema. El usuario se encuentra en la pantalla de inicio de sesión. |
| **Pasos** | 1. Abrir la pantalla de login. 2. Ingresar un correo válido. 3. Ingresar la contraseña correcta. 4. Presionar **Iniciar sesión**. |
| **Datos de entrada** | Email y contraseña válidos de un usuario con rol **Superadmin** o **Especialista**. |
| **Resultado esperado** | El sistema autentica al usuario, crea la sesión, registra el inicio de sesión en la trazabilidad y redirige al dashboard correspondiente al rol del usuario. No permite acceder a rutas de otro rol. |
| **Resultado real** |  Se accedió como Superadmin con éxito. |
| **Estado** | PASS |

**Evidencia:**
<img width="1919" height="1031" alt="image" src="https://github.com/user-attachments/assets/b614aa57-cf16-4745-b640-907fd13ee001" />

---

### PA-AUTH-02 — Manejo de error: credenciales inválidas

| Campo | Detalle |
|---|---|
| **ID** | PA-AUTH-02 |
| **Descripción** | Verificar que el sistema rechaza credenciales incorrectas mostrando un mensaje genérico. |
| **Precondiciones** | El usuario se encuentra en la pantalla de inicio de sesión. |
| **Pasos** | 1. Ingresar un correo y/o contraseña incorrectos. 2. Presionar **Iniciar sesión**. |
| **Datos de entrada** | Correo o contraseña inválidos. |
| **Resultado esperado** | El sistema muestra el mensaje **"Credenciales inválidas"**, no crea la sesión, no revela si el correo existe y registra el intento fallido en el log de trazabilidad. |
| **Resultado real** | Se muestra un mensaje cuando el correo o contraseña son incorrectos. |
| **Estado** | PASS |

**Evidencia:**

<img width="466" height="551" alt="image" src="https://github.com/user-attachments/assets/6b78f5ef-9b6b-4748-9771-0c68b705fa0a" />

---

## PA-AUTH-003 — Manejo de error: cuenta inactiva

| Campo | Detalle |
|---|---|
| **ID** | PA-AUTH-03 |
| **Descripción** | Verificar que una cuenta inactiva no puede iniciar sesión aunque las credenciales sean correctas. |
| **Precondiciones** | Existe una cuenta registrada marcada como inactiva. |
| **Pasos** | 1. Abrir la pantalla de login. 2. Ingresar el correo de la cuenta inactiva. 3. Ingresar la contraseña correcta. 4. Presionar **Iniciar sesión**. |
| **Datos de entrada** | Correo y contraseña válidos de una cuenta inactiva. |
| **Resultado esperado** | El sistema muestra el mensaje **"Cuenta inactiva. Contacte al administrador"**, no crea la sesión y registra el intento en el log de trazabilidad. |
| **Resultado real** | No se accede con esta cuenta y se muestra que es una cuenta inactiva. |
| **Estado** | PASS |

**Evidencia:**

<img width="456" height="582" alt="image" src="https://github.com/user-attachments/assets/16a3d996-aeb0-4858-b3ef-2f5a0b2c0d48" />

---

## PA-AUTH-004 — Recuperar contraseña

| Campo | Detalle |
|---|---|
| **ID** | PA-AUTH-04 |
| **Descripción** | Verificar que el sistema procesa correctamente la solicitud de recuperación de contraseña. |
| **Precondiciones** | El usuario posee una cuenta registrada en el sistema. |
| **Pasos** | 1. Seleccionar **¿Olvidó su contraseña?**. 2. Ingresar un correo electrónico. 3. Presionar **Enviar**. |
| **Datos de entrada** | Correo registrado en el sistema. |
| **Resultado esperado** | El sistema envía un enlace único de recuperación con tiempo de vigencia limitado, registra la solicitud en la trazabilidad y, si el correo no existe, muestra un mensaje neutro sin revelar información. |
| **Resultado real** | Si bien solicita el correo electrónico, no llega a hacer el envío. |
| **Estado** | FAIL |

**Evidencia:**
<img width="721" height="695" alt="image" src="https://github.com/user-attachments/assets/2dd1b502-f026-4ccb-b641-f0add68de9e1" />

---

## PA-AUTH-005 — Cambiar contraseña desde enlace de recuperación

| Campo | Detalle |
|---|---|
| **ID** | PA-AUTH-05 |
| **Descripción** | Verificar que el usuario puede cambiar su contraseña mediante un enlace de recuperación válido. |
| **Precondiciones** | El usuario dispone de un enlace de recuperación válido y no expirado. |
| **Pasos** | 1. Abrir el enlace recibido por correo. 2. Ingresar una nueva contraseña. 3. Confirmar la contraseña. 4. Presionar **Guardar**. |
| **Datos de entrada** | Nueva contraseña válida y confirmación idéntica. |
| **Resultado esperado** | El sistema actualiza la contraseña, invalida el enlace de recuperación, registra el cambio en la trazabilidad, muestra un mensaje de éxito y redirige al usuario a la pantalla de inicio de sesión. |
| **Resultado real** | No se envió el mensaje |
| **Estado** | FAIL |

**Evidencia:**


---


## 2. Gestión de Usuarios (USR) — Superadmin

## PA-USR-001 — Listar usuarios con filtros

| Campo | Detalle |
|---|---|
| **ID** | PA-USR-01 |
| **Descripción** | Verificar que el Superadmin puede visualizar el listado de usuarios y aplicar filtros por rol, estado y búsqueda por nombre. |
| **Precondiciones** | El Superadmin ha iniciado sesión y existen usuarios registrados en el sistema. |
| **Pasos** | 1. Acceder al módulo de usuarios. 2. Visualizar el listado. 3. Aplicar filtros por rol, estado y búsqueda por nombre. 4. Combinar los filtros entre sí. |
| **Datos de entrada** | Rol: Especialista. Estado: Activo. Nombre: coincidencia parcial (ej. "Juan"). |
| **Resultado esperado** | La tabla muestra nombre, correo, rol y estado. Los filtros restringen correctamente los resultados, la búsqueda admite coincidencias parciales y los filtros pueden utilizarse de forma combinada. |
| **Resultado real** | Se logra hacer el filtrado de los pacientes con éxito |
| **Estado** | PASS |

**Evidencia:**
<img width="1920" height="708" alt="image" src="https://github.com/user-attachments/assets/7f81f8d9-1c5c-44b3-a221-ca60a2f0e71e" />

---

## PA-USR-002 — Crear usuario

| Campo | Detalle |
|---|---|
| **ID** | PA-USR-02 |
| **Descripción** | Verificar que el Superadmin puede registrar un nuevo usuario con datos válidos. |
| **Precondiciones** | El Superadmin ha iniciado sesión y el correo no se encuentra registrado. |
| **Pasos** | 1. Acceder al formulario de creación. 2. Completar nombre, correo, contraseña temporal y rol. 3. Presionar **Guardar**. |
| **Datos de entrada** | Nombre válido, correo con formato válido, contraseña temporal y rol Especialista. |
| **Resultado esperado** | El sistema crea el usuario en estado activo, valida los campos obligatorios y el formato del correo, impide correos duplicados, muestra un mensaje de confirmación, agrega el usuario al listado y registra la acción en el log de trazabilidad. |
| **Resultado real** | Permite la creación de nuevos usuarios con datos personales. |
| **Estado** | PASS |

**Evidencia:**
<img width="602" height="603" alt="image" src="https://github.com/user-attachments/assets/e9e7b988-7c8d-408c-ac9f-80f5b042b16a" />
<img width="602" height="610" alt="image" src="https://github.com/user-attachments/assets/91b4bc7b-5536-4849-90e5-677d491a6655" />
<img width="1558" height="381" alt="image" src="https://github.com/user-attachments/assets/df62c3f8-47ff-44f3-8bd2-3065226e5ebf" />

---

## PA-USR-003 — Editar usuario

| Campo | Detalle |
|---|---|
| **ID** | PA-USR-03 |
| **Descripción** | Verificar que el Superadmin puede modificar la información de un usuario existente. |
| **Precondiciones** | El Superadmin ha iniciado sesión y el usuario existe en el sistema. |
| **Pasos** | 1. Seleccionar un usuario del listado. 2. Abrir la opción **Editar**. 3. Modificar los datos necesarios. 4. Guardar los cambios. |
| **Datos de entrada** | Nuevos datos personales y/o rol del usuario. |
| **Resultado esperado** | El formulario carga la información actual, valida los campos obligatorios, actualiza los datos correctamente, muestra un mensaje de éxito y registra en la trazabilidad los campos modificados. |
| **Resultado real** | No guarda los cambios del perfil. |
| **Estado** | FAIL |

**Evidencia:**
<img width="520" height="384" alt="image" src="https://github.com/user-attachments/assets/64d5251c-82d5-4f63-bf41-ae3b4eb0ea9d" />

---

## PA-USR-004 — Activar / Desactivar cuenta de usuario

| Campo | Detalle |
|---|---|
| **ID** | PA-USR-04 |
| **Descripción** | Verificar que el Superadmin puede activar o desactivar una cuenta de usuario. |
| **Precondiciones** | El Superadmin ha iniciado sesión y el usuario existe en el sistema. |
| **Pasos** | 1. Acceder al listado de usuarios. 2. Seleccionar un usuario. 3. Cambiar su estado entre activo e inactivo. |
| **Datos de entrada** | Usuario existente. |
| **Resultado esperado** | El estado del usuario cambia correctamente, un usuario desactivado no puede continuar realizando acciones o iniciar sesión, un usuario inactivo puede reactivarse y la acción queda registrada en el log de trazabilidad. |
| **Resultado real** | El modal de confirmación aparece y el usuario pasa a "Inactivo". Sin embargo, al confirmar también se abre el panel de edición del especialista. El usuario pasa a "Activo", pero al ejecutar la acción también se abre el panel de edición. |
| **Estado** | FAIL |

**Evidencia:**
<img width="397" height="219" alt="image" src="https://github.com/user-attachments/assets/a5aa5a9d-5aed-47fa-90e1-d1ea3c29d912" />
<img width="496" height="366" alt="image" src="https://github.com/user-attachments/assets/dd7a5b42-da09-4782-9fc3-d6cad8df02ab" />
<img width="1639" height="119" alt="image" src="https://github.com/user-attachments/assets/629a2be2-4702-42d1-ad34-161b3bea9cc7" />
<img width="398" height="218" alt="image" src="https://github.com/user-attachments/assets/14a74036-033e-4dc6-a4f8-057b69975c6a" />
<img width="1630" height="89" alt="image" src="https://github.com/user-attachments/assets/5e0101bb-f930-4a1a-b96a-68a29634e07d" />

---

## PA-USR-005 — Ver log de trazabilidad individual por usuario

| Campo | Detalle |
|---|---|
| **ID** | PA-USR-05 |
| **Descripción** | Verificar que el Superadmin puede consultar el historial de acciones de un usuario específico. |
| **Precondiciones** | El Superadmin ha iniciado sesión y el usuario existe en el sistema. |
| **Pasos** | 1. Acceder al listado de usuarios. 2. Seleccionar un usuario. 3. Abrir la opción **Ver trazabilidad**. |
| **Datos de entrada** | Usuario existente. |
| **Resultado esperado** | El sistema muestra únicamente los eventos del usuario seleccionado, incluyendo acción, entidad afectada, fecha y hora, ordenados cronológicamente del más reciente al más antiguo. |
| **Resultado real** | La tabla muestra todas las columnas esperadas con registros paginados. |
| **Estado** | PASS |

**Evidencia:**
<img width="1898" height="888" alt="image" src="https://github.com/user-attachments/assets/92614169-c8fa-429d-997c-cd1f023a037b" />


## 3. Dashboard de Administración (ADM) — Superadmin

## PA-ADM-001 — Conteo de usuarios activos

| Campo | Detalle |
|---|---|
| **ID** | PA-ADM-01 |
| **Descripción** | Verificar que el dashboard muestra correctamente el número de especialistas y pacientes activos. |
| **Precondiciones** | El Superadmin ha iniciado sesión y existen usuarios y pacientes registrados. |
| **Pasos** | 1. Acceder al dashboard. 2. Visualizar los contadores. 3. Recargar la página. |
| **Datos de entrada** | Especialistas y pacientes activos registrados en el sistema. |
| **Resultado esperado** | El dashboard muestra el número correcto de especialistas activos y pacientes no archivados. Los conteos se actualizan al recargar el dashboard. |
| **Resultado real** | No se hace un conteo, sino un listado |
| **Estado** | FAIL |

**Evidencia:**
<img width="1614" height="429" alt="image" src="https://github.com/user-attachments/assets/df54eeaa-cd56-4f52-9c40-29ca868bde04" />

---

## PA-ADM-002 — Accesos rápidos del dashboard

| Campo | Detalle |
|---|---|
| **ID** | PA-ADM-02 |
| **Descripción** | Verificar que los accesos rápidos del dashboard redirigen a las vistas correspondientes. |
| **Precondiciones** | El Superadmin ha iniciado sesión. |
| **Pasos** | 1. Acceder al dashboard. 2. Seleccionar **Crear usuario**. 3. Regresar al dashboard. 4. Seleccionar **Ver logs**. |
| **Datos de entrada** | Ninguno. |
| **Resultado esperado** | El acceso **Crear usuario** redirige al formulario de creación de usuarios y **Ver logs** redirige al log global de trazabilidad. |
| **Resultado real** | Ambos botones navegan a las URLs correctas. |
| **Estado** | PASS |

**Evidencia:**
<img width="1919" height="534" alt="image" src="https://github.com/user-attachments/assets/ecc6d7d0-8d5b-496d-ac54-34ba57a69d36" />
<img width="1919" height="784" alt="image" src="https://github.com/user-attachments/assets/98a97c6b-f729-4c02-a8fe-35d638814bdd" />

---

## PA-ADM-003 — Actividad reciente del sistema

| Campo | Detalle |
|---|---|
| **ID** | PA-ADM-03 |
| **Descripción** | Verificar que el dashboard muestra las acciones recientes del sistema. |
| **Precondiciones** | El Superadmin ha iniciado sesión y existen registros en la trazabilidad. |
| **Pasos** | 1. Acceder al dashboard. 2. Revisar la sección de actividad reciente. 3. Seleccionar la sección. |
| **Datos de entrada** | Registros existentes en el log. |
| **Resultado esperado** | Se muestran las acciones más recientes ordenadas de la más reciente a la más antigua, incluyendo usuario, acción y fecha/hora. Al seleccionar la sección se redirige al log global. |
| **Resultado real** | El dashboard muestra la actividad reciente con éxito. |
| **Estado** | PASS |

**Evidencia:**
<img width="771" height="555" alt="image" src="https://github.com/user-attachments/assets/8322781c-f6f8-4eed-8514-ca89a976375c" />

---

## 4. Log de Trazabilidad (LOG)

## PA-LOG-001 — Registro automático de login/logout

| Campo | Detalle |
|---|---|
| **ID** | PA-LOG-01 |
| **Descripción** | Verificar que el sistema registra automáticamente los eventos de inicio y cierre de sesión. |
| **Precondiciones** | Existe un usuario registrado. |
| **Pasos** | 1. Iniciar sesión. 2. Cerrar sesión. 3. Consultar el log de trazabilidad. |
| **Datos de entrada** | Usuario válido. |
| **Resultado esperado** | El sistema registra automáticamente los eventos de login y logout con usuario, rol, IP y timestamp. |
| **Resultado real** | El log muestra el registro con tipo login, nombre del superadmin y timestamp. No se registran los eventos logout. |
| **Estado** | FAIL |

**Evidencia:**
<img width="1658" height="165" alt="image" src="https://github.com/user-attachments/assets/a5cdc54e-415a-46c2-bf90-51dbb32152ac" />
<img width="1497" height="202" alt="image" src="https://github.com/user-attachments/assets/83182047-5e97-43d1-800e-2cbc531e1bf7" />

---

## PA-LOG-002 — Registro automático de creación/edición/archivado de paciente

| Campo | Detalle |
|---|---|
| **ID** | PA-LOG-02 |
| **Descripción** | Verificar que las acciones sobre pacientes generan registros automáticos de trazabilidad. |
| **Precondiciones** | El Especialista ha iniciado sesión y existe un paciente. |
| **Pasos** | 1. Crear, editar o archivar un paciente. 2. Consultar el log. |
| **Datos de entrada** | Datos válidos de un paciente. |
| **Resultado esperado** | El sistema registra la acción indicando usuario responsable, paciente afectado, campos modificados (si corresponde) y timestamp. El archivado se registra como una acción diferenciada. |
| **Resultado real** | Se logra ver que se puede crear, archivar y editar un usuario. |
| **Estado** | PASS |

**Evidencia:**
<img width="1524" height="195" alt="image" src="https://github.com/user-attachments/assets/06a5754d-e0b1-49ae-ad32-87513a362de2" />

---

## PA-LOG-003 — Registro automático de inicio de sesión de juego

| Campo | Detalle |
|---|---|
| **ID** | PA-LOG-03 |
| **Descripción** | Verificar que el inicio de una sesión de rehabilitación queda registrado automáticamente. |
| **Precondiciones** | Existe una sesión programada lista para ejecutarse. |
| **Pasos** | 1. Iniciar la sesión de rehabilitación. 2. Consultar el log. |
| **Datos de entrada** | Sesión válida. |
| **Resultado esperado** | El sistema registra el especialista, paciente, parámetros configurados y timestamp de inicio de la sesión. |
| **Resultado real** | El sistema registra el especialista, paciente, parámetros configurados y timestamp de inicio de la sesión. |
| **Estado** | PASS |

**Evidencia:**
<img width="1670" height="131" alt="image" src="https://github.com/user-attachments/assets/8685f748-d046-4204-be3a-6232c6aaa584" />

---

## PA-LOG-004 — Registro automático de fin de sesión de juego

| Campo | Detalle |
|---|---|
| **ID** | PA-LOG-04 |
| **Descripción** | Verificar que el fin de una sesión de rehabilitación queda registrado automáticamente. |
| **Precondiciones** | Existe una sesión de rehabilitación en ejecución. |
| **Pasos** | 1. Finalizar la sesión. 2. Consultar el log. |
| **Datos de entrada** | Sesión activa. |
| **Resultado esperado** | El sistema registra el especialista, paciente, duración efectiva de la sesión y timestamp de finalización. |
| **Resultado real** | Se quedan guardadas las sesiones ya terminadas con su estado de Terminado en ellas |
| **Estado** | PASS |

**Evidencia:**
<img width="1647" height="564" alt="image" src="https://github.com/user-attachments/assets/d9365de7-f1ce-460c-add5-958946c48f90" />

---

## PA-LOG-005 — Registro automático de generación/descarga de reporte PDF

| Campo | Detalle |
|---|---|
| **ID** | PA-LOG-05 |
| **Descripción** | Verificar que la generación o descarga de un reporte PDF queda registrada automáticamente. |
| **Precondiciones** | Existe un reporte disponible para generar o descargar. |
| **Pasos** | 1. Generar o descargar un reporte PDF. 2. Consultar el log. |
| **Datos de entrada** | Reporte válido. |
| **Resultado esperado** | El sistema registra el especialista, paciente, sesión relacionada y timestamp de la operación. |
| **Resultado real** | El sistema sí registra los datos de sesión, pero no se descarga automáticamente el ODF de esta sesión |
| **Estado** | FAIL |

---

## PA-LOG-006 — Visualización de log de trazabilidad global

| Campo | Detalle |
|---|---|
| **ID** | PA-LOG-06 |
| **Descripción** | Verificar que el Superadmin puede consultar y filtrar el log global de trazabilidad. |
| **Precondiciones** | El Superadmin ha iniciado sesión y existen registros de trazabilidad. |
| **Pasos** | 1. Acceder al log global. 2. Aplicar filtros por usuario, acción y rango de fechas. 3. Navegar entre páginas si existen múltiples registros. |
| **Datos de entrada** | Usuario, tipo de acción y rango de fechas válidos. |
| **Resultado esperado** | La tabla muestra usuario, rol, acción, entidad afectada y fecha/hora. Los filtros funcionan correctamente, pueden combinarse y la tabla soporta paginación. |
| **Resultado real** | El log se logra visualizar con todos los datos: usuario, rol, acción, entidad afectada y fecha/hora |
| **Estado** | PASS |

**Evidencia:**
<img width="1597" height="856" alt="image" src="https://github.com/user-attachments/assets/b8b4cb72-36d0-4f3e-839d-65363ebe2912" />

---

## PA-LOG-007 — Exportar log de trazabilidad

| Campo | Detalle |
|---|---|
| **ID** | PA-LOG-07 |
| **Descripción** | Verificar que el Superadmin puede exportar el log en formato CSV o PDF. |
| **Precondiciones** | El Superadmin se encuentra en la vista del log global. |
| **Pasos** | 1. Aplicar filtros (opcional). 2. Seleccionar exportación en CSV o PDF. |
| **Datos de entrada** | Formato CSV o PDF. |
| **Resultado esperado** | El sistema genera un archivo descargable respetando los filtros activos, conserva la estructura esperada y registra la acción de exportación en la trazabilidad. |
| **Resultado real** | 	Se descarga el reporte de sesión con éxito con los parámetros de la sesión. |
| **Estado** | PASS |

**Evidencia:**
<img width="1227" height="930" alt="image" src="https://github.com/user-attachments/assets/86cb4657-32e7-4dd1-882c-6c30fd9011aa" />

---

## PA-LOG-008 — Visualización de log de trazabilidad propio

| Campo | Detalle |
|---|---|
| **ID** | PA-LOG-08 |
| **Descripción** | Verificar que el Especialista solo puede consultar su propio historial de acciones. |
| **Precondiciones** | El Especialista ha iniciado sesión y existen registros asociados a su usuario. |
| **Pasos** | 1. Acceder al log personal. 2. Intentar acceder al log de otro usuario mediante modificación de la URL o ID. |
| **Datos de entrada** | Usuario Especialista autenticado. |
| **Resultado esperado** | El sistema muestra únicamente las acciones del Especialista autenticado, impide el acceso a registros de otros usuarios y presenta las columnas de acción, entidad afectada, fecha y hora. |
| **Resultado real** | Se puede ver las acciones del Especialista en el módulo Mi Perfil. |
| **Estado** | PASS |

**Evidencia:**
<img width="783" height="250" alt="image" src="https://github.com/user-attachments/assets/9ff2bb04-ea23-43b8-89d2-eca5b844d97e" />

---

## 5. Dashboard del Especialista (ESP)

## PA-ESP-001 — Lista de pacientes recientes

| Campo | Detalle |
|---|---|
| **ID** | PA-ESP-01 |
| **Descripción** | Verificar que el dashboard muestra únicamente los pacientes asignados al Especialista, ordenados por su actividad más reciente. |
| **Precondiciones** | El Especialista ha iniciado sesión y tiene pacientes asignados. |
| **Pasos** | 1. Acceder al dashboard. 2. Revisar la lista de pacientes. 3. Seleccionar un paciente. |
| **Datos de entrada** | Pacientes asignados al Especialista. |
| **Resultado esperado** | Se muestran únicamente los pacientes asignados al Especialista autenticado, ordenados por última actividad. Al seleccionar un paciente se accede a su ficha individual. |
| **Resultado real** | Se ven la lista de pacientes desde el más reciente al menos reciente.  |
| **Estado** | PASS |

**Evidencia:**
<img width="785" height="460" alt="image" src="https://github.com/user-attachments/assets/c684014f-8170-4cac-a008-45f94866e80d" />

---

## PA-ESP-002 — Resumen de última sesión por paciente

| Campo | Detalle |
|---|---|
| **ID** | PA-ESP-02 |
| **Descripción** | Verificar que el dashboard muestra el resumen de la última sesión de cada paciente. |
| **Precondiciones** | El Especialista ha iniciado sesión y existen pacientes con y sin sesiones registradas. |
| **Pasos** | 1. Acceder al dashboard. 2. Revisar la información de la última sesión de cada paciente. |
| **Datos de entrada** | Pacientes con y sin sesiones registradas. |
| **Resultado esperado** | Para pacientes con sesiones se muestra la fecha y duración de la última sesión. Para pacientes sin sesiones se muestra el mensaje **"Sin sesiones registradas"**. |
| **Resultado real** | Se logran ver las sesiones en el apartado de sesiones. |
| **Estado** | PASS |
<img width="1614" height="257" alt="image" src="https://github.com/user-attachments/assets/e117e6bd-eb89-4498-8a45-bc7e057d8fbd" />

---

## PA-ESP-003 — Accesos rápidos del dashboard

| Campo | Detalle |
|---|---|
| **ID** | PA-ESP-03 |
| **Descripción** | Verificar que los accesos rápidos redirigen a las pantallas correspondientes. |
| **Precondiciones** | El Especialista ha iniciado sesión. |
| **Pasos** | 1. Acceder al dashboard. 2. Seleccionar **Nuevo paciente**. 3. Regresar al dashboard. 4. Seleccionar **Nueva sesión**. |
| **Datos de entrada** | Ninguno. |
| **Resultado esperado** | El acceso **Nuevo paciente** abre el formulario de creación de paciente y **Nueva sesión** redirige a la selección de paciente para configurar una sesión. |
| **Resultado real** | Ambos botones llevan de manera inmediata a su apartado correspondiente. |
| **Estado** | PASS |

**Evidencia:**
<img width="1543" height="894" alt="image" src="https://github.com/user-attachments/assets/c0ec7f44-a8d2-4029-b5ef-23bbf16e976b" />
<img width="1450" height="876" alt="image" src="https://github.com/user-attachments/assets/1578d136-d412-4663-b2b8-4212323400b8" />

---

## 6. Gestión de Pacientes (PAC)

## PA-PAC-001 — Listar pacientes asignados con búsqueda y filtro

| Campo | Detalle |
|---|---|
| **ID** | PA-PAC-01 |
| **Descripción** | Verificar que el Especialista puede consultar el listado de sus pacientes utilizando búsqueda y filtros. |
| **Precondiciones** | El Especialista ha iniciado sesión y tiene pacientes asignados. |
| **Pasos** | 1. Acceder al módulo de pacientes. 2. Buscar un paciente por nombre. 3. Aplicar el filtro por estado. |
| **Datos de entrada** | Nombre parcial del paciente y estado (Activo/Archivado). |
| **Resultado esperado** | Solo se muestran pacientes asignados al Especialista. La búsqueda admite coincidencias parciales y el filtro restringe correctamente los resultados. |
| **Resultado real** | Se ve el listado con pacientes archivados y activos. |
| **Estado** | PASS |
 **Evidencia:**
<img width="1614" height="337" alt="image" src="https://github.com/user-attachments/assets/4b9fb8a6-8dda-481d-b0eb-395f1e046094" />

---

## PA-PAC-002 — Crear paciente

| Campo | Detalle |
|---|---|
| **ID** | PA-PAC-02 |
| **Descripción** | Verificar que el Especialista puede registrar un nuevo paciente con datos válidos. |
| **Precondiciones** | El Especialista ha iniciado sesión. |
| **Pasos** | 1. Acceder al formulario de creación. 2. Completar los datos obligatorios. 3. Guardar el registro. |
| **Datos de entrada** | Nombre, fecha de nacimiento (4–17 años), diagnóstico y datos de contacto. |
| **Resultado esperado** | El sistema valida los campos obligatorios, verifica la edad pediátrica, crea el paciente en estado activo, lo asocia al Especialista y registra la acción en la trazabilidad. |
| **Resultado real** | Se crea un paciente con éxito |
| **Estado** | PASS |

**Evidencia:**
<img width="747" height="844" alt="image" src="https://github.com/user-attachments/assets/0feb310f-bf43-44fe-b4f7-a0fbb24ee237" />
<img width="773" height="833" alt="image" src="https://github.com/user-attachments/assets/078ae863-8173-4bd8-937e-dd972fad5717" />
<img width="1588" height="264" alt="image" src="https://github.com/user-attachments/assets/ed5b91cd-f65c-47a1-9e95-c73169b09c17" />

---

## PA-PAC-003 — Editar paciente

| Campo | Detalle |
|---|---|
| **ID** | PA-PAC-03 |
| **Descripción** | Verificar que el Especialista puede modificar la información de un paciente asignado. |
| **Precondiciones** | El paciente existe y está asignado al Especialista. |
| **Pasos** | 1. Abrir la ficha del paciente. 2. Seleccionar **Editar**. 3. Modificar los datos. 4. Guardar los cambios. |
| **Datos de entrada** | Nuevos datos válidos del paciente. |
| **Resultado esperado** | El formulario carga los datos actuales, aplica las validaciones correspondientes, actualiza la información y registra la modificación en la trazabilidad. |
| **Resultado real** | Se logró modificar el dato de edad. |
| **Estado** | PASS |

**Evidencia**
<img width="1588" height="264" alt="image" src="https://github.com/user-attachments/assets/ed5b91cd-f65c-47a1-9e95-c73169b09c17" />
<img width="1602" height="319" alt="image" src="https://github.com/user-attachments/assets/5dd79dc1-40fa-4d8e-8d48-84fe8e8249a9" />

---

## PA-PAC-004 — Archivar paciente

| Campo | Detalle |
|---|---|
| **ID** | PA-PAC-04 |
| **Descripción** | Verificar que el Especialista puede archivar un paciente sin eliminar su historial. |
| **Precondiciones** | El paciente existe y se encuentra activo. |
| **Pasos** | 1. Abrir la ficha del paciente. 2. Seleccionar **Archivar**. 3. Confirmar la acción. |
| **Datos de entrada** | Paciente activo. |
| **Resultado esperado** | El sistema solicita confirmación, cambia el estado a archivado, conserva el historial del paciente, registra la acción y evita que el paciente aparezca en el listado activo o que se programen nuevas sesiones. |
| **Resultado real** | Se archivó con éxito a una paciente. |
| **Estado** | PASS |

**Evidencia**
<img width="1555" height="73" alt="image" src="https://github.com/user-attachments/assets/6982965b-34ae-494d-9c5c-f43848c7a245" />

---

## PA-PAC-005 — Ver ficha individual del paciente

| Campo | Detalle |
|---|---|
| **ID** | PA-PAC-05 |
| **Descripción** | Verificar que el Especialista puede visualizar la ficha completa de un paciente. |
| **Precondiciones** | El paciente existe y está asignado al Especialista. |
| **Pasos** | 1. Acceder al listado de pacientes. 2. Seleccionar un paciente. |
| **Datos de entrada** | Paciente existente. |
| **Resultado esperado** | La ficha muestra los datos personales, clínicos, el estado del consentimiento informado y ofrece las opciones de editar o archivar al paciente. |
| **Resultado real** | Se logra visualizar la ficha del paciente con éxito. |
| **Estado** | PASS |

**Evidencia**
<img width="1516" height="856" alt="image" src="https://github.com/user-attachments/assets/ffa7dd8b-ebd2-4088-a006-538c61e32d3d" />

---

## PA-PAC-006 — Historial de sesiones en ficha del paciente

| Campo | Detalle |
|---|---|
| **ID** | PA-PAC-06 |
| **Descripción** | Verificar que la ficha del paciente muestra el historial de sesiones en orden cronológico. |
| **Precondiciones** | El paciente posee sesiones registradas. |
| **Pasos** | 1. Acceder a la ficha del paciente. 2. Revisar el historial de sesiones. |
| **Datos de entrada** | Paciente con sesiones registradas. |
| **Resultado esperado** | Las sesiones se muestran desde la más reciente a la más antigua, indicando al menos fecha y duración, con acceso a la vista de resultados. |
| **Resultado real** | Se logra visualizar el historial de sesiones del paciente. |
| **Estado** | PASS |

**Evidencia**
<img width="1438" height="521" alt="image" src="https://github.com/user-attachments/assets/2afdff60-3a7d-4a14-87c1-f08d0e193653" />

---

## PA-PAC-007 — Gráfica de evolución general del paciente

| Campo | Detalle |
|---|---|
| **ID** | PA-PAC-07 |
| **Descripción** | Verificar que la ficha del paciente muestra la gráfica de evolución cuando existen datos suficientes. |
| **Precondiciones** | El paciente cuenta con al menos dos sesiones válidas registradas. |
| **Pasos** | 1. Acceder a la ficha del paciente. 2. Revisar la gráfica de evolución. |
| **Datos de entrada** | Paciente con dos o más sesiones registradas. |
| **Resultado esperado** | La gráfica utiliza la fecha de cada sesión como eje horizontal y representa los datos correspondientes. Si existen menos de dos sesiones, el sistema muestra un mensaje indicando que aún no hay suficientes datos para visualizar la evolución. |
| **Resultado real** | Se pueden comparar solo si hay 2 sesiones, en caso de no haber 1 anterior no se puede hacer la comparación. |
| **Estado** | PASS |

**Evidencia:**
<img width="653" height="409" alt="image" src="https://github.com/user-attachments/assets/eabf1d00-2c2a-45a3-b59a-170ed44133c9" />
<img width="658" height="314" alt="image" src="https://github.com/user-attachments/assets/6ce2e62d-8235-4826-833f-6b0b323b56f5" />


---

## 7. Consentimiento Informado (CONS)

## PA-CONS-001 — Subir documento de consentimiento informado

| Campo | Detalle |
|---|---|
| **ID** | PA-CONS-01 |
| **Descripción** | Verificar que el Especialista puede cargar un consentimiento informado válido para un paciente. |
| **Precondiciones** | El paciente existe en el sistema. |
| **Pasos** | 1. Acceder a la ficha del paciente. 2. Seleccionar **Subir consentimiento**. 3. Cargar un archivo válido. 4. Completar nombre del tutor y fecha de firma. 5. Guardar. |
| **Datos de entrada** | Archivo PDF/JPG/PNG válido, nombre del tutor y fecha de firma. |
| **Resultado esperado** | El sistema valida el formato y tamaño del archivo, almacena el documento, cambia el estado del consentimiento a **Registrado** y registra la acción en la trazabilidad. |
| **Resultado real** | No permite subir un documento PDF con el consentimiento del paciente |
| **Estado** | FAIL |

**Evidencia**
<img width="608" height="468" alt="image" src="https://github.com/user-attachments/assets/66cc8c42-6c95-49c0-8aed-0de04da58f63" />

---

## PA-CONS-002 — Registrar metadata del consentimiento

| Campo | Detalle |
|---|---|
| **ID** | PA-CONS-02 |
| **Descripción** | Verificar que el sistema almacena automáticamente la metadata asociada al consentimiento. |
| **Precondiciones** | Se realiza la carga de un consentimiento informado. |
| **Pasos** | 1. Subir un consentimiento. 2. Consultar la información del documento. |
| **Datos de entrada** | Documento de consentimiento válido. |
| **Resultado esperado** | Se almacena y muestra el nombre del tutor, usuario que realizó la carga, fecha de firma y fecha de carga generada automáticamente por el sistema. |
| **Resultado real** | No se logró la subida del documento.  |
| **Estado** | FAIL |

---

## PA-CONS-003 — Visualizar / descargar consentimiento almacenado

| Campo | Detalle |
|---|---|
| **ID** | PA-CONS-03 |
| **Descripción** | Verificar que el Especialista puede visualizar y descargar el consentimiento vigente. |
| **Precondiciones** | El paciente posee un consentimiento registrado. |
| **Pasos** | 1. Acceder a la ficha del paciente. 2. Abrir el consentimiento. 3. Descargar el archivo. |
| **Datos de entrada** | Paciente con consentimiento vigente. |
| **Resultado esperado** | El sistema muestra el documento junto con su metadata y permite descargar el archivo original sin modificaciones. |
| **Resultado real** | La opción de generación de consentimiento no hizo la descarga de este. |
| **Estado** | FAIL |
 **Evidencia**
<img width="1245" height="158" alt="image" src="https://github.com/user-attachments/assets/e9db684a-b0e7-400b-97f9-2278b7afe54a" />

---

## PA-CONS-004 — Bloquear inicio de sesión sin consentimiento válido

| Campo | Detalle |
|---|---|
| **ID** | PA-CONS-04 |
| **Descripción** | Verificar que no es posible iniciar una sesión de rehabilitación sin un consentimiento registrado. |
| **Precondiciones** | El paciente no posee consentimiento informado vigente. |
| **Pasos** | 1. Intentar iniciar una nueva sesión de rehabilitación para el paciente. |
| **Datos de entrada** | Paciente sin consentimiento registrado. |
| **Resultado esperado** | El botón **Iniciar sesión** permanece deshabilitado o el sistema rechaza la acción mostrando un mensaje que solicita registrar el consentimiento antes de continuar. |
| **Resultado real** | Se puede usar la sesión aún sin el consentimiento firmado. |
| **Estado** | FAIL |

---

## PA-CONS-005 — Reemplazar / actualizar documento de consentimiento

| Campo | Detalle |
|---|---|
| **ID** | PA-CONS-05 |
| **Descripción** | Verificar que el Especialista puede reemplazar un consentimiento conservando el historial de versiones. |
| **Precondiciones** | El paciente ya posee un consentimiento registrado. |
| **Pasos** | 1. Acceder al consentimiento del paciente. 2. Cargar una nueva versión. 3. Consultar el historial. |
| **Datos de entrada** | Nuevo documento de consentimiento válido. |
| **Resultado esperado** | La nueva versión queda como vigente, las versiones anteriores permanecen disponibles en el historial y la acción se registra en la trazabilidad. |
| **Resultado real** | No se ha logrado la subida del consentimiento |
| **Estado** | FAIL |

---

## 8. Configuración y Control de Sesión de Rehabilitación (SES)

## PA-SES-001 — Selección del paciente para nueva sesión

| Campo | Detalle |
|---|---|
| **ID** | PA-SES-01 |
| **Descripción** | Verificar que el Especialista puede seleccionar un paciente activo para configurar una sesión. |
| **Precondiciones** | El Especialista posee al menos un paciente activo asignado. |
| **Pasos** | 1. Acceder a **Nueva sesión**. 2. Seleccionar un paciente. |
| **Datos de entrada** | Paciente activo. |
| **Resultado esperado** | Solo se muestran pacientes activos y, al seleccionar uno, el sistema avanza a la configuración de parámetros. |
| **Resultado real** | Se crea la nueva sesión para el paciente, primero pasando por la configuración de esta. |
| **Estado** | PASS |
**Evidencia:**
<img width="1370" height="207" alt="image" src="https://github.com/user-attachments/assets/b7a4abb6-0fdc-4cb5-9995-22723c1e6dbe" />
<img width="1511" height="879" alt="image" src="https://github.com/user-attachments/assets/421a3a41-807c-4a63-9275-7b915509a462" />
---

## PA-SES-002 — Configurar parámetros de sesión


| Campo | Detalle |
|---|---|
| **ID** | PA-SES-02 |
| **Descripción** | Verificar que el Especialista puede configurar parámetros válidos para una sesión. |
| **Precondiciones** | Se ha seleccionado un paciente. |
| **Pasos** | 1. Ingresar duración. 2. Seleccionar dificultad. 3. Configurar umbrales. 4. Guardar la configuración. |
| **Datos de entrada** | Duración válida, dificultad predefinida y umbrales dentro del rango permitido. |
| **Resultado esperado** | El sistema valida todos los parámetros y guarda la configuración para la sesión. |
| **Resultado real** | La configuración de la sesión aparecen con valores estándar, pero puede ser ajustado. |
| **Estado** | PASS |

**Evidencia:**
<img width="1511" height="879" alt="image" src="https://github.com/user-attachments/assets/421a3a41-807c-4a63-9275-7b915509a462" />
<img width="616" height="745" alt="image" src="https://github.com/user-attachments/assets/0731f7aa-01e8-41e8-883a-d0974add5062" />

---

## PA-SES-003 — Guardar configuración como plantilla

| Campo | Detalle |
|---|---|
| **ID** | PA-SES-03 |
| **Descripción** | Verificar que el Especialista puede guardar una configuración como plantilla reutilizable. |
| **Precondiciones** | Existen parámetros válidos configurados. |
| **Pasos** | 1. Seleccionar **Guardar como plantilla**. 2. Ingresar un nombre. 3. Guardar. |
| **Datos de entrada** | Nombre único de plantilla. |
| **Resultado esperado** | La plantilla se almacena correctamente y queda disponible para futuras sesiones. |
| **Resultado real** | No se puede guardar la plantilla. |
| **Estado** | FAIL |

**Evidencia:**

<img width="635" height="355" alt="image" src="https://github.com/user-attachments/assets/22c292c2-0f44-4042-8dd4-729673184267" />

---

## PA-SES-004 — Cargar plantilla existente

| Campo | Detalle |
|---|---|
| **ID** | PA-SES-04 |
| **Descripción** | Verificar que el Especialista puede utilizar una plantilla previamente guardada. |
| **Precondiciones** | Existe al menos una plantilla registrada. |
| **Pasos** | 1. Seleccionar una plantilla. 2. Revisar los parámetros cargados. 3. Modificar un valor. |
| **Datos de entrada** | Plantilla existente. |
| **Resultado esperado** | Todos los parámetros se completan automáticamente y pueden modificarse sin alterar la plantilla original. |
| **Resultado real** | No se puede cargar una plantilla, esto porque no se pueden guardar. |
| **Estado** | FAIL |
**Evidencia:**
<img width="1311" height="205" alt="image" src="https://github.com/user-attachments/assets/0f10db6a-4f4c-4be3-86e3-c9a0e7253e87" />

---

## PA-SES-005 — Pantalla de pre-sesión

| Campo | Detalle |
|---|---|
| **ID** | PA-SES-05 |
| **Descripción** | Verificar que la pantalla de pre-sesión muestra la información antes de iniciar la rehabilitación. |
| **Precondiciones** | La configuración de la sesión ha finalizado. |
| **Pasos** | 1. Acceder a la pantalla de pre-sesión. 2. Revisar la información. |
| **Datos de entrada** | Paciente y parámetros configurados. |
| **Resultado esperado** | Se muestran el paciente, duración, dificultad y umbrales configurados. El botón **Iniciar** solo está disponible si existe un consentimiento vigente. |
| **Resultado real** | Se muestra una pantalla de seguridad con la información de los parámetros antes de iniciar la sesión. |
| **Estado** | PASS |

**Evidencia:**
<img width="1680" height="858" alt="image" src="https://github.com/user-attachments/assets/cd3e446f-6ea2-48f8-80e5-6f02f68db84b" />

---

## PA-SES-006 — Iniciar sesión (lanzar Unity)

| Campo | Detalle |
|---|---|
| **ID** | PA-SES-06 |
| **Descripción** | Verificar que el sistema inicia correctamente la sesión de rehabilitación en Unity. |
| **Precondiciones** | La pre-sesión fue confirmada y el paciente posee consentimiento vigente. |
| **Pasos** | 1. Presionar **Iniciar**. |
| **Datos de entrada** | Configuración válida de sesión. |
| **Resultado esperado** | El sistema envía los parámetros a Unity, inicia la sesión, cambia a la pantalla de sesión en curso y registra el evento en la trazabilidad. |
| **Resultado real** | Se ejecuta Unity con los parámetros de la sesión. |
| **Estado** | PASS |

<img width="1693" height="879" alt="image" src="https://github.com/user-attachments/assets/63bde2c2-4a1b-4ff9-9fb2-2897f005448f" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2a7185e0-71da-4c63-a3fd-1c3e4ac4765a" />

---

## PA-SES-007 — Sesión en curso: temporizador, pausa y término

| Campo | Detalle |
|---|---|
| **ID** | PA-SES-07 |
| **Descripción** | Verificar el funcionamiento del temporizador, pausa y finalización de la sesión. |
| **Precondiciones** | Existe una sesión de rehabilitación en ejecución. |
| **Pasos** | 1. Observar el temporizador. 2. Pausar la sesión. 3. Reanudar. 4. Seleccionar **Terminar**. |
| **Datos de entrada** | Sesión activa. |
| **Resultado esperado** | El temporizador avanza en tiempo real, la pausa detiene el conteo, el tiempo pausado no se contabiliza y la finalización solicita confirmación. |
| **Resultado real** | El temporizador corre adecuadamente, cuando se pausa el juego también se pausa el temporizador. |
| **Estado** | PASS |
**Evidencia:**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/98b6ca07-46f2-43f2-b634-e20a6953ca11" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c1b344ac-db55-45bd-a662-dcc70e9a9390" />

---

## PA-SES-008 — Confirmación de fin de sesión

| Campo | Detalle |
|---|---|
| **ID** | PA-SES-08 |
| **Descripción** | Verificar que el sistema solicita confirmación antes de finalizar una sesión. |
| **Precondiciones** | Existe una sesión de rehabilitación en curso. |
| **Pasos** | 1. Presionar **Terminar**. 2. Confirmar la acción. |
| **Datos de entrada** | Confirmación de finalización. |
| **Resultado esperado** | El sistema finaliza la sesión únicamente tras la confirmación del Especialista, registra el evento de fin de sesión y redirige automáticamente a la vista de resultados. |
| **Resultado real** | Se puede terminar una sesión, peor se necesita confirmar, una vez confirmada aparecerá un cuadrod e diálogo y los datos no se guardarán. |
| **Estado** | PASS |

**Evidencia:**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/44059daa-66c9-412d-ab3f-cf2058d6bd20" />
<img width="1581" height="818" alt="image" src="https://github.com/user-attachments/assets/7287a2b4-63fe-43a3-94d2-f95f0102a61d" />


---

## 9. Resultados de Sesión — Kinect (RES)

## PA-RES-001 — Resumen general de la sesión

| Campo | Detalle |
|---|---|
| **ID** | PA-RES-01 |
| **Descripción** | Verificar que la vista de resultados muestra correctamente el resumen de una sesión finalizada. |
| **Precondiciones** | Existe una sesión finalizada. |
| **Pasos** | 1. Acceder a la vista de resultados de la sesión. |
| **Datos de entrada** | Sesión finalizada. |
| **Resultado esperado** | Se muestran la fecha de ejecución y la duración efectiva de la sesión, excluyendo los tiempos de pausa. |
| **Resultado real** | Se muestran los resultados de la sesión que se hizo. |
| **Estado** | PASS |

**Evidencia:**
<img width="1920" height="899" alt="image" src="https://github.com/user-attachments/assets/697befd4-ce9b-4135-bc62-5544d7d74f17" />

---

## PA-RES-002 — Gráfica de centro de masa en el tiempo

| Campo | Detalle |
|---|---|
| **ID** | PA-RES-02 |
| **Descripción** | Verificar que el sistema presenta la gráfica de centro de masa utilizando los datos capturados por Kinect. |
| **Precondiciones** | La sesión posee datos válidos registrados por Kinect. |
| **Pasos** | 1. Acceder a la vista de resultados. 2. Revisar la gráfica. |
| **Datos de entrada** | Datos Kinect de la sesión. |
| **Resultado esperado** | La gráfica representa el tiempo en el eje horizontal y el centro de masa en el eje vertical. Si no existen datos, el sistema muestra un mensaje indicando la ausencia de información. |
| **Resultado real** | Al terminar la sesión se muestra el centro de masa mediante una gráfica, sabiendo así el movimiento que tuvo el cuerpo. |
| **Estado** | PASS |

**Evidencia:**
<img width="678" height="478" alt="image" src="https://github.com/user-attachments/assets/183eb2ff-8243-4980-b9b1-47a81e97805b" />

---

## PA-RES-003 — Comparativa con sesión anterior

| Campo | Detalle |
|---|---|
| **ID** | PA-RES-03 |
| **Descripción** | Verificar que el sistema permite comparar la sesión actual con la inmediatamente anterior del paciente. |
| **Precondiciones** | El paciente posee al menos una sesión previa. |
| **Pasos** | 1. Acceder a la vista de resultados de la sesión actual. |
| **Datos de entrada** | Paciente con sesiones previas. |
| **Resultado esperado** | Se muestran en un mismo contexto visual la duración y los datos del centro de masa de ambas sesiones. Si no existe una sesión anterior, el sistema informa que no hay datos para comparar. |
| **Resultado real** | Se pueden comparar solo si hay 2 sesiones, en caso de no haber 1 anterior no se puede hacer la comparación. |
| **Estado** | PASS |

**Evidencia:**
<img width="653" height="409" alt="image" src="https://github.com/user-attachments/assets/2e830569-7397-4a45-80e3-9dee5e2c01ae" />
<img width="658" height="314" alt="image" src="https://github.com/user-attachments/assets/651229a0-c047-4ee3-b0a5-f50e2c0014e5" />

---

## PA-RES-004 — Notas clínicas del especialista

| Campo | Detalle |
|---|---|
| **ID** | PA-RES-04 |
| **Descripción** | Verificar que el Especialista puede registrar y editar notas clínicas de una sesión. |
| **Precondiciones** | La sesión se encuentra finalizada. |
| **Pasos** | 1. Acceder a la vista de resultados. 2. Escribir una nota clínica. 3. Guardar. 4. Editar la nota. |
| **Datos de entrada** | Texto libre. |
| **Resultado esperado** | Las notas se almacenan correctamente, permanecen editables en consultas posteriores y no modifican los resultados registrados de la sesión. |
| **Resultado real** | Se lograron almacenar de manera correcta las notas. |
| **Estado** | PASS |

**Evidencia:**
<img width="668" height="436" alt="image" src="https://github.com/user-attachments/assets/0ed2cf30-4a8d-49a9-bfd1-cf8f1087c8b8" />

---

## PA-RES-005 — Generar reporte PDF desde resultados

| Campo | Detalle |
|---|---|
| **ID** | PA-RES-05 |
| **Descripción** | Verificar que el Especialista puede iniciar la generación del reporte PDF desde la vista de resultados. |
| **Precondiciones** | La sesión ha finalizado y posee resultados disponibles. |
| **Pasos** | 1. Acceder a la vista de resultados. 2. Seleccionar **Generar reporte**. |
| **Datos de entrada** | Sesión con resultados. |
| **Resultado esperado** | El sistema redirige a la vista de previsualización del reporte con los datos de la sesión precargados. |
| **Resultado real** | Existe la opción de generar y descargar un PDF con el reporte de la sesión. |
| **Estado** | PASS |

**Evidencia:**
<img width="1227" height="930" alt="image" src="https://github.com/user-attachments/assets/fa960c9d-96ca-476e-9363-2bfd7fbfda54" />

---

## 10. Historial de Sesiones (HIST)

## PA-HIST-001 — Listar sesiones por paciente

| Campo | Detalle |
|---|---|
| **ID** | PA-HIST-01 |
| **Descripción** | Verificar que el historial muestra todas las sesiones del paciente ordenadas cronológicamente. |
| **Precondiciones** | El paciente posee al menos una sesión registrada. |
| **Pasos** | 1. Acceder al historial del paciente. |
| **Datos de entrada** | Paciente con sesiones registradas. |
| **Resultado esperado** | El historial muestra las sesiones desde la más reciente hasta la más antigua, indicando al menos la fecha y duración de cada una. |
| **Resultado real** | Se puede ver el historial de sesiones por cada paciente. |
| **Estado** | PASS |

**Evidencia:**
<img width="1647" height="564" alt="image" src="https://github.com/user-attachments/assets/4ad5dd91-f376-4449-9064-b59f42b975dc" />

---

## PA-HIST-002 — Filtrar historial por rango de fechas
| Campo | Detalle |
|---|---|
| **ID** | PA-HIST-02 |
| **Descripción** | Verificar que el historial puede filtrarse por un rango de fechas. |
| **Precondiciones** | El Especialista se encuentra en el historial de un paciente. |
| **Pasos** | 1. Seleccionar una fecha de inicio. 2. Seleccionar una fecha de fin. 3. Aplicar el filtro. |
| **Datos de entrada** | Fecha inicial y fecha final válidas. |
| **Resultado esperado** | Se muestran únicamente las sesiones comprendidas dentro del rango seleccionado. Si no existen resultados se informa explícitamente y el sistema valida que la fecha inicial no sea posterior a la final. |
| **Resultado real** | Se logró hacer el filtro por fechas. |
| **Estado** | PASS |

**Evidencia:**
<img width="1609" height="288" alt="image" src="https://github.com/user-attachments/assets/6a8a72a2-2f82-491d-8694-044f3e407953" />

---

## PA-HIST-003 — Acceso directo a vista de resultados

| Campo | Detalle |
|---|---|
| **ID** | PA-HIST-03 |
| **Descripción** | Verificar que el Especialista puede acceder a la vista de resultados desde el historial de sesiones. |
| **Precondiciones** | Existe al menos una sesión registrada en el historial. |
| **Pasos** | 1. Acceder al historial del paciente. 2. Seleccionar una sesión. |
| **Datos de entrada** | Sesión registrada. |
| **Resultado esperado** | El sistema redirige a la vista de resultados correspondiente exactamente a la sesión seleccionada. |
| **Resultado real** | Se visualiza la existencia de un botón para ver los resultados de la sesión. |
| **Estado** | PASS |

**Evidencia**

<img width="1123" height="827" alt="image" src="https://github.com/user-attachments/assets/5a24bdf4-4871-40fd-9651-c550af677412" />

---

## 11. Generación de Reporte PDF (REP)

## PA-REP-001 — Previsualización del reporte

| Campo | Detalle |
|---|---|
| **ID** | PA-REP-01 |
| **Descripción** | Verificar que el sistema muestra una previsualización completa del reporte antes de su exportación. |
| **Precondiciones** | Existe una sesión finalizada con resultados disponibles. |
| **Pasos** | 1. Acceder a la opción **Generar reporte** desde los resultados de una sesión. 2. Revisar la previsualización. |
| **Datos de entrada** | Sesión con resultados disponibles. |
| **Resultado esperado** | La previsualización muestra los datos del paciente, especialista, parámetros de la sesión, gráfica de centro de masa, comparativa con la sesión anterior (si existe) y notas clínicas. El contenido coincide con el que se exportará en el PDF. |
| **Resultado real** | No hay una previsualización en sí, son los datos de la sesión, pero cambian los colores de fondo. |
| **Estado** | FAIL |

---

## PA-REP-002 — Exportar / descargar reporte PDF

| Campo | Detalle |
|---|---|
| **ID** | PA-REP-02 |
| **Descripción** | Verificar que el Especialista puede descargar correctamente el reporte en formato PDF. |
| **Precondiciones** | Se visualiza la previsualización del reporte. |
| **Pasos** | 1. Confirmar la generación del reporte. 2. Descargar el archivo PDF. |
| **Datos de entrada** | Reporte listo para exportación. |
| **Resultado esperado** | El sistema genera y descarga un archivo PDF idéntico a la previsualización, con un nombre que identifica al paciente y la fecha de la sesión. Cada descarga genera un nuevo registro de trazabilidad. |
| **Resultado real** | Se descarga del PDF con éxito. |
| **Estado** | PASS |

**Evidencia:**
<img width="298" height="250" alt="image" src="https://github.com/user-attachments/assets/169eff9a-34f2-473e-8524-58c473e9017e" />

---

## PA-REP-003 — Trazabilidad de generación de reporte

| Campo | Detalle |
|---|---|
| **ID** | PA-REP-03 |
| **Descripción** | Verificar que toda generación o descarga de un reporte queda registrada en la trazabilidad. |
| **Precondiciones** | Se ha generado o descargado un reporte PDF. |
| **Pasos** | 1. Generar o descargar un reporte. 2. Consultar el log de trazabilidad. |
| **Datos de entrada** | Reporte PDF generado. |
| **Resultado esperado** | El sistema registra el especialista, paciente, sesión asociada y timestamp. El registro es visible tanto en el log global como en el log propio del usuario. |
| **Resultado real** | Se generó el log con éxito. |
| **Estado** | PASS |


---

## 12. Mi Cuenta (CTA)

## PA-CTA-001 — Ver y editar datos de perfil

| Campo | Detalle |
|---|---|
| **ID** | PA-CTA-01 |
| **Descripción** | Verificar que un usuario autenticado puede consultar y actualizar únicamente su propio perfil. |
| **Precondiciones** | El usuario ha iniciado sesión. |
| **Pasos** | 1. Acceder a **Mi cuenta**. 2. Modificar los datos permitidos. 3. Guardar los cambios. |
| **Datos de entrada** | Datos personales válidos. |
| **Resultado esperado** | El sistema actualiza el perfil, valida los campos obligatorios, impide modificar el rol del usuario y registra la acción en la trazabilidad. |
| **Resultado real** | No se logro actualizar los datos del perfil. |
| **Estado** | FAIL |

**Evidencia:**
<img width="817" height="878" alt="image" src="https://github.com/user-attachments/assets/18cd73ea-a13a-4dd5-bec5-6fa5dbbe40d9" />

---

## PA-CTA-002 — Cambiar contraseña

| Campo | Detalle |
|---|---|
| **ID** | PA-CTA-02 |
| **Descripción** | Verificar que un usuario autenticado puede cambiar su contraseña. |
| **Precondiciones** | El usuario ha iniciado sesión. |
| **Pasos** | 1. Acceder a **Cambiar contraseña**. 2. Ingresar la contraseña actual. 3. Ingresar y confirmar la nueva contraseña. 4. Guardar. |
| **Datos de entrada** | Contraseña actual válida y nueva contraseña que cumple la política de seguridad. |
| **Resultado esperado** | El sistema valida la contraseña actual, verifica los requisitos de seguridad de la nueva contraseña, actualiza la contraseña, muestra un mensaje de confirmación y registra la acción en la trazabilidad. |
| **Resultado real** | El sistema acepta el cambio, cierra el modal y redirige correctamente al dashboard. |
| **Estado** | PASS |

**Evidencia:**
<img width="492" height="610" alt="image" src="https://github.com/user-attachments/assets/40171e01-a65c-4616-910b-59654c147ccd" />

---

## PA-CTA-003 — Ver log de trazabilidad propio

| Campo | Detalle |
|---|---|
| **ID** | PA-CTA-03 |
| **Descripción** | Verificar que el usuario puede consultar únicamente su propio historial de acciones desde **Mi cuenta**. |
| **Precondiciones** | El usuario ha iniciado sesión. |
| **Pasos** | 1. Acceder a **Mi cuenta**. 2. Seleccionar **Ver historial**. |
| **Datos de entrada** | Usuario autenticado. |
| **Resultado esperado** | El sistema muestra exclusivamente los registros donde el usuario autenticado es el actor y no permite visualizar acciones de otros usuarios. |
| **Resultado real** |  |
| **Estado** | PASS |

**Evidencia:**
<img width="1123" height="827" alt="image" src="https://github.com/user-attachments/assets/52e8ce6c-8edf-42dd-827e-d7108c02f660" />

---
