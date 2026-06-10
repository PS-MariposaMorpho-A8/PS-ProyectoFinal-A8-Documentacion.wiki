<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Diseño de Casos de Prueba Funcionales — RehabACV Frontend</h1>
<h2>Convenciones</h2>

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

---

### TC-AU-FUNC-04 — Visibilidad de contraseña (mostrar/ocultar)

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-FUNC-04 |
| **Descripción** | Verificar que el ícono dentro del campo contraseña permite alternar entre texto visible y oculto. |
| **Precondiciones** | El sistema muestra la pantalla de login. |
| **Pasos** | 1. Ingresar una contraseña en el campo. 2. Presionar el ícono de mostrar/ocultar contraseña. 3. Verificar que el texto es visible. 4. Presionar nuevamente el ícono. |
| **Datos de entrada** | Contraseña: `superadmin123` |
| **Resultado esperado** | Al presionar el ícono, la contraseña cambia entre texto visible y puntos/asteriscos. |
| **Resultado real** | |
| **Estado** | |

---

### TC-AU-NEG-01 — Login con contraseña incorrecta

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-NEG-01 |
| **Descripción** | Verificar que el sistema muestra el mensaje de error correcto al ingresar contraseña incorrecta sin limpiar los campos. |
| **Precondiciones** | El sistema muestra la pantalla de login. |
| **Pasos** | 1. Ingresar un correo válido. 2. Ingresar una contraseña incorrecta. 3. Presionar el botón de ingreso. |
| **Datos de entrada** | Correo: `superadmin123@gmail.com` · Contraseña: `wrongpassword` |
| **Resultado esperado** | El sistema muestra el mensaje "Correo o contraseña incorrectos" bajo el formulario. Los campos no se limpian. No se produce redirección. |
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

---

### TC-AU-NEG-03 — Login con cuenta desactivada

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-NEG-03 |
| **Descripción** | Verificar que el sistema muestra el banner de advertencia al intentar ingresar con una cuenta desactivada. |
| **Precondiciones** | Existe un usuario con cuenta desactivada en el sistema. |
| **Pasos** | 1. Ingresar las credenciales de un usuario con cuenta desactivada. 2. Presionar el botón de ingreso. |
| **Datos de entrada** | Credenciales de cuenta desactivada (ej. especialista bloqueado). |
| **Resultado esperado** | El sistema muestra un banner amarillo con el mensaje "Tu cuenta está desactivada. Contacta al administrador." No se produce redirección. |
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

---

### TC-AU-VAL-01 — Estado del botón durante autenticación

| Campo | Detalle |
|---|---|
| **ID** | TC-AU-VAL-01 |
| **Descripción** | Verificar que el botón de ingreso se deshabilita y muestra indicador de carga mientras se procesa la autenticación. |
| **Precondiciones** | El sistema muestra la pantalla de login. |
| **Pasos** | 1. Ingresar credenciales válidas. 2. Presionar el botón de ingreso. 3. Observar el estado del botón inmediatamente después de presionarlo. |
| **Datos de entrada** | Correo: `superadmin123@gmail.com` · Contraseña: `superadmin123` |
| **Resultado esperado** | El botón se deshabilita y muestra un indicador de carga (spinner u otro) mientras se procesa la solicitud. |
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado esperado** | Se muestran las tarjetas: Especialistas Activos, Pacientes Activos, Sesiones de la semana actual y Acciones recientes, todas con valores numéricos (no vacías ni con error). |
| **Resultado real** | |
| **Estado** | |

---

### TC-DA-FUNC-02 — Visualización de actividad reciente

| Campo | Detalle |
|---|---|
| **ID** | TC-DA-FUNC-02 |
| **Descripción** | Verificar que la tabla de actividad reciente muestra hasta 8 entradas con los datos esperados. |
| **Precondiciones** | El superadmin está en `/admin/dashboard`. Existen acciones registradas en el sistema. |
| **Pasos** | 1. Observar la sección de actividad reciente. 2. Contar las entradas mostradas. 3. Verificar las columnas de cada entrada. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Se muestran máximo 8 entradas. Cada entrada incluye: usuario, acción (con badge), y fecha/hora. |
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

---

### TC-GU-FUNC-02 — Crear usuario especialista con datos válidos

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-02 |
| **Descripción** | Verificar que el superadmin puede registrar un nuevo usuario especialista con todos los campos válidos. |
| **Precondiciones** | El superadmin está en `/admin/users`. |
| **Pasos** | 1. Presionar el botón de crear usuario. 2. Completar el paso 1 del modal (selección de tipo). 3. Completar el paso 2 con los datos del especialista. 4. Usar el botón de generar contraseña si está disponible. 5. Confirmar la creación. |
| **Datos de entrada** | Nombre: `María López Torres` · Correo: `mlopez@rehab.pe` · Contraseña: generada por el sistema · Rol: `Especialista` · DNI: `74123456` · Teléfono: `987000111` |
| **Resultado esperado** | El usuario aparece en la tabla con estado "Activo". El modal se cierra y no se muestran errores. |
| **Resultado real** | |
| **Estado** | |

---

