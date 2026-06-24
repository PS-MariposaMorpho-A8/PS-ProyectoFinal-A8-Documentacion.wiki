# Pruebas de Funcionalidad

## Entorno de Pruebas (QA)

Las pruebas funcionales fueron ejecutadas en un entorno de pruebas controlado y compartido, 
accesible para todos los integrantes del equipo. Este entorno es independiente del entorno 
de desarrollo local, garantizando condiciones homogéneas durante la ejecución de los casos de prueba.

| Componente | URL |
|------------|-----|
| Frontend | https://ps-proyecto-final-a8-frontend.vercel.app |
| Backend / API (Swagger) | https://rehab-backend-qa.onrender.com/docs |

## Convenciones

| Campo | Descripción |
|---|---|
| **ID** | Identificador único del caso |
| **Descripción** | Objetivo concreto de la prueba |
| **Precondiciones** | Estado del sistema antes de ejecutar |
| **Pasos** | Secuencia de acciones del tester |
| **Datos de entrada** | Valores específicos utilizados |
| **Resultado esperado** | Comportamiento correcto del sistema |
| **Resultado real** | Lo que ocurrió al ejecutar |
| **Estado** | PASS / FAIL / BLOQUEADO |

**Prefijos de ID:**  
`AU` = Autenticación · `AC` = Control de Acceso · `DA` = Dashboard Admin · `GU` = Gestión de Usuarios · `TZ` = Trazabilidad · `PL` = Primer Login · `DE` = Dashboard Especialista · `GP` = Gestión de Pacientes · `CS` = Configuración de Sesión · `MC` = Mi Cuenta

**Tipos:** `FUNC` = Flujo funcional · `NEG` = Caso negativo / borde · `VAL` = Validación de interfaz

---

## 1. Autenticación

### TC-AU-FUNC-01 — Login exitoso como Superadmin

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-FUNC-01 |
| **Descripción** | Verificar que el sistema permite el ingreso con credenciales válidas de superadmin y redirige al dashboard correspondiente. |
| **Precondiciones** | El sistema está desplegado y accesible. El usuario no tiene sesión activa. |
| **Pasos** | 1. Navegar a la URL del sistema. 2. Verificar que el formulario de login carga con los campos vacíos. 3. Ingresar correo y contraseña válidos de superadmin. 4. Presionar el botón de ingreso. |
| **Datos de entrada** | Correo: `admin@local.test` · Contraseña: `Admin1234` |
| **Resultado esperado** | El sistema autentica al usuario y redirige a `/admin/dashboard`. La sesión queda activa. |
| **Resultado real** | El sistema autentica al usuario y redirige a `/admin/dashboard`. La sesión queda activa. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/5ee72ee3-61b6-4c5c-a62d-049972ea80f1" width="600"/>

---

### TC-AU-FUNC-02 — Persistencia de sesión al recargar página

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-FUNC-02 |
| **Descripción** | Verificar que la sesión del superadmin se mantiene activa al recargar la página (F5). |
| **Precondiciones** | El superadmin tiene sesión activa en el dashboard. |
| **Pasos** | 1. Con sesión activa en `/admin/dashboard`, presionar F5. 2. Observar si el sistema solicita login nuevamente o mantiene la sesión. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El sistema mantiene la sesión activa y muestra el dashboard sin solicitar nuevas credenciales. |
| **Resultado real** | El sistema mantiene la sesión activa y muestra el dashboard sin solicitar nuevas credenciales. |
| **Estado** | ✅ PASS|

**Evidencia:**

<img src="https://github.com/user-attachments/assets/2c996d83-4817-43ae-84cb-67a449611cdd" width="600"/>

---

### TC-AU-FUNC-03 — Cierre de sesión (logout)

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-FUNC-03 |
| **Descripción** | Verificar que el superadmin puede cerrar sesión correctamente y es redirigido al login. |
| **Precondiciones** | El superadmin tiene sesión activa. |
| **Pasos** | 1. Localizar la opción de cerrar sesión. 2. Ejecutar el logout. 3. Intentar navegar de vuelta a `/admin/dashboard` manualmente. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El sistema cierra la sesión y redirige a `/login`. Al intentar acceder al dashboard sin sesión, redirige nuevamente a `/login`. |
| **Resultado real** | El sistema cierra la sesión y redirige a `/login`. Al intentar acceder al dashboard sin sesión, redirige nuevamente a `/login`.  |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/4ed0a0d1-9e35-41b2-a616-babc9d342769" width="600"/>

---

### TC-AU-FUNC-04 — Visibilidad de contraseña (mostrar/ocultar)

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-FUNC-04 |
| **Descripción** | Verificar que el ícono dentro del campo contraseña permite alternar entre texto visible y oculto. |
| **Precondiciones** | El sistema muestra la pantalla de login. |
| **Pasos** | 1. Ingresar una contraseña en el campo. 2. Presionar el ícono de mostrar/ocultar. 3. Verificar que el texto es visible. 4. Presionar nuevamente el ícono. |
| **Datos de entrada** | Contraseña: `superadmin123` |
| **Resultado esperado** | La contraseña cambia entre texto visible y asteriscos. |
| **Resultado real** | Al presionar el ícono, la contraseña cambia entre texto visible y asteriscos. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/185500e7-3cab-45aa-83e1-9ee0a4354981" width="400"/>

---

### TC-AU-NEG-01 — Login con contraseña incorrecta

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-NEG-01 |
| **Descripción** | Verificar que el sistema muestra el mensaje de error correcto al ingresar contraseña incorrecta sin limpiar los campos. |
| **Precondiciones** | El sistema muestra la pantalla de login. |
| **Pasos** | 1. Ingresar un correo válido. 2. Ingresar una contraseña incorrecta. 3. Presionar el botón de ingreso. |
| **Datos de entrada** | Correo: `admin@local.test` · Contraseña: `wrongpassword` |
| **Resultado esperado** | Muestra "Correo o contraseña incorrectos" bajo el formulario. Los campos no se limpian. |
| **Resultado real** | El sistema muestra el mensaje "Correo o contraseña incorrectos". Los campos no se limpian. No se produce redirección. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/e394cbe4-0db2-402e-ad89-2bf3e932e2fe" width="400"/>

---

### TC-AU-NEG-02 — Login con correo inexistente

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-NEG-02 |
| **Descripción** | Verificar el comportamiento al ingresar un correo que no existe en el sistema. |
| **Precondiciones** | El sistema muestra la pantalla de login. |
| **Pasos** | 1. Ingresar un correo inexistente. 2. Ingresar cualquier contraseña. 3. Presionar el botón de ingreso. |
| **Datos de entrada** | Correo: `noexiste@rehab.pe` · Contraseña: `cualquier123` |
| **Resultado esperado** | Muestra "Correo o contraseña incorrectos". Los campos no se limpian. |
| **Resultado real** | El sistema muestra el mensaje "Correo o contraseña incorrectos". Los campos no se limpian. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/fc6ba752-f51f-4719-99bc-ed2a918db473" width="400"/>

---

### TC-AU-NEG-03 — Login con cuenta desactivada

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-NEG-03 |
| **Descripción** | Verificar que el sistema muestra el banner de advertencia al intentar ingresar con una cuenta desactivada. |
| **Precondiciones** | Existe un usuario con cuenta desactivada en el sistema. |
| **Pasos** | 1. Ingresar las credenciales de un usuario desactivado. 2. Presionar el botón de ingreso. |
| **Datos de entrada** | Correo: `especialista@rehab.pe` · Contraseña: `a@Kwv#62q` |
| **Resultado esperado** | Banner amarillo con "Tu cuenta está desactivada. Contacta al administrador." Sin redirección. |
| **Resultado real** | El sistema muestra el banner amarillo con el mensaje esperado. No se produce redirección. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/1f1aa57a-c3e4-4512-86f0-26f6bcf6388f" width="400"/>

