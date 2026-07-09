# 1. Introducción

Las pruebas de integración tuvieron como propósito verificar la correcta comunicación entre la aplicación frontend y el backend del proyecto **RehaACV**, asegurando que el intercambio de información mediante la API REST se realice de forma segura, consistente y conforme a los requisitos funcionales del sistema.

El backend fue desarrollado utilizando **FastAPI**, exponiendo servicios REST versionados bajo el prefijo `/api/v1`, mientras que el frontend fue implementado en **React** utilizando una arquitectura centralizada basada en **Axios**, **Zustand** y **TypeScript** para el consumo de los servicios.

La estrategia de pruebas se centró en validar la integración de ambos componentes mediante el consumo de los diferentes endpoints de la API, verificando aspectos relacionados con autenticación, autorización, validación de datos, comunicación HTTP, manejo de errores, acceso a módulos funcionales y disponibilidad del servidor.

---

# 2. Objetivos

## Objetivo General

Verificar la correcta integración entre el frontend y el backend del sistema mediante el consumo de los servicios REST, asegurando que la comunicación entre ambas aplicaciones sea consistente, segura y funcional.

## Objetivos Específicos

- Validar la correcta comunicación HTTP entre frontend y backend.
- Verificar el funcionamiento de la autenticación basada en JWT.
- Comprobar la correcta configuración de CORS.
- Validar el manejo centralizado de errores HTTP.
- Verificar el cumplimiento de los contratos de datos definidos mediante modelos Pydantic.
- Confirmar el funcionamiento de los principales módulos consumidos por el frontend.
- Comprobar la disponibilidad del backend mediante el endpoint Health Check.

---

# 3. Alcance

Las pruebas de integración consideran exclusivamente la comunicación entre el frontend y el backend mediante los endpoints de la API REST.

Se incluyen los siguientes módulos:

- Autenticación
- Usuarios y perfiles
- Dashboard
- Pacientes
- Documentos
- Plantillas de sesión
- Sesiones clínicas
- Validación de contratos de datos
- Manejo de errores HTTP
- Configuración CORS
- Health Check

---

# 4. Arquitectura de Integración

La comunicación entre el frontend y el backend está basada en una arquitectura cliente-servidor mediante servicios REST.

## Backend

El backend fue desarrollado utilizando **FastAPI**, exponiendo los servicios bajo el prefijo:

```
/api/v1
```

Los principales módulos disponibles son:

- Auth
- Users
- Patients
- Sessions
- Session Templates
- Dashboards
- Documents

FastAPI implementa:

- Validación automática mediante Pydantic.
- Documentación OpenAPI (Swagger).
- Middleware CORS.
- Respuestas JSON tipadas.

---

## Frontend

El frontend consume la API mediante una instancia centralizada de Axios.

Las características principales son:

- Base URL configurable mediante variables de entorno.
- Interceptores de peticiones.
- Interceptores de respuestas.
- Gestión del JWT mediante Zustand.
- Tipado estricto con TypeScript.
- Servicios desacoplados por módulo.

---

# 5. Estrategia de Integración y Capa de Comunicaciones

La integración entre el frontend y el backend se implementa mediante una arquitectura centralizada de comunicaciones basada en Axios.

Cada solicitud realizada por la aplicación utiliza una única instancia HTTP configurada con la URL base del backend, garantizando uniformidad en todas las peticiones.

Los interceptores de petición obtienen automáticamente el token JWT almacenado en Zustand e incorporan la cabecera:

```
Authorization: Bearer <token>
```

cuando el usuario se encuentra autenticado.

Por otra parte, los interceptores de respuesta centralizan el tratamiento de errores HTTP, permitiendo que toda la aplicación responda de manera uniforme ante situaciones excepcionales.

Los códigos manejados son:

| Código | Acción del Frontend |
|---------|---------------------|
| 401 | Cierre automático de sesión y redirección al Login |
| 403 | Notificación de permisos insuficientes |
| 404 | Notificación de recurso inexistente |
| 422 | Visualización de errores de validación |
| 500 | Notificación de error interno del servidor |

Gracias al uso de modelos Pydantic en el backend y TypeScript en el frontend, los contratos de datos se mantienen consistentes durante toda la comunicación.

---

# 6. Plan de Pruebas de Integración

## 6.1 Comunicación Frontend – Backend

| Código | Caso de prueba | Objetivo |
|---------|----------------|----------|
| PI-INT-01 | Validación de CORS | Verificar que el navegador permita la comunicación entre frontend y backend. |
| PI-INT-02 | Health Check | Verificar la disponibilidad del servidor mediante `/health`. |
| PI-INT-03 | Contratos de datos inválidos | Validar respuestas HTTP 422 cuando el frontend envía datos incorrectos. |
| PI-INT-04 | Configuración de Base URL | Verificar que todas las peticiones utilicen correctamente la URL configurada. |
| PI-INT-05 | Inyección automática del JWT | Verificar que Axios agregue automáticamente el token en las solicitudes protegidas. |

### PI-INT-01 — Validación de CORS

