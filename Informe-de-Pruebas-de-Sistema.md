## 11. Lanzamiento de Sesión

### TC-LS-FUNC-01 — Crear una sesión programada (scheduled)

| Campo | Detalle |
|---|---|
| **ID** | TC-LS-FUNC-01 |
| **Descripción** | Verificar que el especialista puede crear una sesión programada con paciente y parámetros válidos, y que queda en estado `scheduled`. |
| **Precondiciones** | Existe al menos un paciente activo. El formulario de configuración de sesión está accesible. |
| **Pasos** | 1. Navegar a `/specialist/sessions/config`. 2. Seleccionar un paciente activo. 3. Configurar los parámetros con los sliders. 4. Ingresar fecha y hora en el campo `scheduled_at`. 5. Presionar el botón de guardar/crear sesión. 6. Navegar a la lista de sesiones. |
| **Datos de entrada** | Paciente: paciente activo registrado · Velocidad: `1.5` · Rocas: `15` · Monedas: `30` · Duración: `180s` · Sensibilidad: `5` · Kinect: activado · Fecha programada: fecha futura válida |
| **Resultado esperado** | La sesión aparece en la lista con estado `scheduled`. Los botones disponibles son "Editar", "Lanzar sesión" y "Cancelar". |
| **Resultado real** | Se creó Correctamente la sesión. La sesión aparece en la lista con estado scheduled. Los botones disponibles son "Editar", "Lanzar sesión" y "Cancelar". |
| **Estado** | PASS |

**Evidencia:**
<img width="1670" height="131" alt="image" src="https://github.com/user-attachments/assets/251d3e9c-acf2-4a09-8bee-bdd5cc2e302e" />

---

### TC-LS-FUNC-02 — Lanzar sesión: pre-chequeo de seguridad

| Campo | Detalle |
|---|---|
| **ID** | TC-LS-FUNC-02 |
| **Descripción** | Verificar que al iniciar el lanzamiento de una sesión el sistema muestra la pantalla de pre-sesión con el checklist de seguridad del paciente. |
| **Precondiciones** | Existe una sesión en estado `scheduled`. El dispositivo Kinect está conectado. |
| **Pasos** | 1. En la lista de sesiones, presionar "Lanzar sesión" sobre una sesión programada. 2. Observar la pantalla que aparece. |
| **Datos de entrada** | Sesión en estado `scheduled`. |
| **Resultado esperado** | Se muestra la fase `pre` con el resumen del paciente, los parámetros configurados, el estado de conexión del Kinect y un checklist de seguridad antes de iniciar. |
| **Resultado real** | Se muestra el chequeo de seguridad de manera correcta antes de iniciar con la sesión. |
| **Estado** | PASS |

**Evidencia:**
<img width="1680" height="858" alt="image" src="https://github.com/user-attachments/assets/a2c6d8a4-febb-4e17-95a7-2b0e98a9c634" />

---

### TC-LS-FUNC-03 — Iniciar sesión con Kinect y lanzar Unity

| Campo | Detalle |
|---|---|
| **ID** | TC-LS-FUNC-03 |
| **Descripción** | Verificar que al confirmar el inicio de sesión el sistema lanza Unity automáticamente y la sesión pasa a estado `in_progress`. |
| **Precondiciones** | El especialista está en la pantalla de pre-sesión. El Kinect está conectado. |
| **Pasos** | 1. Completar el checklist de seguridad. 2. Presionar el botón "Lanzar sesión". 3. Observar si Unity se abre automáticamente. 4. Verificar que el temporizador inicia. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El ejecutable Unity se lanza automáticamente. El sistema entra en fase `run` mostrando el temporizador en tiempo real. La sesión queda en estado `in_progress`. |
| **Resultado real** | El ejecutable Unity se lanza automáticamente. El sistema entra en fase run mostrando el temporizador en tiempo real. La sesión queda en estado in_progress. El resultado de la prueba fue exitoso. |
| **Estado** | PASS |

**Evidencia:**
<img width="1693" height="879" alt="image" src="https://github.com/user-attachments/assets/daf12125-b12b-4f1b-994e-1e557d39f8a9" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3ab412b6-bc49-447f-89e5-92b964f8db5c" />

---

### TC-LS-FUNC-04 — Pausar una sesión en curso

