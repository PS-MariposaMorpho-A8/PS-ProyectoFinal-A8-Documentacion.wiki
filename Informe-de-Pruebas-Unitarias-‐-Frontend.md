# Pruebas Unitarias - Frontend
Este documento sirve como la guía principal para la suite de pruebas automatizadas del frontend de **RehabACV**. Todas las pruebas están escritas usando **Vitest** y **React Testing Library**.

## 1. Objetivo

Garantizar la estabilidad y prevenir regresiones en los flujos principales de la aplicación, como la autenticación, la gestión de usuarios (especialistas y pacientes) y la programación de sesiones de rehabilitación.

## 2. Módulo Autenticación

El módulo de autenticación es el encargado de gestionar el acceso de los usuarios al sistema RehabACV. Su función principal es validar las credenciales ingresadas, identificar el rol del usuario (Especialista o Superadministrador) y redirigirlo a la interfaz correspondiente. Además, controla situaciones especiales como el primer inicio de sesión, donde se requiere el cambio obligatorio de contraseña, y proporciona retroalimentación adecuada ante intentos de acceso fallidos. Este módulo constituye la primera capa de seguridad de la aplicación y garantiza que únicamente usuarios autorizados puedan acceder a las funcionalidades del sistema.

### 2.1. Tabla de Casos de Prueba


| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-01 | Renderización correcta del formulario | Renderizar componente Login | Se muestran los campos de correo electrónico, contraseña y botón de inicio de sesión | PASS |
| PU-02 | Ingreso de datos en los campos | Email y contraseña válidos | Los valores ingresados son mostrados correctamente en los campos | PASS |
| PU-03 | Inicio de sesión exitoso como Especialista | Credenciales válidas de especialista | Usuario autenticado y redirección a `/specialist/dashboard` | PASS |
| PU-04 | Validación de primer inicio de sesión | Usuario con `must_change_password = true` | Se actualiza el estado indicando que el usuario debe cambiar su contraseña | PASS |
| PU-05 | Inicio de sesión exitoso como Superadministrador | Credenciales válidas de superadministrador | Usuario autenticado y redirección a `/admin/dashboard` | PASS |
| PU-06 | Inicio de sesión fallido | Credenciales inválidas | Se muestra mensaje de error y los campos conservan sus valores | PASS |
| PU-07 | Alternar visibilidad de contraseña | Clic sobre el botón de mostrar/ocultar contraseña | El campo cambia entre tipo `password` y `text` | PASS |
| PU-08 | Manejo de error interno del servidor | Error HTTP 500 durante el inicio de sesión | Se muestra un mensaje de error genérico al usuario | PASS |
| PU-09 | Manejo de error de red | Falla de conexión sin respuesta del servidor | El sistema maneja el error sin bloquear la interfaz | PASS |
| PU-10 | Validación de envío con formulario vacío | Intento de iniciar sesión sin ingresar credenciales | No se realiza la petición de autenticación | PASS |
| PU-11 | Validación de formato de correo electrónico | Correo con formato inválido | El campo conserva el valor ingresado y aplica las validaciones correspondientes | PASS |
| PU-12 | Consulta del estado de primer inicio de sesión | Usuario autenticado correctamente | Se invoca el servicio de verificación de primer inicio de sesión | PASS |
| PU-13 | Manejo de rol no reconocido | Usuario autenticado con rol no válido | No se realiza ninguna redirección a dashboards del sistema | PASS |

## 3. Módulo Dashboard

El módulo Dashboard proporciona una vista resumida de la información más relevante del sistema según el rol del usuario autenticado. Para los administradores, presenta indicadores generales, actividad reciente y accesos rápidos a funcionalidades de gestión. Para los especialistas, muestra información relacionada con sus pacientes, sesiones de rehabilitación y métricas de actividad. Este módulo permite a los usuarios acceder rápidamente a la información crítica para la toma de decisiones y el desarrollo eficiente de sus actividades diarias.