---

### TC-AU-NEG-04 — Login con campos vacíos

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-NEG-04 |
| **Descripción** | Verificar que el sistema impide el envío del formulario con campos vacíos. |
| **Precondiciones** | El sistema muestra la pantalla de login con campos vacíos. |
| **Pasos** | 1. Dejar ambos campos vacíos. 2. Presionar el botón de ingreso. |
| **Datos de entrada** | Correo: *(vacío)* · Contraseña: *(vacía)* |
| **Resultado esperado** | Mensajes de validación bajo los campos requeridos. Sin llamada al backend. |
| **Resultado real** | El sistema muestra mensajes de validación bajo los campos requeridos. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/a4dd5ca2-a318-49dc-ba18-1e9b2999879c" width="400"/>

---

### TC-AU-NEG-05 — Login con formato de correo inválido

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-NEG-05 |
| **Descripción** | Verificar que el sistema valida el formato del correo electrónico antes de intentar autenticar. |
| **Precondiciones** | El sistema muestra la pantalla de login. |
| **Pasos** | 1. Ingresar texto sin formato de correo. 2. Ingresar una contraseña. 3. Presionar el botón de ingreso. |
| **Datos de entrada** | Correo: `superadmin_sin_arroba` · Contraseña: `superadmin123` |
| **Resultado esperado** | Mensaje de validación inline de formato inválido. Sin autenticación. |
| **Resultado real** | El sistema muestra un mensaje de validación inline. No se realiza autenticación. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/7e518de9-6125-451c-ba2d-635e55be2e4b" width="400"/>

---

### TC-AU-VAL-01 — Estado del botón durante autenticación

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-VAL-01 |
| **Descripción** | Verificar que el botón de ingreso se deshabilita y muestra indicador de carga durante la autenticación. |
| **Precondiciones** | El sistema muestra la pantalla de login. |
| **Pasos** | 1. Ingresar credenciales válidas. 2. Presionar el botón de ingreso. 3. Observar el estado del botón inmediatamente. |
| **Datos de entrada** | Correo: `admin@local.test` · Contraseña: `Admin1234` |
| **Resultado esperado** | El botón se deshabilita y muestra un spinner mientras se procesa la solicitud. |
| **Resultado real** | El botón se deshabilita y muestra un indicador de carga mientras se procesa la solicitud. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/b69c12bf-3be3-4c43-94a9-f7a4db94d6a8" width="400"/>

---

## 2. Control de Acceso por Roles

### TC-AC-FUNC-01 — Redirección a login desde ruta protegida sin sesión

| Campo | Detalle |
|---|---|
| **ID** | TC-AC-FUNC-01 |
| **Descripción** | Verificar que un usuario no autenticado es redirigido al login al intentar acceder a una ruta protegida. |
| **Precondiciones** | No hay sesión activa en el navegador. |
| **Pasos** | 1. Sin iniciar sesión, ingresar directamente `/admin/dashboard` en el navegador. |
| **Datos de entrada** | URL: `/admin/dashboard` |
| **Resultado esperado** | Redirige automáticamente a `/login`. No se muestra contenido del dashboard. |
| **Resultado real** |Redirige automáticamente a `/login`. No se muestra contenido del dashboard.|
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/7d0bbac5-682b-4c77-a4fd-e7f0e3fc6bac" width="600"/>

---

### TC-AC-FUNC-02 — Superadmin no puede acceder a rutas de especialista

| Campo | Detalle |
|---|---|
| **ID** | TC-AC-FUNC-02 |
| **Descripción** | Verificar que un superadmin autenticado no puede acceder a rutas del rol especialista. |
| **Precondiciones** | El superadmin tiene sesión activa. |
| **Pasos** | 1. Con sesión de superadmin activa, ingresar manualmente `/specialist/dashboard`. |
| **Datos de entrada** | URL: `/specialist/dashboard` |
| **Resultado esperado** | Redirige a `/admin/dashboard` con mensaje "No tienes permisos para acceder a esta sección." |
| **Resultado real** | Redirige a `/admin/dashboard` con mensaje "No tienes permisos para acceder a esta sección."  |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/7ef01dbd-cc37-4477-895e-685087faf69c" width="600"/>

---

### TC-AC-FUNC-03 — Acceso directo a rutas de admin con sesión activa

| Campo | Detalle |
|---|---|
| **ID** | TC-AC-FUNC-03 |
| **Descripción** | Verificar que el superadmin puede navegar entre rutas del área admin sin ser redirigido. |
| **Precondiciones** | El superadmin tiene sesión activa. |
| **Pasos** | 1. Con sesión activa, ingresar manualmente `/admin/users`. 2. Luego ingresar `/admin/logs`. |
| **Datos de entrada** | URLs: `/admin/users`, `/admin/logs` |
| **Resultado esperado** | Ambas rutas cargan correctamente sin errores de acceso. |
| **Resultado real** |Ambas rutas cargan correctamente sin errores de acceso. |
| **Estado** | ✅ PASS  |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/aedd3518-1918-48ee-9b3d-2bae88ae7b14" width="600"/>


---

## 3. Dashboard Superadmin

### TC-DA-FUNC-01 — Visualización correcta de métricas del dashboard

| Campo | Detalle |
|---|---|
| **ID** | TC-DA-FUNC-01 |
| **Descripción** | Verificar que el dashboard muestra las cuatro métricas principales con valores numéricos. |
| **Precondiciones** | El superadmin tiene sesión activa y está en `/admin/dashboard`. |
| **Pasos** | 1. Observar las tarjetas de métricas. 2. Verificar que cada tarjeta muestra un valor numérico. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Tarjetas: Especialistas Activos, Pacientes Activos, Sesiones de la semana y Acciones recientes con valores numéricos. |
| **Resultado real** | Se muestran las cuatro tarjetas con valores numéricos correctamente. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/a48e7d4b-e874-467c-bcda-5f35618cd2a3" width="600"/>

---

### TC-DA-FUNC-02 — Visualización de actividad reciente

| Campo | Detalle |
|---|---|
| **ID** | TC-DA-FUNC-02 |
| **Descripción** | Verificar que la tabla de actividad reciente muestra hasta 8 entradas con los datos esperados. |
| **Precondiciones** | El superadmin está en `/admin/dashboard`. Existen acciones registradas. |
| **Pasos** | 1. Observar la sección de actividad reciente. 2. Contar las entradas. 3. Verificar las columnas. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Máximo 8 entradas con: usuario, acción y fecha/hora. |
| **Resultado real** | Se muestran máximo 8 entradas con usuario, acción y fecha/hora. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/369fdf08-3728-4ecd-b021-5c343715ab2e" width="600"/>

---

### TC-DA-FUNC-03 — Accesos rápidos del dashboard

| Campo | Detalle |
|---|---|
| **ID** | TC-DA-FUNC-03 |
| **Descripción** | Verificar que los botones de acceso rápido navegan a las secciones correctas. |
| **Precondiciones** | El superadmin está en `/admin/dashboard`. |
| **Pasos** | 1. Presionar "Gestionar usuarios". 2. Verificar URL. 3. Regresar. 4. Presionar "Log de trazabilidad". 5. Verificar URL. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | "Gestionar usuarios" → `/admin/users`. "Log de trazabilidad" → `/admin/logs`. |
| **Resultado real** | Ambos botones navegan a las URLs correctas. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/445a9485-802c-440d-a630-15a224921f8f" width="600"/>

