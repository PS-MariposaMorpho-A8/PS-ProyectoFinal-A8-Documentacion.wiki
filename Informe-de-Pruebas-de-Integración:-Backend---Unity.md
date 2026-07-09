# Pruebas de Integración Unity – Backend

## Objetivo

El objetivo de las pruebas de integración fue validar el correcto funcionamiento de la comunicación entre la aplicación desarrollada en Unity y el backend implementado con FastAPI, verificando que los distintos componentes del sistema interactúen correctamente durante el proceso de rehabilitación.

Estas pruebas permiten comprobar que las solicitudes realizadas desde Unity son procesadas adecuadamente por la API, ejecutan la lógica de negocio correspondiente, realizan operaciones sobre la base de datos y devuelven respuestas consistentes para la aplicación cliente.

---

# Arquitectura evaluada

Durante las pruebas se validó el siguiente flujo de integración:


```text
Unity
   │
   │ HTTP (GET / POST)
   ▼
FastAPI (API REST)
   │
   ▼
Endpoints (app/api/v1)
   │
   ▼
SessionService
   │
   ▼
SQLAlchemy ORM
   │
   ▼
PostgreSQL / SQLite (Pruebas)
   │
   ▼
Respuesta JSON
   │
   ▼
Unity
```

Cada prueba verifica la interacción entre los distintos niveles de la arquitectura, garantizando que la información fluya correctamente desde el cliente Unity hasta la base de datos y viceversa.

---

# Casos de prueba implementados

Se implementó una batería de nueve pruebas de integración enfocadas exclusivamente en la comunicación entre Unity y el backend.

| Código | Caso de prueba | Componentes involucrados | Estado |
|---------|----------------|--------------------------|--------|
| PI-BACK-35 | Lanzamiento del Runtime Unity | Unity Runtime – API – SessionService | ✅ Aprobado |
| PI-BACK-36 | Consulta del estado del Runtime | Unity Runtime – API – Base de Datos | ✅ Aprobado |
| PI-BACK-37 | Obtención de la sesión activa | Unity – API – SessionService – PostgreSQL | ✅ Aprobado |
| PI-BACK-38 | Consulta de registros Kinect | Unity – API – KinectRecord – PostgreSQL | ✅ Aprobado |
| PI-BACK-39 | Registro de notas clínicas | API – ClinicalNote – PostgreSQL | ✅ Aprobado |
| PI-BACK-40 | Endpoints temporales para Unity | Unity Test – API – Base de Datos | ✅ Aprobado |
| PI-BACK-41 | Obtención del resumen de sesión | SessionService – ClinicalNote – KinectRecord | ✅ Aprobado |
| PI-BACK-42 | Finalización de sesión | API – SessionService – Auditoría – Base de Datos | ✅ Aprobado |
| PI-BACK-43 | Cancelación de sesión | API – SessionService – Auditoría – Base de Datos | ✅ Aprobado |

---

# Descripción de las pruebas

## PI-BACK-35 – Lanzamiento del Runtime Unity

**Objetivo**

Verificar que el backend inicie correctamente el proceso de ejecución del entorno Unity.

**Flujo validado**

```text
Unity
   │
POST /unity/launch
   │
API
   │
UnityRuntimeService
   │
Estado de la sesión
```

**Resultado esperado**

- El Runtime inicia correctamente.
- La sesión permanece en ejecución.
- El backend devuelve el identificador del proceso y el estado correspondiente.

---

## PI-BACK-36 – Consulta del estado del Runtime

**Objetivo**

Validar que el backend detecte correctamente cuando Unity finaliza la ejecución.

**Flujo validado**

```text
Unity Runtime
      │
GET /unity/status
      │
UnityRuntimeService
      │
SessionService
      │
Base de Datos
```

**Resultado esperado**

- Se detecta el cierre del Runtime.
- La sesión cambia automáticamente a estado **Completed**.
- La información queda sincronizada en la base de datos.

---

## PI-BACK-37 – Obtención de la sesión activa

**Objetivo**

Verificar que Unity reciba correctamente la configuración de la sesión terapéutica activa.

