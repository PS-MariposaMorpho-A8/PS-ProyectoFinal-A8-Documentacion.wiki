# Pruebas Unitarias - Frontend
Este documento sirve como la guía principal para la suite de pruebas automatizadas del frontend de **RehabACV**. Todas las pruebas están escritas usando **Vitest** y **React Testing Library**.

## 1. Objetivo

Garantizar la estabilidad y prevenir regresiones en los flujos principales de la aplicación, como la autenticación, la gestión de usuarios (especialistas y pacientes) y la programación de sesiones de rehabilitación.

## 2. Módulo Autenticación

El módulo de autenticación es el encargado de gestionar el acceso de los usuarios al sistema RehabACV. Su función principal es validar las credenciales ingresadas, identificar el rol del usuario (Especialista o Superadministrador) y redirigirlo a la interfaz correspondiente. Además, controla situaciones especiales como el primer inicio de sesión, donde se requiere el cambio obligatorio de contraseña, y proporciona retroalimentación adecuada ante intentos de acceso fallidos. Este módulo constituye la primera capa de seguridad de la aplicación y garantiza que únicamente usuarios autorizados puedan acceder a las funcionalidades del sistema.

### 2.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-FRONT-01 | Renderización correcta del formulario | Renderizar componente Login | Se muestran los campos de correo electrónico, contraseña y los botones de acceso para especialista y superadministrador | PASS |
| PU-FRONT-02 | Ingreso de datos en los campos | Correo electrónico y contraseña válidos | Los valores ingresados son mostrados correctamente en los campos correspondientes | PASS |
| PU-FRONT-03 | Inicio de sesión exitoso como Especialista | Credenciales válidas de especialista | Usuario autenticado, actualización del store y redirección a `/specialist/dashboard` | PASS |
| PU-FRONT-04 | Validación de primer inicio de sesión | Usuario con `must_change_password = true` | Se actualiza el estado global indicando que el usuario debe cambiar su contraseña y se almacena la sugerencia recibida | PASS |
| PU-FRONT-05 | Inicio de sesión exitoso como Superadministrador | Credenciales válidas de superadministrador | Usuario autenticado y redirección a `/admin/dashboard` | PASS |
| PU-FRONT-06 | Inicio de sesión fallido | Credenciales inválidas | Se muestra un mensaje de error y los campos conservan los valores ingresados | PASS |
| PU-FRONT-07 | Alternar visibilidad de contraseña | Clic sobre el botón mostrar/ocultar contraseña | El campo alterna correctamente entre los tipos `password` y `text` | PASS |

## 3. Módulo Dashboard

El módulo Dashboard proporciona una vista resumida de la información más relevante del sistema según el rol del usuario autenticado. Para los administradores, presenta indicadores generales, actividad reciente y accesos rápidos a funcionalidades de gestión. Para los especialistas, muestra información relacionada con sus pacientes, sesiones de rehabilitación y métricas de actividad. Este módulo permite a los usuarios acceder rápidamente a la información crítica para la toma de decisiones y el desarrollo eficiente de sus actividades diarias.

### 3.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-FRONT-08 | Renderización de métricas generales (Administrador) | Dashboard cargado con datos simulados de especialistas, pacientes y sesiones | Las métricas principales se muestran correctamente según los datos obtenidos del servicio | PASS |
| PU-FRONT-09 | Límite de registros de actividad reciente | Dashboard cargado con 10 registros de actividad reciente | Solo se visualizan los primeros 7 registros en la sección de actividad reciente | PASS |
| PU-FRONT-10 | Navegación mediante accesos rápidos (Administrador) | Selección de los botones "Gestionar usuarios" y "Log de trazabilidad" | El sistema redirige a `/admin/users` y `/admin/logs` respectivamente | PASS |
| PU-FRONT-11 | Visualización de saludo personalizado (Especialista) | Especialista autenticado con nombre "Gomez" | Se muestra el saludo personalizado "Dr. Gomez" en el dashboard | PASS |
| PU-FRONT-12 | Límite de pacientes recientes | Dashboard cargado con 7 pacientes recientes | Solo se visualizan los primeros 5 pacientes en la lista de pacientes recientes | PASS |
| PU-FRONT-13 | Renderización del resumen de actividad (Especialista) | Dashboard cargado con datos simulados de pacientes y sesiones | Las métricas de pacientes totales y sesiones totales se muestran correctamente | PASS |
| PU-FRONT-14 | Navegación mediante accesos rápidos (Especialista) | Selección de los botones "Nuevo Paciente" y "Nueva Sesión" | El sistema redirige a `/specialist/patients` y `/specialist/sessions/config` respectivamente | PASS |

