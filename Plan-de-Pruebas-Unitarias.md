<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Plan de Pruebas Unitarias — Sistema de Rehabilitación ACV</h1><h2>Proyecto</h2><p>Sistema de Rehabilitación ACV — Frontend y Backend</p><h2>Equipo</h2><p>Mariposa Morpho</p><h2>Curso</h2><p>Pruebas de Software</p><hr><h1>1. Objetivo</h1><p>Definir las actividades, herramientas, cobertura y criterios de aceptación para la ejecución de pruebas unitarias del sistema de rehabilitación clínica basado en Kinect y Unity, asegurando el correcto funcionamiento de los módulos frontend y backend antes de la integración completa.</p><hr><h1>2. Alcance</h1><p>Las pruebas unitarias cubrirán los siguientes módulos:</p><h2>Frontend (React + TypeScript + Vitest)</h2><ul><li><p>Autenticación</p></li><li><p>Dashboard</p></li><li><p>Gestión de usuarios</p></li><li><p>Gestión de pacientes</p></li><li><p>Sesiones de rehabilitación</p></li><li><p>Visualización de resultados</p></li><li><p>Formularios y validaciones</p></li><li><p>Componentes reutilizables</p></li></ul><h2>Backend (FastAPI + Pytest)</h2><ul><li><p>Autenticación JWT</p></li><li><p>Endpoints REST</p></li><li><p>CRUD de usuarios</p></li><li><p>CRUD de pacientes</p></li><li><p>Gestión de sesiones</p></li><li><p>Generación de PDF</p></li><li><p>Logs de trazabilidad</p></li><li><p>Validaciones y modelos</p></li></ul><hr><h1>3. Herramientas de Pruebas</h1>
Herramienta | Uso
-- | --
Vitest | Pruebas unitarias frontend
React Testing Library | Renderizado y pruebas UI
Pytest | Pruebas unitarias backend
SQLite Test DB | Base de datos temporal
GitHub Actions | Ejecución automática
Coverage.py / Vitest Coverage | Métricas de cobertura

</body></html><!--EndFragment-->



<!--StartFragment--><h1><span>4. Distribución del Equipo</span></h1>
Integrante | Responsabilidad
-- | --
Integrante 1 | Pruebas de autenticación frontend/backend
Integrante 2 | Gestión de usuarios
Integrante 3 | Gestión de pacientes
Integrante 4 | Sesiones de rehabilitación
Integrante 5 | Resultados, gráficas y PDF
Integrante 6 | Logs, validaciones y cobertura final

<!--EndFragment-->

<!--StartFragment--><h1><span>5. Actividades de Prueba</span></h1>
Actividad | Descripción
-- | --
Diseño de pruebas | Identificación de funciones y componentes críticos
Implementación frontend | Desarrollo de pruebas con Vitest y RTL
Implementación backend | Desarrollo de pruebas con Pytest
Ejecución | Verificación de resultados esperados
Corrección de errores | Solución de fallos encontrados
Reejecución | Validación posterior a correcciones
Cobertura | Revisión de porcentaje cubierto
Evidencias | Capturas y reportes de ejecución

<p class="isSelectedEnd"><span>Actualmente el frontend cuenta con 31 pruebas unitarias implementadas y ejecutándose correctamente.</span></p><div contenteditable="false"><hr></div><h1><span>7. Criterios de Aceptación</span></h1><p class="isSelectedEnd"><span>Las pruebas unitarias serán consideradas satisfactorias cuando:</span></p><ul data-spread="false"><li><span>Todas las pruebas críticas pasen correctamente.</span></li><li><span>No existan errores bloqueantes.</span></li><li><span>La cobertura mínima sea del 80%.</span></li><li><span>Las validaciones de formularios funcionen correctamente.</span></li><li><span>Los endpoints respondan según lo esperado.</span></li><li><span>Los componentes rendericen sin errores.</span></li><li><span>Los reportes PDF y métricas se generen correctamente.</span></li></ul><div contenteditable="false"><hr></div><h1><span>8. Evidencias</span></h1><p class="isSelectedEnd"><span>Las evidencias incluirán:</span></p><ul data-spread="false"><li><span>Capturas de consola con pruebas exitosas</span></li><li><span>Reportes de cobertura</span></li><li><span>Resultados de ejecución Vitest y Pytest</span></li><li><span>Historial de ejecución en GitHub Actions</span></li></ul><div contenteditable="false"><hr></div><h1></h1><!--EndFragment-->
</body>
</html>





