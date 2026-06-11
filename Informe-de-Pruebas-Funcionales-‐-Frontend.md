## Convenciones

Campo | Descripción
-- | --
ID | Identificador único del caso
Descripción | Objetivo concreto de la prueba
Precondiciones | Estado del sistema antes de ejecutar
Pasos | Secuencia de acciones del tester
Datos de entrada | Valores específicos utilizados
Resultado esperado | Comportamiento correcto del sistema
Resultado real | Lo que ocurrió al ejecutar (completar durante la prueba)
Estado | PASS / FAIL / BLOQUEADO


**Prefijos de ID:**  
`AU` = Autenticación · `AC` = Control de Acceso · `DA` = Dashboard Admin · `GU` = Gestión de Usuarios · `TZ` = Trazabilidad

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
| **Resultado real** |El sistema autentica al usuario y redirige a `/admin/dashboard`. La sesión queda activa. |
| **Estado** |PASS |
<img width="1919" height="1031" alt="image" src="https://github.com/user-attachments/assets/5ee72ee3-61b6-4c5c-a62d-049972ea80f1" />

---

### TC-AU-FUNC-02 — Persistencia de sesión al recargar página

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-FUNC-02 |
| **Descripción** | Verificar que la sesión del superadmin se mantiene activa al recargar la página (F5). |
| **Precondiciones** | El superadmin tiene sesión activa en el dashboard. |
| **Pasos** | 1. Con sesión activa en `/admin/dashboard`, presionar F5 o recargar el navegador. 2. Observar si el sistema solicita login nuevamente o mantiene la sesión. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El sistema mantiene la sesión activa y muestra el dashboard sin solicitar nuevas credenciales. |
| **Resultado real** |El sistema mantiene la sesión activa no obstante muestra un error al redirigir al dashboard . |
| **Estado** |FAIL|
<img width="1180" height="625" alt="image" src="https://github.com/user-attachments/assets/a9b9dd13-dccd-4a6f-843e-712c2d94a322" />

---

### TC-AU-FUNC-03 — Cierre de sesión (logout)

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-FUNC-03 |
| **Descripción** | Verificar que el superadmin puede cerrar sesión correctamente y es redirigido al login. |
| **Precondiciones** | El superadmin tiene sesión activa. |
| **Pasos** | 1. Localizar la opción de cerrar sesión en la interfaz. 2. Ejecutar el logout. 3. Intentar navegar de vuelta a `/admin/dashboard` manualmente. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El sistema cierra la sesión y redirige a `/login`. Al intentar acceder al dashboard sin sesión, redirige nuevamente a `/login`. |
| **Resultado real** |El sistema cierra la sesión y redirige a `/login`. Al intentar acceder al dashboard se muestra una pagina de error 404 |
| **Estado** |FAIL |
<img width="965" height="665" alt="image" src="https://github.com/user-attachments/assets/d12e5451-01bd-4fe8-bb6c-df7b83dc319e" />

---

### TC-AU-FUNC-04 — Visibilidad de contraseña (mostrar/ocultar)

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-FUNC-04 |
| **Descripción** | Verificar que el ícono dentro del campo contraseña permite alternar entre texto visible y oculto. |
| **Precondiciones** | El sistema muestra la pantalla de login. |
| **Pasos** | 1. Ingresar una contraseña en el campo. 2. Presionar el ícono de mostrar/ocultar contraseña. 3. Verificar que el texto es visible. 4. Presionar nuevamente el ícono. |
| **Datos de entrada** | Contraseña: `superadmin123` |
| **Resultado esperado** | Al presionar el ícono, la contraseña cambia entre texto visible y asteriscos. |
| **Resultado real** | Al presionar el ícono, la contraseña cambia entre texto visible y asteriscos.|
| **Estado** | PASS|
<img width="518" height="526" alt="image" src="https://github.com/user-attachments/assets/185500e7-3cab-45aa-83e1-9ee0a4354981" />

---

### TC-AU-NEG-01 — Login con contraseña incorrecta

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-NEG-01 |
| **Descripción** | Verificar que el sistema muestra el mensaje de error correcto al ingresar contraseña incorrecta sin limpiar los campos. |
| **Precondiciones** | El sistema muestra la pantalla de login. |
| **Pasos** | 1. Ingresar un correo válido. 2. Ingresar una contraseña incorrecta. 3. Presionar el botón de ingreso. |
| **Datos de entrada** | Correo: `admin@local.test` · Contraseña: `wrongpassword` |
| **Resultado esperado** | El sistema muestra el mensaje "Correo o contraseña incorrectos" bajo el formulario. Los campos no se limpian. No se produce redirección. |
| **Resultado real** |El sistema muestra el mensaje "Correo o contraseña incorrectos" bajo el formulario. Los campos no se limpian. No se produce redirección. |
| **Estado** |PASS |
<img width="479" height="590" alt="image" src="https://github.com/user-attachments/assets/e394cbe4-0db2-402e-ad89-2bf3e932e2fe" />

---

### TC-AU-NEG-02 — Login con correo inexistente

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-NEG-02 |
| **Descripción** | Verificar el comportamiento al ingresar un correo que no existe en el sistema. |
| **Precondiciones** | El sistema muestra la pantalla de login. |
| **Pasos** | 1. Ingresar un correo que no pertenece a ningún usuario. 2. Ingresar cualquier contraseña. 3. Presionar el botón de ingreso. |
| **Datos de entrada** | Correo: `noexiste@rehab.pe` · Contraseña: `cualquier123` |
| **Resultado esperado** | El sistema muestra el mensaje "Correo o contraseña incorrectos". Los campos no se limpian. |
| **Resultado real** |El sistema muestra el mensaje "Correo o contraseña incorrectos". Los campos no se limpian. |
| **Estado** |PASS |
<img width="466" height="551" alt="image" src="https://github.com/user-attachments/assets/fc6ba752-f51f-4719-99bc-ed2a918db473" />

---

### TC-AU-NEG-03 — Login con cuenta desactivada

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-NEG-03 |
| **Descripción** | Verificar que el sistema muestra el banner de advertencia al intentar ingresar con una cuenta desactivada. |
| **Precondiciones** | Existe un usuario con cuenta desactivada en el sistema. |
| **Pasos** | 1. Ingresar las credenciales de un usuario con cuenta desactivada. 2. Presionar el botón de ingreso. |
| **Datos de entrada** | Correo: `especialista@rehab.pe` · Contraseña: `a@Kwv#62q` |
| **Resultado esperado** | El sistema muestra un banner amarillo con el mensaje "Tu cuenta está desactivada. Contacta al administrador." No se produce redirección. |
| **Resultado real** |El sistema muestra un banner amarillo con el mensaje "Tu cuenta está desactivada. Contacta al administrador." No se produce redirección |
| **Estado** |PASS |
<img width="456" height="582" alt="image" src="https://github.com/user-attachments/assets/1f1aa57a-c3e4-4512-86f0-26f6bcf6388f" />

---

### TC-AU-NEG-04 — Login con campos vacíos

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-NEG-04 |
| **Descripción** | Verificar que el sistema impide el envío del formulario con campos vacíos. |
| **Precondiciones** | El sistema muestra la pantalla de login con campos vacíos. |
| **Pasos** | 1. Dejar ambos campos vacíos. 2. Presionar el botón de ingreso. |
| **Datos de entrada** | Correo: *(vacío)* · Contraseña: *(vacía)* |
| **Resultado esperado** | El sistema muestra mensajes de validación bajo los campos requeridos. No se realiza ninguna llamada al backend. |
| **Resultado real** |El sistema muestra mensajes de validación bajo los campos requeridos.|
| **Estado** |PASS |
<img width="450" height="511" alt="image" src="https://github.com/user-attachments/assets/a4dd5ca2-a318-49dc-ba18-1e9b2999879c" />

---

### TC-AU-NEG-05 — Login con formato de correo inválido

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-NEG-05 |
| **Descripción** | Verificar que el sistema valida el formato del correo electrónico antes de intentar autenticar. |
| **Precondiciones** | El sistema muestra la pantalla de login. |
| **Pasos** | 1. Ingresar un texto sin formato de correo en el campo email. 2. Ingresar una contraseña. 3. Presionar el botón de ingreso. |
| **Datos de entrada** | Correo: `superadmin_sin_arroba` · Contraseña: `superadmin123` |
| **Resultado esperado** | El sistema muestra un mensaje de validación inline indicando formato de correo inválido. No se realiza autenticación. |
| **Resultado real** |El sistema muestra un mensaje de validación inline indicando formato de correo inválido. No se realiza autenticación. |
| **Estado** |PASS |
<img width="485" height="474" alt="image" src="https://github.com/user-attachments/assets/7e518de9-6125-451c-ba2d-635e55be2e4b" />

---