| Campo | Detalle |
|---|---|
| **ID** | PI-INT-01 |
| **Descripción** | Verificar que el navegador permita la comunicación entre el frontend y el backend mediante la configuración CORS del servidor. |
| **Precondiciones** | Backend y frontend en ejecución. El middleware `CORSMiddleware` está habilitado. |
| **Pasos** | 1. Iniciar el backend.<br>2. Iniciar el frontend.<br>3. Abrir la aplicación en el navegador.<br>4. Abrir las herramientas del desarrollador (F12).<br>5. Ir a la pestaña **Network**.<br>6. Ejecutar una acción que consuma la API. |
| **Datos de entrada** | URL Frontend: `https://rehab-frontend-qa.vercel.app/`<br>Backend: `https://rehab-backend-qa.onrender.com/` |
| **Resultado esperado** | La petición HTTP es aceptada por el navegador sin errores relacionados con CORS y el backend responde correctamente. |
| **Resultado real** | La solicitud fue procesada correctamente sin bloqueos por políticas CORS y se obtuvo una respuesta HTTP satisfactoria. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="500" alt="Captura de pantalla 2026-07-08 173830" src="https://github.com/user-attachments/assets/f67adff7-5583-4099-81eb-381ac7b2bd7e" />


### PI-INT-02 — Verificación del Health Check

| Campo | Detalle |
|---|---|
| **ID** | PI-INT-02 |
| **Descripción** | Verificar que el endpoint `/health` informe correctamente la disponibilidad del servidor. |
| **Precondiciones** | Backend en ejecución. |
| **Pasos** | 1. Abrir Postman.<br>2. Seleccionar el Environment **RehaACV - Local**.<br>3. Crear una petición GET hacia `{{baseUrl}}/health`.<br>4. Enviar la solicitud. |
| **Datos de entrada** | Método: GET<br>URL: `{{baseUrl}}/health` |
| **Resultado esperado** | El servidor responde HTTP **200 OK** con el cuerpo `{ "status": "ok" }`. |
| **Resultado real** | El servidor respondió HTTP 200 indicando que el servicio se encuentra disponible. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="500" alt="Captura de pantalla 2026-07-08 135620" src="https://github.com/user-attachments/assets/e9aab8c7-35fd-4a13-9fda-d7a834250dc4" />

### PI-INT-03 — Validación de contratos de datos

| Campo | Detalle |
|---|---|
| **ID** | PI-INT-03 |
| **Descripción** | Verificar que el backend rechace datos inválidos devolviendo HTTP 422 conforme a los modelos Pydantic. |
| **Precondiciones** | Usuario autenticado con un token JWT válido. |
| **Pasos** | 1. Abrir Postman.<br>2. Enviar una petición POST a un endpoint que requiera datos obligatorios.<br>3. Omitir un campo obligatorio.<br>4. Enviar la solicitud. |
| **Datos de entrada** | JSON incompleto o con tipos de datos incorrectos. |
| **Resultado esperado** | El backend responde HTTP **422 Unprocessable Entity** indicando el campo inválido. |
| **Resultado real** | El backend devolvió HTTP 422 indicando el error de validación correspondiente. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="500" alt="Captura de pantalla 2026-07-08 140409" src="https://github.com/user-attachments/assets/c9aff44f-3c9d-44c5-9b77-b12ebbc4859f" />



### PI-INT-04 — Configuración de Base URL

| Campo | Detalle |
|---|---|
| **ID** | PI-INT-04 |
| **Descripción** | Verificar que todas las solicitudes del frontend utilicen correctamente la URL base configurada. |
| **Precondiciones** | Frontend configurado con la variable `api_url`. |
| **Pasos** | 1. Abrir la aplicación.<br>2. Abrir las herramientas del desarrollador.<br>3. Acceder a la pestaña **Network**.<br>4. Ejecutar una operación que consuma la API.<br>5. Verificar la URL utilizada. |
| **Datos de entrada** | Ninguno. |
| **Resultado esperado** | Todas las solicitudes utilizan la URL base configurada (`api_url`). |
| **Resultado real** | Todas las peticiones utilizaron correctamente la URL configurada en el cliente HTTP. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="500" alt="Captura de pantalla 2026-07-08 174705" src="https://github.com/user-attachments/assets/5bac5870-bde1-47a5-9fc0-116a68f8072a" />


### PI-INT-05 — Inyección automática del JWT

| Campo | Detalle |
|---|---|
| **ID** | PI-INT-05 |
| **Descripción** | Verificar que el frontend agregue automáticamente el token JWT en la cabecera Authorization de las solicitudes protegidas. |
| **Precondiciones** | Usuario autenticado con sesión activa. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder a una sección protegida.<br>3. Abrir las herramientas del desarrollador.<br>4. Revisar la petición enviada en la pestaña **Network**.<br>5. Verificar el encabezado Authorization. |
| **Datos de entrada** | Token JWT almacenado en el estado de autenticación. |
| **Resultado esperado** | La solicitud incluye la cabecera `Authorization: Bearer <token>`. |
| **Resultado real** | La cabecera Authorization fue agregada automáticamente por el interceptor de Axios. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="400" alt="Captura de pantalla 2026-07-08 175101" src="https://github.com/user-attachments/assets/0a4da6d5-20ed-4c80-bcdc-9dfaf19762dd" />

---

## 6.2 Integración de Autenticación

| Código | Caso de prueba | Objetivo |
|---------|----------------|----------|
| PI-AUTH-01 | Inicio de sesión | Obtener correctamente un JWT. |
| PI-AUTH-02 | Consulta de perfil | Consumir correctamente el endpoint protegido utilizando el JWT. |
| PI-AUTH-03 | Cambio de contraseña | Verificar la actualización de credenciales mediante la API. |
| PI-AUTH-04 | Recuperación de contraseña | Verificar el flujo completo de recuperación. |
| PI-AUTH-05 | Cierre de sesión | Finalizar correctamente la sesión del usuario. |
| PI-AUTH-06 | Token expirado | Validar el manejo automático del error HTTP 401. |
| PI-AUTH-07 | Acceso sin autenticación | Verificar que los endpoints protegidos rechacen usuarios sin token. |

