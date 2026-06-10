<h1 align="center" >Sistema de Rehabilitación ACV — Plan de Pruebas Unitarias</h1>

## Plan de Pruebas Unitarias y Funcionales

> **Versión:** 1.0  
> **Proyecto:** Sistema de Rehabilitación ACV  
> **Fecha:** Junio 2026

---

# 1. Introducción

El presente documento describe la planificación, organización y estrategia de las pruebas unitarias y funcionales del **Sistema de Rehabilitación ACV**, una plataforma web orientada al apoyo de procesos de rehabilitación para pacientes pediátricos que han sufrido accidentes cerebrovasculares (ACV).

El objetivo de este plan es definir las actividades necesarias para verificar el correcto funcionamiento de los componentes desarrollados, identificar defectos de manera temprana y garantizar que el sistema cumpla los requisitos funcionales establecidos.

Las pruebas funcionales serán ejecutadas utilizando la técnica de **Caja Negra**, evaluando el comportamiento observable del sistema sin considerar su implementación interna.

## 1.1 Alcance

El presente plan contempla:

- Pruebas unitarias de los componentes desarrollados.
- Pruebas funcionales de los módulos del sistema.
- Validación de funcionalidades implementadas en Frontend.
- Validación de funcionalidades implementadas en Backend.
- Validación de funcionalidades implementadas en Unity.
- Verificación del cumplimiento de requisitos funcionales.

No forman parte del alcance:

- Pruebas de rendimiento.
- Pruebas de carga.
- Pruebas de seguridad avanzadas.
- Pruebas de penetración.
- Certificaciones clínicas o médicas.

## 1.2 Referencias

- ISO/IEC/IEEE 29119 – Software Testing.
- Documento de Requisitos del Sistema de Rehabilitación ACV.
- Documento de Arquitectura del Proyecto.
- Documentación oficial de React.
- Documentación oficial de Django REST Framework.
- Documentación oficial de Unity.

## 1.3 Glosario

| Término | Descripción |
|----------|-------------|
| ACV | Accidente Cerebrovascular. |
| API | Interfaz de Programación de Aplicaciones. |
| CRUD | Operaciones de Crear, Leer, Actualizar y Eliminar. |
| Frontend | Interfaz de usuario del sistema. |
| Backend | Componente encargado de la lógica de negocio y persistencia. |
| Unity | Motor utilizado para desarrollar los videojuegos terapéuticos. |
| Kinect | Dispositivo utilizado para la captura de movimiento. |
| Caso de Prueba | Conjunto de condiciones para verificar una funcionalidad. |
| Caja Negra | Técnica de prueba basada únicamente en entradas y salidas del sistema. |

---

# 2. Contexto de las Pruebas

## 2.1 Componentes Bajo Prueba

### Frontend

<!-- Los módulos específicos del Frontend serán definidos por el equipo Frontend -->

### Backend

<!-- Los módulos específicos del Backend serán definidos por el equipo Backend -->

### Unity

Los siguientes componentes serán sometidos a pruebas unitarias y funcionales:

- Gestión de ejercicios terapéuticos.
- Detección de movimientos mediante Kinect.
- Sistema de puntuación.
- Control de progreso del paciente.
- Gestión de sesiones de rehabilitación.
- Validación de rangos de movimiento.
- Eventos de inicio y finalización de ejercicios.

## 2.2 Tipos de Prueba

### Pruebas Unitarias

Las pruebas unitarias tienen como objetivo validar de manera aislada el comportamiento de funciones, componentes y clases desarrolladas dentro de cada módulo del sistema.

### Pruebas Funcionales

Las pruebas funcionales tienen como objetivo verificar que las funcionalidades implementadas cumplan los requisitos establecidos.

Para estas pruebas se utilizará la técnica de **Caja Negra**, evaluando únicamente las entradas y salidas del sistema.

## 2.3 Suposiciones

