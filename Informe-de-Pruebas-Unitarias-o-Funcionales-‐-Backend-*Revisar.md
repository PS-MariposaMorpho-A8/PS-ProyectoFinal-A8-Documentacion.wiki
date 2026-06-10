# Pruebas Unitarias de Caja negra de Backend
Las pruebas unitarias estaban en una carpeta en específico llamada Test, en total se encontraron 119 pruebas de las cuales se clasificaron para obtener únicamente las pruebas unitarias, se dividieron en módulos:

##Módulo de Bootstrap de Base de Datos

| Código     | Descripción                                 | Entrada                                    | Resultado Esperado                                          |
|------------|---------------------------------------------|--------------------------------------------|-------------------------------------------------------------|
| UT-BTS-001 | Orquestar bootstrap completo                | Ejecución de bootstrap_database()          | Se invocan todas las funciones necesarias de inicialización |
| UT-BTS-002 | Detectar esquema ya migrado                 | Existe tabla users_legacy                  | El método finaliza sin modificar el esquema                 |
| UT-BTS-003 | Renombrar tabla users antigua               | Tabla users con columnas faltantes         | La tabla es renombrada a users_legacy                       |
| UT-BTS-004 | Eliminar dependencias heredadas             | Existen FK hacia users_legacy              | Se eliminan tablas dependientes                             |
| UT-BTS-005 | Manejar ausencia de tabla legacy            | No existe users_legacy                     | No se realiza ninguna copia                                 |
| UT-BTS-006 | Migrar usuarios heredados                   | Registros existentes en users_legacy       | Los usuarios son copiados correctamente                     |
| UT-BTS-007 | Evitar duplicados                           | Usuarios ya migrados                       | No se insertan registros duplicados                         |
| UT-BTS-008 | Detectar referencias heredadas              | FK apuntando a users_legacy                | Retorna True                                                |
| UT-BTS-009 | Verificar ausencia de referencias heredadas | Sin FK hacia users_legacy                  | Retorna False                                               |
| UT-BTS-010 | Eliminar tablas dependientes                | Ejecución del método                       | Se ejecutan todas las sentencias DROP                       |
| UT-BTS-011 | Procesar nombres heredados                  | Nombre completo, email o nombre simple     | Se generan correctamente nombre y apellido                  |
| UT-BTS-012 | Validar configuración mínima                | Configuración incompleta                   | No se crea usuario administrador                            |
| UT-BTS-013 | Verificar existencia del rol                | Rol SuperAdmin inexistente                 | No se crea usuario                                          |
| UT-BTS-014 | Actualizar administrador existente          | Usuario administrador ya registrado        | Los datos del usuario son actualizados                      |
| UT-BTS-015 | Crear administrador inicial                 | Usuario inexistente y configuración válida | Se crea un nuevo usuario administrador                      |

##Módulo de Configuración



##Módulo de Base de Datos
##Módulo de Generación de PDF
##Módulo de Seguridad
##Módulo de Inicialización y Arranque del Sistema
##Módulo de Manejo de Fecha y Hora
##Módulo de Modelo de Usuario
##Módulo de Dependencias de API