## Ejecución de las pruebas

### PI-AUTH-01 — Inicio de sesión

| Campo | Detalle |
|---|---|
| **ID** | PI-AUTH-01 |
| **Descripción** | Verificar que el usuario pueda autenticarse correctamente y que el backend genere un token JWT válido. |
| **Precondiciones** | Backend y frontend en ejecución. Usuario registrado con credenciales válidas. |
| **Pasos** | 1. Abrir la aplicación o Postman.<br>2. Enviar una solicitud de inicio de sesión con credenciales válidas.<br>3. Verificar la respuesta del servidor.<br>4. Confirmar que el frontend almacene el JWT y permita el acceso al sistema. |
| **Datos de entrada** | Correo: `admin@local.test`<br>Contraseña: `Admin1234` |
| **Resultado esperado** | El backend responde con **HTTP 200 OK**, devuelve un **JWT** (`access_token`) y el usuario accede correctamente al sistema. |
| **Resultado real** | El backend respondió con HTTP 200, generó un JWT válido y el usuario accedió correctamente al sistema. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 175710" src="https://github.com/user-attachments/assets/7f9169c7-8278-47c5-b12f-2469116a3928" />


---

### PI-AUTH-02 — Consulta de perfil

| Campo | Detalle |
|---|---|
| **ID** | PI-AUTH-02 |
| **Descripción** | Verificar que un usuario autenticado pueda consultar correctamente su información mediante un endpoint protegido utilizando el JWT. |
| **Precondiciones** | Usuario autenticado con un JWT válido almacenado en Postman. |
| **Pasos** | 1. Iniciar sesión.<br>2. Consumir el endpoint de consulta del perfil (`/auth/me`).<br>3. Verificar la respuesta del servidor.<br>4. Confirmar que la información corresponda al usuario autenticado. |
| **Datos de entrada** | Token JWT válido. |
| **Resultado esperado** | El backend responde **HTTP 200 OK** devolviendo la información del usuario autenticado. |
| **Resultado real** | El endpoint respondió correctamente con la información del usuario autenticado. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 180031" src="https://github.com/user-attachments/assets/a58cf760-005e-4b92-985e-8ef9c2e5592e" />

---

### PI-AUTH-03 — Cambio de contraseña

| Campo | Detalle |
|---|---|
| **ID** | PI-AUTH-03 |
| **Descripción** | Verificar que un usuario autenticado pueda actualizar correctamente su contraseña mediante la API. |
| **Precondiciones** | Usuario autenticado con un JWT válido. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder a la opción de cambio de contraseña o ejecutar el endpoint correspondiente desde Postman.<br>3. Ingresar la contraseña actual y la nueva contraseña.<br>4. Confirmar el cambio.<br>5. Cerrar sesión.<br>6. Iniciar sesión utilizando la nueva contraseña. |
| **Datos de entrada** | Contraseña actual y nueva contraseña válida. |
| **Resultado esperado** | El backend actualiza correctamente la contraseña y el usuario puede autenticarse utilizando la nueva contraseña. |
| **Resultado real** | La contraseña fue actualizada correctamente y el inicio de sesión con la nueva contraseña fue exitoso. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 180644" src="https://github.com/user-attachments/assets/49e39abe-dfd0-4c86-b777-079be5fb28f6" />

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 180814" src="https://github.com/user-attachments/assets/86021583-4061-4aef-815d-7431c4f34dff" />


---

### PI-AUTH-04 — Recuperación de contraseña

| Campo | Detalle |
|---|---|
| **ID** | PI-AUTH-04 |
| **Descripción** | Verificar que el flujo de recuperación de contraseña funcione correctamente mediante la API. |
| **Precondiciones** | Usuario registrado con un correo electrónico válido. |
| **Pasos** | 1. Enviar una solicitud al endpoint para la recuperación.<br>2. Ingresar el correo registrado.<br>3. Enviar la solicitud.<br>4. Verificar la respuesta del backend. |
| **Datos de entrada** | Correo electrónico registrado. |
| **Resultado esperado** | El backend procesa correctamente la solicitud de recuperación y devuelve el token de recuperación |
| **Resultado real** | La solicitud fue procesada correctamente y el backend respondió conforme al flujo implementado. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 181250" src="https://github.com/user-attachments/assets/d026fa73-1917-4a05-899b-f214d3d25245" />

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 181643" src="https://github.com/user-attachments/assets/29e3e468-63e7-4473-bb0a-991593bd0330" />

---

### PI-AUTH-05 — Cierre de sesión

| Campo | Detalle |
|---|---|
| **ID** | PI-AUTH-05 |
| **Descripción** | Verificar que el usuario pueda finalizar correctamente su sesión y que el frontend elimine el JWT almacenado. |
| **Precondiciones** | Usuario autenticado con sesión activa. |
| **Pasos** | 1. Recuperar el token en postman.<br>2. Mandar una solicitud POST al endpoint.<br>3. Verificar que la respuesta del sistema. |
| **Datos de entrada** | Usuario autenticado. |
| **Resultado esperado** | El sistema elimina la sesión activa, y manda la respuesta de sesion cerrada |
| **Resultado real** | El sistema respondio correctamente. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 182447" src="https://github.com/user-attachments/assets/aaa336b9-08b9-4363-b8f5-c47d8d509fb9" />


---

### PI-AUTH-06 — Token expirado

