# Sistema de Rehabilitación ACV — Documentación de Pruebas de Software

> **Curso:** Pruebas de Software  
> **Equipo:** Mariposa Morpho  
> **Sprint actual:** Sprint 2 — Hito 2  
> **Fecha:** Junio 2026

---

# Índice

1. [[Home]]

   * Descripción del Proyecto
   * Objetivo General
   * Equipo de Desarrollo
   * Arquitectura del Sistema
   * Stack Tecnológico
   * Herramientas de Testing
   * Módulos del Sistema
   * Herramientas de Gestión del Proyecto
   * Estado del Proyecto

2. [[Informe de Pruebas Funcionales - Backend]]

   * Módulo de Autenticación y Seguridad
   * Módulo de Gestión Documental
   * Módulo de Gestión de Pacientes
   * Módulo de Gestión de Sesiones
   * Módulo de Integración Unity Runtime
   * Módulo de Gestión de Usuarios y Auditoría

3. [[Informe de Pruebas Funcionales - Frontend]]

   * Convenciones
   * Pruebas de Autenticación
   * Control de Acceso por Roles
   * Dashboard Superadmin
   * Gestión de Usuarios
   * Trazabilidad (Audit Logs)
   * Primer Login y Cambio de Contraseña
   * Dashboard Especialista
   * Gestión de Pacientes
   * Configuración de Sesión
   * Mi Cuenta
   * Resumen de Casos de Prueba

4. [[Informe de Pruebas Unitarias - Backend]]

   * Objetivo y Alcance
   * Bootstrap de Base de Datos
   * Configuración
   * Base de Datos
   * Generación de PDF
   * Seguridad
   * Inicialización del Sistema
   * Fecha y Hora
   * Modelo de Usuario
   * Dependencias de API
   * Cobertura de Pruebas

5. [[Informe de Pruebas Unitarias - Frontend]]

   * Objetivo
   * Módulo Autenticación
   * Dashboard
   * Gestión de Pacientes
   * Gestión de Sesiones
   * Gestión de Usuarios
   * Smoke Test
   * Configuración HTTP
   * Cambio de Contraseña Inicial
   * Enrutamiento y Control de Acceso
   * API Layer
   * Cobertura de Pruebas

6. [[Informe de Pruebas Unitarias - Unity]]

   * Módulo Analysis
   * Módulo Core
   * Módulo Game
   * Módulo Network
   * Módulo Targets
   * Módulo Tracking
   * Módulo Visualization
   * Resumen General
   * Cobertura de Código
   * Herramientas Utilizadas
   * Conclusión

7. [[Plan de Pruebas de Integración]]

   * Autenticación + Sesiones + Base de Datos
   * Dashboard + Usuarios + Roles
   * Documentos
   * Pacientes
   * Plantillas y Sesiones
   * Unity + Sesión
   * Integración General del Sistema
   * Migraciones y Base de Datos

8. [[Plan de Pruebas Unitarias y Funcionales]]

   * Introducción
   * Contexto de las Pruebas
   * Componentes Bajo Prueba
   * Tipos de Prueba
   * Comunicación de las Pruebas
   * Registro de Riesgos
   * Estrategia de Pruebas
   * Entregables
   * Criterios de Finalización
   * Herramientas de Prueba
   * Organización del Equipo
   * Responsabilidades
   * Matriz RACI
   * Leyenda






## Descripción del Proyecto

El **Sistema de Rehabilitación ACV** es una plataforma clínica orientada a la rehabilitación de pacientes pediátricos de entre 4 y 17 años que han sufrido accidentes cerebrovasculares (ACV). Integra tecnologías web modernas con el dispositivo **Kinect** y videojuegos terapéuticos desarrollados en **Unity** para apoyar el seguimiento clínico y la ejecución de sesiones de rehabilitación.

El sistema está compuesto por tres componentes principales:

- **Frontend web** para la gestión de autenticación, usuarios, pacientes, sesiones y resultados.
- **Backend REST** para la lógica de negocio, persistencia de datos y orquestación del entorno Unity.
- **Cliente Unity** con videojuegos terapéuticos controlados mediante Kinect.

---

## Objetivo General

Desarrollar una plataforma web capaz de gestionar sesiones de rehabilitación terapéutica utilizando Kinect y Unity, permitiendo el monitoreo clínico y la administración segura de pacientes y especialistas.

---

## Equipo de Desarrollo — Mariposa Morpho

| Integrante | Rol |
|---|---|
| Borda Espinoza Gabriela Nayely | Líder General / Líder Backend |
| Ccorimanya Zamata José Luis | Líder Frontend |
| Orbegozo Lescano Joshua Gilbert | Líder Unity |
| Betanzos Rosas Taylor Anthony | Equipo Frontend |
| Garcia Valdivia Ronald Pablo | Equipo Backend |
| Ccoscco Alvis Italo Frankdux | Equipo Unity |

---

## Arquitectura del Sistema