### TC-AU-VAL-01 — Estado del botón durante autenticación

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-VAL-01 |
| **Descripción** | Verificar que el botón de ingreso se deshabilita y muestra indicador de carga mientras se procesa la autenticación. |
| **Precondiciones** | El sistema muestra la pantalla de login. |
| **Pasos** | 1. Ingresar credenciales válidas. 2. Presionar el botón de ingreso. 3. Observar el estado del botón inmediatamente después de presionarlo. |
| **Datos de entrada** | Correo: `admin@local.test` · Contraseña: `Admin1234` |
| **Resultado esperado** | El botón se deshabilita y muestra un indicador de carga (spinner u otro) mientras se procesa la solicitud. |
| **Resultado real** |El botón se deshabilita y muestra un indicador de carga (spinner u otro) mientras se procesa la solicitud. |
| **Estado** |PASS |
<img width="465" height="521" alt="image" src="https://github.com/user-attachments/assets/b69c12bf-3be3-4c43-94a9-f7a4db94d6a8" />

---

## 2. Control de Acceso por Roles

### TC-AC-FUNC-01 — Redirección a login desde ruta protegida sin sesión

| Campo | Detalle |
|---|---|
| **ID** | TC-AC-FUNC-01 |
| **Descripción** | Verificar que un usuario no autenticado es redirigido al login al intentar acceder directamente a una ruta protegida. |
| **Precondiciones** | No hay sesión activa en el navegador. |
| **Pasos** | 1. Sin iniciar sesión, ingresar directamente la URL `/admin/dashboard` en el navegador. |
| **Datos de entrada** | URL: `/admin/dashboard` |
| **Resultado esperado** | El sistema redirige automáticamente a `/login`. No se muestra ningún contenido del dashboard. |
| **Resultado real** |El sisteam manda a una pagina de error 404 |
| **Estado** |FAIL |
<img width="869" height="702" alt="image" src="https://github.com/user-attachments/assets/f4faeaf5-1e14-4e59-b436-d45bfa67bc36" />

---

### TC-AC-FUNC-02 — Superadmin no puede acceder a rutas de especialista

| Campo | Detalle |
|---|---|
| **ID** | TC-AC-FUNC-02 |
| **Descripción** | Verificar que un usuario autenticado como superadmin no puede acceder a rutas del rol especialista. |
| **Precondiciones** | El superadmin tiene sesión activa. |
| **Pasos** | 1. Con sesión de superadmin activa, ingresar manualmente la URL `/specialist/dashboard`. |
| **Datos de entrada** | URL: `/specialist/dashboard` |
| **Resultado esperado** | El sistema redirige al dashboard del superadmin (`/admin/dashboard`) y muestra el mensaje "No tienes permisos para acceder a esta sección." |
| **Resultado real** |Se redirecciona a una pagina de error |
| **Estado** |FAIL |
<img width="870" height="665" alt="image" src="https://github.com/user-attachments/assets/4d0085d2-bb42-4201-8302-84af21de8489" />

---

### TC-AC-FUNC-03 — Acceso directo a rutas de admin con sesión activa

| Campo | Detalle |
|---|---|
| **ID** | TC-AC-FUNC-03 |
| **Descripción** | Verificar que el superadmin puede navegar entre rutas del área admin sin ser redirigido. |
| **Precondiciones** | El superadmin tiene sesión activa. |
| **Pasos** | 1. Con sesión activa, ingresar manualmente `/admin/users`. 2. Luego ingresar `/admin/logs`. |
| **Datos de entrada** | URLs: `/admin/users`, `/admin/logs` |
| **Resultado esperado** | Ambas rutas cargan correctamente sin redireccionamientos ni mensajes de error de acceso. |
| **Resultado real** |Se redirecciona a una pagina de error. |
| **Estado** |FAIL |
<img width="819" height="647" alt="image" src="https://github.com/user-attachments/assets/74a18455-f4c1-4e96-89a7-e45f7aa92849" />
<img width="855" height="660" alt="image" src="https://github.com/user-attachments/assets/e459c291-09a1-427f-8793-9ef062d410cc" />

---

## 3. Dashboard Superadmin

### TC-DA-FUNC-01 — Visualización correcta de métricas del dashboard

| Campo | Detalle |
|---|---|
| **ID** | TC-DA-FUNC-01 |
| **Descripción** | Verificar que el dashboard muestra las cuatro métricas principales con valores numéricos. |
| **Precondiciones** | El superadmin tiene sesión activa y está en `/admin/dashboard`. |
| **Pasos** | 1. Observar las tarjetas de métricas del dashboard. 2. Verificar que cada tarjeta muestra un valor numérico. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Se muestran las tarjetas: Especialistas Activos, Pacientes Activos, Sesiones de la semana actual y Acciones recientes, todas con valores numéricos. |
| **Resultado real** |Se muestran las tarjetas: Especialistas Activos, Pacientes Activos, Sesiones de la semana actual y Acciones recientes, todas con valores numéricos. |
| **Estado** |PASS |
<img width="1918" height="938" alt="image" src="https://github.com/user-attachments/assets/a48e7d4b-e874-467c-bcda-5f35618cd2a3" />

---

### TC-DA-FUNC-02 — Visualización de actividad reciente

| Campo | Detalle |
|---|---|
| **ID** | TC-DA-FUNC-02 |
| **Descripción** | Verificar que la tabla de actividad reciente muestra hasta 8 entradas con los datos esperados. |
| **Precondiciones** | El superadmin está en `/admin/dashboard`. Existen acciones registradas en el sistema. |
| **Pasos** | 1. Observar la sección de actividad reciente. 2. Contar las entradas mostradas. 3. Verificar las columnas de cada entrada. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Se muestran máximo 8 entradas. Cada entrada incluye: usuario, acción, y fecha/hora. |
| **Resultado real** |Se muestran máximo 8 entradas. Cada entrada incluye: usuario, acción, y fecha/hora. |
| **Estado** |PASS |
<img width="845" height="517" alt="image" src="https://github.com/user-attachments/assets/369fdf08-3728-4ecd-b021-5c343715ab2e" />

---

### TC-DA-FUNC-03 — Accesos rápidos del dashboard

| Campo | Detalle |
|---|---|
| **ID** | TC-DA-FUNC-03 |
| **Descripción** | Verificar que los botones de acceso rápido del dashboard navegan a las secciones correctas. |
| **Precondiciones** | El superadmin está en `/admin/dashboard`. |
| **Pasos** | 1. Presionar el botón "Gestionar usuarios". 2. Verificar la URL destino. 3. Regresar al dashboard. 4. Presionar el botón "Log de trazabilidad". 5. Verificar la URL destino. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | "Gestionar usuarios" navega a `/admin/users`. "Log de trazabilidad" navega a `/admin/logs`. |
| **Resultado real** |"Gestionar usuarios" navega a `/admin/users`. "Log de trazabilidad" navega a `/admin/logs`.|
| **Estado** |PASS |
<img width="1918" height="585" alt="image" src="https://github.com/user-attachments/assets/445a9485-802c-440d-a630-15a224921f8f" />
<img width="1919" height="695" alt="image" src="https://github.com/user-attachments/assets/dd41aaa6-4e8d-4ece-89d4-af68e17e6913" />

---

## 4. Gestión de Usuarios

### TC-GU-FUNC-01 — Visualización de la lista de usuarios

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-01 |
| **Descripción** | Verificar que la tabla de usuarios carga correctamente con las columnas esperadas. |
| **Precondiciones** | El superadmin está en `/admin/users`. |
| **Pasos** | 1. Observar la tabla de usuarios. 2. Verificar las columnas presentes. 3. Verificar que los datos se muestran paginados. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | La tabla muestra columnas: nombre, correo, rol, estado y fecha de creación. Los datos están paginados y son legibles. |
| **Resultado real** |La tabla muestra columnas: nombre, correo, rol, estado y fecha de creación. Los datos están paginados y son legibles. |
| **Estado** |PASS |
<img width="1919" height="607" alt="image" src="https://github.com/user-attachments/assets/577b0190-31a7-41a9-b908-ccf6f9b94766" />

---

### TC-GU-FUNC-02 — Crear usuario especialista con datos válidos

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-02 |
| **Descripción** | Verificar que el superadmin puede registrar un nuevo usuario especialista con todos los campos válidos. |
| **Precondiciones** | El superadmin está en `/admin/users`. |
| **Pasos** | 1. Presionar el botón de crear usuario. 2. Completar el paso 1 del modal. 3. Completar el paso 2 con los datos del especialista. 4. Usar el botón de generar contraseña si está disponible. 5. Confirmar la creación. |
| **Datos de entrada** | Nombres: `María` · Apellidos: `López Torres` · Correo: `mlopez@rehab.pe` · Contraseña: `8FBHj$p!XW` · Rol: `Especialista` · DNI: `74123456` · Teléfono: `987000111` · Genero: `Femenino` · Fecha de Nacimiento: `01/01/2000` |
| **Resultado esperado** | El usuario aparece en la tabla con estado "Activo". El modal se cierra y no se muestran errores. |
| **Resultado real** |El usuario aparece en la tabla con estado "Activo". El modal se cierra y no se muestran errores. |
| **Estado** |PASS |
<img width="602" height="603" alt="image" src="https://github.com/user-attachments/assets/9d0b5414-960c-4cd3-9480-acb8b35c17f3" />
<img width="602" height="610" alt="image" src="https://github.com/user-attachments/assets/93f8aafc-1b2a-479c-9d39-59e87b254e98" />
<img width="1558" height="381" alt="image" src="https://github.com/user-attachments/assets/dd1abb77-3f9d-42a9-94c9-8ec6e7e74da8" />