| Campo | Detalle |
|---|---|
| **ID** | TC-LS-FUNC-04 |
| **Descripción** | Verificar que el especialista puede pausar una sesión activa y el temporizador se detiene. |
| **Precondiciones** | Existe una sesión en estado `in_progress` con el temporizador corriendo. |
| **Pasos** | 1. Con la sesión activa en fase `run`, presionar el botón "Pausar". 2. Observar el temporizador. 3. Verificar el estado de los controles. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El temporizador se detiene. El estado interno pasa a `in_progress` con `is_run: false`. Aparece el botón "Reanudar". |
| **Resultado real** | El temporizador se detiene y se muestran botones de Regresar, Reintentar y Reanudar. |
| **Estado** | PASS |

**Evidencia:**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8f34431f-00b9-4bd1-a418-bb5d25cd1335" />

---

### TC-LS-FUNC-05 — Reanudar una sesión pausada

| Campo | Detalle |
|---|---|
| **ID** | TC-LS-FUNC-05 |
| **Descripción** | Verificar que el especialista puede reanudar una sesión pausada y el temporizador continúa. |
| **Precondiciones** | Existe una sesión pausada (`in_progress`, `is_run: false`). |
| **Pasos** | 1. Con la sesión pausada, presionar el botón "Reanudar". 2. Observar el temporizador. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El temporizador retoma el conteo desde donde se pausó. El estado vuelve a `in_progress` activo. |
| **Resultado real** |SOLO FUNCIONA CON EL ESC EL BOTON PLAY |
| **Estado** | FAIL |

**Evidencia:**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2bdb4af3-c042-4226-9787-e3f6d3831988" />

---

### TC-LS-FUNC-06 — Completar una sesión con confirmación

| Campo | Detalle |
|---|---|
| **ID** | TC-LS-FUNC-06 |
| **Descripción** | Verificar que al finalizar la sesión el sistema solicita confirmación y registra la duración real. |
| **Precondiciones** | Existe una sesión en estado `in_progress`. |
| **Pasos** | 1. Con la sesión en curso, presionar el botón "Finalizar". 2. Verificar que aparece un modal de confirmación. 3. Confirmar la finalización. 4. Observar la redirección. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El sistema muestra modal de confirmación antes de finalizar. Tras confirmar, la sesión pasa a `completed` y redirige automáticamente a la vista de resultados. |
| **Resultado real** | El sistema muestra modal de confirmación antes de finalizar. Tras confirmar, la sesión pasa a `completed` y redirige automáticamente a la vista de resultados.  |
| **Estado** | PASS |

**Evidencia:**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d0bebcdd-feea-4600-a4cc-e01049c59fd6" />

<img width="1920" height="899" alt="image" src="https://github.com/user-attachments/assets/e683ec8f-0373-4f6f-a79b-100eac392586" />

---

### TC-LS-FUNC-07 — Cancelar una sesión programada

| Campo | Detalle |
|---|---|
| **ID** | TC-LS-FUNC-07 |
| **Descripción** | Verificar que el especialista puede cancelar una sesión `scheduled` con diálogo de confirmación. |
| **Precondiciones** | Existe una sesión en estado `scheduled`. |
| **Pasos** | 1. En la lista de sesiones, presionar "Cancelar" sobre una sesión programada. 2. Verificar que aparece el diálogo de confirmación con el nombre del paciente. 3. Confirmar. |
| **Datos de entrada** | Sesión en estado `scheduled`. |
| **Resultado esperado** | El diálogo muestra el nombre del paciente. Tras confirmar, la sesión pasa a estado `cancelled` y desaparecen los botones de acción. |
| **Resultado real** | Se cancela la sesión con éxito, mostrando el estado de la sesión como "cancelled". |
| **Estado** | PASS |

**Evidencia:**
<img width="1667" height="110" alt="image" src="https://github.com/user-attachments/assets/cbd963da-d354-4f62-8b03-dd643595ab95" />
<img width="741" height="420" alt="image" src="https://github.com/user-attachments/assets/c1b19180-b03a-42b2-b277-d9fd5443c35e" />
<img width="1650" height="133" alt="image" src="https://github.com/user-attachments/assets/2cf6d031-d700-4386-8bb3-5a64d1c538b7" />

---

### TC-LS-FUNC-08 — Verificar botones contextuales según estado de sesión