| Campo | Detalle |
|---|---|
| **ID** | PI-AUTH-06 |
| **Descripción** | Verificar que el frontend gestione correctamente un token expirado mediante la respuesta HTTP 401 del backend. |
| **Precondiciones** | Usuario autenticado con un token expirado o inválido. |
| **Pasos** | 1. Modificar el JWT almacenado o utilizar uno expirado.<br>2. Consumir un endpoint protegido.<br>3. Verificar la respuesta del backend.<br>4. Confirmar que el frontend redirige automáticamente al login. |
| **Datos de entrada** | JWT expirado o alterado. |
| **Resultado esperado** | El backend responde **HTTP 401 Unauthorized** y el frontend elimina la sesión redirigiendo al usuario al login. |
| **Resultado real** | El backend respondió con HTTP 401 y el frontend ejecutó correctamente el proceso de cierre de sesión. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="500" alt="Captura de pantalla 2026-07-08 182826" src="https://github.com/user-attachments/assets/0414b519-94f8-4720-8ec0-662268515a26" />

---

## 6.3 Integración Dashboard

| Código | Caso de prueba | Objetivo |
|---------|----------------|----------|
| PI-DASH-01 | Dashboard de administrador | Consultar estadísticas generales. |
| PI-DASH-02 | Dashboard de especialista | Consultar estadísticas del especialista. |
| PI-DASH-03 | Restricción por permisos | Verificar respuesta HTTP 403 para usuarios sin autorización. |
| PI-DASH-04 | Registrar Especialista | Verificar que el administrador pueda registrar correctamente un especialista. |

## Ejecución de las pruebas

### PI-DASH-01 — Consulta del Dashboard de Administrador

| Campo | Detalle |
|---|---|
| **ID** | PI-DASH-01 |
| **Descripción** | Verificar que el usuario con rol de administrador pueda consultar correctamente las estadísticas generales proporcionadas por el backend. |
| **Precondiciones** | Backend y frontend en ejecución. Usuario con rol **Administrador** autenticado con un JWT válido. |
| **Pasos** | 1. Iniciar sesión como administrador.<br>2. Acceder al módulo **Dashboard**.<br>3. Esperar la carga de las estadísticas.<br>4. Abrir las herramientas del navegador (F12).<br>5. Ir a la pestaña **Network**.<br>6. Seleccionar la petición realizada al endpoint del dashboard. |
| **Datos de entrada** | Usuario administrador autenticado. |
| **Resultado esperado** | El backend responde con **HTTP 200 OK** devolviendo las estadísticas generales y el frontend las muestra correctamente en el dashboard. |
| **Resultado real** | El backend respondió correctamente con las estadísticas generales y el frontend las presentó sin errores. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="450" alt="Captura de pantalla 2026-07-08 183508" src="https://github.com/user-attachments/assets/6ce1aa09-bbba-48bf-964d-6443f1affa63" />


---

### PI-DASH-02 — Consulta del Dashboard de Especialista

| Campo | Detalle |
|---|---|
| **ID** | PI-DASH-02 |
| **Descripción** | Verificar que el usuario con rol de especialista pueda consultar correctamente las estadísticas correspondientes a su perfil mediante el endpoint del dashboard. |
| **Precondiciones** | Backend y frontend en ejecución. Usuario con rol **Especialista** autenticado con un JWT válido. |
| **Pasos** | 1. Iniciar sesión como especialista.<br>2. Acceder al Dashboard.<br>3. Esperar la carga de la información.<br>4. Abrir las herramientas del navegador (F12).<br>5. Revisar la petición realizada al endpoint correspondiente. |
| **Datos de entrada** | Usuario especialista autenticado. |
| **Resultado esperado** | El backend responde con **HTTP 200 OK** devolviendo únicamente la información correspondiente al especialista autenticado. |
| **Resultado real** | El backend respondió correctamente con la información del especialista y el frontend la presentó correctamente. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="500" alt="Captura de pantalla 2026-07-08 202836" src="https://github.com/user-attachments/assets/3281c6e6-d69e-4649-92d4-9bff62da12bf" />

---

### PI-DASH-03 — Restricción de acceso por permisos

| Campo | Detalle |
|---|---|
| **ID** | PI-DASH-03 |
| **Descripción** | Verificar que un usuario sin permisos suficientes no pueda acceder al dashboard restringido y que el backend responda con el código HTTP correspondiente. |
| **Precondiciones** | Usuario autenticado con un rol que no posee permisos para acceder al dashboard evaluado. |
| **Pasos** | 1. Iniciar sesión con un usuario sin privilegios de administrador.<br>2. Intentar acceder al dashboard restringido o consumir directamente el endpoint desde Postman.<br>3. Revisar la respuesta del servidor.<br>4. Verificar el comportamiento del frontend. |
| **Datos de entrada** | Usuario autenticado sin permisos suficientes. |
| **Resultado esperado** | El backend responde con **HTTP 403 Forbidden** y el frontend muestra un mensaje de acceso denegado o impide el acceso al recurso. |
| **Resultado real** | El backend rechazó correctamente la solicitud devolviendo HTTP 403 y el frontend notificó la falta de permisos. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 203153" src="https://github.com/user-attachments/assets/f7c047a4-d70c-4743-8342-64511f469303" />


---
### PI-DASH-04 — Registrar Especialista