---

### TC-GU-FUNC-03 — Editar datos de un usuario existente

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-03 |
| **Descripción** | Verificar que el superadmin puede editar el nombre de un usuario existente. |
| **Precondiciones** | Existe al menos un usuario especialista en la lista. |
| **Pasos** | 1. Localizar un usuario en la tabla. 2. Abrir el modal de edición. 3. Modificar el nombre. 4. Confirmar los cambios. |
| **Datos de entrada** | Apellido editado: `López Sánchez` |
| **Resultado esperado** | La tabla refleja el nombre actualizado. El correo no es editable desde este modal. |
| **Resultado real** |Al realizar click en guardar cambios este no realiza ninguna accion |
| **Estado** |FAIL |
<img width="520" height="384" alt="image" src="https://github.com/user-attachments/assets/20a84d60-3c49-4b38-9a1c-649d017ccffb" />

---

### TC-GU-FUNC-04 — Desactivar una cuenta de usuario

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-04 |
| **Descripción** | Verificar que el superadmin puede desactivar un usuario y que el sistema solicita confirmación antes de ejecutar la acción. |
| **Precondiciones** | Existe un usuario con estado "Activo" en la lista. |
| **Pasos** | 1. Localizar un usuario activo. 2. Presionar la acción de desactivar. 3. Verificar que aparece un modal de confirmación. 4. Confirmar la desactivación. |
| **Datos de entrada** | Usuario activo a desactivar. |
| **Resultado esperado** | El modal de confirmación se muestra antes de ejecutar. Tras confirmar, el usuario aparece en la tabla con estado "Inactivo". |
| **Resultado real** |El modal de confirmación se muestra antes de ejecutar. Tras confirmar, el usuario aparece en la tabla con estado "Inactivo". No obstante al realizar la confirmacion se muestra el panel de editar especialista.|
| **Estado** |FAIL|
<img width="397" height="219" alt="image" src="https://github.com/user-attachments/assets/f7ae4d8f-0e5d-48c6-8a4e-10e14e79eec0" />
<img width="496" height="366" alt="image" src="https://github.com/user-attachments/assets/80358662-c0a3-4975-84f3-1a049653b247" />

---

### TC-GU-FUNC-05 — Reactivar una cuenta de usuario desactivada

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-05 |
| **Descripción** | Verificar que el superadmin puede reactivar un usuario previamente desactivado. |
| **Precondiciones** | Existe un usuario con estado "Inactivo". |
| **Pasos** | 1. Localizar un usuario inactivo. 2. Presionar la acción de activar. 3. Confirmar en el modal. |
| **Datos de entrada** | Usuario inactivo a reactivar. |
| **Resultado esperado** | El usuario aparece en la tabla con estado "Activo". |
| **Resultado real** |El usuario aparece en la tabla con estado "Activo". No obstante al hacer la accion se muestra la ventana de editar, |
| **Estado** |FAIL |
<img width="1639" height="119" alt="image" src="https://github.com/user-attachments/assets/897da5bd-56a6-447a-9148-c9a5d4e3c4f4" />
<img width="398" height="218" alt="image" src="https://github.com/user-attachments/assets/fa93b9ba-557f-4490-ba2e-482d6bdf096a" />
<img width="1630" height="89" alt="image" src="https://github.com/user-attachments/assets/bce2ea9d-0c61-422d-8670-f2fa611efae1" />

---

### TC-GU-FUNC-06 — Buscar usuario por nombre en tiempo real

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-06 |
| **Descripción** | Verificar que el buscador filtra los usuarios por nombre en tiempo real sin necesidad de presionar Enter o un botón. |
| **Precondiciones** | La tabla de usuarios tiene al menos dos usuarios con nombres distintos. |
| **Pasos** | 1. Escribir parte del nombre de un usuario en el campo de búsqueda. 2. Observar la tabla mientras se escribe. |
| **Datos de entrada** | Texto de búsqueda: primeras letras del nombre de un usuario conocido. |
| **Resultado esperado** | La tabla se filtra dinámicamente mostrando solo los usuarios cuyo nombre coincide con el texto ingresado. |
| **Resultado real** |La tabla se filtra dinámicamente mostrando solo los usuarios cuyo nombre coincide con el texto ingresado. |
| **Estado** |PASS |
<img width="1653" height="235" alt="image" src="https://github.com/user-attachments/assets/ab6f4a0b-e399-4643-b2b1-22d5bc2eb7e8" />

---

### TC-GU-FUNC-07 — Filtrar usuarios por estado

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-07 |
| **Descripción** | Verificar que el filtro por estado muestra solo los usuarios activos o solo los inactivos según la selección. |
| **Precondiciones** | Existen usuarios activos e inactivos en la lista. |
| **Pasos** | 1. Seleccionar el filtro "Activo". 2. Verificar los resultados. 3. Seleccionar el filtro "Inactivo". 4. Verificar los resultados. |
| **Datos de entrada** | Filtro: `Activo` luego `Inactivo` |
| **Resultado esperado** | Con filtro "Activo" solo aparecen usuarios activos. Con "Inactivo" solo aparecen inactivos. |
| **Resultado real** |Con filtro "Activo" solo aparecen usuarios activos. Con "Inactivo" solo aparecen inactivos. |
| **Estado** |PASS |
<img width="1538" height="372" alt="image" src="https://github.com/user-attachments/assets/4aacefe2-3ea3-4fb8-a317-2275209ab2ee" />
<img width="1559" height="191" alt="image" src="https://github.com/user-attachments/assets/3b3ab141-81ce-4c64-bbbb-93f8d4804de8" />

---

### TC-GU-NEG-01 — Crear usuario con correo duplicado

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-NEG-01 |
| **Descripción** | Verificar que el sistema impide crear un usuario con un correo que ya está registrado. |
| **Precondiciones** | Existe un usuario registrado con un correo conocido. |
| **Pasos** | 1. Abrir el modal de creación de usuario. 2. Completar todos los campos usando el correo de un usuario ya existente. 3. Confirmar la creación. |
| **Datos de entrada** |  Nombres: `Lucia` · Apellidos: `López Torres` · Correo: `mlopez@rehab.pe` · Contraseña: `bzjR4#PZhm` · Rol: `Especialista` · DNI: `74123457` · Teléfono: `987000222` · Genero: `Femenino` · Fecha de Nacimiento: `01/01/2002`  |
| **Resultado esperado** | El sistema muestra un mensaje de error indicando que el correo ya está en uso. El usuario no se crea. |
| **Resultado real** |El sistema pasa a revisar datos pero al dar a confirmar y crear este no realiza ninguna accion ni se muestra un mensaje de error |
| **Estado** |FAIL |
<img width="595" height="622" alt="image" src="https://github.com/user-attachments/assets/e48fbd7a-60e6-4d3d-b654-bd2c129dea0c" />

---

### TC-GU-NEG-02 — Crear usuario con correo en formato inválido

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-NEG-02 |
| **Descripción** | Verificar que el sistema valida el formato del correo al crear un usuario. |
| **Precondiciones** | El modal de creación de usuario está abierto. |
| **Pasos** | 1. Ingresar un texto sin formato válido de correo. 2. Completar los demás campos. 3. Intentar guardar. |
| **Datos de entrada** | Nombres: `Lucia` · Apellidos: `López Torres` · Correo: `correo_sin_arroba` · Contraseña: `bY2W7!vPu$` · Rol: `Especialista` · DNI: `74123457` · Teléfono: `987000222` · Genero: `Femenino` · Fecha de Nacimiento: `01/01/2002` |
| **Resultado esperado** | El sistema muestra un mensaje de error de formato inline. El usuario no se crea. |
| **Resultado real** |El sistema muestra un mensaje de error de formato inline. El usuario no se crea. |
| **Estado** |PASS |
<img width="609" height="625" alt="image" src="https://github.com/user-attachments/assets/14902c04-4fc3-4307-9dd1-febfaf028da8" />

---

### TC-GU-NEG-03 — Crear usuario con nombre demasiado corto

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-NEG-03 |
| **Descripción** | Verificar que el sistema rechaza nombres con menos de 3 caracteres. |
| **Precondiciones** | El modal de creación de usuario está abierto. |
| **Pasos** | 1. Ingresar `AB` en el campo de nombre. 2. Completar los demás campos con datos válidos. 3. Intentar guardar. |
| **Datos de entrada** | Nombres: `A` · Apellidos: `López Torres` · Correo: `mtorres@rehab.pe` · Contraseña: `vGBn7KJG*V` · Rol: `Especialista` · DNI: `74123457` · Teléfono: `987000222` · Genero: `Femenino` · Fecha de Nacimiento: `01/01/2002` |
| **Resultado esperado** | El sistema muestra un mensaje de error inline indicando que el nombre debe tener al menos 2 caracteres. |
| **Resultado real** |El sistema muestra un mensaje de error inline indicando que el nombre debe tener al menos 2 caracteres. |
| **Estado** |PASS |
<img width="602" height="610" alt="image" src="https://github.com/user-attachments/assets/becd440b-6e82-4461-9d67-cec6c2d23cdc" />