```
┌─────────────────────┐        ┌─────────────────────┐
│      Frontend       │◄──────►│      Backend        │
│  React 19 + Vite    │  REST  │  FastAPI + SQLite    │
│  TypeScript         │  API   │  SQLAlchemy + JWT    │
└─────────────────────┘        └──────────┬──────────┘
                                           │
                                           ▼
                               ┌─────────────────────┐
                               │    Cliente Unity     │
                               │  Videojuego + Kinect │
                               └─────────────────────┘
```

---

## Stack Tecnológico

### Frontend
| Tecnología | Versión | Propósito |
|---|---|---|
| React | 19 | Framework de interfaz de usuario |
| TypeScript | — | Tipado estático |
| Vite | — | Bundler y servidor de desarrollo |
| Tailwind CSS | — | Estilos utilitarios |
| Zustand | — | Gestión de estado global |
| Axios | — | Cliente HTTP |
| React Hook Form | — | Manejo de formularios |
| Recharts | — | Visualización de datos clínicos |

### Backend
| Tecnología | Versión | Propósito |
|---|---|---|
| Python | 3.11 | Lenguaje base |
| FastAPI | — | Framework REST |
| SQLite | — | Base de datos por defecto |
| SQLAlchemy | — | ORM |
| Alembic | — | Migraciones de base de datos |
| JWT (Bearer) | — | Autenticación |
| Pydantic | — | Validación de esquemas |

### Unity
| Tecnología | Propósito |
|---|---|
| Unity | Motor de videojuegos terapéuticos |
| Kinect | Captura de movimiento del paciente |
| Unity Test Framework | Pruebas unitarias de scripts |

### Herramientas de Testing
| Herramienta | Componente | Propósito |
|---|---|---|
| Vitest | Frontend | Pruebas unitarias |
| React Testing Library | Frontend | Pruebas de componentes |
| Pytest | Backend | Pruebas unitarias y funcionales |
| Unity Test Framework | Unity | Pruebas de scripts y mecánicas |

---

## Módulos del Sistema

### Frontend — `src/pages`

| Módulo | Archivos principales | Descripción |
|---|---|---|
| Autenticación | `Login.tsx`, `RecoverPassword.tsx`, `ChangePassword.tsx` | Inicio de sesión y gestión de contraseñas |
| Especialista | `SpecDashboard.tsx`, `PatientList.tsx`, `PatientProfile.tsx` | Dashboard y gestión de pacientes |
| Especialista | `SessionConfig.tsx`, `SessionLaunch.tsx`, `SessionResults.tsx` | Configuración y lanzamiento de terapias |
| Superadministrador | `AdminDashboard.tsx`, `UserList.tsx`, `GlobalLog.tsx` | Métricas, gestión de cuentas y auditoría |

### Backend — `app/`

| Módulo | Ruta | Descripción |
|---|---|---|
| Core | `app/core/` | Configuración, seguridad, base de datos |
| Auth | `app/api/v1/auth` | JWT, inicio y cierre de sesión |
| Users | `app/api/v1/users` | Gestión de administradores y especialistas |
| Patients | `app/api/v1/patients` | CRUD de expedientes clínicos |
| Sessions | `app/api/v1/sessions` | Programación y seguimiento de terapias |
| Session Templates | `app/api/v1/session_templates` | Plantillas clínicas estándar |
| Dashboards | `app/api/v1/dashboards` | Indicadores estadísticos clínicos |
| Documents | `app/api/v1/documents` | Generación de PDFs (consentimiento informado) |
| Unity Runtime | `app/api/v1/unity_runtime` | Orquestación del cliente Unity |

---

## Herramientas de Gestión del Proyecto

| Herramienta | Uso |
|---|---|
| GitHub Projects | Tablero Kanban / seguimiento de tareas |
| GitHub Wiki | Documentación de planes e informes de pruebas |
| GitHub Pages | Publicación de resultados y reportes |
| GitHub Actions | Integración y despliegue continuo (CI/CD) |
| GitHub Issues | Registro y seguimiento de defectos |

---

## Estructura de la Wiki

| Página | Contenido |
|---|---|
| [Home](Home) | Descripción general del proyecto (esta página) |
| [Plan de Pruebas Unitarias y Funcionales](Plan-de-Pruebas-Unitarias-y-Funcionales) | Estrategia, alcance, cronograma y casos de prueba |
| [Informe de Pruebas Unitarias](Informe-de-Pruebas-Unitarias) | Resultados y evidencias de ejecución |
| [Plan de Pruebas de Integración](Plan-de-Pruebas-de-Integracion) | Estrategia de pruebas entre componentes |

---

## Estado del Proyecto

| Hito | Fecha | Estado |
|---|---|---|
| Hito 1 — Plan de Pruebas Unitarias | 27 May 2026 | Entregado |
| Hito 2 — Pruebas Unitarias + Funcionales + Plan Integración | 10 Jun 2026 | En progreso |
| Hito 3 — Pruebas de Sistema y Aceptación | 08 Jul 2026 | Pendiente |
| Sustentación Final | 16/17 Jul 2026 | Pendiente |