| Campo | Detalle |
|---|---|
| **ID** | TC-LS-FUNC-08 |
| **Descripción** | Verificar que la lista de sesiones muestra los botones de acción correctos según el estado de cada sesión. |
| **Precondiciones** | Existen sesiones en distintos estados: `scheduled`, `in_progress`, `completed`, `cancelled`. |
| **Pasos** | 1. Navegar a la lista de sesiones. 2. Observar los botones disponibles para cada sesión según su estado. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | `scheduled` → "Editar", "Lanzar sesión", "Cancelar", "Cancelar". `completed` → "Ver resultados". `cancelled` → sin acciones. |
| **Resultado real** | Se visualizan botones de acciones según el estado de la sesión. Las sesiones con el estado de "Programado" muestran las acciones Editar, Lanzar sesión, Cancelar. Las sesiones con el estado de "Terminada" muestran la acción Ver resultados. Las sesiones con el estado de "Cancelada" no muestran ninguna acción.|
| **Estado** | PASS |

**Evidencia:**
<img width="1647" height="564" alt="image" src="https://github.com/user-attachments/assets/118615b6-12f5-44d4-b1c7-97c98198847c" />

---

### TC-LS-FUNC-09 — Autocompletado de sesión por Unity

| Campo | Detalle |
|---|---|
| **ID** | TC-LS-FUNC-09 |
| **Descripción** | Verificar que cuando Unity reporta `auto_completed` el sistema pasa automáticamente a la fase `done` sin intervención manual. |
| **Precondiciones** | Existe una sesión en fase `run` con Unity activo. |
| **Pasos** | 1. Con la sesión en curso, esperar a que el juego Unity termine por tiempo. 2. Observar si el sistema detecta el cierre automático. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El sistema detecta `auto_completed: true` mediante polling, pasa a la fase `done` automáticamente y muestra el botón "Ver resultados" sin necesidad de que el especialista presione "Finalizar". |
| **Resultado real** | El sistema detecta cierre automático, muestra el botón "Ver resultados" sin necesidad de que el especialista presione "Finalizar". |
| **Estado** | PASS |

**Evidencia:**
<img width="1920" height="899" alt="image" src="https://github.com/user-attachments/assets/064f6570-be74-4d6f-945f-839068881c0c" />

---

### TC-LS-NEG-01 — Cancelar una sesión en curso

| Campo | Detalle |
|---|---|
| **ID** | TC-LS-NEG-01 |
| **Descripción** | Verificar que una sesión `in_progress` puede cancelarse y el sistema solicita confirmación. |
| **Precondiciones** | Existe una sesión en estado `in_progress`. |
| **Pasos** | 1. En la lista de sesiones, presionar "Cancelar" sobre la sesión en curso. 2. Verificar el diálogo de confirmación. 3. Confirmar. |
| **Datos de entrada** | Sesión en estado `in_progress`. |
| **Resultado esperado** | El diálogo de confirmación se muestra. Tras confirmar, la sesión pasa a `cancelled`. |
| **Resultado real** | La sesión se cancela con éxito, aparece un cuadro de diálogo anunciando la cancelación de la sesión y no se registran datos de la sesión. |
| **Estado** | PASS |

**Evidencia:**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/aa8aa3e2-2ede-42ea-95f5-9c3770175b22" />
<img width="1581" height="818" alt="image" src="https://github.com/user-attachments/assets/5913087a-dc12-4000-afcf-7eff16798de8" />

---

### TC-LS-NEG-02 — Intentar lanzar sesión sin Kinect conectado

| Campo | Detalle |
|---|---|
| **ID** | TC-LS-NEG-02 |
| **Descripción** | Verificar que el sistema muestra advertencia visual cuando el Kinect no está conectado, pero permite iniciar bajo responsabilidad del especialista. |
| **Precondiciones** | Existe una sesión `scheduled`. El Kinect está desconectado. |
| **Pasos** | 1. Desconectar el Kinect. 2. Intentar lanzar la sesión desde la lista. 3. Observar la pantalla de pre-sesión. |
| **Datos de entrada** | Kinect desconectado. |
| **Resultado esperado** | La pantalla de pre-sesión muestra una advertencia visual sobre el Kinect desconectado. El botón de inicio sigue disponible para que el especialista decida continuar bajo su responsabilidad. |
| **Resultado real** |Se lanza el juego con normalidad, no se pueden realizar acciones |
| **Estado** | FAIL |

**Evidencia:**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f9b85e2d-fd36-4fe7-b446-8e2c769747ce" />

---

### TC-LS-VAL-01 — Temporizador en tiempo real durante la sesión