<img src="https://github.com/user-attachments/assets/dd41aaa6-4e8d-4ece-89d4-af68e17e6913" width="600"/>

---

## 4. Gestión de Usuarios

### TC-GU-FUNC-01 — Visualización de la lista de usuarios

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-01 |
| **Descripción** | Verificar que la tabla de usuarios carga correctamente con las columnas esperadas. |
| **Precondiciones** | El superadmin está en `/admin/users`. |
| **Pasos** | 1. Observar la tabla. 2. Verificar columnas. 3. Verificar paginación. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Columnas: nombre, correo, rol, estado y fecha de creación. Datos paginados. |
| **Resultado real** | La tabla muestra las columnas esperadas con datos paginados y legibles. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/577b0190-31a7-41a9-b908-ccf6f9b94766" width="600"/>

---

### TC-GU-FUNC-02 — Crear usuario especialista con datos válidos

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-02 |
| **Descripción** | Verificar que el superadmin puede registrar un nuevo usuario especialista con todos los campos válidos. Nota: la contraseña es generada automáticamente por el sistema; el superadmin no la ingresa manualmente. |
| **Precondiciones** | El superadmin está en `/admin/users`. |
| **Pasos** | 1. Presionar el botón de crear usuario. 2. Completar el paso 1 del modal. 3. Completar el paso 2. 4. Usar el botón de generar contraseña. 5. Confirmar la creación. |
| **Datos de entrada** | Nombres: `María` · Apellidos: `López Torres` · Correo: `mlopez@rehab.pe` · Contraseña: `8FBHj$p!XW` (generada) · Rol: `Especialista` · DNI: `74123456` · Teléfono: `987000111` · Género: `Femenino` · Fecha de nacimiento: `01/01/2000` |
| **Resultado esperado** | El usuario aparece en la tabla con estado "Activo". El modal se cierra sin errores. |
| **Resultado real** | El usuario aparece en la tabla con estado "Activo". El modal se cierra sin errores. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/9d0b5414-960c-4cd3-9480-acb8b35c17f3" width="500"/>

<img src="https://github.com/user-attachments/assets/93f8aafc-1b2a-479c-9d39-59e87b254e98" width="500"/>

<img src="https://github.com/user-attachments/assets/dd1abb77-3f9d-42a9-94c9-8ec6e7e74da8" width="600"/>

---

### TC-GU-FUNC-03 — Editar datos de un usuario existente

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-03 |
| **Descripción** | Verificar que el superadmin puede editar el nombre de un usuario existente. |
| **Precondiciones** | Existe al menos un usuario especialista en la lista. |
| **Pasos** | 1. Localizar un usuario. 2. Abrir el modal de edición. 3. Modificar el apellido. 4. Confirmar los cambios. |
| **Datos de entrada** | Apellido editado: `López Sánchez` |
| **Resultado esperado** | La tabla refleja el nombre actualizado. El correo no es editable. |
| **Resultado real** | Al hacer clic en "Guardar cambios" no se realiza ninguna acción. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/20a84d60-3c49-4b38-9a1c-649d017ccffb" width="500"/>

---

### TC-GU-FUNC-04 — Desactivar una cuenta de usuario

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-04 |
| **Descripción** | Verificar que el superadmin puede desactivar un usuario con confirmación previa. |
| **Precondiciones** | Existe un usuario con estado "Activo". |
| **Pasos** | 1. Localizar un usuario activo. 2. Presionar desactivar. 3. Verificar el modal de confirmación. 4. Confirmar. |
| **Datos de entrada** | Usuario activo a desactivar. |
| **Resultado esperado** | Modal de confirmación previo. Tras confirmar, usuario con estado "Inactivo". |
| **Resultado real** | El modal de confirmación aparece y el usuario pasa a "Inactivo". Sin embargo, al confirmar también se abre el panel de edición del especialista. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/f7ae4d8f-0e5d-48c6-8a4e-10e14e79eec0" width="400"/>

<img src="https://github.com/user-attachments/assets/80358662-c0a3-4975-84f3-1a049653b247" width="500"/>

---

### TC-GU-FUNC-05 — Reactivar una cuenta de usuario desactivada

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-05 |
| **Descripción** | Verificar que el superadmin puede reactivar un usuario previamente desactivado. |
| **Precondiciones** | Existe un usuario con estado "Inactivo". |
| **Pasos** | 1. Localizar un usuario inactivo. 2. Presionar activar. 3. Confirmar en el modal. |
| **Datos de entrada** | Usuario inactivo a reactivar. |
| **Resultado esperado** | El usuario aparece con estado "Activo". |
| **Resultado real** | El usuario pasa a "Activo", pero al ejecutar la acción también se abre el panel de edición. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/897da5bd-56a6-447a-9148-c9a5d4e3c4f4" width="600"/>

<img src="https://github.com/user-attachments/assets/fa93b9ba-557f-4490-ba2e-482d6bdf096a" width="400"/>

<img src="https://github.com/user-attachments/assets/bce2ea9d-0c61-422d-8670-f2fa611efae1" width="600"/>

---

### TC-GU-FUNC-06 — Buscar usuario por nombre en tiempo real

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-06 |
| **Descripción** | Verificar que el buscador filtra usuarios por nombre en tiempo real. |
| **Precondiciones** | La tabla tiene al menos dos usuarios con nombres distintos. |
| **Pasos** | 1. Escribir parte del nombre en el buscador. 2. Observar la tabla mientras se escribe. |
| **Datos de entrada** | Primeras letras de un usuario conocido. |
| **Resultado esperado** | La tabla se filtra dinámicamente con los usuarios coincidentes. |
| **Resultado real** | La tabla se filtra dinámicamente mostrando solo los usuarios cuyo nombre coincide. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/ab6f4a0b-e399-4643-b2b1-22d5bc2eb7e8" width="600"/>

---

### TC-GU-FUNC-07 — Filtrar usuarios por estado

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-07 |
| **Descripción** | Verificar que el filtro por estado muestra solo activos o solo inactivos según la selección. |
| **Precondiciones** | Existen usuarios activos e inactivos. |
| **Pasos** | 1. Seleccionar filtro "Activo". 2. Verificar. 3. Seleccionar "Inactivo". 4. Verificar. |
| **Datos de entrada** | Filtro: `Activo`, luego `Inactivo` |
| **Resultado esperado** | Cada filtro muestra únicamente los usuarios en el estado correspondiente. |
| **Resultado real** | Con "Activo" solo aparecen activos. Con "Inactivo" solo aparecen inactivos. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/4aacefe2-3ea3-4fb8-a317-2275209ab2ee" width="600"/>

<img src="https://github.com/user-attachments/assets/3b3ab141-81ce-4c64-bbbb-93f8d4804de8" width="600"/>

---

### TC-GU-NEG-01 — Crear usuario con correo duplicado

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-NEG-01 |
| **Descripción** | Verificar que el sistema impide crear un usuario con un correo ya registrado. |
| **Precondiciones** | Existe un usuario con correo conocido. |
| **Pasos** | 1. Abrir el modal de creación. 2. Completar todos los campos con el correo de un usuario existente. 3. Confirmar. |
| **Datos de entrada** | Nombres: `Lucia` · Apellidos: `López Torres` · Correo: `mlopez@rehab.pe` · Contraseña: `bzjR4#PZhm` · Rol: `Especialista` · DNI: `74123457` · Teléfono: `987000222` · Género: `Femenino` · Fecha de nacimiento: `01/01/2002` |
| **Resultado esperado** | Mensaje de error indicando que el correo ya está en uso. El usuario no se crea. |
| **Resultado real** | El sistema pasa a revisar datos pero al confirmar no realiza ninguna acción ni muestra mensaje de error. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/e48fbd7a-60e6-4d3d-b654-bd2c129dea0c" width="500"/>