---

### TC-GU-NEG-04 — Intentar eliminar un usuario

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-NEG-04 |
| **Descripción** | Verificar que el sistema no ofrece la opción de eliminar usuarios de forma permanente. |
| **Precondiciones** | El superadmin está en `/admin/users` con la lista de usuarios visible. |
| **Pasos** | 1. Revisar todas las acciones disponibles por usuario en la tabla. 2. Buscar alguna opción de eliminación permanente. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | No existe ningún botón ni opción de eliminación permanente. Solo se ofrecen acciones de activar/desactivar y editar. |
| **Resultado real** |No existe ningún botón ni opción de eliminación permanente. Solo se ofrecen acciones de activar/desactivar y editar. |
| **Estado** |PASS |
<img width="1604" height="337" alt="image" src="https://github.com/user-attachments/assets/5ed7169c-88b3-46a1-a510-6240518ee8e0" />

---

### TC-GU-VAL-01 — Verificar que correo y contraseña no son editables en modal de edición

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-VAL-01 |
| **Descripción** | Verificar que el modal de edición de usuario no permite modificar el correo electrónico ni la contraseña. |
| **Precondiciones** | El superadmin abre el modal de edición de un usuario. |
| **Pasos** | 1. Presionar "Editar" sobre un usuario. 2. Observar los campos disponibles en el modal. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El modal no muestra campos editables para correo ni contraseña. Solo nombre, apellido y correo son modificables. |
| **Resultado real** |El modal no muestra campos editables para correo ni contraseña. Solo nombre, apellido y correo son modificables.  |
| **Estado** |PASS |
<img width="496" height="366" alt="image" src="https://github.com/user-attachments/assets/d9d076b9-15f5-4f12-83cc-1cd6cc3a5d22" />

---

## 5. Trazabilidad (Audit Logs)

### TC-TZ-FUNC-01 — Visualización de la tabla de logs

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-01 |
| **Descripción** | Verificar que la tabla de trazabilidad carga correctamente con todas las columnas esperadas. |
| **Precondiciones** | El superadmin está en `/admin/logs`. |
| **Pasos** | 1. Navegar a la sección de logs. 2. Observar la tabla cargada. 3. Verificar las columnas presentes. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | La tabla muestra columnas: usuario, rol, tipo de acción, entidad afectada, dirección IP y fecha/hora. Los registros están paginados. |
| **Resultado real** |La tabla muestra columnas: usuario, rol, tipo de acción, entidad afectada, dirección IP y fecha/hora. Los registros están paginados. |
| **Estado** |PASS |
<img width="1898" height="888" alt="image" src="https://github.com/user-attachments/assets/1eb9319b-c683-439c-8139-bf3c1bc48300" />

---

### TC-TZ-FUNC-02 — Filtrar logs por tipo de acción

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-02 |
| **Descripción** | Verificar que el filtro por tipo de acción muestra solo los registros del tipo seleccionado. |
| **Precondiciones** | La tabla de logs tiene registros de distintos tipos. |
| **Pasos** | 1. Seleccionar el filtro "Login/Logout". 2. Verificar que solo aparecen registros de ese tipo. 3. Cambiar al filtro "Sesión". 4. Verificar los resultados. |
| **Datos de entrada** | Filtros: `Login/Logout`, `Sesión` |
| **Resultado esperado** | Cada filtro muestra únicamente los registros correspondientes al tipo seleccionado. |
| **Resultado real** |Los filtros no muestran las accines|
| **Estado** |FAIL |
<img width="1919" height="673" alt="image" src="https://github.com/user-attachments/assets/abe02e0e-dc67-4b77-8d11-b1d14e6ac17d" />

---

### TC-TZ-FUNC-03 — Filtrar logs por rango de fechas

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-03 |
| **Descripción** | Verificar que el filtro por rango de fechas acota correctamente los registros mostrados. |
| **Precondiciones** | Existen registros de al menos dos fechas distintas en el log. |
| **Pasos** | 1. Ingresar una fecha de inicio en el filtro `start_date`. 2. Ingresar una fecha de fin en el filtro `end_date`. 3. Aplicar el filtro. 4. Verificar que los registros mostrados caen dentro del rango. |
| **Datos de entrada** | Fecha inicio: fecha conocida con registros · Fecha fin: fecha posterior con registros |
| **Resultado esperado** | Solo se muestran registros con fecha dentro del rango ingresado. |
| **Resultado real** |No se actualiza los registros según el rango de fecha |
| **Estado** |FAIL |
<img width="1647" height="358" alt="image" src="https://github.com/user-attachments/assets/d92c741b-d17f-45e5-84f7-cce37c10790c" />

---

### TC-TZ-FUNC-04 — Exportar logs a CSV

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-04 |
| **Descripción** | Verificar que el botón de exportación genera y descarga un archivo CSV con los logs visibles. |
| **Precondiciones** | El superadmin está en `/admin/logs` con registros visibles en la tabla. |
| **Pasos** | 1. Presionar el botón "Exportar CSV". 2. Verificar que se descarga un archivo. 3. Abrir el archivo y revisar su contenido. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Se descarga un archivo `.csv` con nombre `audit_logs_YYYY-MM-DD.csv`. El archivo contiene las columnas: usuario, rol, tipo de acción, entidad afectada, IP y fecha/hora. |
| **Resultado real** |Se descarga un archivo `.csv` con nombre `audit_logs_YYYY-MM-DD.csv`. El archivo contiene las columnas: usuario, rol, tipo de acción, entidad afectada, IP y fecha/hora.  |
| **Estado** |PASS |
<img width="1209" height="716" alt="image" src="https://github.com/user-attachments/assets/c2019511-80e1-4a78-baf1-ce2e9d298b66" />
<img width="1252" height="589" alt="image" src="https://github.com/user-attachments/assets/bd2564b2-0d71-4d0c-bb5c-2c3dbfbe6902" />

---

### TC-TZ-FUNC-05 — Exportar logs a PDF

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-05 |
| **Descripción** | Verificar que el botón de exportación PDF genera un documento con el formato correcto. |
| **Precondiciones** | El superadmin está en `/admin/logs` con registros visibles. |
| **Pasos** | 1. Presionar el botón "Exportar PDF". 2. Verificar que se descarga o abre un archivo PDF. 3. Revisar el contenido del PDF. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El PDF incluye: título del reporte, fecha de generación, nombre del superadmin que lo generó y tabla con los registros ordenados por fecha descendente. |
| **Resultado real** |No se realiza la descarga del pdf.|
| **Estado** |FAIL |
<img width="1674" height="244" alt="image" src="https://github.com/user-attachments/assets/d286d9ce-e87a-4f8b-8cd7-7c36feabd6f2" />

---

### TC-TZ-FUNC-06 — Registro automático del evento login en trazabilidad

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-06 |
| **Descripción** | Verificar que al iniciar sesión el sistema registra automáticamente el evento `login` en el log de trazabilidad. |
| **Precondiciones** | El superadmin puede acceder al log de trazabilidad. |
| **Pasos** | 1. Cerrar sesión. 2. Iniciar sesión nuevamente con credenciales válidas. 3. Navegar al log de trazabilidad. 4. Buscar el registro más reciente. |
| **Datos de entrada** | Credenciales: `superadmin123@gmail.com` / `superadmin123` |
| **Resultado esperado** | El log muestra un registro con tipo de acción `login`, el nombre del superadmin y el timestamp del ingreso. |
| **Resultado real** |El log muestra un registro con tipo de acción `login`, el nombre del superadmin y el timestamp del ingreso. |
| **Estado** |PASS |
<img width="1658" height="165" alt="image" src="https://github.com/user-attachments/assets/22171c51-eeda-4842-930a-30b81d5e8fce" />

---

### TC-TZ-FUNC-07 — Registro automático del evento logout en trazabilidad

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-07 |
| **Descripción** | Verificar que al cerrar sesión el sistema registra automáticamente el evento `logout`. |
| **Precondiciones** | El superadmin tiene sesión activa y puede acceder a logs. |
| **Pasos** | 1. Cerrar sesión desde la interfaz. 2. Iniciar sesión nuevamente. 3. Revisar el log de trazabilidad. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El log muestra un registro con tipo de acción `logout` y el timestamp correspondiente al cierre de sesión. |
| **Resultado real** |No se registran los logout |
| **Estado** |FAIL |
<img width="1497" height="202" alt="image" src="https://github.com/user-attachments/assets/b11b52b1-b677-4d7f-957a-01d69c358361" />

---

