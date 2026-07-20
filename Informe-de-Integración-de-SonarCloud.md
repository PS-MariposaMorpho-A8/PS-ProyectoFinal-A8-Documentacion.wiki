# Integración de SonarCloud (SonarQube) al Pipeline CI/CD — Backend

## Objetivo

Integrar un análisis de calidad de código con SonarCloud al pipeline de CI/CD (GitHub Actions) del backend, incluyendo el cálculo de cobertura de tests (pytest) dentro del dashboard.

## Stack

- Python 3.12
- FastAPI
- pytest + pytest-cov + coverage.py 7.13.5
- GitHub Actions
- SonarCloud (proyecto: `gabrielaborda_PS-ProyectoFinal-A8-Backend`)

## Estado inicial

El pipeline ya ejecutaba pytest, generaba `coverage.xml` y corría el análisis de SonarCloud sin errores (`ANALYSIS SUCCESSFUL`). Sin embargo, el widget de **Coverage** en el dashboard mostraba:

```
There are not enough lines to compute coverage
```

## Diagnóstico

Revisando el log detallado (`-X`) del step de análisis, se encontró la causa exacta:

```
WARN  Invalid directory path in 'source' element: /home/runner/work/PS-ProyectoFinal-A8-Backend/PS-ProyectoFinal-A8-Backend/app
ERROR Cannot resolve the file path '__init__.py' of the coverage report, the file does not exist in all 'source'.
ERROR Cannot resolve 64 file paths, ignoring coverage measures for those files
```

**Causa raíz:** `coverage.py` generaba el `coverage.xml` con **rutas absolutas** del filesystem del runner de GitHub Actions (`/home/runner/work/...`). El scanner de SonarCloud (`SonarSource/sonarcloud-github-action`) corre dentro de un **contenedor Docker**, que no tiene acceso a esas rutas absolutas del host. Como resultado, ningún archivo del reporte podía ser resuelto, y el total de líneas cubiertas quedaba en 0.

## Solución implementada

### 1. Rutas relativas en el reporte de cobertura

Se creó un archivo `.coveragerc` en la raíz del repo:

```ini
[run]
relative_files = True
source = app
```

Esto hace que `coverage.py` escriba rutas relativas (`app`, `main.py`, etc.) en lugar de absolutas, haciendo el `coverage.xml` portable entre el entorno donde se generan los tests y el contenedor donde corre el scanner.

**Resultado verificado en el log tras el fix:**

```
INFO  Parsing report '/github/workspace/coverage.xml'
DEBUG Saving coverage measures for file 'app/models/base.py'
DEBUG Saving coverage measures for file 'app/services/session_template_service.py'
...
```

Sin ningún `WARN` ni `ERROR` de resolución de rutas.

### 2. Configuración final de `sonar-project.properties`

```properties
sonar.projectKey=gabrielaborda_PS-ProyectoFinal-A8-Backend
sonar.organization=gabrielaborda
sonar.projectName=PS-ProyectoFinal-A8-Backend
sonar.sources=app
sonar.tests=tests
sonar.python.version=3.12
sonar.python.coverage.reportPaths=coverage.xml
sonar.sourceEncoding=UTF-8
sonar.exclusions=**/__pycache__/**,**/migrations/**,**/*.png,**/*.jpg,**/*.jpeg,**/*.svg,**/*.ico,**/assets/**
```

### 3. Ajustes en el workflow (`.github/workflows/*.yml`)

En el job `unit-tests` (el que ejecuta el análisis de SonarCloud), se cambió el checkout para traer el historial completo del repositorio:

```yaml
- name: Clonar repositorio
  uses: actions/checkout@v4
  with:
    fetch-depth: 0
```

## Warnings adicionales resueltos

Además del problema de cobertura, el análisis reportaba tres warnings, todos corregidos:

| Warning | Causa | Solución |
|---|---|---|
| *"code is analyzed as compatible with all Python 3 versions"* | Faltaba especificar la versión de Python | `sonar.python.version=3.12` en `sonar-project.properties` |
| *"problems with file encoding in the source code"* | Sonar intentaba leer una imagen binaria (`app/pdf/assets/images/unsa-logo-optimized.png`) como si fuera código fuente | Se agregaron exclusiones de imágenes/assets en `sonar.exclusions` |
| *"Shallow clone detected"* | El checkout solo traía el último commit, sin historial | `fetch-depth: 0` en el step de checkout del job `unit-tests` |

## Resultado final

| Métrica | Valor |
|---|---|
| Quality Gate (Sonar way) | ✅ Passed |
| Coverage | 96.9% (sobre 2.7k líneas a cubrir) |
| Duplications | 0.6% (sobre 6.7k líneas) |
| Security | 2 issues abiertos — rating C |
| Reliability | 3 issues abiertos — rating C |
| Maintainability | 23 issues abiertos — rating A |
| Accepted Issues | 0 |

El análisis corre automáticamente en cada `push` y `pull_request` a la rama `main`, quedando así integrado al pipeline de CI/CD del proyecto.

## Conclusión

SonarCloud quedó correctamente integrado al pipeline CI/CD del backend, con análisis automático de calidad de código y cobertura de tests visibles en el dashboard del proyecto. Quedan pendientes de revisión (no bloqueantes para el Quality Gate) los issues de Security y Reliability señalados por el análisis, recomendados como siguiente paso de mejora continua.