### 3.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-14 | Renderización de métricas generales (Administrador) | Dashboard cargado con datos simulados de especialistas, pacientes y sesiones | Las métricas principales se muestran correctamente según los datos obtenidos del servicio | PASS |
| PU-15 | Límite de registros de actividad reciente | Dashboard cargado con 10 registros de actividad reciente | Solo se visualizan los primeros 7 registros en la sección de actividad reciente | PASS |
| PU-16 | Navegación mediante accesos rápidos (Administrador) | Selección de los botones "Gestionar usuarios" y "Log de trazabilidad" | El sistema redirige a `/admin/users` y `/admin/logs` respectivamente | PASS |
| PU-17 | Visualización de saludo personalizado (Especialista) | Especialista autenticado con nombre "Gomez" | Se muestra el saludo personalizado "Dr. Gomez" en el dashboard | PASS |
| PU-18 | Límite de pacientes recientes | Dashboard cargado con 7 pacientes recientes | Solo se visualizan los primeros 5 pacientes en la lista de pacientes recientes | PASS |
| PU-19 | Renderización del resumen de actividad (Especialista) | Dashboard cargado con datos simulados de pacientes y sesiones | Las métricas de pacientes totales y sesiones totales se muestran correctamente | PASS |
| PU-20 | Navegación mediante accesos rápidos (Especialista) | Selección de los botones "Nuevo Paciente" y "Nueva Sesión" | El sistema redirige a `/specialist/patients` y `/specialist/sessions/config` respectivamente | PASS |

## 4. Módulo Gestión de Pacientes

El módulo de Gestión de Pacientes permite a los especialistas visualizar, buscar, registrar y administrar la información de los pacientes asignados. Además, facilita la gestión de datos clínicos y de los apoderados responsables, garantizando un acceso rápido a la información necesaria para el seguimiento de los procesos de rehabilitación. Este módulo también incorpora validaciones para asegurar la integridad de los datos ingresados y mecanismos para archivar pacientes cuando sea necesario.

### 4.1. Tabla de Casos de Prueba


| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-21 | Renderización de la lista de pacientes | Acceso al módulo con pacientes registrados | Se muestra correctamente la lista de pacientes obtenida desde la API | PASS |
| PU-22 | Visualización de información de paciente | Selección de un paciente de la lista | Se muestran los datos personales y clínicos del paciente seleccionado | PASS |
| PU-23 | Búsqueda de pacientes por nombre | Ingreso de texto en la barra de búsqueda | La lista se filtra mostrando únicamente los pacientes coincidentes | PASS |
| PU-24 | Filtrado de pacientes por estado | Selección de un estado en el filtro correspondiente | Se muestran únicamente los pacientes que cumplen el criterio seleccionado | PASS |
| PU-25 | Generación de consentimiento informado exitosa | Solicitud de generación de consentimiento | Se genera el documento PDF y se habilita su visualización o descarga | PASS |
| PU-26 | Error durante la generación de consentimiento | Fallo simulado del servicio de generación | Se muestra un mensaje de error al usuario | PASS |
| PU-27 | Carga válida de consentimiento informado | Archivo PDF válido seleccionado | El documento es cargado correctamente al sistema | PASS |
| PU-28 | Rechazo de archivo inválido | Archivo con formato distinto a PDF | Se muestra una validación indicando formato no permitido | PASS |
| PU-29 | Edición de información del paciente | Modificación de datos personales o clínicos | Los cambios son guardados y reflejados en la interfaz | PASS |
| PU-30 | Archivado de paciente con confirmación | Confirmación de archivado desde el diálogo correspondiente | El paciente cambia a estado archivado y se actualiza la lista | PASS |
| PU-31 | Cancelación del archivado de paciente | Cancelación del diálogo de confirmación | No se realizan cambios sobre el estado del paciente | PASS |
| PU-32 | Manejo de error al obtener pacientes | Fallo simulado en la consulta de la API | Se muestra mensaje de error y opción de reintento | PASS |
| PU-33 | Reintento de carga de pacientes | Selección de la opción de reintento tras un error | Los datos son consultados nuevamente y se actualiza la vista | PASS |