### TC-TZ-FUNC-08 — Registro automático al crear usuario

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-FUNC-08 |
| **Descripción** | Verificar que la creación de un usuario genera automáticamente un registro `create_user` en el log. |
| **Precondiciones** | El superadmin puede crear usuarios y acceder al log. |
| **Pasos** | 1. Crear un nuevo usuario (ver TC-GU-FUNC-02). 2. Navegar al log de trazabilidad. 3. Revisar el registro más reciente. |
| **Datos de entrada** | Usuario creado en TC-GU-FUNC-02. |
| **Resultado esperado** | El log muestra un registro con tipo `create_user`, el nombre del usuario creado y el timestamp. |
| **Resultado real** | El log muestra un registro con tipo `create_user`, el nombre del usuario creado y el timestamp.|
| **Estado** |PASS |
<img width="1522" height="51" alt="image" src="https://github.com/user-attachments/assets/7e81985a-2b5f-4af3-990f-15566f704559" />

---

### TC-TZ-NEG-01 — Filtrar logs con rango de fechas invertido

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-NEG-01 |
| **Descripción** | Verificar el comportamiento al ingresar una fecha de inicio posterior a la fecha de fin. |
| **Precondiciones** | El superadmin está en `/admin/logs`. |
| **Pasos** | 1. Ingresar como fecha de inicio una fecha posterior a la fecha de fin. 2. Aplicar el filtro. |
| **Datos de entrada** | Fecha inicio: `2026-06-20` · Fecha fin: `2026-06-10` |
| **Resultado esperado** | El sistema muestra un mensaje de error de validación, no muestra resultados o muestra la tabla vacía con un mensaje indicativo. No se produce un error crítico. |
| **Resultado real** |No se muestra ningun mensaje de validacion y no muestra datos, las modificaiones en este filtro no hacen nada |
| **Estado** |FAIL |
<img width="1665" height="252" alt="image" src="https://github.com/user-attachments/assets/7ac51332-a016-4c10-bdee-527ff749f242" />

---

## 6. Primer Login — Cambio de Contraseña Temporal

### TC-PL-FUNC-01 — Modal de cambio de contraseña al primer ingreso

| Campo | Detalle |
|---|---|
| **ID** | TC-PL-FUNC-01 |
| **Descripción** | Verificar que al iniciar sesión con una cuenta recién creada el sistema muestra automáticamente el modal de cambio de contraseña temporal. |
| **Precondiciones** | Existe una cuenta de especialista recién creada que nunca ha iniciado sesión. |
| **Pasos** | 1. Iniciar sesión con las credenciales de la cuenta recién creada. 2. Observar si aparece un modal o pantalla de cambio de contraseña. |
| **Datos de entrada** | Credenciales de cuenta nueva con contraseña temporal. |
| **Resultado esperado** | El sistema muestra automáticamente el modal `FirstLoginModal` solicitando el cambio de contraseña antes de acceder al dashboard. |
| **Resultado real** |El sistema muestra automáticamente el modal `FirstLoginModal` solicitando el cambio de contraseña antes de acceder al dashboard. |
| **Estado** |PASS |
<img width="546" height="649" alt="image" src="https://github.com/user-attachments/assets/1565795f-e7d6-4e1a-8fcf-4c949e543f0f" />

---

### TC-PL-FUNC-02 — Cambio exitoso de contraseña temporal

| Campo | Detalle |
|---|---|
| **ID** | TC-PL-FUNC-02 |
| **Descripción** | Verificar que el especialista puede cambiar la contraseña temporal por una nueva válida y acceder al dashboard. |
| **Precondiciones** | El modal de cambio de contraseña está visible tras el primer login. |
| **Pasos** | 1. Ingresar la contraseña temporal en el campo correspondiente. 2. Ingresar una contraseña nueva que cumpla los requisitos. 3. Confirmar la nueva contraseña. 4. Guardar el cambio. |
| **Datos de entrada** | Contraseña actual: *(contraseña temporal generada)* · Nueva contraseña: `Rehab2024!` · Confirmación: `Rehab2024!` |
| **Resultado esperado** | El sistema acepta el cambio, cierra el modal y redirige al especialista a `/specialist/dashboard`. |
| **Resultado real** |El sistema acepta el cambio, cierra el modal y redirige al especialista a `/specialist/dashboard`. |
| **Estado** |PASS |
<img width="492" height="610" alt="image" src="https://github.com/user-attachments/assets/11c03274-2cac-4548-96d6-c0a3ee9fd1f6" />
<img width="1919" height="793" alt="image" src="https://github.com/user-attachments/assets/505879f4-977d-494c-a090-c6e26e1990df" />

---

### TC-PL-NEG-01 — Intentar guardar con nueva contraseña y confirmación distintas

| Campo | Detalle |
|---|---|
| **ID** | TC-PL-NEG-01 |
| **Descripción** | Verificar que el sistema rechaza el cambio cuando la nueva contraseña y su confirmación no coinciden. |
| **Precondiciones** | El modal de cambio de contraseña está visible. |
| **Pasos** | 1. Ingresar la contraseña temporal. 2. Ingresar una nueva contraseña. 3. Ingresar una confirmación diferente. 4. Intentar guardar. |
| **Datos de entrada** | Nueva contraseña: `Rehab2024!` · Confirmación: `Rehab2025!` |
| **Resultado esperado** | El sistema muestra un mensaje de error inline indicando que las contraseñas no coinciden. No se realiza el cambio. |
| **Resultado real** |El sistema muestra un mensaje de error inline indicando que las contraseñas no coinciden. No se realiza el cambio. |
| **Estado** |PASS |
<img width="488" height="670" alt="image" src="https://github.com/user-attachments/assets/a0ab73c2-422f-48be-94ba-5a4ce67832c2" />

---

### TC-PL-NEG-02 — Intentar guardar nueva contraseña que no cumple requisitos

| Campo | Detalle |
|---|---|
| **ID** | TC-PL-NEG-02 |
| **Descripción** | Verificar que el sistema rechaza una nueva contraseña con menos de 8 caracteres o sin número. |
| **Precondiciones** | El modal de cambio de contraseña está visible. |
| **Pasos** | 1. Ingresar la contraseña temporal. 2. Ingresar `abc12` como nueva contraseña. 3. Repetir la misma en confirmación. 4. Intentar guardar. |
| **Datos de entrada** | Nueva contraseña: `abc12` · Confirmación: `abc12` |
| **Resultado esperado** | El sistema muestra un error inline indicando que la contraseña no cumple los requisitos mínimos. No se realiza el cambio. |
| **Resultado real** |El sistema muestra un error inline indicando que la contraseña no cumple los requisitos mínimos. No se realiza el cambio. |
| **Estado** |PASS |
<img width="471" height="640" alt="image" src="https://github.com/user-attachments/assets/19b39fe9-fa25-4532-8fc9-795b749a8075" />

---

### TC-PL-NEG-03 — Intentar omitir el cambio de contraseña y acceder directamente al dashboard

| Campo | Detalle |
|---|---|
| **ID** | TC-PL-NEG-03 |
| **Descripción** | Verificar que el sistema impide acceder al dashboard sin completar el cambio de contraseña en el primer login. |
| **Precondiciones** | El modal de cambio de contraseña está visible tras el primer login. |
| **Pasos** | 1. Con el modal visible, intentar cerrarlo o navegar manualmente a `/specialist/dashboard`. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El sistema mantiene el modal activo o redirige de vuelta al flujo de cambio de contraseña. No es posible acceder al dashboard sin completar el cambio. |
| **Resultado real** |El sistema mantiene el modal activo o redirige de vuelta al flujo de cambio de contraseña. No es posible acceder al dashboard sin completar el cambio. |
| **Estado** |PASS |
<img width="567" height="680" alt="image" src="https://github.com/user-attachments/assets/204cddcc-2375-4c6d-9bb7-ffa181924a68" />

---

## 7. Dashboard Especialista

### TC-DE-FUNC-01 — Saludo personalizado con nombre del especialista

| Campo | Detalle |
|---|---|
| **ID** | TC-DE-FUNC-01 |
| **Descripción** | Verificar que el dashboard muestra un saludo con el nombre del especialista autenticado. |
| **Precondiciones** | El especialista tiene sesión activa en `/specialist/dashboard`. |
| **Pasos** | 1. Observar la sección de saludo en el dashboard. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El saludo incluye el nombre del especialista en formato "Dr. MARÍA LÓPEZ TORRES" y es coherente con la cuenta autenticada. |
| **Resultado real** |El saludo incluye el nombre del especialista en formato "Dr. MARÍA LÓPEZ TORRES" y es coherente con la cuenta autenticada. |
| **Estado** |PASS |
<img width="1919" height="690" alt="image" src="https://github.com/user-attachments/assets/0c825466-b177-4cf6-b089-1586c8963a29" />

---

### TC-DE-FUNC-02 — Visualización de métricas del dashboard

