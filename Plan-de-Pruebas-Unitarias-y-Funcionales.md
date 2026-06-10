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

### Frontend (React + TypeScript + Vite)

Aplicación web con autenticación por roles (Especialista Clínico y Superadministrador). Los módulos bajo prueba son:

| Módulo | Archivos Principales |
|---|---|
| Autenticación | `Login.tsx`, `RecoverPassword.tsx`, `ChangePassword.tsx` |
| Especialista — Dashboard | `SpecDashboard.tsx` |
| Especialista — Pacientes | `PatientList.tsx`, `PatientProfile.tsx` |
| Especialista — Sesiones | `SessionConfig.tsx`, `SessionLaunch.tsx`, `SessionResults.tsx` |
| Superadmin — Dashboard | `AdminDashboard.tsx` |
| Superadmin — Usuarios | `UserList.tsx` |
| Superadmin — Auditoría | `GlobalLog.tsx` |

Las pruebas unitarias cubrirán: lógica de componentes, hooks personalizados, servicios de llamadas a API y funciones de validación de formularios.

### Backend (FastAPI + Python + SQLAlchemy + SQLite)

API REST con arquitectura en capas (Router → Service → Model/Repository). Los módulos bajo prueba son:

| Módulo | Descripción |
|---|---|
| `app/core/` | Seguridad (hasheo/verificación de contraseñas), utilidades de zona horaria, constantes. |
| `app/services/auth` | Lógica de autenticación, generación y validación de tokens JWT. |
| `app/services/users` | Lógica de gestión de usuarios: creación, actualización, desactivación. |
| `app/services/patients` | CRUD y lógica de expedientes clínicos. |
| `app/services/sessions` | Programación, progreso y finalización de sesiones. |
| `app/services/session_templates` | Gestión de plantillas terapéuticas. |
| `app/services/dashboards` | Cálculo de indicadores estadísticos. |
| `app/schemas/` | Validaciones de modelos Pydantic. |

Las pruebas unitarias aislarán la lógica de negocio de la base de datos mediante mocks de repositorios.

### Unity (C# — Unity Test Framework)

Cliente de videojuego terapéutico con un único juego de rehabilitación. Dado que no cuenta con pruebas previas, se implementarán desde cero priorizando los scripts de mayor riesgo.

| Módulo | Descripción |
|---|---|
| Gestión de ejercicios terapéuticos | Scripts que controlan el flujo y lógica de cada ejercicio. |
| Detección de movimientos (Kinect) | Procesamiento de eventos de entrada del dispositivo Kinect. |
| Sistema de puntuación | Funciones de cálculo y actualización de puntaje del paciente. |
| Control de progreso | Seguimiento del avance del paciente durante la sesión. |
| Gestión de sesiones | Lógica de inicio, desarrollo y finalización de sesiones de rehabilitación. |
| Validación de rangos de movimiento | Verificación de que los movimientos capturados se encuentren dentro de los rangos terapéuticos aceptables. |
| Eventos de ejercicio | Manejo de eventos de inicio y finalización de cada ejercicio. |

Dado que el dispositivo Kinect no está disponible en el entorno de pruebas unitarias, su comportamiento será simulado mediante mocks. Unity requiere configuración manual del Test Runner en cada máquina del equipo.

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
|---|---|
| WhatsApp | Comunicación rápida y coordinación diaria entre integrantes. |
| Google Meet | Reuniones de coordinación, revisión de avance y resolución de bloqueos. |
| GitHub Issues | Reporte, asignación y seguimiento de defectos encontrados. |
| GitHub Projects | Seguimiento del estado de tareas en el tablero Scrum. |
| GitHub Wiki | Publicación de documentación, planes e informes. |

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

Cada integrante es responsable de las pruebas unitarias del módulo que desarrolla, siguiendo el principio de que **el desarrollador escribe sus propias pruebas** en el ambiente de desarrollo (DEV). El objetivo mínimo de cobertura es **85% por componente** (Frontend, Backend, Unity).

### Frontend — Vitest + React Testing Library

**Entorno:** Node.js. Vitest ya configurado en el proyecto (`npm install` es suficiente).

**Comandos:**
```bash
npm install
npm run test          # Ejecutar pruebas
npm run test:coverage # Reporte de cobertura
```

**Unidades bajo prueba y técnicas:**

| Tipo de Unidad | Técnica | Herramienta |
|---|---|---|
| Componentes React | Render + assertions sobre DOM | React Testing Library |
| Hooks personalizados | `renderHook` + act | React Testing Library |
| Servicios (llamadas API) | Mock de `fetch`/`axios` | Vitest mocks |
| Funciones de validación | Prueba de valores de entrada/salida | Vitest |

**Criterio de aislamiento:** Todas las llamadas HTTP serán mockeadas. No se realizarán llamadas reales al backend durante las pruebas unitarias.

### Backend — Pytest

**Entorno:** Python. Pytest disponible en `requirements.txt` (`pip install -r requirements.txt`).

**Comandos:**
```bash
pip install -r requirements.txt
pytest                          # Ejecutar pruebas
pytest --cov=app --cov-report=html  # Reporte de cobertura
```

**Unidades bajo prueba y técnicas:**

| Tipo de Unidad | Técnica | Herramienta |
|---|---|---|
| Servicios (`app/services/`) | Mock de repositorios/BD | `pytest-mock` / `unittest.mock` |
| Lógica de seguridad (`app/core/`) | Prueba directa de funciones puras | Pytest |
| Esquemas Pydantic (`app/schemas/`) | Validación de entradas válidas e inválidas | Pytest |
| Modelos SQLAlchemy | BD en memoria (SQLite) | Pytest + fixtures |

**Criterio de aislamiento:** La base de datos real (`data/app.db`) no será tocada durante las pruebas unitarias. Se usará una BD en memoria o mocks de repositorio según el caso.

> **Nota importante:** Los casos de prueba CP-AUTH, CP-DASH, CP-PAT, CP-TEMP, CP-DEP identificados en el diseño inicial prueban endpoints HTTP completos con base de datos real. Estos se clasifican como **pruebas de integración** y serán documentados en el plan de pruebas de integración correspondiente, no en este plan.

### Unity — Unity Test Framework

**Entorno:** Unity Editor. Configuración manual requerida en cada máquina.

**Pasos de configuración:**
1. Abrir el proyecto en Unity Editor.
2. Ir a `Window > General > Test Runner`.
3. Seleccionar modo `EditMode` para pruebas de lógica pura.
4. Ejecutar pruebas desde el panel Test Runner.

**Unidades bajo prueba (a confirmar durante diseño):**

| Tipo de Unidad | Modo | Descripción |
|---|---|---|
| Scripts de mecánicas de juego | EditMode | Lógica de puntuación, estados del juego. |
| Procesamiento de eventos de entrada | EditMode | Simulación de eventos sin Kinect real. |
| Funciones de cálculo de progreso | EditMode | Cálculos de métricas terapéuticas. |

**Estado inicial:** Unity parte desde cero en cobertura de pruebas. Se implementarán casos incrementalmente priorizando los scripts de mayor riesgo clínico o complejidad lógica.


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
# 6. Personal

## 6.1 Organización del Equipo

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

## 6.2 Responsabilidades

| Rol | Responsabilidad |
|------|----------------|
| Líder General | Supervisar y coordinar el proceso de pruebas. |
| Líder de Subgrupo | Coordinar las pruebas de su módulo. |
| Integrantes | Diseñar, ejecutar y documentar pruebas. |

## 6.3 Matriz RACI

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