---

### TC-GU-NEG-02 — Crear usuario con correo en formato inválido

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-NEG-02 |
| **Descripción** | Verificar que el sistema valida el formato del correo al crear un usuario. |
| **Precondiciones** | El modal de creación está abierto. |
| **Pasos** | 1. Ingresar texto sin formato de correo. 2. Completar los demás campos. 3. Intentar guardar. |
| **Datos de entrada** | Nombres: `Lucia` · Apellidos: `López Torres` · Correo: `correo_sin_arroba` · Contraseña: `bY2W7!vPu$` · Rol: `Especialista` · DNI: `74123457` · Teléfono: `987000222` · Género: `Femenino` · Fecha de nacimiento: `01/01/2002` |
| **Resultado esperado** | Mensaje de error de formato inline. El usuario no se crea. |
| **Resultado real** | El sistema muestra un mensaje de error de formato inline. El usuario no se crea. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/14902c04-4fc3-4307-9dd1-febfaf028da8" width="500"/>

---

### TC-GU-NEG-03 — Crear usuario con nombre demasiado corto

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-NEG-03 |
| **Descripción** | Verificar que el sistema rechaza nombres con menos de 2 caracteres. |
| **Precondiciones** | El modal de creación está abierto. |
| **Pasos** | 1. Ingresar `A` en el campo nombre. 2. Completar los demás campos. 3. Intentar guardar. |
| **Datos de entrada** | Nombres: `A` · Apellidos: `López Torres` · Correo: `mtorres@rehab.pe` · Contraseña: `vGBn7KJG*V` · Rol: `Especialista` · DNI: `74123457` · Teléfono: `987000222` · Género: `Femenino` · Fecha de nacimiento: `01/01/2002` |
| **Resultado esperado** | Error inline indicando que el nombre debe tener al menos 2 caracteres. |
| **Resultado real** | El sistema muestra el error inline indicando mínimo 2 caracteres. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/becd440b-6e82-4461-9d67-cec6c2d23cdc" width="500"/>

---

### TC-GU-NEG-04 — Intentar eliminar un usuario

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-NEG-04 |
| **Descripción** | Verificar que el sistema no ofrece la opción de eliminar usuarios de forma permanente. |
| **Precondiciones** | El superadmin está en `/admin/users` con la lista visible. |
| **Pasos** | 1. Revisar todas las acciones disponibles por usuario. 2. Buscar opción de eliminación permanente. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | No existe botón de eliminación permanente. Solo activar/desactivar y editar. |
| **Resultado real** | No existe ningún botón de eliminación. Solo se ofrecen activar/desactivar y editar. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/5ed7169c-88b3-46a1-a510-6240518ee8e0" width="600"/>

---

### TC-GU-VAL-01 — Correo y contraseña no editables en modal de edición

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-VAL-01 |
| **Descripción** | Verificar que el modal de edición no permite modificar el correo ni la contraseña. |
| **Precondiciones** | El superadmin abre el modal de edición de un usuario. |
| **Pasos** | 1. Presionar "Editar" sobre un usuario. 2. Observar los campos disponibles. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Sin campos editables para correo ni contraseña. Solo nombre y apellido modificables. |
| **Resultado real** | El modal no muestra campos editables para correo ni contraseña. Solo nombre y apellido son modificables. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/d9d076b9-15f5-4f12-83cc-1cd6cc3a5d22" width="500"/>

---

## 5. Trazabilidad (Audit Logs)

### TC-TZ-FUNC-01 — Visualización de la tabla de logs

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-01 |
| **Descripción** | Verificar que la tabla de trazabilidad carga con todas las columnas esperadas. |
| **Precondiciones** | El superadmin está en `/admin/logs`. |
| **Pasos** | 1. Navegar a la sección de logs. 2. Observar la tabla. 3. Verificar columnas. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Columnas: usuario, rol, tipo de acción, entidad afectada, IP y fecha/hora. Registros paginados. |
| **Resultado real** | La tabla muestra todas las columnas esperadas con registros paginados. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/1eb9319b-c683-439c-8139-bf3c1bc48300" width="600"/>

---

### TC-TZ-FUNC-02 — Filtrar logs por tipo de acción

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-02 |
| **Descripción** | Verificar que el filtro por tipo de acción muestra solo los registros del tipo seleccionado. |
| **Precondiciones** | La tabla tiene registros de distintos tipos. |
| **Pasos** | 1. Seleccionar filtro "Login/Logout". 2. Verificar. 3. Cambiar a "Sesión". 4. Verificar. |
| **Datos de entrada** | Filtros: `Login/Logout`, `Sesión` |
| **Resultado esperado** | Cada filtro muestra únicamente los registros del tipo seleccionado. |
| **Resultado real** | Los filtros no muestran las acciones correspondientes. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/abe02e0e-dc67-4b77-8d11-b1d14e6ac17d" width="600"/>

---

### TC-TZ-FUNC-03 — Filtrar logs por rango de fechas

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-03 |
| **Descripción** | Verificar que el filtro por rango de fechas acota correctamente los registros. |
| **Precondiciones** | Existen registros de al menos dos fechas distintas. |
| **Pasos** | 1. Ingresar fecha inicio. 2. Ingresar fecha fin. 3. Aplicar filtro. 4. Verificar registros. |
| **Datos de entrada** | Fecha inicio y fin con registros conocidos. |
| **Resultado esperado** | Solo registros dentro del rango ingresado. |
| **Resultado real** | No se actualizan los registros según el rango de fecha. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/d92c741b-d17f-45e5-84f7-cce37c10790c" width="600"/>

---

### TC-TZ-FUNC-04 — Exportar logs a CSV

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-04 |
| **Descripción** | Verificar que el botón de exportación genera y descarga un archivo CSV con los logs visibles. |
| **Precondiciones** | El superadmin está en `/admin/logs` con registros visibles. |
| **Pasos** | 1. Presionar "Exportar CSV". 2. Verificar la descarga. 3. Abrir el archivo. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Archivo `audit_logs_YYYY-MM-DD.csv` con columnas: usuario, rol, tipo de acción, entidad afectada, IP y fecha/hora. |
| **Resultado real** | Se descarga el archivo `.csv` con el nombre y columnas esperadas. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/c2019511-80e1-4a78-baf1-ce2e9d298b66" width="600"/>

<img src="https://github.com/user-attachments/assets/bd2564b2-0d71-4d0c-bb5c-2c3dbfbe6902" width="600"/>

---

### TC-TZ-FUNC-05 — Exportar logs a PDF

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-05 |
| **Descripción** | Verificar que el botón de exportación PDF genera un documento con el formato correcto. |
| **Precondiciones** | El superadmin está en `/admin/logs` con registros visibles. |
| **Pasos** | 1. Presionar "Exportar PDF". 2. Verificar descarga. 3. Revisar contenido. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | PDF con título, fecha de generación, nombre del superadmin y tabla de registros por fecha descendente. |
| **Resultado real** | No se realiza la descarga del PDF. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/d286d9ce-e87a-4f8b-8cd7-7c36feabd6f2" width="600"/>

---