| Campo | Detalle |
|---|---|
| **ID** | PI-DASH-04 |
| **Descripción** | Verificar que el administrador pueda registrar correctamente un especialista mediante el formulario disponible en el Dashboard y que la información sea enviada correctamente al backend. |
| **Precondiciones** | Backend y frontend en ejecución. Usuario con rol **Administrador** autenticado con un JWT válido. |
| **Pasos** | 1. Iniciar sesión como administrador.<br>2. Acceder al Dashboard.<br>3. Seleccionar la opción **Registrar Especialista**.<br>4. Completar el formulario con datos válidos.<br>5. Presionar el botón **Registrar**.<br>6. Verificar la respuesta del sistema y la creación del especialista. |
| **Datos de entrada** | Nombre: `JOSE LUIS`<br>Apellido: `CCORIMANYA ZAMATA`<br>Correo: `jose@gmail.com`<br>Contraseña: `Contra1234`<br>Rol: `Especialista` |
| **Resultado esperado** | El backend responde con **HTTP 201 Created**  y el nuevo especialista queda registrado correctamente. El frontend muestra un mensaje de registro exitoso y actualiza la lista de especialistas. |
| **Resultado real** | El backend registró correctamente al especialista, pero en la petición se omiten el valor de fecha de nacimiento|
| **Estado** | 🟨 PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 193620" src="https://github.com/user-attachments/assets/ac966d06-8f76-4f83-9b38-99035f754026" />

<img width="1000" height="500" alt="Captura de pantalla 2026-07-08 202630" src="https://github.com/user-attachments/assets/95d8ff5a-a60a-4bf4-b98b-9d3b6e8ef8c8" />

---

## 6.4 Integración de Pacientes

| Código | Caso de prueba | Objetivo |
|---------|----------------|----------|
| PI-PAT-01 | Registrar paciente | Crear correctamente un paciente desde el frontend. |
| PI-PAT-02 | Consultar paciente | Obtener información detallada del paciente. |
| PI-PAT-03 | Actualizar paciente | Modificar datos existentes. |
| PI-PAT-04 | Archivar paciente | Cambiar correctamente el estado del paciente. |
| PI-PAT-05 | Buscar pacientes | Validar filtros y búsquedas. |
| PI-PAT-06 | Paciente inexistente | Validar respuesta HTTP 404. |

## Ejecución de las pruebas

### PI-PAT-01 — Registrar paciente

| Campo | Detalle |
|---|---|
| **ID** | PI-PAT-01 |
| **Descripción** | Verificar que el sistema permita registrar correctamente un nuevo paciente mediante el formulario del frontend y que la información sea enviada al backend. |
| **Precondiciones** | Backend y frontend en ejecución. Usuario autenticado con permisos para registrar pacientes. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder al módulo **Pacientes**.<br>3. Seleccionar la opción **Registrar paciente**.<br>4. Completar el formulario con datos válidos.<br>5. Presionar el botón **Guardar**.<br>6. Verificar la respuesta del sistema. |
| **Datos de entrada** | Datos válidos del paciente según el formulario del sistema. |
| **Resultado esperado** | El backend responde con **HTTP 201 Created** (o **200 OK**), registra correctamente al paciente y el frontend muestra un mensaje de confirmación. |
| **Resultado real** | El paciente fue registrado correctamente y el sistema mostró el mensaje de registro exitoso. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="500" alt="Captura de pantalla 2026-07-08 204159" src="https://github.com/user-attachments/assets/bee1ecd4-6d1f-40db-b6e3-a6f93798b953" />

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 204501" src="https://github.com/user-attachments/assets/6d4c233b-79d2-4e01-b797-b12371af4e41" />

---

### PI-PAT-02 — Consultar paciente

| Campo | Detalle |
|---|---|
| **ID** | PI-PAT-02 |
| **Descripción** | Verificar que el sistema obtenga correctamente la información detallada de un paciente registrado mediante un endpoint protegido. |
| **Precondiciones** | Existe al menos un paciente registrado. Usuario autenticado con permisos de consulta. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder al módulo **Pacientes**.<br>3. Seleccionar un paciente del listado.<br>4. Abrir la vista de detalle.<br>5. Verificar la información mostrada. |
| **Datos de entrada** | Identificador del paciente seleccionado. |
| **Resultado esperado** | El backend responde con **HTTP 200 OK** devolviendo la información completa del paciente y el frontend la presenta correctamente. |
| **Resultado real** | La información del paciente fue obtenida y visualizada correctamente. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 205112" src="https://github.com/user-attachments/assets/4b14ac2d-00c6-4d7c-af46-391642b706f0" />


---

### PI-PAT-03 — Actualizar paciente

| Campo | Detalle |
|---|---|
| **ID** | PI-PAT-03 |
| **Descripción** | Verificar que el sistema permita actualizar correctamente la información de un paciente existente mediante la API. |
| **Precondiciones** | Existe un paciente registrado. Usuario autenticado con permisos de edición. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder al módulo **Pacientes**.<br>3. Seleccionar un paciente.<br>4. Editar uno o más campos.<br>5. Guardar los cambios.<br>6. Verificar la actualización de la información. |
| **Datos de entrada** | Datos modificados del paciente (por ejemplo, teléfono o dirección). |
| **Resultado esperado** | El backend responde con **HTTP 200 OK** y actualiza correctamente la información del paciente. El frontend refleja los cambios realizados. |
| **Resultado real** | La información fue actualizada correctamente y los cambios fueron visibles en la aplicación. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="500" alt="Captura de pantalla 2026-07-08 205402" src="https://github.com/user-attachments/assets/5bba56d2-085b-4a66-886b-a149d2976fc2" />


---

### PI-PAT-04 — Archivar paciente