| Campo | Detalle |
|---|---|
| **ID** | TC-DE-FUNC-02 |
| **Descripción** | Verificar que las tarjetas de métricas del dashboard muestran valores numéricos correctos. |
| **Precondiciones** | El especialista está en `/specialist/dashboard`. |
| **Pasos** | 1. Observar las tarjetas de métricas. 2. Verificar que cada una tiene un valor numérico visible. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Se muestran las métricas: Pacientes Activos, Pacientes Totales, Sesiones programadas y Sesiones Totales, todas con valores numéricos sin errores. |
| **Resultado real** |Se muestran las métricas: Pacientes Activos, Pacientes Totales, Sesiones programadas y Sesiones Totales, todas con valores numéricos sin errores. |
| **Estado** |PASS |
<img width="1668" height="596" alt="image" src="https://github.com/user-attachments/assets/c6509e66-96f3-44ea-b997-f3a273546976" />

---

### TC-DE-FUNC-03 — Lista de pacientes recientes

| Campo | Detalle |
|---|---|
| **ID** | TC-DE-FUNC-03 |
| **Descripción** | Verificar que la sección de pacientes recientes muestra un máximo de 5 entradas y que cada una es navegable. |
| **Precondiciones** | El especialista tiene pacientes registrados. |
| **Pasos** | 1. Observar la lista de pacientes recientes. 2. Contar las entradas mostradas. 3. Presionar sobre un paciente de la lista. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Se muestran máximo 5 pacientes. Al presionar sobre uno, navega a la ficha de detalle del paciente. |
| **Resultado real** |Se muestran máximo 5 pacientes. Al presionar sobre uno, navega a la ficha de detalle del paciente. |
| **Estado** |PASS |
<img width="820" height="606" alt="image" src="https://github.com/user-attachments/assets/9d58cedc-2c1b-475d-a53e-6ed4b20c0929" />

---

### TC-DE-FUNC-04 — Accesos rápidos del dashboard de especialista

| Campo | Detalle |
|---|---|
| **ID** | TC-DE-FUNC-04 |
| **Descripción** | Verificar que los botones de acceso rápido navegan a las secciones correctas. |
| **Precondiciones** | El especialista está en `/specialist/dashboard`. |
| **Pasos** | 1. Presionar "Nuevo paciente". 2. Verificar la URL destino. 3. Regresar. 4. Presionar "Nueva sesión". 5. Verificar la URL destino. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | "Nuevo paciente" navega a `/specialist/patients`. "Nueva sesión" navega a `/specialist/sessions/config`. |
| **Resultado real** | "Nuevo paciente" navega a `/specialist/patients`. "Nueva sesión" navega a `/specialist/sessions/config`. |
| **Estado** |PASS |
<img width="1919" height="534" alt="image" src="https://github.com/user-attachments/assets/cfc58963-93e9-44d8-bb74-bebdba552082" />
<img width="1919" height="784" alt="image" src="https://github.com/user-attachments/assets/6a4a3a43-57ec-4683-afb8-9c046d6d56c8" />

---

## 8. Gestión de Pacientes

### TC-GP-FUNC-01 — Visualización de la lista de pacientes

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-01 |
| **Descripción** | Verificar que la tabla de pacientes carga con las columnas esperadas y datos paginados. |
| **Precondiciones** | El especialista está en `/specialist/patients`. |
| **Pasos** | 1. Observar la tabla de pacientes. 2. Verificar las columnas presentes. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | La tabla muestra columnas: nombre, diagnóstico, edad, sesiones, última sesión y estado. Los datos están paginados. |
| **Resultado real** |La tabla muestra columnas: nombre, diagnóstico, edad, sesiones, última sesión y estado. Los datos están paginados.|
| **Estado** |PASS |
<img width="1674" height="262" alt="image" src="https://github.com/user-attachments/assets/793de955-80de-4eba-8eed-22c9da4766f6" />

---

### TC-GP-FUNC-02 — Registrar un paciente con datos válidos

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-02 |
| **Descripción** | Verificar que el especialista puede registrar un nuevo paciente con todos los campos requeridos válidos. |
| **Precondiciones** | El especialista está en `/specialist/patients`. |
| **Pasos** | 1. Presionar el botón de crear paciente. 2. Completar los datos del paciente. 3. Completar los datos del apoderado. 4. Confirmar el registro. |
| **Datos de entrada** | Nombre: `Juan` · Apellidos: `Quispe Mamani` · Fecha de nacimiento: `2012-03-15` · DNI: `30456789` · Diagnóstico: `ACV isquémico` · Género: `Masculino` · Apoderado: `Rosa Mamani` · DNI apoderado: `45678901` · Relación: `Madre` · Teléfono apoderado: `987111333` · Correo apoderado: `mamani@gmail.com`|
| **Resultado esperado** | El paciente aparece en la lista con estado "Activo". El formulario se cierra sin errores. |
| **Resultado real** |El paciente aparece en la lista con estado "Activo". El formulario se cierra sin errores. |
| **Estado** |PASS |
<img width="590" height="660" alt="image" src="https://github.com/user-attachments/assets/88181675-5d4f-4c88-92ed-63b262894c8a" />
<img width="1669" height="217" alt="image" src="https://github.com/user-attachments/assets/2dd6a267-9512-498c-a83e-b930a22e6c4e" />

---

### TC-GP-FUNC-03 — Editar datos de un paciente existente

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-03 |
| **Descripción** | Verificar que el especialista puede editar los datos de un paciente y los cambios se reflejan en la lista. |
| **Precondiciones** | Existe al menos un paciente registrado. |
| **Pasos** | 1. Presionar "Editar" sobre un paciente. 2. Modificar el diagnóstico. 3. Guardar los cambios. |
| **Datos de entrada** | Diagnóstico editado: `ACV isquémico con hemiparesia derecha` |
| **Resultado esperado** | La ficha del paciente refleja el diagnóstico actualizado. |
| **Resultado real** |La ficha del paciente refleja el diagnóstico actualizado. |
| **Estado** |PASS |
<img width="1648" height="174" alt="image" src="https://github.com/user-attachments/assets/0491b379-62e9-4aa1-a5b6-fc4d3c0f51d9" />

---

### TC-GP-FUNC-04 — Archivar un paciente activo

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-04 |
| **Descripción** | Verificar que el especialista puede archivar un paciente y que el sistema solicita confirmación antes de ejecutar. |
| **Precondiciones** | Existe un paciente con estado "Activo". |
| **Pasos** | 1. Localizar un paciente activo. 2. Presionar "Archivar". 3. Verificar que aparece un diálogo de confirmación. 4. Confirmar. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El diálogo de confirmación se muestra con el nombre del paciente. Tras confirmar, el paciente aparece con estado "Archivado" y no desaparece del historial. |
| **Resultado real** |El diálogo de confirmación se muestra con el nombre del paciente. Tras confirmar, el paciente aparece con estado "Archivado" y no desaparece del historial |
| **Estado** |PASS |
<img width="413" height="240" alt="image" src="https://github.com/user-attachments/assets/72ddf6f0-340f-4b55-bf7b-3cef11f6d40e" />
<img width="1657" height="144" alt="image" src="https://github.com/user-attachments/assets/a9dd862c-12ef-4f3f-9760-56d74df36247" />

---

### TC-GP-FUNC-05 — Reactivar un paciente archivado

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-05 |
| **Descripción** | Verificar que el especialista puede restaurar un paciente archivado a estado activo. |
| **Precondiciones** | Existe un paciente con estado "Archivado". |
| **Pasos** | 1. Filtrar la lista por estado "Archivado". 2. Localizar el paciente. 3. Presionar la acción de reactivar. 4. Confirmar. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El paciente regresa al estado "Activo" y aparece en la lista de pacientes activos. |
| **Resultado real** |No se puede reactivar un paciente archivado |
| **Estado** |FAIL |
<img width="1662" height="143" alt="image" src="https://github.com/user-attachments/assets/e245a9be-7ede-4c3d-aab9-596a0ab1df98" />

---

### TC-GP-FUNC-06 — Buscar paciente por nombre en tiempo real

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-06 |
| **Descripción** | Verificar que el buscador filtra pacientes por nombre dinámicamente. |
| **Precondiciones** | Existen al menos dos pacientes con nombres distintos. |
| **Pasos** | 1. Escribir parte del nombre de un paciente en el campo de búsqueda. 2. Observar la tabla mientras se escribe. |
| **Datos de entrada** | Texto de búsqueda: primeras letras del nombre de un paciente conocido. |
| **Resultado esperado** | La tabla se filtra en tiempo real mostrando solo los pacientes cuyo nombre coincide. |
| **Resultado real** |La tabla se filtra en tiempo real mostrando solo los pacientes cuyo nombre coincide. |
| **Estado** |PASS |
<img width="1693" height="228" alt="image" src="https://github.com/user-attachments/assets/180a54eb-7178-4d17-b002-c28050b5413c" />
<img width="1683" height="286" alt="image" src="https://github.com/user-attachments/assets/f4d8fe8f-29e1-4110-aa27-74bc2a2769dd" />

---