- El entorno de pruebas se encontrará disponible durante el periodo de ejecución.
- Los módulos desarrollados estarán implementados antes del inicio de las pruebas.
- Los integrantes dispondrán de acceso a las herramientas necesarias.

## 2.4 Restricciones

- El tiempo disponible está sujeto al cronograma académico.
- Las pruebas se realizarán utilizando datos simulados.
- La disponibilidad del dispositivo Kinect puede ser limitada.

---

# 3. Comunicación de las Pruebas

La comunicación entre los integrantes permitirá coordinar actividades, reportar defectos y realizar seguimiento al avance de las pruebas.

## 3.1 Medios de Comunicación

| Medio | Propósito |
|---------|-----------|
| WhatsApp | Comunicación rápida entre integrantes. |
| Google Meet | Reuniones de coordinación y seguimiento. |
| GitHub | Gestión de código, incidencias y evidencias. |
| Google Drive | Almacenamiento de documentación. |

## 3.2 Reuniones

| Actividad | Frecuencia |
|------------|-----------|
| Reunión de coordinación | Semanal |
| Revisión de avance | Semanal |
| Presentación al docente | Según cronograma |

---

# 4. Registro de Riesgos

La severidad de cada riesgo se obtiene mediante la siguiente fórmula:

**Severidad = Probabilidad × Impacto**

| N° | Riesgo | Probabilidad | Impacto | Severidad | Mitigación |
|----|---------|-------------|----------|-----------|-----------|
| 1 | Retraso en el desarrollo de módulos | 3 | 5 | 15 | Seguimiento periódico del avance. |
| 2 | Defectos críticos encontrados tardíamente | 3 | 4 | 12 | Ejecución temprana de pruebas unitarias. |
| 3 | Datos de prueba insuficientes | 3 | 3 | 9 | Preparar datos de prueba previamente. |
| 4 | Disponibilidad limitada del Kinect | 4 | 3 | 12 | Planificar sesiones de prueba anticipadamente. |
| 5 | Retraso en corrección de defectos | 3 | 4 | 12 | Asignar responsables y prioridades. |

---

# 5. Estrategia de Prueba

## 5.1 Pruebas Unitarias

Las pruebas unitarias serán ejecutadas sobre los componentes desarrollados por cada subgrupo.

### Frontend

- Componentes React.
- Hooks.
- Servicios.
- Validaciones.

### Backend

- Modelos.
- Servicios.
- Controladores.
- Reglas de negocio.

#### Casos de Prueba Unitarios Unity

| ID | Módulo | Caso de Prueba | Entrada | Resultado Esperado |
|----|---------|---------------|----------|-------------------|
| UT-U-01 | Ejercicio Terapéutico | Inicializar ejercicio | Datos válidos del ejercicio | El ejercicio se carga correctamente |
| UT-U-02 | Ejercicio Terapéutico | Finalizar ejercicio | Tiempo completado | Estado = Completado |
| UT-U-03 | Detección Kinect | Movimiento válido | Coordenadas dentro del rango | Movimiento aceptado |
| UT-U-04 | Detección Kinect | Movimiento inválido | Coordenadas fuera del rango | Movimiento rechazado |
| UT-U-05 | Sistema de Puntuación | Sumar puntos | Acierto de ejercicio | Puntaje incrementado |
| UT-U-06 | Sistema de Puntuación | No sumar puntos | Movimiento incorrecto | Puntaje sin cambios |
| UT-U-07 | Progreso del Paciente | Actualizar progreso | Ejercicio completado | Progreso incrementado |
| UT-U-08 | Progreso del Paciente | Guardar progreso | Datos válidos | Registro almacenado |
| UT-U-09 | Sesión Terapéutica | Iniciar sesión | Paciente válido | Estado = Activa |
| UT-U-10 | Sesión Terapéutica | Finalizar sesión | Sesión activa | Estado = Finalizada |

## 5.2 Pruebas Funcionales