## 4. Módulo Gestión de Pacientes

El módulo de Gestión de Pacientes permite a los especialistas visualizar, buscar, registrar y administrar la información de los pacientes asignados. Además, facilita la gestión de datos clínicos y de los apoderados responsables, garantizando un acceso rápido a la información necesaria para el seguimiento de los procesos de rehabilitación. Este módulo también incorpora validaciones para asegurar la integridad de los datos ingresados y mecanismos para archivar pacientes cuando sea necesario.

### 4.1. Tabla de Casos de Prueba


| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-FRONT-15 | Renderización de la lista de pacientes | Acceso al módulo con pacientes registrados | Se muestra correctamente la lista de pacientes obtenida desde la API | PASS |
| PU-FRONT-16 | Visualización de información de paciente | Selección de un paciente de la lista | Se muestran los datos personales y clínicos del paciente seleccionado | PASS |
| PU-FRONT-17 | Búsqueda de pacientes por nombre | Ingreso de texto en la barra de búsqueda | La lista se filtra mostrando únicamente los pacientes coincidentes | PASS |
| PU-FRONT-18 | Filtrado de pacientes por estado | Selección de un estado en el filtro correspondiente | Se muestran únicamente los pacientes que cumplen el criterio seleccionado | PASS |
| PU-FRONT-19 | Generación de consentimiento informado exitosa | Solicitud de generación de consentimiento | Se genera el documento PDF y se habilita su visualización o descarga | PASS |
| PU-FRONT-20 | Error durante la generación de consentimiento | Fallo simulado del servicio de generación | Se muestra un mensaje de error al usuario | PASS |
| PU-FRONT-21 | Carga válida de consentimiento informado | Archivo PDF válido seleccionado | El documento es cargado correctamente al sistema | PASS |
| PU-FRONT-22 | Rechazo de archivo inválido | Archivo con formato distinto a PDF | Se muestra una validación indicando formato no permitido | PASS |
| PU-FRONT-23 | Edición de información del paciente | Modificación de datos personales o clínicos | Los cambios son guardados y reflejados en la interfaz | PASS |
| PU-FRONT-24 | Archivado de paciente con confirmación | Confirmación de archivado desde el diálogo correspondiente | El paciente cambia a estado archivado y se actualiza la lista | PASS |
| PU-FRONT-25 | Cancelación del archivado de paciente | Cancelación del diálogo de confirmación | No se realizan cambios sobre el estado del paciente | PASS |
| PU-FRONT-26 | Manejo de error al obtener pacientes | Fallo simulado en la consulta de la API | Se muestra mensaje de error y opción de reintento | PASS |
| PU-FRONT-27 | Reintento de carga de pacientes | Selección de la opción de reintento tras un error | Los datos son consultados nuevamente y se actualiza la vista | PASS |

## 5. Módulo Gestión de Sesiones

El módulo de Gestión de Sesiones permite a los especialistas visualizar, programar, editar y administrar las sesiones de rehabilitación asignadas a sus pacientes. Además, proporciona herramientas para filtrar sesiones, monitorear su estado, configurar parámetros terapéuticos y controlar el ciclo de vida de cada sesión. Este módulo constituye uno de los componentes centrales del sistema, ya que gestiona la planificación y ejecución de las actividades de rehabilitación.