### TC-TZ-FUNC-06 — Registro automático del evento login

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-06 |
| **Descripción** | Verificar que al iniciar sesión el sistema registra automáticamente el evento `login` en el log. |
| **Precondiciones** | El superadmin puede acceder al log. |
| **Pasos** | 1. Cerrar sesión. 2. Iniciar sesión nuevamente. 3. Navegar al log. 4. Buscar el registro más reciente. |
| **Datos de entrada** | Credenciales del superadmin. |
| **Resultado esperado** | Registro con tipo `login`, nombre del superadmin y timestamp del ingreso. |
| **Resultado real** | El log muestra el registro con tipo `login`, nombre del superadmin y timestamp. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/22171c51-eeda-4842-930a-30b81d5e8fce" width="600"/>

---

### TC-TZ-FUNC-07 — Registro automático del evento logout

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-07 |
| **Descripción** | Verificar que al cerrar sesión el sistema registra automáticamente el evento `logout`. |
| **Precondiciones** | El superadmin tiene sesión activa y puede acceder al log. |
| **Pasos** | 1. Cerrar sesión. 2. Iniciar sesión nuevamente. 3. Revisar el log. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Registro con tipo `logout` y timestamp del cierre. |
| **Resultado real** | No se registran los eventos logout. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/b11b52b1-b677-4d7f-957a-01d69c358361" width="600"/>

---

### TC-TZ-FUNC-08 — Registro automático al crear usuario

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-08 |
| **Descripción** | Verificar que la creación de un usuario genera automáticamente un registro `create_user`. |
| **Precondiciones** | El superadmin puede crear usuarios y acceder al log. |
| **Pasos** | 1. Crear un nuevo usuario (TC-GU-FUNC-02). 2. Navegar al log. 3. Revisar el registro más reciente. |
| **Datos de entrada** | Usuario creado en TC-GU-FUNC-02. |
| **Resultado esperado** | Registro con tipo `create_user`, nombre del usuario creado y timestamp. |
| **Resultado real** | El log muestra el registro con tipo `create_user`, nombre del usuario y timestamp. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/7e81985a-2b5f-4af3-990f-15566f704559" width="600"/>

---

### TC-TZ-NEG-01 — Filtrar logs con rango de fechas invertido

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-NEG-01 |
| **Descripción** | Verificar el comportamiento al ingresar fecha de inicio posterior a la fecha de fin. |
| **Precondiciones** | El superadmin está en `/admin/logs`. |
| **Pasos** | 1. Ingresar fecha inicio posterior a la fecha fin. 2. Aplicar el filtro. |
| **Datos de entrada** | Fecha inicio: `2026-06-20` · Fecha fin: `2026-06-10` |
| **Resultado esperado** | Mensaje de error de validación o tabla vacía con mensaje indicativo. Sin error crítico. |
| **Resultado real** | No se muestra ningún mensaje de validación y no se muestran datos. Las modificaciones en el filtro no tienen efecto. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/7ac51332-a016-4c10-bdee-527ff749f242" width="600"/>

---

## 6. Primer Login — Cambio de Contraseña Temporal

### TC-PL-FUNC-01 — Modal de cambio de contraseña al primer ingreso

| Campo | Detalle |
|---|---|
| **ID** | TC-PL-FUNC-01 |
| **Descripción** | Verificar que al iniciar sesión con una cuenta nueva el sistema muestra el modal de cambio de contraseña temporal. |
| **Precondiciones** | Cuenta de especialista recién creada que nunca ha iniciado sesión. |
| **Pasos** | 1. Iniciar sesión con las credenciales de la cuenta nueva. 2. Observar si aparece el modal. |
| **Datos de entrada** | Credenciales de cuenta nueva con contraseña temporal. |
| **Resultado esperado** | El sistema muestra automáticamente el `FirstLoginModal` antes de acceder al dashboard. |
| **Resultado real** | El sistema muestra automáticamente el modal de cambio de contraseña. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/1565795f-e7d6-4e1a-8fcf-4c949e543f0f" width="500"/>

---

### TC-PL-FUNC-02 — Cambio exitoso de contraseña temporal

| Campo | Detalle |
|---|---|
| **ID** | TC-PL-FUNC-02 |
| **Descripción** | Verificar que el especialista puede cambiar la contraseña temporal y acceder al dashboard. |
| **Precondiciones** | El modal de cambio está visible tras el primer login. |
| **Pasos** | 1. Ingresar la contraseña temporal. 2. Ingresar nueva contraseña válida. 3. Confirmarla. 4. Guardar. |
| **Datos de entrada** | Contraseña actual: *(temporal)* · Nueva: `Rehab2024!` · Confirmación: `Rehab2024!` |
| **Resultado esperado** | El sistema acepta el cambio, cierra el modal y redirige a `/specialist/dashboard`. |
| **Resultado real** | El sistema acepta el cambio, cierra el modal y redirige correctamente al dashboard. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/11c03274-2cac-4548-96d6-c0a3ee9fd1f6" width="500"/>

<img src="https://github.com/user-attachments/assets/505879f4-977d-494c-a090-c6e26e1990df" width="600"/>

---

### TC-PL-NEG-01 — Nueva contraseña y confirmación distintas

| Campo | Detalle |
|---|---|
| **ID** | TC-PL-NEG-01 |
| **Descripción** | Verificar que el sistema rechaza el cambio cuando nueva contraseña y confirmación no coinciden. |
| **Precondiciones** | El modal de cambio está visible. |
| **Pasos** | 1. Ingresar contraseña temporal. 2. Ingresar nueva contraseña. 3. Ingresar confirmación diferente. 4. Intentar guardar. |
| **Datos de entrada** | Nueva: `Rehab2024!` · Confirmación: `Rehab2025!` |
| **Resultado esperado** | Error inline indicando que las contraseñas no coinciden. Sin cambio. |
| **Resultado real** | El sistema muestra el error inline. No se realiza el cambio. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/a0ab73c2-422f-48be-94ba-5a4ce67832c2" width="500"/>

---

### TC-PL-NEG-02 — Nueva contraseña que no cumple requisitos

| Campo | Detalle |
|---|---|
| **ID** | TC-PL-NEG-02 |
| **Descripción** | Verificar que el sistema rechaza contraseña con menos de 8 caracteres o sin número. |
| **Precondiciones** | El modal de cambio está visible. |
| **Pasos** | 1. Ingresar contraseña temporal. 2. Ingresar `abc12`. 3. Repetir en confirmación. 4. Intentar guardar. |
| **Datos de entrada** | Nueva: `abc12` · Confirmación: `abc12` |
| **Resultado esperado** | Error inline indicando que no cumple requisitos mínimos. Sin cambio. |
| **Resultado real** | El sistema muestra el error inline. No se realiza el cambio. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/19b39fe9-fa25-4532-8fc9-795b749a8075" width="500"/>

---

### TC-PL-NEG-03 — Intentar omitir el cambio de contraseña

| Campo | Detalle |
|---|---|
| **ID** | TC-PL-NEG-03 |
| **Descripción** | Verificar que el sistema impide acceder al dashboard sin completar el cambio de contraseña. |
| **Precondiciones** | El modal está visible tras el primer login. |
| **Pasos** | 1. Con el modal visible, intentar cerrarlo o navegar manualmente al dashboard. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El modal se mantiene activo. No es posible acceder al dashboard sin completar el cambio. |
| **Resultado real** | El sistema mantiene el modal activo. No es posible omitir el cambio. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/204cddcc-2375-4c6d-9bb7-ffa181924a68" width="500"/>

---

## 7. Dashboard Especialista

### TC-DE-FUNC-01 — Saludo personalizado con nombre del especialista