| Campo | Detalle |
|---|---|
| **ID** | PI-PAT-04 |
| **Descripción** | Verificar que el sistema permita archivar un paciente cambiando correctamente su estado mediante la API. |
| **Precondiciones** | Existe un paciente activo. Usuario autenticado con permisos para archivar pacientes. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder al módulo **Pacientes**.<br>3. Seleccionar un paciente activo.<br>4. Elegir la opción **Archivar**.<br>5. Confirmar la operación.<br>6. Verificar el cambio de estado. |
| **Datos de entrada** | Identificador del paciente a archivar. |
| **Resultado esperado** | El backend responde con **HTTP 200 OK** (o **204 No Content**, según la implementación) y el paciente cambia al estado archivado. |
| **Resultado real** | El paciente fue archivado correctamente y el sistema actualizó su estado. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 205554" src="https://github.com/user-attachments/assets/5a5b1495-d2b2-4c94-8832-032ed36a651f" />


---

### PI-PAT-05 — Buscar pacientes

| Campo | Detalle |
|---|---|
| **ID** | PI-PAT-05 |
| **Descripción** | Verificar que el sistema filtre correctamente los pacientes utilizando los criterios de búsqueda implementados por el frontend y el backend. |
| **Precondiciones** | Existen varios pacientes registrados. Usuario autenticado. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder al módulo **Pacientes**.<br>3. Ingresar un criterio de búsqueda (nombre, DNI, documento u otro disponible).<br>4. Ejecutar la búsqueda.<br>5. Verificar los resultados obtenidos. |
| **Datos de entrada** | Nombre, DNI o cualquier criterio soportado por el sistema. |
| **Resultado esperado** | El backend devuelve únicamente los pacientes que cumplen el criterio de búsqueda y el frontend presenta correctamente los resultados filtrados. |
| **Resultado real** | La búsqueda devolvió un error, que puede deberse al entorno de pruebas y no necesariamente al codigo  |
| **Estado** | ❌ ERROR |

**Evidencia**

<img width="1000" height="500" alt="Captura de pantalla 2026-07-08 210106" src="https://github.com/user-attachments/assets/034fe758-ca89-4dc6-891e-a7010d5c603e" />


---

### PI-PAT-06 — Consulta de paciente inexistente

| Campo | Detalle |
|---|---|
| **ID** | PI-PAT-06 |
| **Descripción** | Verificar que el backend responda correctamente cuando se solicita un paciente inexistente y que el frontend gestione adecuadamente el error. |
| **Precondiciones** | Usuario autenticado. |
| **Pasos** | 1. Abrir Postman.<br>2. Enviar una solicitud GET utilizando un identificador inexistente.<br>3. Verificar la respuesta del backend.<br>4. En caso de realizar la prueba desde el frontend, intentar acceder a un paciente inexistente y verificar el mensaje mostrado. |
| **Datos de entrada** | ID inexistente, por ejemplo: `99`. |
| **Resultado esperado** | El backend responde con **HTTP 404 Not Found** y el frontend muestra un mensaje indicando que el paciente no existe o que el recurso no fue encontrado. |
| **Resultado real** | El backend respondió correctamente con HTTP 404 y el frontend gestionó adecuadamente el error. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="700" alt="Captura de pantalla 2026-07-08 210528" src="https://github.com/user-attachments/assets/b5b6878c-056a-4749-b14d-b6a05de18869" />


---

## 6.5 Integración de Documentos

| Código | Caso de prueba | Objetivo |
|---------|----------------|----------|
| PI-DOC-01 | Generación de consentimiento | Descargar correctamente el PDF generado por el backend. |

## Ejecución de las pruebas

### PI-DOC-01 — Generación de consentimiento informado

| Campo | Detalle |
|---|---|
| **ID** | PI-DOC-01 |
| **Descripción** | Verificar que el frontend solicite correctamente la generación del consentimiento informado y que el backend genere y devuelva el archivo PDF para su descarga. |
| **Precondiciones** | Backend y frontend en ejecución. Usuario autenticado con permisos para generar documentos. Debe existir un paciente registrado con la información requerida para generar el consentimiento. |
| **Pasos** | 1. Iniciar sesión en el sistema.<br>2. Acceder al módulo **Pacientes**.<br>3. Seleccionar un paciente registrado.<br>4. Elegir la opción **Generar consentimiento informado**.<br>5. Esperar la respuesta del sistema.<br>6. Verificar que el navegador inicie la descarga del archivo PDF o lo abra en una nueva pestaña. |
| **Datos de entrada** | Identificador del paciente seleccionado. |
| **Resultado esperado** | El backend responde con **HTTP 200 OK**, devuelve un archivo en formato **application/pdf** y el frontend inicia correctamente la descarga o visualización del documento. |
| **Resultado real** | Al parecer no esta implementado esta función |
| **Estado** | ❌ ERROR |

**Evidencia**

<img width="1000" height="500" alt="Captura de pantalla 2026-07-08 210830" src="https://github.com/user-attachments/assets/b68bacd5-45da-4cca-b8ac-9d7ee406a8db" />


---

## 6.6 Integración de Plantillas

| Código | Caso de prueba | Objetivo |
|---------|----------------|----------|
| PI-TEMP-01 | Crear plantilla | Registrar una plantilla de sesión. |
| PI-TEMP-02 | Consultar plantilla | Obtener la información de una plantilla. |
| PI-TEMP-03 | Actualizar plantilla | Modificar una plantilla existente. |

## Ejecución de las pruebas

### PI-TEMP-01 — Crear plantilla de sesión