### 5.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-FRONT-28 | Renderización de sesiones programadas | Lista de sesiones obtenida desde la API | Se muestran correctamente paciente, estado y fecha de cada sesión | PASS |
| PU-FRONT-29 | Filtrado de sesiones por paciente | Nombre del paciente ingresado en el buscador | Solo se muestran las sesiones asociadas al paciente buscado | PASS |
| PU-FRONT-30 | Filtrado de sesiones por estado | Selección de estado (Programada, En curso, Terminada o Cancelada) | La lista muestra únicamente las sesiones que coinciden con el estado seleccionado | PASS |
| PU-FRONT-31 | Acciones disponibles para sesión programada | Sesión con estado `scheduled` | Se muestran las opciones Editar, Lanzar sesión y Cancelar | PASS |
| PU-FRONT-32 | Acciones disponibles para sesión en curso | Sesión con estado `in_progress` | Se muestran las opciones Retomar y Cancelar | PASS |
| PU-FRONT-33 | Confirmación de cancelación de sesión | Selección de la opción Cancelar | Se muestra un cuadro de confirmación antes de ejecutar la acción | PASS |
| PU-FRONT-34 | Renderización del formulario de programación | Acceso al módulo de configuración de sesión | Se muestran todas las secciones y controles necesarios para programar una sesión | PASS |
| PU-FRONT-35 | Configuración de sensibilidad | Modificación del valor del control de sensibilidad | El valor seleccionado es almacenado y enviado correctamente al sistema | PASS |
| PU-FRONT-36 | Creación exitosa de sesión | Datos válidos de paciente y configuración | Se registra la sesión y se envía la información correcta a la API | PASS |
| PU-FRONT-37 | Carga de sesión en modo edición | Acceso mediante URL con parámetro `?id=` | Se recuperan los datos de la sesión y se habilita el modo actualización | PASS |
| PU-FRONT-38 | Manejo de error al obtener sesiones | Fallo simulado en la consulta de sesiones | Se muestra un mensaje de error al usuario | PASS |
| PU-FRONT-39 | Manejo de error al cancelar sesión | Fallo simulado durante la cancelación | Se informa el error mediante notificación visual | PASS |
| PU-FRONT-40 | Filtrado por rango de fechas | Selección de fecha inicial y final | Solo se muestran las sesiones dentro del rango indicado | PASS |
| PU-FRONT-41 | Validación de fecha pasada | Programación de sesión con fecha anterior a la actual | El sistema impide la programación y muestra mensaje de error | PASS |
| PU-FRONT-42 | Activación y desactivación de Kinect | Interacción con la opción Azure Kinect | El estado del dispositivo cambia correctamente y se refleja en la configuración enviada | PASS |

## 6. Módulo Gestión de Usuarios

El módulo de Gestión de Usuarios permite a los superadministradores administrar especialistas y pacientes dentro del sistema RehabACV. Entre sus funcionalidades se encuentran la visualización de usuarios registrados, la búsqueda y filtrado de información, la creación de nuevas cuentas, la consulta de pacientes asignados a especialistas y la activación o desactivación de usuarios. Este módulo garantiza un control centralizado de los recursos humanos y clínicos involucrados en los procesos de rehabilitación.