Las pruebas funcionales verificarán que cada requisito funcional sea cumplido correctamente.

Se utilizarán las siguientes técnicas de Caja Negra:

- Partición de Equivalencia.
- Análisis de Valores Límite.
- Casos de Uso.
- Pruebas Exploratorias.

## 5.3 Entregables

- Plan de Pruebas.
- Casos de Prueba.
- Registro de Defectos.
- Evidencias de Ejecución.
- Informe Final de Pruebas.

## 5.4 Criterios de Finalización

Las pruebas se considerarán finalizadas cuando:

- Se haya ejecutado el 100% de los casos de prueba planificados.
- No existan defectos críticos pendientes.
- Los resultados hayan sido documentados.
- El equipo apruebe el cierre de pruebas.

## 5.5 Herramientas de Prueba

| Herramienta | Uso |
|------------|-----|
| Jest | Pruebas unitarias Frontend. |
| React Testing Library | Pruebas de componentes React. |
| Pytest | Pruebas unitarias Backend. |
| Unity Test Framework | Pruebas unitarias Unity. |
| GitHub | Gestión de incidencias y evidencias. |

---

# 6. Actividades y Estimados

## 6.1 Planificación de Pruebas

Definición del alcance, estrategia y cronograma de pruebas.

## 6.2 Diseño de Casos de Prueba

Elaboración de casos de prueba unitarios y funcionales.

## 6.3 Configuración del Entorno

Preparación de herramientas y recursos necesarios.

## 6.4 Ejecución de Pruebas

Ejecución de los casos de prueba planificados.

## 6.5 Registro y Seguimiento de Defectos

Documentación y control de defectos encontrados.

## 6.6 Re-testing

Validación de correcciones realizadas.

## 6.7 Informe Final

Consolidación de resultados y cierre del proceso de pruebas.

---

# 7. Personal

## 7.1 Organización del Equipo

### Líder General del Proyecto

- Gabriela Nayely Borda Espinoza

### Equipo Frontend

**Líder Frontend**

- José Luis Ccorimanya Zamata

**Integrantes**

- José Luis Ccorimanya Zamata
- Taylor Anthony Betanzos Rosas

### Equipo Backend

**Líder Backend**

- Gabriela Nayely Borda Espinoza

**Integrantes**

- Gabriela Nayely Borda Espinoza
- Ronald Pablo Garcia Valdivia

### Equipo Unity

**Líder Unity**

- Joshua Gilbert Orbegozo Lescano

**Integrantes**

- Joshua Gilbert Orbegozo Lescano
- Italo Frankdux Ccoscco Alvis

## 7.2 Responsabilidades

| Rol | Responsabilidad |
|------|----------------|
| Líder General | Supervisar y coordinar el proceso de pruebas. |
| Líder de Subgrupo | Coordinar las pruebas de su módulo. |
| Integrantes | Diseñar, ejecutar y documentar pruebas. |

## 7.3 Matriz RACI

| Actividad | Líder General | Líderes de Subgrupo | Integrantes |
|------------|---------------|-------------------|-------------|
| Planificación | A | C | I |
| Diseño de Casos de Prueba | C | A | R |
| Ejecución de Pruebas | I | A | R |
| Registro de Defectos | I | A | R |
| Informe Final | A | R | C |

### Leyenda

- **R** = Responsable
- **A** = Aprobador
- **C** = Consultado
- **I** = Informado

## 7.4 Necesidades de Capacitación

Antes del inicio de las pruebas, todos los integrantes deberán familiarizarse con:

- Arquitectura general del sistema.
- Funcionalidades principales del proyecto.
- Herramientas de pruebas seleccionadas.
- Flujo de reporte y seguimiento de defectos.

---

# 8. Cronograma

El cronograma detallado de actividades será elaborado por el equipo de pruebas y actualizado periódicamente para realizar el seguimiento del avance, cumplimiento de tareas y ejecución de los ciclos de prueba planificados.