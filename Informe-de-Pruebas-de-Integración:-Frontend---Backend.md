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
| **Datos de entrada** | URL Frontend: `http://localhost:5173`<br>Backend: `http://localhost:8000/api/v1` |
| **Resultado esperado** | La petición HTTP es aceptada por el navegador sin errores relacionados con CORS y el backend responde correctamente. |
| **Resultado real** | La solicitud fue procesada correctamente sin bloqueos por políticas CORS y se obtuvo una respuesta HTTP satisfactoria. |
| **Estado** | ✅ PASS |

**Evidencia**

<img width="1000" height="500" alt="Captura de pantalla 2026-07-08 134613" src="https://github.com/user-attachments/assets/74801ec9-9494-42c3-ab6d-06c507827cbe" />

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
| **Precondiciones** | Frontend configurado con la variable `API_URL`. |
| **Pasos** | 1. Abrir la aplicación.<br>2. Abrir las herramientas del desarrollador.<br>3. Acceder a la pestaña **Network**.<br>4. Ejecutar una operación que consuma la API.<br>5. Verificar la URL utilizada. |
| **Datos de entrada** | Ninguno. |
| **Resultado esperado** | Todas las solicitudes utilizan la URL base configurada (`API_URL`). |
| **Resultado real** | Todas las peticiones utilizaron correctamente la URL configurada en el cliente HTTP. |
| **Estado** | ✅ PASS |

**Evidencia**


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

---

## 6.3 Integración Dashboard

| Código | Caso de prueba | Objetivo |
|---------|----------------|----------|
| PI-DASH-01 | Dashboard de administrador | Consultar estadísticas generales. |
| PI-DASH-02 | Dashboard de especialista | Consultar estadísticas del especialista. |
| PI-DASH-03 | Restricción por permisos | Verificar respuesta HTTP 403 para usuarios sin autorización. |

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

---

## 6.5 Integración de Documentos

| Código | Caso de prueba | Objetivo |
|---------|----------------|----------|
| PI-DOC-01 | Generación de consentimiento | Descargar correctamente el PDF generado por el backend. |

---

## 6.6 Integración de Plantillas

| Código | Caso de prueba | Objetivo |
|---------|----------------|----------|
| PI-TEMP-01 | Crear plantilla | Registrar una plantilla de sesión. |
| PI-TEMP-02 | Consultar plantilla | Obtener la información de una plantilla. |
| PI-TEMP-03 | Actualizar plantilla | Modificar una plantilla existente. |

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

---

## 6.8 Manejo de Errores HTTP

| Código | Caso de prueba | Objetivo |
|---------|----------------|----------|
| PI-ERR-01 | Error HTTP 401 | Verificar cierre automático de sesión. |
| PI-ERR-02 | Error HTTP 403 | Mostrar mensaje de permisos insuficientes. |
| PI-ERR-03 | Error HTTP 404 | Mostrar mensaje de recurso inexistente. |
| PI-ERR-04 | Error HTTP 422 | Mostrar errores de validación provenientes de Pydantic. |
| PI-ERR-05 | Error HTTP 500 | Mostrar mensaje de error interno del servidor. |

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