### 6.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-FRONT-43 | Visualización de especialistas por defecto | Carga inicial del módulo de usuarios | Se muestran únicamente los especialistas activos y se excluyen usuarios de otros roles | PASS |
| PU-FRONT-44 | Cambio a pestaña de pacientes | Selección de la pestaña "Pacientes" | Se visualiza la lista de pacientes registrados junto con su especialista asignado | PASS |
| PU-FRONT-45 | Filtrado de especialistas por estado | Selección del estado "Inactivo" en el filtro | La lista se actualiza mostrando únicamente especialistas con el estado seleccionado | PASS |
| PU-FRONT-46 | Búsqueda de especialistas por nombre | Ingreso de texto en la barra de búsqueda | La lista se filtra dinámicamente según el nombre ingresado | PASS |
| PU-FRONT-47 | Apertura del flujo de creación de especialista | Selección de la opción "Especialista" en el modal de creación | Se muestra el formulario para registrar un nuevo especialista | PASS |
| PU-FRONT-48 | Validación de campos obligatorios para especialista | Intento de continuar sin completar los campos requeridos | El botón de avance permanece deshabilitado y no permite continuar | PASS |
| PU-FRONT-49 | Apertura del formulario de paciente | Selección de la opción "Paciente" en el modal de creación | Se muestra correctamente el formulario con datos del paciente y del apoderado | PASS |
| PU-FRONT-50 | Visualización de pacientes asignados a especialista | Selección de la opción "Ver pacientes" de un especialista | Se abre un modal mostrando los pacientes asociados al especialista seleccionado | PASS |
| PU-FRONT-51 | Cambio de estado de especialista | Confirmación de desactivación de un especialista activo | Se solicita confirmación y se ejecuta correctamente la desactivación del especialista | PASS |
| PU-FRONT-52 | Manejo de errores en la carga inicial de datos | Error en las peticiones de especialistas y pacientes | La aplicación mantiene la estabilidad y muestra el estado vacío correspondiente | PASS |

## 7. Smoke Test - Aplicación Principal

El Smoke Test tiene como objetivo verificar que la aplicación pueda inicializarse correctamente y que los componentes principales de la arquitectura, como el sistema de enrutamiento y las dependencias esenciales, funcionen sin generar errores críticos. Esta prueba constituye una primera validación de estabilidad antes de ejecutar el resto de la suite de pruebas unitarias.

### 7.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-FRONT-53 | Renderización de la aplicación y montaje del enrutador principal | Renderización del componente raíz `<App />` | La aplicación se inicializa correctamente, monta el RouterProvider y redirige al Login mostrando el campo "Correo electrónico" sin errores de ejecución | PASS |

## 8. Configuración HTTP (Axios Interceptors)
Este módulo agrupa las pruebas unitarias relacionadas con la configuración centralizada de las comunicaciones HTTP de la aplicación. Su objetivo es verificar el correcto funcionamiento de los interceptores implementados sobre Axios, los cuales son responsables de adjuntar automáticamente los tokens de autenticación a las solicitudes, gestionar errores de autorización y autenticación, así como proporcionar mensajes de retroalimentación adecuados ante diferentes códigos de respuesta del servidor.

### 8.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-FRONT-54 | Inclusión automática del token de autenticación | Solicitud HTTP con token válido almacenado en el store | El encabezado `Authorization: Bearer <token>` se agrega automáticamente a la petición | PASS |
| PU-FRONT-55 | Solicitud sin token de autenticación | Solicitud HTTP sin token almacenado en el store | La petición se envía sin el encabezado `Authorization` | PASS |
| PU-FRONT-56 | Manejo de error 401 en rutas protegidas | Respuesta HTTP con código 401 en una ruta distinta de `/auth/login` | El sistema cierra la sesión del usuario y redirige automáticamente a `/login` | PASS |
| PU-FRONT-57 | Manejo de error 401 durante autenticación | Respuesta HTTP con código 401 en la ruta `/auth/login` | No se realiza cierre de sesión ni redirección automática | PASS |
| PU-FRONT-58 | Manejo de error 403 (Acceso denegado) | Respuesta HTTP con código 403 | Se muestra un mensaje indicando falta de permisos para realizar la acción | PASS |
| PU-FRONT-59 | Manejo de error 404 (Recurso no encontrado) | Respuesta HTTP con código 404 | Se muestra un mensaje indicando que el recurso solicitado no fue encontrado | PASS |
| PU-FRONT-60 | Manejo de error 422 (Validación de datos) | Respuesta HTTP con código 422 | Se muestra un mensaje indicando que los datos enviados no son válidos | PASS |
| PU-FRONT-61 | Manejo de error 500 (Error interno del servidor) | Respuesta HTTP con código 500 | Se muestra un mensaje informando un error interno del servidor | PASS |
| PU-FRONT-62 | Manejo de códigos de error no mapeados | Respuesta HTTP con código 400 | No se muestra ningún mensaje de error personalizado | PASS |
| PU-FRONT-63 | Manejo de errores de red sin respuesta HTTP | Error de conexión o red sin objeto `response` | El error se procesa correctamente sin generar mensajes inesperados ni fallos en la aplicación | PASS |

