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

## 3. Módulo Dashboard

El módulo Dashboard proporciona una vista resumida de la información más relevante del sistema según el rol del usuario autenticado. Para los administradores, presenta indicadores generales, actividad reciente y accesos rápidos a funcionalidades de gestión. Para los especialistas, muestra información relacionada con sus pacientes, sesiones de rehabilitación y métricas de actividad. Este módulo permite a los usuarios acceder rápidamente a la información crítica para la toma de decisiones y el desarrollo eficiente de sus actividades diarias.

### 3.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-08 | Renderización de métricas generales (Administrador) | Dashboard cargado con datos simulados: 50 pacientes activos, 12 sesiones activas y 14 especialistas | Las métricas se muestran correctamente con los valores proporcionados por el sistema | PASS |
| PU-09 | Límite de actividad reciente | Dashboard cargado con 10 registros de actividad reciente | Solo se visualizan los primeros 7 registros de actividad | PASS |
| PU-10 | Navegación desde accesos rápidos (Administrador) | Selección de los botones "Gestionar usuarios" y "Log de trazabilidad" | El sistema redirige a `/admin/users` y `/admin/logs` respectivamente | PASS |
| PU-11 | Visualización de saludo personalizado (Especialista) | Especialista autenticado con nombre "Gomez" | Se muestra el saludo personalizado "Dr. Gomez" | PASS |
| PU-12 | Límite de pacientes recientes | Dashboard cargado con 7 pacientes recientes | Solo se visualizan los primeros 5 pacientes de la lista | PASS |
| PU-13 | Renderización del resumen de actividad (Especialista) | Dashboard cargado con 15 pacientes asignados y 45 sesiones totales | Las métricas se muestran correctamente en el panel del especialista | PASS |
| PU-14 | Navegación desde accesos rápidos (Especialista) | Selección de los botones "Nuevo Paciente" y "Nueva Sesión" | El sistema redirige a `/specialist/patients` y `/specialist/sessions/config` respectivamente | PASS |

## 4. Módulo Gestión de Pacientes

El módulo de Gestión de Pacientes permite a los especialistas visualizar, buscar, registrar y administrar la información de los pacientes asignados. Además, facilita la gestión de datos clínicos y de los apoderados responsables, garantizando un acceso rápido a la información necesaria para el seguimiento de los procesos de rehabilitación. Este módulo también incorpora validaciones para asegurar la integridad de los datos ingresados y mecanismos para archivar pacientes cuando sea necesario.

### 4.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-15 | Renderización de la lista de pacientes activos | Lista cargada con pacientes simulados (Juan Perez y Maria Garcia) | Los pacientes y sus datos asociados se muestran correctamente en la tabla | PASS |
| PU-16 | Filtrado de pacientes por nombre | Búsqueda utilizando el texto "Maria" | Se muestran únicamente los pacientes cuyo nombre coincide con el criterio de búsqueda | PASS |
| PU-17 | Filtrado de pacientes por estado | Selección de estados "Archivado" y "Activo" en el filtro | La lista se actualiza mostrando únicamente los pacientes correspondientes al estado seleccionado | PASS |
| PU-18 | Validación de formulario de creación vacío | Intento de registrar un paciente sin completar campos obligatorios | Se muestran mensajes de validación indicando los campos requeridos | PASS |
| PU-19 | Registro exitoso de paciente | Formulario completado con datos válidos de paciente y apoderado | El sistema registra al paciente correctamente y muestra mensaje de confirmación | PASS |
| PU-20 | Archivado de paciente | Confirmación de archivado para el paciente "Juan Perez" | El sistema archiva correctamente al paciente y muestra mensaje de éxito | PASS |

## 4. Módulo Gestión de Pacientes

El módulo de Gestión de Pacientes permite a los especialistas visualizar, buscar, registrar y administrar la información de los pacientes asignados. Además, facilita la gestión de datos clínicos y de los apoderados responsables, garantizando un acceso rápido a la información necesaria para el seguimiento de los procesos de rehabilitación. Este módulo también incorpora validaciones para asegurar la integridad de los datos ingresados y mecanismos para archivar pacientes cuando sea necesario.

