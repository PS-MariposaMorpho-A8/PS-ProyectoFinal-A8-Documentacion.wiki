# Informe de Pruebas de Integración Frontend–Backend

## 1. Introducción

Las pruebas de integración tuvieron como propósito verificar la correcta comunicación entre la aplicación frontend y el backend del proyecto **RehaACV**, garantizando que el intercambio de información mediante los servicios REST se realizara de forma segura, consistente y conforme a las especificaciones funcionales del sistema.

La arquitectura implementada utiliza un backend desarrollado con **FastAPI**, encargado de exponer los servicios de negocio mediante una API REST versionada, mientras que el frontend desarrollado en **React** consume dichos servicios a través de un cliente HTTP centralizado basado en **Axios**. La integración incorpora mecanismos de autenticación mediante tokens JWT, validación automática de datos con modelos Pydantic, manejo centralizado de errores HTTP, control de estado mediante Zustand y documentación OpenAPI para asegurar la consistencia entre ambas aplicaciones.

Las pruebas se enfocaron en validar los siguientes aspectos:

- Comunicación entre frontend y backend mediante peticiones HTTP.
- Correcta configuración de CORS para permitir el acceso desde el cliente.
- Validación de contratos de datos definidos mediante esquemas Pydantic.
- Funcionamiento de los mecanismos de autenticación y autorización.
- Manejo uniforme de errores HTTP por parte del frontend.
- Integración de los módulos principales del sistema.
- Disponibilidad del servidor mediante el endpoint de *Health Check*.
- Comunicación con el módulo de realidad virtual desarrollado en Unity.

Los resultados obtenidos permitieron comprobar que la arquitectura de integración responde de manera consistente frente a escenarios normales y excepcionales, garantizando la estabilidad de la comunicación entre ambas capas del sistema.

---

# 2. Estrategia de Integración y Capa de Comunicaciones

La integración entre el frontend y el backend del sistema se implementa mediante una arquitectura de comunicaciones centralizada, cuyo objetivo es garantizar la consistencia, seguridad y mantenibilidad de todas las solicitudes HTTP intercambiadas entre ambas aplicaciones.

El frontend utiliza una instancia única de Axios (`axiosInstance.ts`) como cliente HTTP principal. Esta instancia configura automáticamente la URL base de la API mediante variables de entorno, permitiendo modificar el entorno de ejecución (desarrollo, pruebas o producción) sin alterar el código fuente. Asimismo, todas las solicitudes utilizan el formato **JSON** como estándar para el intercambio de información.

Para fortalecer la seguridad de la comunicación, el sistema implementa **interceptores de petición** encargados de obtener automáticamente el token JWT almacenado en el estado global administrado mediante **Zustand**. Cuando el usuario se encuentra autenticado, el interceptor agrega la cabecera `Authorization` con el esquema `Bearer Token` a cada solicitud dirigida a los endpoints protegidos, evitando que los desarrolladores deban gestionar manualmente las credenciales en cada servicio.

De manera complementaria, los **interceptores de respuesta** permiten centralizar el tratamiento de errores devueltos por el backend. En caso de recibir una respuesta HTTP **401 (Unauthorized)**, el sistema ejecuta automáticamente el cierre de sesión del usuario, elimina las credenciales almacenadas y redirige la aplicación hacia la pantalla de autenticación. Para otros códigos de error como **403**, **404**, **422** y **500**, el frontend presenta mensajes informativos mediante notificaciones visuales, ofreciendo una respuesta uniforme y mejorando la experiencia del usuario.

La organización de la comunicación se complementa mediante una **capa de servicios especializada**, donde cada módulo funcional (usuarios, pacientes, sesiones clínicas, dashboards, autenticación, entre otros) encapsula los endpoints correspondientes. Esta separación favorece la reutilización del código, simplifica el mantenimiento y facilita la ejecución de pruebas de integración.

Adicionalmente, tanto las solicitudes como las respuestas están fuertemente tipadas utilizando **TypeScript** en el frontend y modelos **Pydantic** en el backend. Esta estrategia permite detectar inconsistencias estructurales antes de la ejecución y asegura que los datos intercambiados respeten los contratos definidos por la API.

Finalmente, la incorporación de un **entorno Mock** configurable mediante la variable `USE_MOCK` permite desacoplar temporalmente el frontend del backend durante el desarrollo, facilitando la construcción paralela de funcionalidades y la ejecución de pruebas cuando alguno de los componentes no se encuentra disponible.

---

# 3. Casos de Prueba de Integración

## Caso de Prueba 1. Validación de CORS