| Campo | Detalle |
|---|---|
| **ID** | TC-LS-VAL-01 |
| **Descripción** | Verificar que el temporizador avanza en tiempo real durante la fase `run` de la sesión. |
| **Precondiciones** | Existe una sesión en fase `run` activa. |
| **Pasos** | 1. Con la sesión en curso, observar el temporizador durante al menos 10 segundos. 2. Verificar que el conteo avanza segundo a segundo. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El temporizador avanza de forma continua y en tiempo real mientras la sesión está activa. |
| **Resultado real** | El temporizador avanza sin detenerse mientras que la sesión esté activa. |
| **Estado** | PASS |

**Evidencia:**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/99ccac1a-240b-43d1-afce-49f8c76fee3f" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/99ccac1a-240b-43d1-afce-49f8c76fee3f" />

---

## 12. Resultados de Sesión

### TC-RS-FUNC-01 — Visualización del resumen de sesión completada

| Campo | Detalle |
|---|---|
| **ID** | TC-RS-FUNC-01 |
| **Descripción** | Verificar que la vista de resultados muestra correctamente el resumen de la sesión con todos sus datos. |
| **Precondiciones** | Existe una sesión en estado `completed`. |
| **Pasos** | 1. Navegar a los resultados de la sesión completada. 2. Verificar la sección de resumen. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Se muestran: nombre del paciente, especialista, fecha, duración real y parámetros usados (velocidad, rocas, monedas, duración configurada). |
| **Resultado real** | Se muestran: nombre del paciente, especialista, fecha, duración real y parámetros usados (velocidad, rocas, monedas, duración configurada). |
| **Estado** | PASS |

**Evidencia:**
<img width="1920" height="899" alt="image" src="https://github.com/user-attachments/assets/e683ec8f-0373-4f6f-a79b-100eac392586" />
<img width="1136" height="803" alt="image" src="https://github.com/user-attachments/assets/e083a0e4-cc60-4b83-b94c-d2b5d28a28cd" />


---

### TC-RS-FUNC-02 — Visualización de gráfica de trayectoria del Centro de Masa (CoM)

| Campo | Detalle |
|---|---|
| **ID** | TC-RS-FUNC-02 |
| **Descripción** | Verificar que la gráfica de trayectoria CoM se renderiza con los ejes X e Y a partir de los datos Kinect. |
| **Precondiciones** | Sesión `completed` con datos Kinect registrados. |
| **Pasos** | 1. Acceder a la vista de resultados. 2. Localizar la sección "Trayectoria del Centro de Masa". 3. Observar la gráfica. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Se muestra un scatter chart con CoM X vs CoM Z. Si algún valor supera `|x| > 0.04m` o `|y| > 0.04m`, se muestra una alerta visual. El eje Z no se visualiza. |
| **Resultado real** | Se muestra la trayectoria del centro de masa resultante de la sesión en 2 dimensiones. |
| **Estado** | PASS |

**Evidencia:**
<img width="678" height="478" alt="image" src="https://github.com/user-attachments/assets/45a29f02-d464-4be8-bf04-8893fcee8099" />

---

### TC-RS-FUNC-03 — Visualización de gráficas de plano frontal y transversal

| Campo | Detalle |
|---|---|
| **ID** | TC-RS-FUNC-03 |
| **Descripción** | Verificar que los charts del plano frontal (CoM X y Tilt) y plano transversal (CoM Z y Pitch) se muestran correctamente con sus alertas. |
| **Precondiciones** | Sesión `completed` con datos Kinect registrados. |
| **Pasos** | 1. En la vista de resultados, localizar las secciones de Plano Frontal y Plano Transversal. 2. Observar ambas gráficas. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Plano Frontal muestra CoM X y Tilt en el tiempo (alerta si `tilt > 16°`). Plano Transversal muestra CoM Z y Pitch (alerta si `pitch > 8°`). |
| **Resultado real** | Las gráficas de los planos se muestran correctamente. |
| **Estado** | PASS |

**Evidencia:**
<img width="652" height="787" alt="image" src="https://github.com/user-attachments/assets/7baa5d8f-da86-4114-9f93-cf0e1d04b0b8" />


---

### TC-RS-FUNC-04 — Visualización de tabla de parámetros de movimiento

| Campo | Detalle |
|---|---|
| **ID** | TC-RS-FUNC-04 |
| **Descripción** | Verificar que la tabla de parámetros de movimiento muestra todas las métricas esperadas. |
| **Precondiciones** | Sesión `completed` con datos Kinect. |
| **Pasos** | 1. En la vista de resultados, localizar la sección de parámetros de movimiento. 2. Verificar las métricas presentes. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | La tabla muestra: puntaje, monedas, rocas, tiempo, desplazamiento, área elíptica, índice de estabilidad y desplazamiento angular. |
| **Resultado real** | Se muestran los parámetros exitosamente así como el valor de estos obtenidos durante la sesión. |
| **Estado** | PASS |