### 4.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-15 | Renderización de la lista de pacientes activos | Lista cargada con pacientes simulados (Juan Perez y Maria Garcia) | Los pacientes y sus datos asociados se muestran correctamente en la tabla | PASS |
| PU-16 | Filtrado de pacientes por nombre | Búsqueda utilizando el texto "Maria" | Se muestran únicamente los pacientes cuyo nombre coincide con el criterio de búsqueda | PASS |
| PU-17 | Filtrado de pacientes por estado | Selección de estados "Archivado" y "Activo" en el filtro | La lista se actualiza mostrando únicamente los pacientes correspondientes al estado seleccionado | PASS |
| PU-18 | Validación de formulario de creación vacío | Intento de registrar un paciente sin completar campos obligatorios | Se muestran mensajes de validación indicando los campos requeridos | PASS |
| PU-19 | Registro exitoso de paciente | Formulario completado con datos válidos de paciente y apoderado | El sistema registra al paciente correctamente y muestra mensaje de confirmación | PASS |
| PU-20 | Archivado de paciente | Confirmación de archivado para el paciente "Juan Perez" | El sistema archiva correctamente al paciente y muestra mensaje de éxito | PASS |

## 5. Módulo Gestión de Sesiones

El módulo de Gestión de Sesiones permite a los especialistas visualizar, programar, editar y administrar las sesiones de rehabilitación asignadas a sus pacientes. Además, proporciona herramientas para filtrar sesiones, monitorear su estado, configurar parámetros terapéuticos y controlar el ciclo de vida de cada sesión. Este módulo constituye uno de los componentes centrales del sistema, ya que gestiona la planificación y ejecución de las actividades de rehabilitación.

### 5.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-21 | Renderización de la lista de sesiones | Lista cargada con sesiones simuladas en estados Programada, En curso, Terminada y Cancelada | Las sesiones se muestran correctamente con paciente, estado y fecha correspondiente | PASS |
| PU-22 | Filtrado de sesiones por paciente | Búsqueda utilizando el nombre "Elena" | Se muestran únicamente las sesiones asociadas al paciente buscado | PASS |
| PU-23 | Filtrado de sesiones por estado | Selección de estados "Programada" y "Terminada" | La lista muestra únicamente las sesiones correspondientes al estado seleccionado | PASS |
| PU-24 | Acciones disponibles para sesión programada | Sesión con estado "Programada" | Se muestran las opciones Editar, Lanzar Sesión y Cancelar | PASS |
| PU-25 | Acciones disponibles para sesión en curso | Sesión con estado "En curso" | Se muestran las opciones Retomar y Cancelar | PASS |
| PU-26 | Confirmación de cancelación de sesión | Selección de la opción Cancelar sobre una sesión programada | Se muestra el diálogo de confirmación antes de realizar la acción | PASS |
| PU-27 | Renderización del formulario de configuración | Acceso al módulo de programación de sesiones | Se muestran correctamente todas las secciones y controles del formulario | PASS |
| PU-28 | Configuración de sensibilidad mediante slider | Modificación del valor de sensibilidad y envío del formulario | El valor configurado se registra correctamente en la sesión creada | PASS |
| PU-29 | Creación de sesión con datos válidos | Selección de paciente y envío del formulario | El sistema genera correctamente la nueva sesión con los parámetros configurados | PASS |
| PU-30 | Carga de datos en modo edición | Acceso al formulario mediante URL con parámetro `?id=101` | Se recuperan los datos de la sesión existente y se habilita el modo actualización | PASS |

## 6. Módulo Gestión de Usuarios

El módulo de Gestión de Usuarios permite a los superadministradores administrar especialistas y pacientes dentro del sistema RehabACV. Entre sus funcionalidades se encuentran la visualización de usuarios registrados, la búsqueda y filtrado de información, la creación de nuevas cuentas, la consulta de pacientes asignados a especialistas y la activación o desactivación de usuarios. Este módulo garantiza un control centralizado de los recursos humanos y clínicos involucrados en los procesos de rehabilitación.