## 5. Módulo Gestión de Sesiones

El módulo de Gestión de Sesiones permite a los especialistas visualizar, programar, editar y administrar las sesiones de rehabilitación asignadas a sus pacientes. Además, proporciona herramientas para filtrar sesiones, monitorear su estado, configurar parámetros terapéuticos y controlar el ciclo de vida de cada sesión. Este módulo constituye uno de los componentes centrales del sistema, ya que gestiona la planificación y ejecución de las actividades de rehabilitación.

### 5.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-34 | Renderización de sesiones programadas | Lista de sesiones obtenida desde la API | Se muestran correctamente paciente, estado y fecha de cada sesión | PASS |
| PU-35 | Filtrado de sesiones por paciente | Nombre del paciente ingresado en el buscador | Solo se muestran las sesiones asociadas al paciente buscado | PASS |
| PU-36 | Filtrado de sesiones por estado | Selección de estado (Programada, En curso, Terminada o Cancelada) | La lista muestra únicamente las sesiones que coinciden con el estado seleccionado | PASS |
| PU-37 | Acciones disponibles para sesión programada | Sesión con estado `scheduled` | Se muestran las opciones Editar, Lanzar sesión y Cancelar | PASS |
| PU-38 | Acciones disponibles para sesión en curso | Sesión con estado `in_progress` | Se muestran las opciones Retomar y Cancelar | PASS |
| PU-39 | Confirmación de cancelación de sesión | Selección de la opción Cancelar | Se muestra un cuadro de confirmación antes de ejecutar la acción | PASS |
| PU-40 | Renderización del formulario de programación | Acceso al módulo de configuración de sesión | Se muestran todas las secciones y controles necesarios para programar una sesión | PASS |
| PU-41 | Configuración de sensibilidad | Modificación del valor del control de sensibilidad | El valor seleccionado es almacenado y enviado correctamente al sistema | PASS |
| PU-42 | Creación exitosa de sesión | Datos válidos de paciente y configuración | Se registra la sesión y se envía la información correcta a la API | PASS |
| PU-43 | Carga de sesión en modo edición | Acceso mediante URL con parámetro `?id=` | Se recuperan los datos de la sesión y se habilita el modo actualización | PASS |
| PU-44 | Manejo de error al obtener sesiones | Fallo simulado en la consulta de sesiones | Se muestra un mensaje de error al usuario | PASS |
| PU-45 | Manejo de error al cancelar sesión | Fallo simulado durante la cancelación | Se informa el error mediante notificación visual | PASS |
| PU-46 | Filtrado por rango de fechas | Selección de fecha inicial y final | Solo se muestran las sesiones dentro del rango indicado | PASS |
| PU-47 | Validación de fecha pasada | Programación de sesión con fecha anterior a la actual | El sistema impide la programación y muestra mensaje de error | PASS |
| PU-48 | Activación y desactivación de Kinect | Interacción con la opción Azure Kinect | El estado del dispositivo cambia correctamente y se refleja en la configuración enviada | PASS |

## 6. Módulo Gestión de Usuarios

El módulo de Gestión de Usuarios permite a los superadministradores administrar especialistas y pacientes dentro del sistema RehabACV. Entre sus funcionalidades se encuentran la visualización de usuarios registrados, la búsqueda y filtrado de información, la creación de nuevas cuentas, la consulta de pacientes asignados a especialistas y la activación o desactivación de usuarios. Este módulo garantiza un control centralizado de los recursos humanos y clínicos involucrados en los procesos de rehabilitación.

