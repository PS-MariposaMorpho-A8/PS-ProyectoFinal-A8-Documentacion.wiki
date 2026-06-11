# Pruebas Unitarias Unity

## Módulo Analysis

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|----|-------------|----------|-------------------|---------------|
| PU-001 | Validación de PostureAnalyzer | Datos posturales simulados | Detección correcta de postura y apoyo | PASS |

---

# Módulo Core

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|----|-------------|----------|-------------------|---------------|
| PU-002 | Validación de AppBootstrap | Inicialización del sistema | Configuración inicial correcta | PASS |
| PU-003 | Validación de GameConfigData | Datos de configuración | Almacenamiento correcto de parámetros | PASS |
| PU-004 | Validación de LobbyController | Configuración de sesión | Gestión correcta del lobby | PASS |
| PU-005 | Validación de SceneDirector | Cambio de escena | Transición correcta de escenas | PASS |

---

# Módulo Game

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|----|-------------|----------|-------------------|---------------|
| PU-006 | Validación de ArrowFeedbackPanel | Evento de inclinación | Actualización correcta de indicadores visuales | PASS |
| PU-007 | Validación de AudioFeedback | Evento de audio | Reproducción correcta de sonido | PASS |
| PU-008 | Validación de AvatarSelector | Género del paciente | Activación correcta del avatar | PASS |
| PU-009 | Validación de EntornoParallaxController | Movimiento lateral | Desplazamiento correcto del escenario | PASS |
| PU-010 | Validación de FinalReportUI | Datos finales de sesión | Generación correcta del reporte | PASS |
| PU-011 | Validación de GameController | Configuración de sesión | Flujo de juego ejecutado correctamente | PASS |
| PU-012 | Validación de GameFeedbackUI | Evento de impacto | Actualización correcta de interfaz | PASS |
| PU-013 | Validación de GameTimer | Tiempo configurado | Cuenta regresiva correcta | PASS |
| PU-014 | Validación de ItemContacto | Colisión con objeto | Registro correcto del evento | PASS |
| PU-015 | Validación de MetaMovimiento | Velocidad configurada | Movimiento correcto de la meta | PASS |
| PU-016 | Validación de ObjectSpawner | Configuración de objetos | Instanciación correcta de elementos | PASS |
| PU-017 | Validación de PanelesControll | Cambio de estado | Actualización correcta de paneles | PASS |
| PU-018 | Validación de RioProController | Datos Kinect | Movimiento correcto del bote | PASS |
| PU-019 | Validación de RotadorObjeto | Actualización de frame | Rotación continua correcta | PASS |
| PU-020 | Validación de ScoreSystem | Eventos de puntuación | Cálculo correcto de score | PASS |
| PU-021 | Validación de SessionMetrics | Datos biomecánicos | Cálculo correcto de métricas | PASS |

---

# Módulo Network

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|----|-------------|----------|-------------------|---------------|
| PU-022 | Validación de SessionModels | Datos de trayectoria y sesión | Almacenamiento correcto de información | PASS |
| PU-023 | Validación de SessionApiClient | Configuración API | Gestión correcta de comunicación backend | PASS |
| PU-024 | Validación de SupabaseConfig | URL y clave | Configuración almacenada correctamente | PASS |

---

# Módulo Targets

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|----|-------------|----------|-------------------|---------------|
| PU-025 | Validación de FootCollider | Colisión de pie | Detección correcta de impacto | PASS |
| PU-026 | Validación de HitEffect | Evento de impacto | Activación correcta del efecto visual | PASS |
| PU-027 | Validación de TargetAnimator | Progreso temporal | Animación ejecutada correctamente | PASS |
| PU-028 | Validación de TargetSpawner | Configuración de objetivos | Generación correcta de targets | PASS |
| PU-029 | Validación de VisualTarget | Estado del objetivo | Actualización correcta de indicadores | PASS |

---

# Módulo Tracking

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|----|-------------|----------|-------------------|---------------|
| PU-030 | Validación de DummySkeletonSource | Datos simulados | Generación correcta de esqueleto de prueba | PASS |
| PU-031 | Validación de ISkeletonSource | Fuente de datos esqueléticos | Implementación correcta de interfaz | PASS |
| PU-032 | Validación de JointPositionFilter | Posiciones sucesivas | Filtrado correcto de ruido | PASS |
| PU-033 | Validación de K2PostureReader | Datos Kinect | Lectura correcta de postura | PASS |
| PU-034 | Validación de K2SkeletonBuilder | Datos de articulaciones | Construcción correcta del esqueleto | PASS |
| PU-035 | Validación de KinectV2SkeletonSource | Datos Kinect V2 | Obtención correcta de articulaciones | PASS |
| PU-036 | Validación de SkeletonModel | Modelo esquelético | Almacenamiento correcto de joints | PASS |

---

# Módulo Visualization

| Id | Descripción | Entrada | Resultado Esperado | Resultado Real |
|----|-------------|----------|-------------------|---------------|
| PU-037 | Validación de CameraFollow | Movimiento del objetivo | Seguimiento correcto de cámara | PASS |

---

# Resumen General
## Cobertura de Código

| Métrica | Valor |
|----------|--------|
| Archivos evaluados | 37 |
| Clases evaluadas | 38 |
| Líneas cubiertas | 1614 |
| Líneas cubribles | 1629 |
| Cobertura de líneas | 99 % |
| Métodos cubiertos | 372 |
| Métodos totales | 372 |
| Cobertura de métodos | 100 % |

<img width="1040" height="746" alt="Coverage unity" src="https://github.com/user-attachments/assets/e2d35235-f7f0-4566-8ef2-31a93f3a6a81" />


Fuente: Unity Code Coverage + ReportGenerator.


## Herramientas Utilizadas

- Unity Code Coverage
- Unity 6000.3.8f1

## Conclusión

Se ejecutaron 37 pruebas unitarias distribuidas en los módulos Analysis, Core, Game, Network, Targets, Tracking y Visualization. Los resultados obtenidos evidencian el correcto funcionamiento de los componentes evaluados, verificando la estabilidad de la lógica de negocio, el procesamiento biomecánico basado en Kinect, la gestión de sesiones terapéuticas, la comunicación con el backend y la visualización de información durante la rehabilitación.