## 9. Módulo Cambio de Contraseña Inicial
Este conjunto de pruebas valida el comportamiento del componente `FirstLoginModal`, encargado de gestionar el cambio obligatorio de contraseña durante el primer inicio de sesión de un usuario. Se verifican escenarios de renderización condicional, validaciones de seguridad, requisitos de complejidad de contraseña, interacción con la interfaz, actualización exitosa de credenciales y manejo de errores provenientes del servidor o de fallos de conexión.

### 9.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-FRONT-64 | Renderización del modal de primer inicio de sesión | Usuario con `mustChangePassword = true` | Se muestra el modal con la sugerencia de contraseña y los campos requeridos | PASS |
| PU-FRONT-65 | Ocultamiento del modal cuando no es requerido | Usuario con `mustChangePassword = false` | El componente no se renderiza y retorna `null` | PASS |
| PU-FRONT-66 | Validación de contraseña duplicada | Nueva contraseña igual a la contraseña actual | Se muestra mensaje de validación y no se ejecuta la actualización | PASS |
| PU-FRONT-67 | Validación de requisitos mínimos de contraseña | Contraseñas con diferentes combinaciones de longitud, mayúsculas y números | Los indicadores visuales reflejan correctamente el cumplimiento de cada requisito | PASS |
| PU-FRONT-68 | Alternar visibilidad de contraseñas | Clic sobre los botones de mostrar/ocultar contraseña | Los campos cambian correctamente entre tipo `password` y `text` | PASS |
| PU-FRONT-69 | Actualización exitosa de contraseña | Contraseña actual válida y nueva contraseña válida | Se actualiza la contraseña, se muestra mensaje de éxito y se desactiva la obligación de cambio | PASS |
| PU-FRONT-70 | Error de actualización por contraseña actual incorrecta | Contraseña actual inválida | Se muestra el mensaje de error retornado por el servidor y no se modifica el estado del usuario | PASS |
| PU-FRONT-71 | Error genérico durante la actualización | Error de red o excepción inesperada | Se muestra un mensaje genérico de error y la contraseña no es actualizada | PASS |

### 10. Módulo Enrutamiento y Control de Acceso

Este conjunto de pruebas valida el comportamiento del sistema de navegación y protección de rutas de la aplicación. Se verifican los mecanismos de autenticación y autorización implementados mediante los componentes `PrivateRoute`, `RoleRoute` y `AppRouter`, asegurando que únicamente los usuarios autenticados y con los roles adecuados puedan acceder a los recursos protegidos. Asimismo, se comprueban las redirecciones automáticas, el manejo de rutas inexistentes y el comportamiento del sistema durante la hidratación inicial del estado global.