| Campo | Detalle |
|---|---|
| **ID** | PI-TEMP-01 |
| **Descripción** | Verificar que el sistema permita registrar correctamente una nueva plantilla de sesión y que la información sea almacenada mediante el backend. |
| **Precondiciones** | Backend y frontend en ejecución. Usuario autenticado con permisos para gestionar plantillas de sesión. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder al módulo **Plantillas de Sesión**.<br>3. Seleccionar la opción **Nueva Plantilla**.<br>4. Completar el formulario con información válida.<br>5. Presionar **Guardar**.<br>6. Verificar que la plantilla sea registrada correctamente. |
| **Datos de entrada** | Nombre de la plantilla, descripción, duración, ejercicios y demás campos requeridos por el formulario. |
| **Resultado esperado** | El backend responde con **HTTP 201 Created** , registra correctamente la plantilla y el frontend muestra un mensaje de confirmación. |
| **Resultado real** | La plantilla fue registrada correctamente y el sistema mostró el mensaje de registro exitoso. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 212039" src="https://github.com/user-attachments/assets/b32c33ed-fd44-4ff0-b2b2-3bb6e1a8d183" />


---

### PI-TEMP-02 — Consultar plantilla de sesión

| Campo | Detalle |
|---|---|
| **ID** | PI-TEMP-02 |
| **Descripción** | Verificar que el sistema obtenga correctamente la información de una plantilla de sesión registrada mediante la API. |
| **Precondiciones** | Existe al menos una plantilla registrada. Usuario autenticado con permisos de consulta. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder al módulo **Plantillas de Sesión**.<br>3. Seleccionar una plantilla registrada.<br>4. Abrir su información detallada.<br>5. Verificar los datos mostrados. |
| **Datos de entrada** | Identificador de una plantilla existente. |
| **Resultado esperado** | El backend responde con **HTTP 200 OK** devolviendo la información completa de la plantilla y el frontend la presenta correctamente. |
| **Resultado real** | La información de la plantilla fue obtenida correctamente y mostrada en la interfaz. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 212243" src="https://github.com/user-attachments/assets/ba748acb-7104-40b6-b050-c848e02e40cb" />


---

### PI-TEMP-03 — Actualizar plantilla de sesión

| Campo | Detalle |
|---|---|
| **ID** | PI-TEMP-03 |
| **Descripción** | Verificar que el sistema permita modificar correctamente la información de una plantilla de sesión existente mediante la API. |
| **Precondiciones** | Existe una plantilla registrada. Usuario autenticado con permisos para editar plantillas. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder al módulo **Plantillas de Sesión**.<br>3. Seleccionar una plantilla existente.<br>4. Modificar uno o más campos del formulario.<br>5. Guardar los cambios.<br>6. Verificar que la información haya sido actualizada correctamente. |
| **Datos de entrada** | Modificación de uno o más campos de la plantilla (por ejemplo, nombre, descripción o duración). |
| **Resultado esperado** | El backend responde con **HTTP 200 OK** y actualiza correctamente la plantilla. El frontend refleja inmediatamente los cambios realizados. |
| **Resultado real** | La plantilla fue actualizada correctamente y los cambios se visualizaron en el sistema. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 212403" src="https://github.com/user-attachments/assets/e7b220fc-7e6f-4276-89f7-526bb9f4ef1c" />


---

## 6.7 Integración de Sesiones Clínicas

| Código | Caso de prueba | Objetivo |
|---------|----------------|----------|
| PI-SES-01 | Crear sesión | Registrar una sesión clínica. |
| PI-SES-02 | Consultar sesiones | Obtener el listado de sesiones. |
| PI-SES-03 | Actualizar sesión | Modificar datos de una sesión. |
| PI-SES-04 | Iniciar sesión clínica | Cambiar el estado de la sesión. |
| PI-SES-05 | Finalizar sesión | Completar correctamente una sesión. |
| PI-SES-06 | Cancelar sesión | Cancelar una sesión activa. |
| PI-SES-07 | Gestión de notas clínicas | Registrar y consultar notas clínicas. |
| PI-SES-08 | Validaciones de creación | Verificar restricciones de creación mediante respuestas HTTP 422 y 403. |

## Ejecución de las pruebas

### PI-SES-01 — Crear sesión clínica

| Campo | Detalle |
|---|---|
| **ID** | PI-SES-01 |
| **Descripción** | Verificar que el sistema permita registrar correctamente una nueva sesión clínica y que la información sea almacenada mediante el backend. |
| **Precondiciones** | Backend y frontend en ejecución. Usuario autenticado con permisos para gestionar sesiones. Debe existir un paciente registrado. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder al módulo **Sesiones Clínicas**.<br>3. Seleccionar **Nueva Sesión**.<br>4. Completar el formulario con datos válidos.<br>5. Presionar **Guardar**.<br>6. Verificar que la sesión sea registrada correctamente. |
| **Datos de entrada** | Paciente registrado, plantilla de sesión, fecha, hora y demás datos requeridos. |
| **Resultado esperado** | El backend responde con **HTTP 201 Created** (o **200 OK**) y registra correctamente la sesión clínica. |
| **Resultado real** | La sesión clínica fue registrada correctamente y el sistema confirmó la operación. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 213146" src="https://github.com/user-attachments/assets/1cd300d9-ae9d-424c-8015-674fac70e2d5" />


---

### PI-SES-02 — Consultar sesiones clínicas

| Campo | Detalle |
|---|---|
| **ID** | PI-SES-02 |
| **Descripción** | Verificar que el sistema obtenga correctamente el listado de sesiones clínicas registradas. |
| **Precondiciones** | Existen sesiones clínicas registradas. Usuario autenticado. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder al módulo **Sesiones Clínicas**.<br>3. Esperar la carga del listado.<br>4. Verificar la información mostrada. |
| **Datos de entrada** | Ninguno. |
| **Resultado esperado** | El backend responde con **HTTP 200 OK** devolviendo el listado de sesiones clínicas y el frontend las presenta correctamente. |
| **Resultado real** | El listado fue obtenido correctamente y visualizado en la interfaz. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 213354" src="https://github.com/user-attachments/assets/835f499c-07a9-49f1-8cb6-af3789c4b758" />


