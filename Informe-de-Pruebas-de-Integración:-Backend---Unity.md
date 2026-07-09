# Pruebas de Integración Unity – Backend

## Objetivo

El objetivo de las pruebas de integración fue validar el correcto funcionamiento de la comunicación entre la aplicación desarrollada en Unity y el backend implementado con FastAPI, verificando que los distintos componentes del sistema interactúen correctamente durante el proceso de rehabilitación.

Estas pruebas permiten comprobar que las solicitudes realizadas desde Unity son procesadas adecuadamente por la API, ejecutan la lógica de negocio correspondiente, realizan operaciones sobre la base de datos y devuelven respuestas consistentes para la aplicación cliente.

---

# Arquitectura evaluada

Durante las pruebas se validó el siguiente flujo de integración:

![alt](https://github.com/PS-MariposaMorpho-A8/PS-ProyectoFinal-A8-Documentacion/blob/e00f92afc08f8e69cfa08062ba6174835d3c37ed/images/Arquitectura_Integraci%C3%B3n%20_Unity_Backend.png)

Cada prueba verifica la interacción entre los distintos niveles de la arquitectura, garantizando que la información fluya correctamente desde el cliente Unity hasta la base de datos y viceversa.

---

# Casos de prueba implementados

Se implementó una batería de nueve pruebas de integración enfocadas exclusivamente en la comunicación entre Unity y el backend.

| ID | Descripción | Precondiciones | Pasos | Datos de entrada | Resultado esperado | Resultado real | Estado |
|----|-------------|----------------|--------|------------------|--------------------|----------------|--------|
| **PI-BACK-35** | Verificar el lanzamiento del Runtime de Unity desde el backend. | Existencia de un paciente, una plantilla terapéutica y una sesión en estado **in_progress**. | 1. Crear la sesión.<br>2. Configurar el Runtime en modo de prueba.<br>3. Consumir `/sessions/{id}/unity/launch`.<br>4. Verificar la respuesta del servicio. | ID de la sesión terapéutica. | El Runtime de Unity inicia correctamente y la sesión permanece en ejecución. | El Runtime fue iniciado correctamente y el backend devolvió el estado esperado de la sesión. | ✅ PASS |
| **PI-BACK-36** | Verificar la detección del cierre del Runtime de Unity. | Existencia de una sesión en ejecución. | 1. Simular la finalización del Runtime.<br>2. Consumir `/sessions/{id}/unity/status`.<br>3. Verificar el estado retornado. | ID de la sesión. | La sesión cambia automáticamente al estado **completed**. | El Runtime fue detectado como finalizado y la sesión se completó correctamente. | ✅ PASS |
| **PI-BACK-37** | Verificar la obtención de la sesión terapéutica activa. | Existencia de una sesión con estado **in_progress**. | 1. Crear una sesión activa.<br>2. Consumir `/sessions/running`.<br>3. Validar los datos recibidos. | Ninguno. | Unity recibe toda la configuración de la sesión activa. | El backend devolvió correctamente la configuración completa de la sesión terapéutica. | ✅ PASS |
| **PI-BACK-38** | Verificar la consulta de registros Kinect asociados a una sesión. | Existencia de registros Kinect almacenados. | 1. Registrar datos Kinect.<br>2. Consumir `/sessions/{id}/kinect-records`.<br>3. Validar la respuesta. | ID de la sesión. | Los registros Kinect son recuperados correctamente desde la base de datos. | Los registros fueron recuperados correctamente y enviados al cliente. | ✅ PASS |
| **PI-BACK-39** | Verificar el registro de una nota clínica. | Existencia de una sesión válida. | 1. Registrar una nota clínica.<br>2. Consumir `/sessions/{id}/clinical-notes`.<br>3. Verificar el almacenamiento. | Contenido de la nota clínica. | La nota clínica queda registrada y asociada a la sesión correspondiente. | La nota clínica fue almacenada correctamente y vinculada a la sesión. | ✅ PASS |
| **PI-BACK-40** | Verificar los endpoints temporales utilizados durante la integración con Unity. | Backend en ejecución. | 1. Obtener un paciente temporal.<br>2. Enviar registros Kinect temporales.<br>3. Verificar la persistencia. | Datos simulados de Kinect. | Los registros temporales son almacenados correctamente. | Los datos temporales fueron insertados correctamente en la base de datos. | ✅ PASS |
| **PI-BACK-41** | Verificar la generación del resumen clínico de una sesión. | Existencia de una sesión con registros y notas clínicas. | 1. Registrar información clínica.<br>2. Consumir `/sessions/{id}/summary`.<br>3. Validar la respuesta. | ID de la sesión. | El resumen contiene la información consolidada de la sesión. | El backend generó correctamente el resumen clínico con notas y registros Kinect. | ✅ PASS |
| **PI-BACK-42** | Verificar la finalización de una sesión terapéutica. | Existencia de una sesión en estado **in_progress**. | 1. Consumir `/sessions/{id}/complete`.<br>2. Validar el cambio de estado.<br>3. Verificar la persistencia. | Fecha de finalización y duración real de la sesión. | La sesión cambia al estado **completed** y registra la duración real. | La sesión fue finalizada correctamente y los cambios quedaron almacenados en la base de datos. | ✅ PASS |
| **PI-BACK-43** | Verificar la cancelación de una sesión terapéutica. | Existencia de una sesión en estado **in_progress**. | 1. Consumir `/sessions/{id}/cancel`.<br>2. Verificar el cambio de estado.<br>3. Validar la persistencia. | ID de la sesión. | La sesión cambia al estado **cancelled** y deja de estar en ejecución. | La sesión fue cancelada correctamente y el estado quedó registrado en la base de datos. | ✅ PASS |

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