### 10.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-FRONT-72 | Validación de hidratación en PrivateRoute | Usuario autenticado con `_hasHydrated = false` | El componente no renderiza contenido hasta completar la hidratación del store | PASS |
| PU-FRONT-73 | Acceso denegado en PrivateRoute | Usuario no autenticado intenta acceder a una ruta protegida | El sistema redirige automáticamente a `/login` | PASS |
| PU-FRONT-74 | Acceso permitido en PrivateRoute | Usuario autenticado accede a una ruta protegida | Se renderiza correctamente el contenido solicitado | PASS |
| PU-FRONT-75 | Validación de hidratación en RoleRoute | Usuario autenticado con `_hasHydrated = false` | El componente no renderiza contenido hasta completar la hidratación del store | PASS |
| PU-FRONT-76 | Acceso denegado por falta de autenticación en RoleRoute | Usuario no autenticado intenta acceder a una ruta restringida por rol | El sistema redirige automáticamente a `/login` | PASS |
| PU-FRONT-77 | Restricción de acceso para especialista en ruta administrativa | Usuario con rol `specialist` intenta acceder a una ruta exclusiva de administradores | El sistema redirige al dashboard de especialista (`/specialist/dashboard`) | PASS |
| PU-FRONT-78 | Restricción de acceso para administrador en ruta de especialista | Usuario con rol `admin` o `superadmin` intenta acceder a una ruta exclusiva de especialistas | El sistema redirige al dashboard administrativo (`/admin/dashboard`) | PASS |
| PU-FRONT-79 | Manejo de roles inválidos o desconocidos | Usuario autenticado con rol no reconocido intenta acceder a una ruta protegida | El sistema redirige a `/login` | PASS |
| PU-FRONT-80 | Acceso permitido para rol autorizado único | Usuario con rol `specialist` accede a una ruta permitida para especialistas | El contenido protegido se renderiza correctamente | PASS |
| PU-FRONT-81 | Acceso permitido para múltiples roles autorizados | Usuario con rol `admin` accede a una ruta permitida para `admin` y `superadmin` | El contenido protegido se renderiza correctamente | PASS |
| PU-FRONT-82 | Redirección raíz para usuarios no autenticados | Navegación a `/` sin sesión activa | El sistema redirige automáticamente a `/login` | PASS |
| PU-FRONT-83 | Redirección raíz para Superadministrador | Navegación a `/` con sesión activa de `superadmin` | El sistema redirige a `/admin/dashboard` | PASS |
| PU-FRONT-84 | Redirección raíz para Administrador | Navegación a `/` con sesión activa de `admin` | El sistema redirige a `/admin/dashboard` | PASS |
| PU-FRONT-85 | Redirección raíz para Especialista | Navegación a `/` con sesión activa de `specialist` | El sistema redirige a `/specialist/dashboard` | PASS |
| PU-FRONT-86 | Manejo de rutas inexistentes (Wildcard) | Acceso a una ruta no registrada en el sistema | El sistema redirige al usuario a la página de inicio de sesión | PASS |
## 11. Módulo API Layer

Este conjunto de pruebas valida el correcto funcionamiento de la capa de acceso a datos de la aplicación. Se verifican tanto los comportamientos en modo simulado (*mock mode*) como las llamadas reales a los servicios HTTP mediante Axios. El objetivo es garantizar que las operaciones de autenticación, recuperación de contraseña, consulta de usuario autenticado y gestión de consentimientos informados se ejecuten correctamente, enviando los parámetros adecuados y procesando las respuestas esperadas.