**Información obtenida**

- Paciente.
- Identificador de sesión.
- Velocidad del juego.
- Cantidad de obstáculos.
- Cantidad de monedas.
- Sensibilidad.
- Duración del juego.

**Resultado esperado**

Unity recibe todos los parámetros necesarios para iniciar la terapia.

---

## PI-BACK-38 – Consulta de registros Kinect

**Objetivo**

Validar la recuperación de los registros generados por Kinect durante una sesión.

**Flujo**

```text
Unity
      │
GET Kinect Records
      │
SessionService
      │
KinectRecord
      │
Base de Datos
```

**Resultado esperado**

Los registros almacenados son recuperados correctamente y enviados a Unity.

---

## PI-BACK-39 – Registro de notas clínicas

**Objetivo**

Comprobar el registro de observaciones clínicas realizadas por el especialista.

**Resultado esperado**

- La nota clínica es almacenada.
- Se registra la auditoría correspondiente.
- La información queda asociada a la sesión.

---

## PI-BACK-40 – Endpoints temporales de Unity

**Objetivo**

Validar los endpoints utilizados durante el proceso de desarrollo e integración entre Unity y el backend.

**Resultado esperado**

- Creación temporal de pacientes.
- Inserción de registros Kinect.
- Persistencia correcta de los datos.

---

## PI-BACK-41 – Resumen de sesión

**Objetivo**

Verificar la generación del resumen clínico de una sesión terapéutica.

**Información obtenida**

- Datos de la sesión.
- Notas clínicas.
- Cantidad de registros Kinect.
- Comparación con sesiones anteriores.

**Resultado esperado**

El resumen contiene toda la información consolidada de la sesión.

---

## PI-BACK-42 – Finalización de sesión

**Objetivo**

Validar el cierre correcto de una sesión terapéutica.

**Resultado esperado**

- Cambio de estado a **Completed**.
- Registro de fecha de finalización.
- Actualización de la duración real.
- Persistencia en la base de datos.

---

## PI-BACK-43 – Cancelación de sesión

**Objetivo**

Verificar la cancelación de una sesión en ejecución.

**Resultado esperado**

- Cambio de estado a **Cancelled**.
- Finalización de la sesión.
- Registro en auditoría.
- Persistencia de los cambios en la base de datos.

---

# Resultados obtenidos

La ejecución de la suite de pruebas produjo el siguiente resultado:

![alt](https://github.com/PS-MariposaMorpho-A8/PS-ProyectoFinal-A8-Documentacion/blob/dba71922886cba4fe65a65cd2c48da19c0a785b8/images/Pruebas_Integracion_Unity_Backend.png)

```text
=================================================
9 passed, 9 warnings in 2.63s
=================================================
```

Todas las pruebas fueron ejecutadas satisfactoriamente, obteniendo un porcentaje de éxito del **100%**.

---

# Análisis de resultados

Las pruebas de integración permitieron verificar que la comunicación entre Unity y el backend funciona correctamente durante todo el flujo terapéutico.

Se comprobó la correcta interacción entre los siguientes componentes:

- Cliente Unity.
- API REST desarrollada en FastAPI.
- Servicios de negocio.
- Modelos ORM implementados con SQLAlchemy.
- Base de datos PostgreSQL (SQLite durante las pruebas automatizadas).

Asimismo, se validó el intercambio de información clínica, la gestión de sesiones terapéuticas, el almacenamiento de resultados obtenidos mediante Kinect y la generación de la información requerida por la aplicación cliente.

---

# Conclusiones

La suite de pruebas de integración desarrollada permitió validar exitosamente los principales procesos de comunicación entre Unity y el backend del sistema de rehabilitación.

Los nueve casos de prueba implementados verifican el correcto funcionamiento de los procesos críticos del sistema, incluyendo la gestión de sesiones, el intercambio de información clínica, la persistencia de datos y la comunicación con el entorno Unity.

Los resultados obtenidos demuestran que la arquitectura implementada presenta un adecuado nivel de integración entre sus componentes, garantizando la consistencia de la información y el correcto funcionamiento de la plataforma de rehabilitación.