### 6.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-49 | Visualización de especialistas por defecto | Carga inicial del módulo de usuarios | Se muestra únicamente la lista de especialistas activos y se excluyen usuarios con otros roles | PASS |
| PU-50 | Cambio a pestaña de pacientes | Selección de la pestaña "Pacientes" | Se muestra correctamente la lista de pacientes registrados y su especialista asignado | PASS |
| PU-51 | Filtrado de especialistas por estado | Selección del estado "Inactivo" en el filtro | La lista se actualiza mostrando únicamente especialistas con el estado seleccionado | PASS |
| PU-52 | Búsqueda de especialistas por nombre | Ingreso de los términos "Maria" e "Inexistente" en la barra de búsqueda | La lista se filtra dinámicamente según el texto ingresado | PASS |
| PU-53 | Apertura del flujo de creación de especialista | Selección de "Especialista" en el modal de creación de usuarios | Se muestra el formulario correspondiente para registrar un nuevo especialista | PASS |
| PU-54 | Generación automática de contraseña | Clic en el botón "Generar" durante la creación de especialista | El sistema genera una contraseña válida y la incorpora al formulario | PASS |
| PU-55 | Creación exitosa de especialista | Registro de datos válidos y confirmación del formulario | Se envía la información al servicio de creación y se registra el especialista correctamente | PASS |
| PU-56 | Validación de campos obligatorios para especialista | Intento de continuar sin completar todos los campos requeridos | El botón de avance permanece deshabilitado y no permite continuar | PASS |
| PU-57 | Apertura del formulario de paciente | Selección de la opción "Paciente" en el modal de creación | Se muestra el formulario con los datos del paciente y del apoderado | PASS |
| PU-58 | Visualización de pacientes asignados a especialista | Selección de la opción "Ver pacientes" de un especialista | Se abre un modal con la lista de pacientes asociados al especialista seleccionado | PASS |
| PU-59 | Cambio de estado de especialista | Confirmación de desactivación de un especialista activo | El sistema solicita confirmación y ejecuta correctamente la desactivación | PASS |
| PU-60 | Manejo de errores en la carga inicial de datos | Error en las peticiones de especialistas y pacientes | La aplicación mantiene la estabilidad y muestra el estado vacío correspondiente | PASS |

## 7. Smoke Test - Aplicación Principal

El Smoke Test tiene como objetivo verificar que la aplicación pueda inicializarse correctamente y que los componentes principales de la arquitectura, como el sistema de enrutamiento y las dependencias esenciales, funcionen sin generar errores críticos. Esta prueba constituye una primera validación de estabilidad antes de ejecutar el resto de la suite de pruebas unitarias.

### 7.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-61 | Inicialización de la aplicación | Renderización del componente raíz `<App />` | La aplicación se inicializa correctamente sin errores fatales de importación, sintaxis o configuración | PASS |
| PU-62 | Montaje del enrutador principal | Carga inicial de la aplicación mediante `RouterProvider` | El enrutador se monta correctamente y administra las rutas de la aplicación sin fallos | PASS |
| PU-63 | Redirección al módulo de autenticación | Usuario no autenticado al iniciar la aplicación | El sistema redirige automáticamente a la pantalla de inicio de sesión (`/login`) | PASS |
| PU-64 | Renderización de la vista de Login tras la redirección | Aplicación iniciada sin sesión activa | Se visualiza correctamente el formulario de autenticación con el campo "Correo electrónico" disponible | PASS |
| PU-65 | Compatibilidad con entorno de pruebas JSDOM | Ejecución del componente utilizando el mock de `window.matchMedia` | La aplicación renderiza correctamente componentes dependientes de media queries sin producir errores | PASS |

## 8. Configuración HTTP (Axios Interceptors)
Este módulo agrupa las pruebas unitarias relacionadas con la configuración centralizada de las comunicaciones HTTP de la aplicación. Su objetivo es verificar el correcto funcionamiento de los interceptores implementados sobre Axios, los cuales son responsables de adjuntar automáticamente los tokens de autenticación a las solicitudes, gestionar errores de autorización y autenticación, así como proporcionar mensajes de retroalimentación adecuados ante diferentes códigos de respuesta del servidor.