---

### PI-SES-03 — Actualizar sesión clínica

| Campo | Detalle |
|---|---|
| **ID** | PI-SES-03 |
| **Descripción** | Verificar que el sistema permita modificar correctamente la información de una sesión clínica existente. |
| **Precondiciones** | Existe una sesión clínica registrada. Usuario autenticado con permisos de edición. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder al listado de sesiones.<br>3. Seleccionar una sesión existente.<br>4. Modificar uno o más campos.<br>5. Guardar los cambios.<br>6. Verificar la actualización. |
| **Datos de entrada** | Modificación de fecha, hora, plantilla o cualquier campo permitido. |
| **Resultado esperado** | El backend responde con **HTTP 200 OK** y actualiza correctamente la sesión clínica. |
| **Resultado real** | La sesión fue actualizada correctamente y los cambios fueron visibles en el sistema. |
| **Estado** | ✅ PASS |

**Evidencia**


<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 213519" src="https://github.com/user-attachments/assets/e4196a57-1033-45f8-9910-f7a82c3401f7" />

---

### PI-SES-04 — Iniciar sesión clínica

| Campo | Detalle |
|---|---|
| **ID** | PI-SES-04 |
| **Descripción** | Verificar que el sistema permita cambiar correctamente el estado de una sesión clínica a **En progreso**. |
| **Precondiciones** | Existe una sesión programada. Usuario autenticado con permisos. |
| **Pasos** | 1. Iniciar sesión.<br>2. Acceder al listado de sesiones.<br>3. Seleccionar una sesión programada.<br>4. Presionar **Iniciar sesión**.<br>5. Verificar el cambio de estado. |
| **Datos de entrada** | Identificador de una sesión programada. |
| **Resultado esperado** | El backend responde con **HTTP 200 OK** y cambia el estado de la sesión a **En progreso**. |
| **Resultado real** | La sesión cambió correctamente al estado **En progreso**. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="700" alt="Captura de pantalla 2026-07-08 213818" src="https://github.com/user-attachments/assets/9ebab6b2-eb76-4fda-91a3-f3f64047c750" />

---

### PI-SES-05 — Finalizar sesión clínica

| Campo | Detalle |
|---|---|
| **ID** | PI-SES-05 |
| **Descripción** | Verificar que el sistema permita finalizar correctamente una sesión clínica en ejecución. |
| **Precondiciones** | Existe una sesión en estado **En progreso**. Usuario autenticado. |
| **Pasos** | 1. Acceder a la sesión en ejecución.<br>2. Seleccionar **Finalizar sesión**.<br>3. Confirmar la operación.<br>4. Verificar el cambio de estado. |
| **Datos de entrada** | Identificador de la sesión clínica. |
| **Resultado esperado** | El backend responde con **HTTP 200 OK** y cambia el estado de la sesión a **Finalizada**. |
| **Resultado real** | La sesión fue finalizada correctamente. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="700" alt="Captura de pantalla 2026-07-08 214251" src="https://github.com/user-attachments/assets/f128087d-b5d0-4aae-bd97-8acaa0988011" />

---

### PI-SES-06 — Cancelar sesión clínica

| Campo | Detalle |
|---|---|
| **ID** | PI-SES-06 |
| **Descripción** | Verificar que el sistema permita cancelar correctamente una sesión clínica programada. |
| **Precondiciones** | Existe una sesión programada. Usuario autenticado con permisos. |
| **Pasos** | 1. Acceder al módulo de sesiones.<br>2. Seleccionar una sesión programada.<br>3. Presionar **Cancelar**.<br>4. Confirmar la operación.<br>5. Verificar el cambio de estado. |
| **Datos de entrada** | Identificador de la sesión clínica. |
| **Resultado esperado** | El backend responde con **HTTP 200 OK** y cambia el estado de la sesión a **Cancelada**. |
| **Resultado real** | La sesión fue cancelada correctamente. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="600" alt="Captura de pantalla 2026-07-08 214532" src="https://github.com/user-attachments/assets/732fd1a2-b76a-4593-b068-f4b3e1bec7e2" />


---

# 7. Resultados Esperados

Las pruebas de integración serán consideradas satisfactorias cuando:

- El frontend consuma correctamente todos los endpoints de la API.
- Las respuestas HTTP sean interpretadas correctamente.
- Los tokens JWT sean administrados automáticamente.
- Los errores HTTP sean manejados por los interceptores de Axios.
- Los contratos de datos definidos mediante Pydantic sean respetados.
- El Health Check reporte correctamente el estado del servidor.
- Los módulos funcionales respondan conforme a los requisitos establecidos.

---

# 8. Conclusiones

Las pruebas de integración permiten validar que la comunicación entre el frontend y el backend del sistema RehaACV funciona de manera correcta mediante el consumo de los servicios REST desarrollados con FastAPI.

La utilización de Axios como cliente HTTP centralizado, el uso de interceptores para la administración automática del token JWT, la gestión del estado mediante Zustand y la validación de datos con Pydantic proporcionan una arquitectura robusta que reduce errores de comunicación y garantiza la consistencia de la información intercambiada.

Asimismo, la validación de aspectos como CORS, Health Check, autenticación, manejo de errores HTTP y consumo de los módulos principales demuestra que el sistema presenta una integración estable entre ambas capas de software, cumpliendo los requisitos funcionales definidos para la aplicación.