**Evidencia:**
<img width="728" height="525" alt="image" src="https://github.com/user-attachments/assets/262c8072-b945-4d65-a5b6-56a235ed2974" />
---

### TC-RS-FUNC-05 — Comparativa con sesión anterior

| Campo | Detalle |
|---|---|
| **ID** | TC-RS-FUNC-05 |
| **Descripción** | Verificar que la vista muestra la comparativa con la sesión anterior cuando existe una sesión previa del mismo paciente. |
| **Precondiciones** | El paciente tiene al menos dos sesiones `completed`. |
| **Pasos** | 1. Acceder a los resultados de la sesión más reciente. 2. Localizar la sección de comparativa. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Se muestra la tabla delta con duración y puntaje comparados, además de los valores de referencia: área elíptica (ref: 12.50 cm²), índice de estabilidad (ref: 3.10 cm) y desplazamiento angular (ref: 15.40°). |
| **Resultado real** | Se logra comparar 2 sesión, además de ver diferencias en el valor de las métricas de ambas. |
| **Estado** | PASS |

**Evidencia:**
<img width="653" height="409" alt="image" src="https://github.com/user-attachments/assets/9909db47-11da-4672-9678-f391423039a6" />

---

### TC-RS-FUNC-06 — Mensaje cuando no hay sesión anterior para comparar

| Campo | Detalle |
|---|---|
| **ID** | TC-RS-FUNC-06 |
| **Descripción** | Verificar que el sistema muestra el mensaje correspondiente cuando es la primera sesión del paciente. |
| **Precondiciones** | El paciente tiene exactamente una sesión `completed` (la primera). |
| **Pasos** | 1. Acceder a los resultados de la única sesión del paciente. 2. Localizar la sección de comparativa. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Se muestra el mensaje "Sin sesión anterior para comparar." No se muestra tabla delta. |
| **Resultado real** | No se puede comparar con una sesión anterior ya que es la primera sesión del paciente y se muestra esta aclaración en la pantalla.  |
| **Estado** | PASS |

**Evidencia:**
<img width="658" height="314" alt="image" src="https://github.com/user-attachments/assets/ee8d3ba9-eae0-4ecc-9de0-1d50ca608392" />

---

### TC-RS-FUNC-07 — Crear nota clínica en la sesión

| Campo | Detalle |
|---|---|
| **ID** | TC-RS-FUNC-07 |
| **Descripción** | Verificar que el especialista puede ingresar y guardar una nota clínica por primera vez en la sesión. |
| **Precondiciones** | Sesión `completed` sin nota clínica previa. |
| **Pasos** | 1. En la vista de resultados, localizar el campo de notas clínicas. 2. Escribir una nota. 3. Presionar guardar. |
| **Datos de entrada** | Nota: `Paciente mostró mejora en equilibrio lateral. Se recomienda aumentar dificultad en próxima sesión.` |
| **Resultado esperado** | La nota queda guardada y visible en el campo. |
| **Resultado real** | Se observa que Se queda guardada la nota de observación que se hizo al inicio. |
| **Estado** | PASS |

**Evidencia:**
<img width="646" height="427" alt="image" src="https://github.com/user-attachments/assets/35c7f5fe-743d-4c99-b92e-cbba478852e2" />

---

### TC-RS-FUNC-08 — Editar nota clínica existente

| Campo | Detalle |
|---|---|
| **ID** | TC-RS-FUNC-08 |
| **Descripción** | Verificar que el especialista puede modificar una nota clínica ya guardada. |
| **Precondiciones** | Sesión `completed` con nota clínica ya registrada (TC-RS-FUNC-07). |
| **Pasos** | 1. Localizar el campo de notas clínicas con la nota existente. 2. Modificar el texto. 3. Guardar los cambios. |
| **Datos de entrada** | Nota editada: `Paciente mostró mejora en equilibrio lateral y lateral derecho. Aumentar dificultad en próxima sesión.` |
| **Resultado esperado** | La nota se actualiza con el nuevo texto. |
| **Resultado real** | No se actualiza la modificación de la nota clínica independientemente del largo del texto. |
| **Estado** | FAIL |

**Evidencia:**
<img width="699" height="415" alt="image" src="https://github.com/user-attachments/assets/eaee1a47-07e4-47ca-a9fc-0cf520cf25b4" />
<img width="742" height="416" alt="image" src="https://github.com/user-attachments/assets/b7984f5e-4d18-4530-9b1f-907fb6ffc9f6" />