| Campo | Detalle |
|---|---|
| **ID** | TC-DE-FUNC-01 |
| **Descripción** | Verificar que el dashboard muestra un saludo con el nombre del especialista autenticado. |
| **Precondiciones** | El especialista tiene sesión activa en `/specialist/dashboard`. |
| **Pasos** | 1. Observar la sección de saludo. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Saludo en formato "Dr. [NOMBRE APELLIDO]" coherente con la cuenta autenticada. |
| **Resultado real** | El saludo muestra "Dr. MARÍA LÓPEZ TORRES" correctamente. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/0c825466-b177-4cf6-b089-1586c8963a29" width="600"/>

---

### TC-DE-FUNC-02 — Visualización de métricas del dashboard

| Campo | Detalle |
|---|---|
| **ID** | TC-DE-FUNC-02 |
| **Descripción** | Verificar que las tarjetas de métricas muestran valores numéricos correctos. |
| **Precondiciones** | El especialista está en `/specialist/dashboard`. |
| **Pasos** | 1. Observar las tarjetas. 2. Verificar valores numéricos. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Métricas: Pacientes Activos, Pacientes Totales, Sesiones programadas y Sesiones Totales con valores numéricos. |
| **Resultado real** | Las cuatro métricas se muestran con valores numéricos correctamente. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/c6509e66-96f3-44ea-b997-f3a273546976" width="600"/>

---

### TC-DE-FUNC-03 — Lista de pacientes recientes

| Campo | Detalle |
|---|---|
| **ID** | TC-DE-FUNC-03 |
| **Descripción** | Verificar que la sección muestra máximo 5 pacientes recientes y cada uno es navegable. |
| **Precondiciones** | El especialista tiene pacientes registrados. |
| **Pasos** | 1. Observar la lista. 2. Contar entradas. 3. Presionar sobre un paciente. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Máximo 5 pacientes. Al presionar, navega a la ficha de detalle. |
| **Resultado real** | Se muestran máximo 5 pacientes y al presionar navega correctamente. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/9d58cedc-2c1b-475d-a53e-6ed4b20c0929" width="600"/>

---

### TC-DE-FUNC-04 — Accesos rápidos del dashboard de especialista

| Campo | Detalle |
|---|---|
| **ID** | TC-DE-FUNC-04 |
| **Descripción** | Verificar que los botones de acceso rápido navegan a las secciones correctas. |
| **Precondiciones** | El especialista está en `/specialist/dashboard`. |
| **Pasos** | 1. Presionar "Nuevo paciente". 2. Verificar URL. 3. Regresar. 4. Presionar "Nueva sesión". 5. Verificar URL. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | "Nuevo paciente" → `/specialist/patients`. "Nueva sesión" → `/specialist/sessions/config`. |
| **Resultado real** | Ambos botones navegan a las URLs correctas. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/cfc58963-93e9-44d8-bb74-bebdba552082" width="600"/>

<img src="https://github.com/user-attachments/assets/6a4a3a43-57ec-4683-afb8-9c046d6d56c8" width="600"/>

---

## 8. Gestión de Pacientes

### TC-GP-FUNC-01 — Visualización de la lista de pacientes

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-01 |
| **Descripción** | Verificar que la tabla de pacientes carga con las columnas esperadas y datos paginados. |
| **Precondiciones** | El especialista está en `/specialist/patients`. |
| **Pasos** | 1. Observar la tabla. 2. Verificar columnas. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Columnas: nombre, diagnóstico, edad, sesiones, última sesión y estado. Datos paginados. |
| **Resultado real** | La tabla muestra todas las columnas esperadas con datos paginados. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/793de955-80de-4eba-8eed-22c9da4766f6" width="600"/>

---

### TC-GP-FUNC-02 — Registrar un paciente con datos válidos

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-02 |
| **Descripción** | Verificar que el especialista puede registrar un nuevo paciente con todos los campos requeridos válidos. |
| **Precondiciones** | El especialista está en `/specialist/patients`. |
| **Pasos** | 1. Presionar crear paciente. 2. Completar datos del paciente. 3. Completar datos del apoderado. 4. Confirmar. |
| **Datos de entrada** | Nombre: `Juan` · Apellidos: `Quispe Mamani` · Nacimiento: `2012-03-15` · DNI: `30456789` · Diagnóstico: `ACV isquémico` · Género: `Masculino` · Apoderado: `Rosa Mamani` · DNI apoderado: `45678901` · Relación: `Madre` · Teléfono: `987111333` · Correo: `mamani@gmail.com` |
| **Resultado esperado** | El paciente aparece en la lista con estado "Activo". Sin errores. |
| **Resultado real** | El paciente aparece en la lista con estado "Activo". El formulario se cierra sin errores. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/88181675-5d4f-4c88-92ed-63b262894c8a" width="500"/>

<img src="https://github.com/user-attachments/assets/2dd6a267-9512-498c-a83e-b930a22e6c4e" width="600"/>

---

### TC-GP-FUNC-03 — Editar datos de un paciente existente

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-03 |
| **Descripción** | Verificar que el especialista puede editar datos de un paciente y los cambios se reflejan. |
| **Precondiciones** | Existe al menos un paciente registrado. |
| **Pasos** | 1. Presionar "Editar". 2. Modificar el diagnóstico. 3. Guardar. |
| **Datos de entrada** | Diagnóstico: `ACV isquémico con hemiparesia derecha` |
| **Resultado esperado** | La ficha refleja el diagnóstico actualizado. |
| **Resultado real** | La ficha del paciente refleja el diagnóstico actualizado. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/0491b379-62e9-4aa1-a5b6-fc4d3c0f51d9" width="600"/>

---

### TC-GP-FUNC-04 — Archivar un paciente activo

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-04 |
| **Descripción** | Verificar que el especialista puede archivar un paciente con confirmación previa. |
| **Precondiciones** | Existe un paciente con estado "Activo". |
| **Pasos** | 1. Localizar paciente activo. 2. Presionar "Archivar". 3. Verificar confirmación. 4. Confirmar. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Modal con nombre del paciente. Tras confirmar, estado "Archivado" sin eliminar historial. |
| **Resultado real** | El modal de confirmación aparece. Tras confirmar, el paciente queda "Archivado" y permanece en el historial. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/72ddf6f0-340f-4b55-bf7b-3cef11f6d40e" width="400"/>

<img src="https://github.com/user-attachments/assets/a9dd862c-12ef-4f3f-9760-56d74df36247" width="600"/>

---

### TC-GP-FUNC-05 — Reactivar un paciente archivado

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-05 |
| **Descripción** | Verificar que el especialista puede restaurar un paciente archivado a estado activo. |
| **Precondiciones** | Existe un paciente con estado "Archivado". |
| **Pasos** | 1. Filtrar por "Archivado". 2. Localizar paciente. 3. Presionar reactivar. 4. Confirmar. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El paciente regresa a estado "Activo". |
| **Resultado real** | No se puede reactivar un paciente archivado. No existe opción de reactivación. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/e245a9be-7ede-4c3d-aab9-596a0ab1df98" width="600"/>

---

### TC-GP-FUNC-06 — Buscar paciente por nombre en tiempo real

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-06 |
| **Descripción** | Verificar que el buscador filtra pacientes por nombre dinámicamente. |
| **Precondiciones** | Al menos dos pacientes con nombres distintos. |
| **Pasos** | 1. Escribir parte del nombre en el buscador. 2. Observar la tabla. |
| **Datos de entrada** | Primeras letras de un paciente conocido. |
| **Resultado esperado** | Tabla filtrada en tiempo real con los pacientes coincidentes. |
| **Resultado real** | La tabla se filtra en tiempo real mostrando los pacientes cuyo nombre coincide. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/180a54eb-7178-4d17-b002-c28050b5413c" width="600"/>