### TC-GP-FUNC-07 — Filtrar pacientes por estado

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-07 |
| **Descripción** | Verificar que el filtro por estado muestra correctamente pacientes activos, archivados o todos. |
| **Precondiciones** | Existen pacientes activos y archivados. |
| **Pasos** | 1. Seleccionar filtro "Activo". 2. Verificar resultados. 3. Seleccionar "Archivado". 4. Verificar resultados. 5. Seleccionar "Todos". |
| **Datos de entrada** | Filtros: `Activo`, `Archivado`, `Todos` |
| **Resultado esperado** | Cada filtro muestra únicamente los pacientes en el estado correspondiente. Con "Todos" aparecen ambos. |
| **Resultado real** |Cada filtro muestra únicamente los pacientes en el estado correspondiente. Con "Todos" aparecen ambos |
| **Estado** |PASS |
<img width="1674" height="249" alt="image" src="https://github.com/user-attachments/assets/e63a3630-12e3-4ffb-bb25-10d45fa7c93b" />
<img width="1655" height="226" alt="image" src="https://github.com/user-attachments/assets/9390f306-2d2e-45cd-8681-abe873e5bba4" />

---

### TC-GP-FUNC-08 — Ver ficha individual de paciente

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-08 |
| **Descripción** | Verificar que la ficha de paciente muestra correctamente todas sus secciones. |
| **Precondiciones** | Existe al menos un paciente registrado. |
| **Pasos** | 1. Presionar sobre un paciente para acceder a su ficha. 2. Verificar la sección de cabecera. 3. Revisar la pestaña de información del apoderado. 4. Revisar la pestaña de historial de sesiones. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | La cabecera muestra nombre, DNI, género, edad calculada, diagnóstico y estado. Las pestañas de apoderado e historial cargan correctamente. |
| **Resultado real** | La cabecera muestra nombre, DNI, género, edad calculada, diagnóstico y estado. Las pestañas de apoderado e historial cargan correctamente |
| **Estado** |PASS |
<img width="1189" height="786" alt="image" src="https://github.com/user-attachments/assets/91291415-3937-4778-8948-f71b1c7cf96f" />

---

### TC-GP-FUNC-09 — Edad calculada automáticamente desde fecha de nacimiento

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-FUNC-09 |
| **Descripción** | Verificar que la edad mostrada en la ficha del paciente es calculada correctamente a partir de la fecha de nacimiento. |
| **Precondiciones** | Existe un paciente con fecha de nacimiento conocida. |
| **Pasos** | 1. Acceder a la ficha del paciente. 2. Verificar el campo edad. 3. Calcular manualmente la edad según la fecha de nacimiento registrada. |
| **Datos de entrada** | Paciente con `birth_date` conocida (ej. `1975-03-15`). |
| **Resultado esperado** | La edad mostrada coincide con la edad real calculada desde la fecha de nacimiento hasta la fecha actual. |
| **Resultado real** |La edad mostrada coincide con la edad real calculada desde la fecha de nacimiento hasta la fecha actual. |
| **Estado** |PASS |
<img width="1086" height="215" alt="image" src="https://github.com/user-attachments/assets/84e47382-820d-42f6-ba3c-989f3b80596a" />

---

### TC-GP-NEG-01 — Crear paciente sin nombre

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-NEG-01 |
| **Descripción** | Verificar que el sistema impide registrar un paciente con el campo nombre vacío. |
| **Precondiciones** | El formulario de creación de paciente está abierto. |
| **Pasos** | 1. Dejar el campo nombre vacío. 2. Completar los demás campos requeridos. 3. Intentar guardar. |
| **Datos de entrada** | Nombre: *(vacío)* |
| **Resultado esperado** | El sistema muestra un error de validación inline. El paciente no se registra. |
| **Resultado real** | El sistema muestra un error de validación inline. El paciente no se registra.  |
| **Estado** |PASS |
<img width="586" height="653" alt="image" src="https://github.com/user-attachments/assets/a6cdebfc-f532-4d71-8c40-d023ab9891e4" />

---


### TC-GP-NEG-02 — Crear paciente con DNI de longitud incorrecta

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-NEG-02 |
| **Descripción** | Verificar que el sistema rechaza un DNI con más o menos de 8 dígitos. |
| **Precondiciones** | El formulario de creación de paciente está abierto. |
| **Pasos** | 1. Ingresar todos los campos válidos. 2. Ingresar `1234567` (7 dígitos) en el campo DNI. 3. Intentar guardar. |
| **Datos de entrada** | DNI: `1234567` (7 dígitos) |
| **Resultado esperado** | El sistema muestra un error de validación indicando que el DNI debe tener 8 dígitos. El paciente no se registra. |
| **Resultado real** |El sistema muestra un error de validación indicando que el DNI debe tener 8 dígitos. El paciente no se registra.  |
| **Estado** |PASS |
<img width="283" height="119" alt="image" src="https://github.com/user-attachments/assets/87c98df5-6d04-417a-a870-1a0eeff04cd4" />

---

### TC-GP-NEG-03 — Crear paciente sin fecha de nacimiento

| Campo | Detalle |
|---|---|
| **ID** | TC-GP-NEG-03 |
| **Descripción** | Verificar que el sistema impide registrar un paciente sin fecha de nacimiento. |
| **Precondiciones** | El formulario de creación de paciente está abierto. |
| **Pasos** | 1. Completar todos los campos excepto la fecha de nacimiento. 2. Intentar guardar. |
| **Datos de entrada** | Fecha de nacimiento: *(vacía)* |
| **Resultado esperado** | El sistema muestra un error de validación inline. El paciente no se registra. |
| **Resultado real** |El sistema muestra un error de validación inline. El paciente no se registra. |
| **Estado** |PASS |
<img width="300" height="127" alt="image" src="https://github.com/user-attachments/assets/336cbaee-61fc-4912-a730-4c896f17af05" />

---

## 9. Configuración de Sesión

> **Nota:** Las pruebas de esta sección cubren únicamente la configuración y guardado de parámetros. Las pruebas de lanzamiento con Kinect están **BLOQUEADAS** por falta de acceso al dispositivo físico.

---

### TC-CS-FUNC-01 — Acceder al formulario de configuración de sesión

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-FUNC-01 |
| **Descripción** | Verificar que el formulario de configuración de sesión carga correctamente con todas sus secciones. |
| **Precondiciones** | El especialista está autenticado. |
| **Pasos** | 1. Navegar a `/specialist/sessions/config`. 2. Observar las secciones del formulario. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El formulario carga con las secciones: Selección de paciente, Parámetros de sesión (sliders), Dispositivos y planificación. |
| **Resultado real** | El formulario carga con las secciones: Selección de paciente, Parámetros de sesión (sliders), Dispositivos y planificación.  |
| **Estado** |PASS |
<img width="1275" height="958" alt="image" src="https://github.com/user-attachments/assets/e6ebab9f-d06e-4b82-aa07-2f63f4e65575" />

---

### TC-CS-FUNC-02 — Seleccionar un paciente activo para la sesión

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-FUNC-02 |
| **Descripción** | Verificar que el selector de paciente solo muestra pacientes con estado activo. |
| **Precondiciones** | Existen pacientes activos y archivados. El formulario de configuración está abierto. |
| **Pasos** | 1. Abrir el selector de paciente. 2. Revisar los pacientes disponibles. 3. Buscar si aparece algún paciente archivado. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Solo aparecen pacientes con estado activo. Los pacientes archivados no están disponibles para selección. |
| **Resultado real** |Aparece un paciente con estado archivado |
| **Estado** |FAIL |
<img width="529" height="228" alt="image" src="https://github.com/user-attachments/assets/ef98d085-3ee4-4f33-aba4-086514acfdf9" />

---

### TC-CS-FUNC-03 — Configurar parámetros de sesión con sliders

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-FUNC-03 |
| **Descripción** | Verificar que los sliders de parámetros funcionan dentro de sus rangos definidos y actualizan el valor mostrado. |
| **Precondiciones** | El formulario de configuración está abierto. |
| **Pasos** | 1. Ajustar el slider de Velocidad del río. 2. Ajustar el slider de Rocas. 3. Ajustar el slider de Monedas. 4. Ajustar el slider de Duración. 5. Ajustar el slider de Sensibilidad. 6. Verificar que cada valor se actualiza visualmente. |
| **Datos de entrada** | Velocidad: `2.0` · Rocas: `20` · Monedas: `35` · Duración: `300s` · Sensibilidad: `7` |
| **Resultado esperado** | Cada slider acepta el valor dentro de su rango y lo muestra actualizado. Ningún slider permite valores fuera de su rango. |
| **Resultado real** |Cada slider acepta el valor dentro de su rango y lo muestra actualizado. Ningún slider permite valores fuera de su rango. |
| **Estado** |PASS |
<img width="567" height="631" alt="image" src="https://github.com/user-attachments/assets/dde83a3c-f030-4642-9f16-660b235aaa72" />

---