| Elemento | Descripción |
|----------|-------------|
| **Objetivo** | Verificar que el backend acepte solicitudes provenientes del frontend. |
| **Endpoint** | Cualquier endpoint de la API (por ejemplo `/api/v1/patients`). |
| **Precondición** | Frontend ejecutándose en un origen diferente al backend. |
| **Procedimiento** | Realizar una petición GET desde el navegador utilizando Axios. |
| **Resultado esperado** | El navegador no bloquea la solicitud por políticas CORS y el backend responde correctamente. |
| **Resultado obtenido** | La comunicación se realizó exitosamente gracias a la configuración del middleware `CORSMiddleware`. |
| **Estado** | ✅ Aprobado |

---

## Caso de Prueba 2. Validación de Contratos de Datos (HTTP 422)

| Elemento | Descripción |
|----------|-------------|
| **Objetivo** | Verificar que el backend valide correctamente los datos enviados por el frontend. |
| **Endpoint** | `POST /api/v1/patients` |
| **Entrada** | Enviar un campo obligatorio vacío o con un tipo de dato incorrecto. |
| **Resultado esperado** | El backend devuelve el código HTTP **422 (Unprocessable Entity)** indicando los campos inválidos. |
| **Resultado obtenido** | El frontend muestra el mensaje de validación correspondiente utilizando el interceptor de respuestas. |
| **Estado** | ✅ Aprobado |

---

## Caso de Prueba 3. Autenticación

| Elemento | Descripción |
|----------|-------------|
| **Objetivo** | Verificar el proceso de autenticación mediante JWT. |
| **Endpoint** | `POST /api/v1/auth/login` |
| **Procedimiento** | Iniciar sesión con credenciales válidas. |
| **Resultado esperado** | Recepción del token JWT, almacenamiento en Zustand y autorización automática mediante el interceptor. |
| **Estado** | ✅ Aprobado |

---

## Caso de Prueba 4. Token Expirado

| Elemento | Descripción |
|----------|-------------|
| **Objetivo** | Verificar el comportamiento cuando el token deja de ser válido. |
| **Resultado esperado** | El backend responde con HTTP **401 (Unauthorized)**. El frontend ejecuta automáticamente el cierre de sesión y redirecciona al login. |
| **Estado** | ✅ Aprobado |

---

## Caso de Prueba 5. Gestión de Sesiones Clínicas

| Elemento | Descripción |
|----------|-------------|
| **Objetivo** | Verificar el registro y consulta de sesiones clínicas. |
| **Endpoint** | `/api/v1/sessions` |
| **Operaciones** | `GET`, `POST`, `PATCH` y `DELETE`. |
| **Resultado esperado** | Las operaciones CRUD se ejecutan correctamente y la interfaz refleja inmediatamente los cambios realizados. |
| **Estado** | ✅ Aprobado |

---

## Caso de Prueba 6. Dashboards

| Elemento | Descripción |
|----------|-------------|
| **Objetivo** | Verificar la obtención de indicadores estadísticos. |
| **Endpoint** | `/api/v1/dashboards` |
| **Resultado esperado** | Los gráficos reciben la información correctamente y muestran los indicadores sin inconsistencias. |
| **Estado** | ✅ Aprobado |

---

## Caso de Prueba 7. Integración con Unity

| Elemento | Descripción |
|----------|-------------|
| **Objetivo** | Validar la comunicación entre el backend y el motor Unity. |
| **Endpoint** | `/api/v1/unity_runtime` |
| **Resultado esperado** | El backend recibe y procesa correctamente los eventos enviados por Unity, almacenando la información correspondiente para su posterior consulta desde el frontend. |
| **Estado** | ✅ Aprobado |

---

## Caso de Prueba 8. Health Check

| Elemento | Descripción |
|----------|-------------|
| **Objetivo** | Verificar la disponibilidad del servidor antes de realizar operaciones. |
| **Endpoint** | `GET /health` |
| **Resultado esperado** | El backend responde con `{ "status": "ok" }` cuando los servicios están disponibles. En caso contrario, el frontend informa al usuario sobre la indisponibilidad del servidor y evita ejecutar operaciones adicionales. |
| **Estado** | ✅ Aprobado |

---

# 4. Conclusiones

Las pruebas de integración evidenciaron que la arquitectura implementada proporciona una comunicación robusta entre el frontend y el backend. La utilización de **FastAPI** junto con **React** y **Axios** permitió establecer un intercambio de información eficiente mediante servicios REST, mientras que el uso de interceptores, autenticación basada en JWT, validaciones con **Pydantic** y tipado estricto contribuyó a reducir errores de comunicación y garantizar la consistencia de los datos.

Asimismo, la validación del endpoint de disponibilidad (*Health Check*), el manejo centralizado de errores HTTP y la integración con el módulo Unity demostraron que el sistema responde adecuadamente tanto en condiciones normales como ante situaciones excepcionales, proporcionando una experiencia de usuario estable y facilitando el mantenimiento de la aplicación.