### 8.1. Tabla de Casos de Prueba 
| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-66 | Inclusión automática del token de autenticación | Solicitud HTTP con token válido almacenado en el store | El encabezado `Authorization: Bearer <token>` se agrega automáticamente a la petición | PASS |
| PU-67 | Solicitud sin token de autenticación | Solicitud HTTP sin token almacenado en el store | La petición se envía sin el encabezado `Authorization` | PASS |
| PU-68 | Manejo de error 401 en rutas protegidas | Respuesta HTTP con código 401 en una ruta distinta de `/auth/login` | El sistema cierra la sesión del usuario y redirige automáticamente a `/login` | PASS |
| PU-69 | Manejo de error 401 durante autenticación | Respuesta HTTP con código 401 en la ruta `/auth/login` | No se realiza cierre de sesión ni redirección automática | PASS |
| PU-70 | Manejo de error 403 (Acceso denegado) | Respuesta HTTP con código 403 | Se muestra un mensaje indicando falta de permisos para realizar la acción | PASS |
| PU-71 | Manejo de error 404 (Recurso no encontrado) | Respuesta HTTP con código 404 | Se muestra un mensaje indicando que el recurso solicitado no fue encontrado | PASS |
| PU-72 | Manejo de error 422 (Validación de datos) | Respuesta HTTP con código 422 | Se muestra un mensaje indicando que los datos enviados no son válidos | PASS |
| PU-73 | Manejo de error 500 (Error interno del servidor) | Respuesta HTTP con código 500 | Se muestra un mensaje informando un error interno del servidor | PASS |
| PU-74 | Manejo de códigos de error no mapeados | Respuesta HTTP con código 400 | No se muestra ningún mensaje de error personalizado | PASS |
| PU-75 | Manejo de errores de red sin respuesta HTTP | Error de conexión o red sin objeto `response` | El error se procesa correctamente sin generar mensajes inesperados ni fallos en la aplicación | PASS |

## 9. Módulo Cambio de Contraseña Inicial
Este conjunto de pruebas valida el comportamiento del componente `FirstLoginModal`, encargado de gestionar el cambio obligatorio de contraseña durante el primer inicio de sesión de un usuario. Se verifican escenarios de renderización condicional, validaciones de seguridad, requisitos de complejidad de contraseña, interacción con la interfaz, actualización exitosa de credenciales y manejo de errores provenientes del servidor o de fallos de conexión.

### 9.1. Tabla de Casos de Prueba
| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-76| Renderización del modal de primer inicio de sesión | Usuario con `mustChangePassword = true` | Se muestra el modal con la sugerencia de contraseña y los campos requeridos | PASS |
| PU-77| Ocultamiento del modal cuando no es requerido | Usuario con `mustChangePassword = false` | El componente no se renderiza y retorna `null` | PASS |
| PU-78| Validación de contraseña duplicada | Nueva contraseña igual a la contraseña actual | Se muestra mensaje de validación y no se ejecuta la actualización | PASS |
| PU-79| Validación de requisitos mínimos de contraseña | Contraseñas con diferentes combinaciones de longitud, mayúsculas y números | Los indicadores visuales reflejan correctamente el cumplimiento de cada requisito | PASS |
| PU-80| Alternar visibilidad de contraseñas | Clic sobre los botones de mostrar/ocultar contraseña | Los campos cambian correctamente entre tipo `password` y `text` | PASS |
| PU-81| Actualización exitosa de contraseña | Contraseña actual válida y nueva contraseña válida | Se actualiza la contraseña, se muestra mensaje de éxito y se desactiva la obligación de cambio | PASS |
| PU-82| Error de actualización por contraseña actual incorrecta | Contraseña actual inválida | Se muestra el mensaje de error retornado por el servidor y no se modifica el estado del usuario | PASS |
| PU-83| Error genérico durante la actualización | Error de red o excepción inesperada | Se muestra un mensaje genérico de error y la contraseña no es actualizada | PASS |

### 10. Módulo Enrutamiento y Control de Acceso

Este conjunto de pruebas valida el comportamiento del sistema de navegación y protección de rutas de la aplicación. Se verifican los mecanismos de autenticación y autorización implementados mediante los componentes `PrivateRoute`, `RoleRoute` y `AppRouter`, asegurando que únicamente los usuarios autenticados y con los roles adecuados puedan acceder a los recursos protegidos. Asimismo, se comprueban las redirecciones automáticas, el manejo de rutas inexistentes y el comportamiento del sistema durante la hidratación inicial del estado global.