### 11.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-FRONT-87 | Inicio de sesión exitoso en modo mock | Credenciales válidas de un usuario simulado | Se retorna el usuario correspondiente y un token de acceso válido | PASS |
| PU-FRONT-88 | Inicio de sesión fallido por credenciales incorrectas en modo mock | Correo o contraseña inválidos | Se genera una respuesta de error con código 401 | PASS |
| PU-FRONT-89 | Inicio de sesión con usuario inactivo en modo mock | Credenciales de un usuario inactivo | Se genera una respuesta de error con código 403 | PASS |
| PU-FRONT-90 | Cierre de sesión en modo mock | Solicitud de logout | Se retorna el mensaje de confirmación de cierre de sesión | PASS |
| PU-FRONT-91 | Recuperación de contraseña en modo mock | Correo electrónico válido | Se retorna un mensaje indicando que el enlace fue enviado correctamente | PASS |
| PU-FRONT-92 | Confirmación de recuperación de contraseña en modo mock | Token y nueva contraseña válidos | Se retorna un mensaje indicando que la contraseña fue restablecida | PASS |
| PU-FRONT-93 | Cambio de contraseña en modo mock | Contraseña actual y nueva contraseña válidas | Se retorna un mensaje indicando actualización exitosa | PASS |
| PU-FRONT-94 | Consulta de estado de primer inicio de sesión en modo mock | Solicitud de verificación | Se retorna `must_change_password = false` | PASS |
| PU-FRONT-95 | Obtención de datos del usuario autenticado en modo mock | Solicitud de información de usuario | Se retorna la información del primer usuario simulado | PASS |
| PU-FRONT-96 | Generación de consentimiento informado en modo mock | Identificador de paciente válido | Se retorna un archivo PDF en formato Blob | PASS |
| PU-FRONT-97 | Carga de consentimiento informado en modo mock | Archivo PDF válido y paciente asociado | Se retorna la información de almacenamiento del consentimiento | PASS |
| PU-FRONT-98 | Inicio de sesión mediante API real | Credenciales válidas | Se realiza una petición POST a `/auth/login` y se procesa la respuesta | PASS |
| PU-FRONT-99 | Cierre de sesión mediante API real | Solicitud de logout | Se realiza una petición POST a `/auth/logout` | PASS |
| PU-FRONT-100 | Solicitud de recuperación de contraseña mediante API real | Correo electrónico válido | Se realiza una petición POST a `/auth/password-recovery/request` | PASS |
| PU-FRONT-101 | Confirmación de recuperación de contraseña mediante API real | Token y nueva contraseña válidos | Se realiza una petición POST a `/auth/password-recovery/confirm` | PASS |
| PU-FRONT-102 | Cambio de contraseña mediante API real | Contraseña actual y nueva contraseña válidas | Se realiza una petición POST a `/auth/change-password` | PASS |
| PU-FRONT-103 | Consulta de estado de primer inicio de sesión mediante API real | Solicitud de verificación | Se realiza una petición GET a `/auth/first-login-status` | PASS |
| PU-FRONT-104 | Obtención de información del usuario autenticado mediante API real | Solicitud de perfil | Se realiza una petición GET a `/auth/me` | PASS |
| PU-FRONT-105 | Generación de consentimiento informado mediante API real | Identificador de paciente válido | Se realiza una petición GET a `/documents/consent-form/{id}` retornando un PDF | PASS |

---
# Cobertura de Pruebas

En el proyecto RehabACV, las pruebas unitarias se enfocan en los módulos críticos de la aplicación, incluyendo autenticación, dashboard, gestión de pacientes, gestión de sesiones, gestión de usuarios e inicialización general del sistema. La cobertura obtenida permite evaluar el nivel de confianza sobre el correcto funcionamiento de las funcionalidades principales y minimizar la probabilidad de regresiones durante futuras modificaciones del sistema.

La cobertura es medida utilizando Vitest y su integración con V8 Coverage, generando reportes detallados sobre:

- Cobertura de líneas (Lines)
- Cobertura de funciones (Functions)
- Cobertura de ramas condicionales (Branches)
- Cobertura de sentencias (Statements)
<p align="center">
  <img width="800" height="400" src="https://github.com/user-attachments/assets/3031d079-80e3-4dad-98ee-d4f2426c5860" />
  <br>
  <b>Figura 1:</b> Dashboard de pruebas en Vitest
</p>

<br>

<p align="center">
  
<img width="800" height="400" alt="Captura de pantalla 2026-07-19 225544" src="https://github.com/user-attachments/assets/a987124b-a86d-4f41-85ee-91acce049c88" />

  <br>
  <b>Figura 2:</b> Cobertura de pruebas
</p>


***

**Conclusión:**  
El proceso de pruebas realizado permitió validar de manera integral el correcto funcionamiento de los distintos módulos del sistema, abarcando desde la capa de interfaz (frontend), la gestión de rutas y autenticación, hasta la capa de acceso a datos (API Layer) tanto en modo simulado(mock) como en servicios reales. Los casos de prueba ejecutados cubren escenarios positivos y negativos, lo que asegura un comportamiento consistente frente a diferentes condiciones de uso.

En general, los resultados obtenidos evidencian que el sistema responde adecuadamente a las operaciones principales, con un coverage mayor a 70% en la mayoria de modulos.