<img src="https://github.com/user-attachments/assets/f4d8fe8f-29e1-4110-aa27-74bc2a2769dd" width="600"/>

---

### TC-GP-FUNC-07 — Filtrar pacientes por estado

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-07 |
| **Descripción** | Verificar que el filtro por estado muestra correctamente activos, archivados o todos. |
| **Precondiciones** | Existen pacientes activos y archivados. |
| **Pasos** | 1. Filtro "Activo". 2. Verificar. 3. Filtro "Archivado". 4. Verificar. 5. Filtro "Todos". |
| **Datos de entrada** | Filtros: `Activo`, `Archivado`, `Todos` |
| **Resultado esperado** | Cada filtro muestra únicamente los pacientes del estado correspondiente. |
| **Resultado real** | Cada filtro muestra correctamente los pacientes del estado correspondiente. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/e63a3630-12e3-4ffb-bb25-10d45fa7c93b" width="600"/>

<img src="https://github.com/user-attachments/assets/9390f306-2d2e-45cd-8681-abe873e5bba4" width="600"/>

---

### TC-GP-FUNC-08 — Ver ficha individual de paciente

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-08 |
| **Descripción** | Verificar que la ficha de paciente muestra correctamente todas sus secciones. |
| **Precondiciones** | Existe al menos un paciente registrado. |
| **Pasos** | 1. Acceder a la ficha. 2. Verificar cabecera. 3. Revisar pestaña apoderado. 4. Revisar historial de sesiones. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Cabecera con nombre, DNI, género, edad, diagnóstico y estado. Pestañas de apoderado e historial correctas. |
| **Resultado real** | La cabecera y ambas pestañas cargan correctamente con la información esperada. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/91291415-3937-4778-8948-f71b1c7cf96f" width="600"/>

---

### TC-GP-FUNC-09 — Edad calculada automáticamente desde fecha de nacimiento

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-09 |
| **Descripción** | Verificar que la edad en la ficha es calculada correctamente desde la fecha de nacimiento. |
| **Precondiciones** | Existe un paciente con fecha de nacimiento conocida. |
| **Pasos** | 1. Acceder a la ficha. 2. Verificar el campo edad. 3. Calcular manualmente. |
| **Datos de entrada** | `birth_date`: `2012-03-15` |
| **Resultado esperado** | Edad coincide con el cálculo real a la fecha actual. |
| **Resultado real** | La edad mostrada coincide con la calculada manualmente. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/84e47382-820d-42f6-ba3c-989f3b80596a" width="500"/>

---

### TC-GP-NEG-01 — Crear paciente sin nombre

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-NEG-01 |
| **Descripción** | Verificar que el sistema impide registrar un paciente con nombre vacío. |
| **Precondiciones** | El formulario de creación está abierto. |
| **Pasos** | 1. Dejar nombre vacío. 2. Completar los demás campos. 3. Intentar guardar. |
| **Datos de entrada** | Nombre: *(vacío)* |
| **Resultado esperado** | Error de validación inline. El paciente no se registra. |
| **Resultado real** | El sistema muestra el error de validación inline. El paciente no se registra. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/a6cdebfc-f532-4d71-8c40-d023ab9891e4" width="500"/>

---

### TC-GP-NEG-02 — Crear paciente con DNI de longitud incorrecta

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-NEG-02 |
| **Descripción** | Verificar que el sistema rechaza un DNI con distinto a 8 dígitos. |
| **Precondiciones** | El formulario de creación está abierto. |
| **Pasos** | 1. Ingresar campos válidos. 2. Ingresar `1234567` (7 dígitos) en DNI. 3. Intentar guardar. |
| **Datos de entrada** | DNI: `1234567` |
| **Resultado esperado** | Error indicando que el DNI debe tener 8 dígitos. El paciente no se registra. |
| **Resultado real** | El sistema muestra el error de validación. El paciente no se registra. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/87c98df5-6d04-417a-a870-1a0eeff04cd4" width="350"/>

---

### TC-GP-NEG-03 — Crear paciente sin fecha de nacimiento

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-NEG-03 |
| **Descripción** | Verificar que el sistema impide registrar un paciente sin fecha de nacimiento. |
| **Precondiciones** | El formulario de creación está abierto. |
| **Pasos** | 1. Completar todos los campos excepto fecha de nacimiento. 2. Intentar guardar. |
| **Datos de entrada** | Fecha de nacimiento: *(vacía)* |
| **Resultado esperado** | Error de validación inline. El paciente no se registra. |
| **Resultado real** | El sistema muestra el error de validación inline. El paciente no se registra. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/336cbaee-61fc-4912-a730-4c896f17af05" width="350"/>

---

## 9. Configuración de Sesión

> **Nota:** Las pruebas de esta sección cubren únicamente la configuración y guardado de parámetros. Las pruebas de lanzamiento con Kinect están **BLOQUEADAS** por falta de acceso al dispositivo físico.

---

### TC-CS-FUNC-01 — Acceder al formulario de configuración de sesión

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-FUNC-01 |
| **Descripción** | Verificar que el formulario carga con todas sus secciones. |
| **Precondiciones** | El especialista está autenticado. |
| **Pasos** | 1. Navegar a `/specialist/sessions/config`. 2. Observar las secciones. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Secciones: Selección de paciente, Parámetros (sliders), Dispositivos y Planificación. |
| **Resultado real** | El formulario carga con todas las secciones esperadas. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/e6ebab9f-d06e-4b82-aa07-2f63f4e65575" width="600"/>

---

### TC-CS-FUNC-02 — Selector de paciente solo muestra activos

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-FUNC-02 |
| **Descripción** | Verificar que el selector solo muestra pacientes con estado activo. |
| **Precondiciones** | Existen pacientes activos y archivados. |
| **Pasos** | 1. Abrir el selector. 2. Revisar los disponibles. 3. Buscar si aparece algún archivado. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Solo pacientes activos. Los archivados no aparecen. |
| **Resultado real** | Aparece un paciente con estado archivado en el selector. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/ef98d085-3ee4-4f33-aba4-086514acfdf9" width="500"/>

---

### TC-CS-FUNC-03 — Configurar parámetros con sliders

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-FUNC-03 |
| **Descripción** | Verificar que los sliders funcionan dentro de sus rangos y actualizan el valor mostrado. |
| **Precondiciones** | El formulario está abierto. |
| **Pasos** | 1. Ajustar cada slider. 2. Verificar que el valor se actualiza visualmente. |
| **Datos de entrada** | Velocidad: `2.0` · Rocas: `20` · Monedas: `35` · Duración: `300s` · Sensibilidad: `7` |
| **Resultado esperado** | Cada slider acepta el valor dentro de su rango y lo muestra actualizado. |
| **Resultado real** | Cada slider acepta valores dentro del rango y lo muestra actualizado. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/dde83a3c-f030-4642-9f16-660b235aaa72" width="500"/>

---

### TC-CS-FUNC-04 — Guardar configuración como plantilla

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-FUNC-04 |
| **Descripción** | Verificar que el especialista puede guardar los parámetros como plantilla reutilizable. |
| **Precondiciones** | El formulario tiene parámetros definidos. |
| **Pasos** | 1. Configurar parámetros. 2. Presionar "Guardar como plantilla". 3. Ingresar nombre. 4. Confirmar. |
| **Datos de entrada** | Nombre: `Sesión inicial estándar` |
| **Resultado esperado** | Plantilla guardada y disponible en el selector. |
| **Resultado real** | La plantilla no queda guardada. El botón no realiza ninguna acción. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/0d7f09a1-afb6-4d6e-9bfc-e0da1eb66282" width="500"/>