### 10.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-84 | Validación de hidratación en PrivateRoute | Usuario autenticado con `_hasHydrated = false` | El componente no renderiza contenido hasta completar la hidratación del store | PASS |
| PU-85 | Acceso denegado en PrivateRoute | Usuario no autenticado intenta acceder a una ruta protegida | El sistema redirige automáticamente a `/login` | PASS |
| PU-86 | Acceso permitido en PrivateRoute | Usuario autenticado accede a una ruta protegida | Se renderiza correctamente el contenido solicitado | PASS |
| PU-87 | Validación de hidratación en RoleRoute | Usuario autenticado con `_hasHydrated = false` | El componente no renderiza contenido hasta completar la hidratación del store | PASS |
| PU-88 | Acceso denegado por falta de autenticación en RoleRoute | Usuario no autenticado intenta acceder a una ruta restringida por rol | El sistema redirige automáticamente a `/login` | PASS |
| PU-89 | Restricción de acceso para especialista en ruta administrativa | Usuario con rol `specialist` intenta acceder a una ruta exclusiva de administradores | El sistema redirige al dashboard de especialista (`/specialist/dashboard`) | PASS |
| PU-90 | Restricción de acceso para administrador en ruta de especialista | Usuario con rol `admin` o `superadmin` intenta acceder a una ruta exclusiva de especialistas | El sistema redirige al dashboard administrativo (`/admin/dashboard`) | PASS |
| PU-91 | Manejo de roles inválidos o desconocidos | Usuario autenticado con rol no reconocido intenta acceder a una ruta protegida | El sistema redirige a `/login` | PASS |
| PU-92 | Acceso permitido para rol autorizado único | Usuario con rol `specialist` accede a una ruta permitida para especialistas | El contenido protegido se renderiza correctamente | PASS |
| PU-93 | Acceso permitido para múltiples roles autorizados | Usuario con rol `admin` accede a una ruta permitida para `admin` y `superadmin` | El contenido protegido se renderiza correctamente | PASS |
| PU-94 | Redirección raíz para usuarios no autenticados | Navegación a `/` sin sesión activa | El sistema redirige automáticamente a `/login` | PASS |
| PU-95 | Redirección raíz para Superadministrador | Navegación a `/` con sesión activa de `superadmin` | El sistema redirige a `/admin/dashboard` | PASS |
| PU-96 | Redirección raíz para Administrador | Navegación a `/` con sesión activa de `admin` | El sistema redirige a `/admin/dashboard` | PASS |
| PU-97 | Redirección raíz para Especialista | Navegación a `/` con sesión activa de `specialist` | El sistema redirige a `/specialist/dashboard` | PASS |
| PU-98 | Manejo de rutas inexistentes (Wildcard) | Acceso a una ruta no registrada en el sistema | El sistema redirige al usuario a la página de inicio de sesión | PASS |

---
# Cobertura de Pruebas

En el proyecto RehabACV, las pruebas unitarias se enfocan en los módulos críticos de la aplicación, incluyendo autenticación, dashboard, gestión de pacientes, gestión de sesiones, gestión de usuarios e inicialización general del sistema. La cobertura obtenida permite evaluar el nivel de confianza sobre el correcto funcionamiento de las funcionalidades principales y minimizar la probabilidad de regresiones durante futuras modificaciones del sistema.

La cobertura es medida utilizando Vitest y su integración con V8 Coverage, generando reportes detallados sobre:

- Cobertura de líneas (Lines)
- Cobertura de funciones (Functions)
- Cobertura de ramas condicionales (Branches)
- Cobertura de sentencias (Statements)

[Covertura de pruebas](url)
---

**Conclusión:**  
El módulo de autenticación superó satisfactoriamente todos los casos de prueba definidos, garantizando el correcto funcionamiento de los procesos de autenticación, validación de credenciales y gestión de roles.