### 6.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-31 | Visualización de especialistas por defecto | Carga inicial del módulo de usuarios | Se muestra la lista de especialistas activos y se excluyen usuarios con otros roles | PASS |
| PU-32 | Cambio a pestaña de pacientes | Selección de la pestaña "Pacientes" | Se muestra correctamente la lista de pacientes registrados y su especialista asignado | PASS |
| PU-33 | Filtrado de especialistas por estado | Selección del estado "Inactivo" en el filtro | La lista se actualiza mostrando únicamente los especialistas correspondientes al estado seleccionado | PASS |
| PU-34 | Búsqueda de especialistas por nombre | Búsqueda utilizando los términos "Maria" e "Inexistente" | La lista filtra dinámicamente los resultados según el texto ingresado | PASS |
| PU-35 | Creación de especialista | Registro de un nuevo especialista con datos válidos y generación automática de contraseña | El sistema crea correctamente la cuenta y envía la información al servicio correspondiente | PASS |
| PU-36 | Validación de formulario de especialista | Intento de continuar sin completar los campos obligatorios | El sistema impide avanzar y mantiene deshabilitada la acción de registro | PASS |
| PU-37 | Selección de creación de paciente | Selección de la opción "Paciente" en el modal de creación | Se muestra el formulario correspondiente con los campos de paciente y apoderado | PASS |
| PU-38 | Visualización de pacientes asignados | Selección de la opción "Ver pacientes" de un especialista | Se abre un modal mostrando los pacientes asociados al especialista seleccionado | PASS |
| PU-39 | Desactivación de especialista | Confirmación de desactivación de un especialista activo | El sistema solicita confirmación y ejecuta correctamente la desactivación del usuario | PASS |
## 7. Smoke Test - Aplicación Principal

El Smoke Test tiene como objetivo verificar que la aplicación pueda inicializarse correctamente y que los componentes principales de la arquitectura, como el sistema de enrutamiento y las dependencias esenciales, funcionen sin generar errores críticos. Esta prueba constituye una primera validación de estabilidad antes de ejecutar el resto de la suite de pruebas unitarias.

### 7.1. Tabla de Casos de Prueba

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|-----|------------|----------|--------------------|---------------|
| PU-40 | Inicialización de la aplicación | Renderización del componente raíz `<App />` sin usuario autenticado | La aplicación se carga correctamente, inicializa el sistema de rutas y redirige a la pantalla de inicio de sesión | PASS |

---
# Cobertura de Pruebas

La cobertura de pruebas representa el porcentaje del código fuente que es ejecutado durante la ejecución de la suite de pruebas automatizadas. Esta métrica permite identificar componentes que han sido validados mediante pruebas unitarias y detectar áreas que requieren una mayor verificación.

En el proyecto RehabACV, las pruebas unitarias se enfocan en los módulos críticos de la aplicación, incluyendo autenticación, dashboard, gestión de pacientes, gestión de sesiones, gestión de usuarios e inicialización general del sistema. La cobertura obtenida permite evaluar el nivel de confianza sobre el correcto funcionamiento de las funcionalidades principales y minimizar la probabilidad de regresiones durante futuras modificaciones del sistema.

La cobertura es medida utilizando Vitest y su integración con V8 Coverage, generando reportes detallados sobre:

- Cobertura de líneas (Lines)
- Cobertura de funciones (Functions)
- Cobertura de ramas condicionales (Branches)
- Cobertura de sentencias (Statements)

Estas métricas permiten determinar qué partes del sistema han sido ejercitadas por la suite de pruebas y facilitan la toma de decisiones para la incorporación de nuevos casos de prueba.
---



**Conclusión:**  
El módulo de autenticación superó satisfactoriamente todos los casos de prueba definidos, garantizando el correcto funcionamiento de los procesos de autenticación, validación de credenciales y gestión de roles.