---

### TC-CS-FUNC-05 — Cargar una plantilla existente

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-FUNC-05 |
| **Descripción** | Verificar que al seleccionar una plantilla los parámetros se autocompletan. |
| **Precondiciones** | Existe al menos una plantilla guardada. |
| **Pasos** | 1. Abrir el selector de plantillas. 2. Seleccionar una. 3. Verificar sliders actualizados. |
| **Datos de entrada** | Plantilla: `Sesión inicial estándar` |
| **Resultado esperado** | Todos los parámetros se actualizan con los valores de la plantilla. |
| **Resultado real** | Al no poder registrar plantillas no se puede acceder a ellas. No existe apartado de plantillas. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/18d5c48f-26d1-4344-9a3b-bf16ee6610cb" width="600"/>

---

### TC-CS-NEG-01 — Crear sesión sin seleccionar paciente

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-NEG-01 |
| **Descripción** | Verificar que el sistema impide avanzar sin paciente seleccionado. |
| **Precondiciones** | Formulario abierto con paciente sin seleccionar. |
| **Pasos** | 1. Dejar selector vacío. 2. Completar demás parámetros. 3. Intentar continuar. |
| **Datos de entrada** | Paciente: *(sin seleccionar)* |
| **Resultado esperado** | Mensaje de validación indicando que se debe seleccionar un paciente. |
| **Resultado real** | El sistema muestra mensaje de validación. No avanza al siguiente paso. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/83744637-5863-49f9-9322-1e4e001a104d" width="600"/>

---

### TC-CS-NEG-02 — Kinect como dispositivo no desactivable

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-NEG-02 |
| **Descripción** | Verificar que el dispositivo Kinect está siempre habilitado y no puede desactivarse. |
| **Precondiciones** | El formulario está abierto. |
| **Pasos** | 1. Localizar la sección de dispositivos. 2. Observar el toggle de Kinect. 3. Intentar desactivarlo. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Toggle de Kinect fijo y no desactivable. |
| **Resultado real** | El toggle puede activarse y desactivarse, aunque no se puede registrar una sesión sin él activado. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/b4efed01-21b7-4a65-b141-6bd3c209fd22" width="600"/>

---

## 10. Mi Cuenta

### TC-MC-FUNC-01 — Visualización de datos del perfil

| Campo | Detalle |
|---|---|
| **ID** | TC-MC-FUNC-01 |
| **Descripción** | Verificar que Mi Cuenta muestra los datos del especialista autenticado. |
| **Precondiciones** | El especialista tiene sesión activa y accede al perfil. |
| **Pasos** | 1. Navegar a Mi Cuenta. 2. Observar los datos. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Se muestran nombre, correo y rol coherentes con la cuenta. |
| **Resultado real** | Se muestran nombre, correo y rol del especialista autenticado. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/460742f3-7087-4557-ba60-7c581d90157d" width="600"/>

---

### TC-MC-FUNC-02 — Cambio de contraseña desde el perfil

| Campo | Detalle |
|---|---|
| **ID** | TC-MC-FUNC-02 |
| **Descripción** | Verificar que el especialista puede cambiar su contraseña ingresando la actual y una nueva válida. |
| **Precondiciones** | El especialista está en la sección de perfil. |
| **Pasos** | 1. Localizar la opción de cambiar contraseña. 2. Ingresar contraseña actual. 3. Ingresar nueva contraseña. 4. Confirmar. 5. Guardar. |
| **Datos de entrada** | Contraseña actual: *(vigente)* · Nueva: `NuevaClave2024&` · Confirmación: `NuevaClave2024&` |
| **Resultado esperado** | El sistema confirma el cambio exitoso. |
| **Resultado real** | El sistema confirma el cambio exitoso. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/ec313739-3131-4dd8-915d-258de57763a4" width="600"/>

---

### TC-MC-NEG-01 — Cambiar contraseña con contraseña actual incorrecta

| Campo | Detalle |
|---|---|
| **ID** | TC-MC-NEG-01 |
| **Descripción** | Verificar que el sistema rechaza el cambio si la contraseña actual es incorrecta. |
| **Precondiciones** | El especialista está en la sección de cambio de contraseña. |
| **Pasos** | 1. Ingresar contraseña actual incorrecta. 2. Ingresar nueva válida. 3. Confirmar. 4. Guardar. |
| **Datos de entrada** | Contraseña actual: `incorrecta123` · Nueva: `NuevaClave2024&` · Confirmación: `NuevaClave2024&` |
| **Resultado esperado** | Mensaje de error indicando contraseña actual incorrecta. Sin cambio. |
| **Resultado real** | El sistema no muestra mensaje de error, no obstante no actualiza la contraseña. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/16fbcd06-9ea6-42ec-a224-5e3984bbb729" width="600"/>

---

### TC-MC-NEG-02 — Cambiar contraseña con confirmación distinta

| Campo | Detalle |
|---|---|
| **ID** | TC-MC-NEG-02 |
| **Descripción** | Verificar que el sistema rechaza el cambio cuando nueva contraseña y confirmación no coinciden. |
| **Precondiciones** | El especialista está en la sección de cambio de contraseña. |
| **Pasos** | 1. Ingresar contraseña actual correcta. 2. Ingresar nueva. 3. Ingresar confirmación diferente. 4. Intentar guardar. |
| **Datos de entrada** | Nueva: `NuevaClave2022&` · Confirmación: `NuevaClave2021&` |
| **Resultado esperado** | Error inline indicando que las contraseñas no coinciden. Sin cambio. |
| **Resultado real** | El sistema bloquea el botón de actualizar pero no muestra mensaje de error visible. |
| **Estado** | ❌ FAIL |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/b3ef3f72-7046-4c36-bd4d-6e97cff011d5" width="600"/>

---

### TC-MC-VAL-01 — Correo no editable desde el perfil

| Campo | Detalle |
|---|---|
| **ID** | TC-MC-VAL-01 |
| **Descripción** | Verificar que el campo correo no permite edición desde la sección Mi Cuenta. |
| **Precondiciones** | El especialista está en Mi Cuenta. |
| **Pasos** | 1. Observar el campo correo. 2. Intentar modificarlo. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Campo deshabilitado o de solo lectura. |
| **Resultado real** | El campo correo está deshabilitado y no permite edición. |
| **Estado** | ✅ PASS |

**Evidencia:**

<img src="https://github.com/user-attachments/assets/c00dc2cd-bb03-4f04-9bab-dc7482e42ae8" width="600"/>

---

## Resumen de Casos de Prueba

| Módulo | FUNC | NEG | VAL | Total | PASS | FAIL |
|---|---|---|---|---|---|---|
| Autenticación | 4 | 5 | 1 | **10** | 10 | 0 |
| Control de Acceso | 3 | — | — | **3** | 3 | 0 |
| Dashboard Superadmin | 3 | — | — | **3** | 3 | 0 |
| Gestión de Usuarios | 7 | 4 | 1 | **12** | 7 | 5 |
| Trazabilidad | 8 | 1 | — | **9** | 4 | 5 |
| Primer Login | 2 | 3 | — | **5** | 5 | 0 |
| Dashboard Especialista | 4 | — | — | **4** | 4 | 0 |
| Gestión de Pacientes | 9 | 3 | — | **12** | 11 | 1 |
| Configuración de Sesión | 5 | 2 | — | **7** | 3 | 4 |
| Mi Cuenta | 3 | 2 | 1 | **6** | 4 | 2 |
| **TOTAL** | **48** | **20** | **3** | **71** | **54** | **17** |

---