---

### TC-RS-FUNC-09 — Descargar reporte PDF desde resultados

| Campo | Detalle |
|---|---|
| **ID** | TC-RS-FUNC-09 |
| **Descripción** | Verificar que el botón "Descargar PDF" genera y descarga el reporte de la sesión localmente con el formato correcto. |
| **Precondiciones** | Sesión `completed` con datos Kinect. |
| **Pasos** | 1. En la vista de resultados, presionar "Descargar PDF". 2. Verificar que se descarga el archivo. 3. Abrir el PDF y revisar su contenido. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Se descarga el archivo `reporte_iba_{nombre_paciente}_{id}.pdf`. El PDF incluye: cabecera con datos del paciente y especialista, tabla de configuración, parámetros de movimiento, las tres gráficas capturadas y comparativa si existe. |
| **Resultado real** | Se descarga el reporte de sesión con éxito con los parámetros de la sesión. |
| **Estado** | PASS |

**Evidencia:**
<img width="1227" height="930" alt="image" src="https://github.com/user-attachments/assets/99cccde1-af0e-4ee5-851b-b2aa6a3bc865" />

---

### TC-RS-FUNC-10 — Registro en trazabilidad al generar PDF

| Campo | Detalle |
|---|---|
| **ID** | TC-RS-FUNC-10 |
| **Descripción** | Verificar que al generar el PDF se registra automáticamente el evento `generate_pdf_local` en el log de trazabilidad. |
| **Precondiciones** | Se acaba de descargar el PDF (TC-RS-FUNC-09). El superadmin puede acceder al log. |
| **Pasos** | 1. Tras descargar el PDF, navegar al log de trazabilidad como superadmin. 2. Buscar el registro más reciente. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | El log muestra un registro con tipo `generate_pdf_local` o `generate_report`, referenciando la sesión correspondiente y con el timestamp de la descarga. |
| **Resultado real** | El log muestra un registro con tipo `generate_pdf_local` o `generate_report`, referenciando la sesión correspondiente y con el timestamp de la descarga con éxito. |
| **Estado** | PASS |

**Evidencia:**
<img width="1597" height="856" alt="image" src="https://github.com/user-attachments/assets/fce746a1-70cf-49a7-a615-026ffff6992b" />

---

### TC-RS-NEG-01 — Ver resultados de sesión cancelada

| Campo | Detalle |
|---|---|
| **ID** | TC-RS-NEG-01 |
| **Descripción** | Verificar que una sesión en estado `cancelled` no ofrece la opción "Ver resultados" en la lista. |
| **Precondiciones** | Existe una sesión en estado `cancelled`. |
| **Pasos** | 1. Navegar a la lista de sesiones. 2. Localizar una sesión cancelada. 3. Verificar los botones disponibles. |
| **Datos de entrada** | Sesión en estado `cancelled`. |
| **Resultado esperado** | La sesión cancelada no muestra ningún botón de acción, incluyendo "Ver resultados". |
| **Resultado real** | La sesión cancelada no muestra ningún botón de acción, incluyendo "Ver resultados". |
| **Estado** | PASS |

**Evidencia:**
<img width="1666" height="97" alt="image" src="https://github.com/user-attachments/assets/2d975e99-a05c-45e8-ad6c-4176543b0444" />

---

### TC-RS-VAL-01 — Historial de sesiones visible desde la ficha del paciente

| Campo | Detalle |
|---|---|
| **ID** | TC-RS-VAL-01 |
| **Descripción** | Verificar que las sesiones completadas del paciente aparecen en la pestaña de historial de su ficha individual. |
| **Precondiciones** | El paciente tiene al menos una sesión `completed`. |
| **Pasos** | 1. Acceder a la ficha del paciente. 2. Ir a la pestaña "Historial de Sesiones". 3. Verificar los datos de cada sesión listada. |
| **Datos de entrada** | N/A |
| **Resultado esperado** | Las sesiones completadas aparecen con: estado, fecha de inicio (`started_at`), fecha de fin (`ended_at`) y duración real (`real_duration_sec`). |
| **Resultado real** | Se puede observar el historial de las sesiones de un paciente, datos como: Fecha, Duración, Estado , Dispositivos. |
| **Estado** | PASS|

**Evidencia:**
<img width="1123" height="827" alt="image" src="https://github.com/user-attachments/assets/55263bda-0b8d-4e9b-ab88-9abcc8268af0" />

---