### TC-GU-FUNC-03 — Editar datos de un usuario existente

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-FUNC-03 |
| **Descripción** | Verificar que el superadmin puede editar el nombre de un usuario existente. |
| **Precondiciones** | Existe al menos un usuario especialista en la lista. |
| **Pasos** | 1. Localizar un usuario en la tabla. 2. Abrir el modal de edición. 3. Modificar el nombre. 4. Confirmar los cambios. |
| **Datos de entrada** | Nombre editado: `María López Sánchez` |
| **Resultado esperado** | La tabla refleja el nombre actualizado. El correo no es editable desde este modal. |
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

---

### TC-GU-NEG-01 — Crear usuario con correo duplicado

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-NEG-01 |
| **Descripción** | Verificar que el sistema impide crear un usuario con un correo que ya está registrado. |
| **Precondiciones** | Existe un usuario registrado con un correo conocido. |
| **Pasos** | 1. Abrir el modal de creación de usuario. 2. Completar todos los campos usando el correo de un usuario ya existente. 3. Confirmar la creación. |
| **Datos de entrada** | Correo: correo de un usuario ya registrado (ej. `mlopez@rehab.pe`). |
| **Resultado esperado** | El sistema muestra un mensaje de error indicando que el correo ya está en uso. El usuario no se crea. |
| **Resultado real** | |
| **Estado** | |

---

### TC-GU-NEG-02 — Crear usuario con contraseña que no cumple requisitos

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-NEG-02 |
| **Descripción** | Verificar que el sistema rechaza contraseñas que no cumplen el mínimo de 8 caracteres con al menos una letra y un número. |
| **Precondiciones** | El modal de creación de usuario está abierto. |
| **Pasos** | 1. Completar todos los campos. 2. Ingresar una contraseña de menos de 8 caracteres o sin números. 3. Intentar guardar. |
| **Datos de entrada** | Contraseña: `abc123` (menos de 8 caracteres) |
| **Resultado esperado** | El sistema muestra un mensaje de error inline indicando que la contraseña no cumple los requisitos. El usuario no se crea. |
| **Resultado real** | |
| **Estado** | |

---

### TC-GU-NEG-03 — Crear usuario con correo en formato inválido

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-NEG-03 |
| **Descripción** | Verificar que el sistema valida el formato del correo al crear un usuario. |
| **Precondiciones** | El modal de creación de usuario está abierto. |
| **Pasos** | 1. Ingresar un texto sin formato válido de correo. 2. Completar los demás campos. 3. Intentar guardar. |
| **Datos de entrada** | Correo: `correo_sin_arroba` |
| **Resultado esperado** | El sistema muestra un mensaje de error de formato inline. El usuario no se crea. |
| **Resultado real** | |
| **Estado** | |

---

### TC-GU-NEG-04 — Crear usuario con nombre demasiado corto

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-NEG-04 |
| **Descripción** | Verificar que el sistema rechaza nombres con menos de 3 caracteres. |
| **Precondiciones** | El modal de creación de usuario está abierto. |
| **Pasos** | 1. Ingresar `AB` en el campo de nombre. 2. Completar los demás campos con datos válidos. 3. Intentar guardar. |
| **Datos de entrada** | Nombre: `AB` |
| **Resultado esperado** | El sistema muestra un mensaje de error inline indicando que el nombre debe tener al menos 3 caracteres. |
| **Resultado real** | |
| **Estado** | |

---

### TC-GU-NEG-05 — Intentar eliminar un usuario

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-NEG-05 |
| **Descripción** | Verificar que el sistema no ofrece la opción de eliminar usuarios de forma permanente. |
| **Precondiciones** | El superadmin está en `/admin/users` con la lista de usuarios visible. |
| **Pasos** | 1. Revisar todas las acciones disponibles por usuario en la tabla. 2. Buscar alguna opción de eliminación permanente. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | No existe ningún botón ni opción de eliminación permanente. Solo se ofrecen acciones de activar/desactivar y editar. |
| **Resultado real** | |
| **Estado** | |

---

### TC-GU-VAL-01 — Verificar que correo y contraseña no son editables en modal de edición

| Campo | Detalle |
|---|---|
| **ID** | TC-GU-VAL-01 |
| **Descripción** | Verificar que el modal de edición de usuario no permite modificar el correo electrónico ni la contraseña. |
| **Precondiciones** | El superadmin abre el modal de edición de un usuario. |
| **Pasos** | 1. Presionar "Editar" sobre un usuario. 2. Observar los campos disponibles en el modal. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El modal no muestra campos editables para correo ni contraseña. Solo nombre (y rol si aplica) son modificables. |
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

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
| **Resultado real** | |
| **Estado** | |

---

### TC-TZ-NEG-01 — Filtrar logs con rango de fechas invertido

| Campo | Detalle |
|---|---|
| **ID** | TC-TZ-NEG-01 |
| **Descripción** | Verificar el comportamiento al ingresar una fecha de inicio posterior a la fecha de fin. |
| **Precondiciones** | El superadmin está en `/admin/logs`. |
| **Pasos** | 1. Ingresar como fecha de inicio una fecha posterior a la fecha de fin. 2. Aplicar el filtro. |
| **Datos de entrada** | Fecha inicio: `2025-12-31` · Fecha fin: `2025-01-01` |
| **Resultado esperado** | El sistema muestra un mensaje de error de validación, no muestra resultados o muestra la tabla vacía con un mensaje indicativo. No se produce un error crítico. |
| **Resultado real** | |
| **Estado** | |

---


---