### TC-CS-FUNC-04 — Guardar configuración como plantilla

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-FUNC-04 |
| **Descripción** | Verificar que el especialista puede guardar los parámetros actuales como una plantilla reutilizable. |
| **Precondiciones** | El formulario de configuración tiene parámetros definidos. |
| **Pasos** | 1. Configurar los parámetros deseados. 2. Presionar "Guardar como plantilla". 3. Ingresar un nombre para la plantilla. 4. Confirmar. |
| **Datos de entrada** | Nombre de plantilla: `Sesión inicial estándar` |
| **Resultado esperado** | La plantilla queda guardada y aparece disponible en el selector de plantillas del formulario. |
| **Resultado real** |La plantila no queda guardada boton no hace nada |
| **Estado** |FAIL |
<img width="515" height="304" alt="image" src="https://github.com/user-attachments/assets/0d7f09a1-afb6-4d6e-9bfc-e0da1eb66282" />

---

### TC-CS-FUNC-05 — Cargar una plantilla existente

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-FUNC-05 |
| **Descripción** | Verificar que al seleccionar una plantilla todos los parámetros del formulario se autocompletan con los valores guardados. |
| **Precondiciones** | Existe al menos una plantilla guardada (puede usarse la de TC-CS-FUNC-04). |
| **Pasos** | 1. Abrir el selector de plantillas en la cabecera del formulario. 2. Seleccionar una plantilla existente. 3. Verificar que los sliders se actualizan. |
| **Datos de entrada** | Plantilla: `Sesión inicial estándar` |
| **Resultado esperado** | Todos los parámetros del formulario (velocidad, rocas, monedas, duración, sensibilidad) se actualizan con los valores de la plantilla seleccionada. |
| **Resultado real** |Al no poder registrar plantillas no se pueden acceder a estas y no hay un apartado paraestas|
| **Estado** |FAIL |
<img width="1919" height="861" alt="image" src="https://github.com/user-attachments/assets/18d5c48f-26d1-4344-9a3b-bf16ee6610cb" />

---

### TC-CS-NEG-01 — Intentar crear sesión sin seleccionar paciente

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-NEG-01 |
| **Descripción** | Verificar que el sistema impide avanzar en la configuración si no se ha seleccionado un paciente. |
| **Precondiciones** | El formulario de configuración está abierto con el campo de paciente vacío. |
| **Pasos** | 1. Dejar el selector de paciente sin selección. 2. Completar los demás parámetros. 3. Intentar guardar o continuar. |
| **Datos de entrada** | Paciente: *(sin seleccionar)* |
| **Resultado esperado** | El sistema muestra un mensaje de validación indicando que se debe seleccionar un paciente. No avanza al siguiente paso. |
| **Resultado real** |El sistema muestra un mensaje de validación indicando que se debe seleccionar un paciente. No avanza al siguiente paso |
| **Estado** |PASS |
<img width="1147" height="748" alt="image" src="https://github.com/user-attachments/assets/83744637-5863-49f9-9322-1e4e001a104d" />

---

### TC-CS-NEG-02 — Verificar que Kinect aparece como dispositivo no desactivable

| Campo | Detalle |
|---|---|
| **ID** | TC-CS-NEG-02 |
| **Descripción** | Verificar que el dispositivo Kinect está siempre habilitado en la sección de dispositivos y no puede desactivarse. |
| **Precondiciones** | El formulario de configuración está abierto. |
| **Pasos** | 1. Localizar la sección de dispositivos y biosensores. 2. Observar el estado del toggle de Kinect. 3. Intentar desactivarlo. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El toggle de Kinect está activado y no permite ser desactivado (aparece deshabilitado o fijo). |
| **Resultado real** |El toggle puede activarse y desactivarse no obstante no se puede registrar un sesion sin este activado |
| **Estado** |FAIL |
<img width="1044" height="615" alt="image" src="https://github.com/user-attachments/assets/b4efed01-21b7-4a65-b141-6bd3c209fd22" />

---

## 10. Mi Cuenta

### TC-MC-FUNC-01 — Visualización de datos del perfil

| Campo | Detalle |
|---|---|
| **ID** | TC-MC-FUNC-01 |
| **Descripción** | Verificar que la sección Mi Cuenta muestra los datos del especialista autenticado. |
| **Precondiciones** | El especialista tiene sesión activa y accede a la sección de perfil. |
| **Pasos** | 1. Navegar a la sección Mi Cuenta. 2. Observar los datos mostrados. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Se muestran nombre, correo y rol del especialista autenticado, coherentes con la cuenta de ingreso. |
| **Resultado real** |Se muestran nombre, correo y rol del especialista autenticado, coherentes con la cuenta de ingreso. |
| **Estado** |PASS |
<img width="1919" height="836" alt="image" src="https://github.com/user-attachments/assets/460742f3-7087-4557-ba60-7c581d90157d" />

---


### TC-MC-FUNC-02 — Cambio de contraseña desde el perfil

| Campo | Detalle |
|---|---|
| **ID** | TC-MC-FUNC-02 |
| **Descripción** | Verificar que el especialista puede cambiar su contraseña ingresando la contraseña actual y una nueva válida. |
| **Precondiciones** | El especialista está en la sección de perfil. |
| **Pasos** | 1. Localizar la opción de cambiar contraseña. 2. Ingresar la contraseña actual. 3. Ingresar una nueva contraseña válida. 4. Confirmar la nueva contraseña. 5. Guardar. |
| **Datos de entrada** | Contraseña actual: *(contraseña vigente)* · Nueva contraseña: `NuevaClave2024&` · Confirmación: `NuevaClave2024&` |
| **Resultado esperado** | El sistema confirma el cambio exitoso. La sesión puede continuar o solicita nuevo login según el comportamiento del sistema. |
| **Resultado real** |El sistema confirma el cambio exitoso. La sesión puede continuar o solicita nuevo login según el comportamiento del sistema. |
| **Estado** |PASS|
<img width="1369" height="455" alt="image" src="https://github.com/user-attachments/assets/ec313739-3131-4dd8-915d-258de57763a4" />

---

### TC-MC-NEG-01 — Cambiar contraseña con contraseña actual incorrecta

| Campo | Detalle |
|---|---|
| **ID** | TC-MC-NEG-01 |
| **Descripción** | Verificar que el sistema rechaza el cambio de contraseña si la contraseña actual ingresada es incorrecta. |
| **Precondiciones** | El especialista está en la sección de cambio de contraseña. |
| **Pasos** | 1. Ingresar una contraseña actual incorrecta. 2. Ingresar una nueva contraseña válida. 3. Confirmarla. 4. Intentar guardar. |
| **Datos de entrada** | Contraseña actual: `incorrecta123` · Nueva: `NuevaClave2024&` · Confirmación: `NuevaClave2024&` |
| **Resultado esperado** | El sistema muestra un mensaje de error indicando que la contraseña actual es incorrecta. No se realiza el cambio. |
| **Resultado real** |El sistema no muestra el mensaje de error no obstante no se actualiza |
| **Estado** |PASS |
<img width="824" height="525" alt="image" src="https://github.com/user-attachments/assets/16fbcd06-9ea6-42ec-a224-5e3984bbb729" />

---

### TC-MC-NEG-02 — Cambiar contraseña con nueva contraseña y confirmación distintas

| Campo | Detalle |
|---|---|
| **ID** | TC-MC-NEG-02 |
| **Descripción** | Verificar que el sistema rechaza el cambio cuando la nueva contraseña y su confirmación no coinciden. |
| **Precondiciones** | El especialista está en la sección de cambio de contraseña. |
| **Pasos** | 1. Ingresar la contraseña actual correcta. 2. Ingresar una nueva contraseña. 3. Ingresar una confirmación diferente. 4. Intentar guardar. |
| **Datos de entrada** | Nueva contraseña: `NuevaClave2022&` · Confirmación: `NuevaClave2021&` |
| **Resultado esperado** | El sistema muestra un error inline indicando que las contraseñas no coinciden. No se realiza el cambio. |
| **Resultado real** |El sistema bloquea el boton de actualizar contraseña pero no muestra un mensaje emergente|
| **Estado** |FAIL |
<img width="798" height="484" alt="image" src="https://github.com/user-attachments/assets/b3ef3f72-7046-4c36-bd4d-6e97cff011d5" />

---

### TC-MC-VAL-01 — Verificar que el correo no es editable desde el perfil

| Campo | Detalle |
|---|---|
| **ID** | TC-MC-VAL-01 |
| **Descripción** | Verificar que el campo correo electrónico no permite edición desde la sección de perfil. |
| **Precondiciones** | El especialista está en la sección Mi Cuenta. |
| **Pasos** | 1. Observar el campo de correo en el perfil. 2. Intentar modificarlo. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El campo correo está deshabilitado o es de solo lectura. No permite edición. |
| **Resultado real** |El campo correo está deshabilitado o es de solo lectura. No permite edición. |
| **Estado** |PASS |
<img width="816" height="414" alt="image" src="https://github.com/user-attachments/assets/c00dc2cd-bb03-4f04-9bab-dc7482e42ae8" />

---
