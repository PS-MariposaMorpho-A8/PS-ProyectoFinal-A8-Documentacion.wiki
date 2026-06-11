# Pruebas Unitarias de Backend
Las pruebas unitarias estaban en una carpeta en específico llamada Test, las carpetas de esta se clasificaron para obtener únicamente las pruebas unitarias; que en total fueron un total de 44. Estas pruebas se dividieron en los siguientes módulos módulos:

## 1. Módulo de Bootstrap de Base de Datos

Se encarga de preparar la base de datos para su uso, esto incluye migración de esquemas antiguos, copia de datos, eliminación de dependencias obsoletas y creación del usuario administrador inicial.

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

## 2. Módulo de Configuración

Gestiona la carga y validación de parámetros de configuración de la aplicación, como es la variable de entorno.

| Código     | Descripción                                     | Entrada              | Resultado Esperado                 |
|------------|-------------------------------------------------|----------------------|------------------------------------|
| PU-BACK-16 | Verificar prioridad de archivo .env             | Existe .env          | Retorna ruta de .env               |
| PU-BACK-17 | Verificar uso de .env.example como respaldo     | Existe .env.example  | Retorna ruta de .env.example       |
| PU-BACK-18 | Verificar ausencia de archivos de configuración | No existen archivos  | Retorna ()                         |
| PU-BACK-19 | Verificar normalización de DEBUG                | release, "dev", True | Convierte correctamente a booleano |

## 3. Módulo de Base de Datos

Administra la conexión con la base de datos, la creación de directorios para SQLite, la configuración de restricciones (Foreign Keys) y el manejo seguro de sesiones y transacciones.

| Código     | Descripción                         | Entrada                  | Resultado Esperado       |
|------------|-------------------------------------|--------------------------|--------------------------|
| PU-BACK-20 | Ignorar BD no SQLite                | URL PostgreSQL           | No ejecuta mkdir         |
| PU-BACK-21 | Ignorar SQLite en memoria           | sqlite:///:memory:       | No ejecuta mkdir         |
| PU-BACK-22 | Crear directorio para SQLite física | Ruta SQLite válida       | Ejecuta mkdir una vez    |
| PU-BACK-23 | Ignorar conexiones no SQLite        | DummyConnection          | Retorna None             |
| PU-BACK-24 | Activar claves foráneas             | Conexión SQLite          | foreign_keys = 1         |
| PU-BACK-25 | Realizar rollback ante error        | Excepción durante sesión | Ejecuta rollback y close |

## 4. Módulo de Generación de PDF

Permite la generación de documentos PDF.

| Código     | Descripción                    | Entrada                 | Resultado Esperado |
|------------|--------------------------------|-------------------------|--------------------|
| PU-BACK-26 | Generar PDF básico             | Título y líneas         | PDF válido         |
| PU-BACK-27 | Generar PDF desde plantilla    | Template y datos        | PDF generado       |
| PU-BACK-28 | Manejar ausencia de WeasyPrint | Dependencia inexistente | RuntimeError       |

## 5. Módulo de Seguridad

Implementa protección como la validación de contraseñas, generación de tokens para las sesiones y el poder recuperar la contraseña.

| Código     | Descripción                                                                            | Entrada                                             | Resultado Esperado                                                         |
|------------|----------------------------------------------------------------------------------------|-----------------------------------------------------|----------------------------------------------------------------------------|
| PU-BACK-29 | Rechazar contraseña corta                                                              | Ab1                                                 | HTTP 422                                                                   |
| PU-BACK-30 | Rechazar falta de mayúsculas                                                           | onlylowercase123                                    | HTTP 422                                                                   |
| PU-BACK-31 | Verificar hash válido                                                                  | Valida123                                           | Verificación exitosa                                                       |
| PU-BACK-32 | Soportar hash heredado                                                                 | hashed_clave                                        | Validación correcta                                                        |
| PU-BACK-33 | Rechazar hash inválido                                                                 | Formatos incorrectos                                |                                    FALSE                                   |
| PU-BACK-34 | Generar contraseña segura                                                              | Longitud 4                                          | ≥8 caracteres y complejidad                                                |
| PU-BACK-35 | Generar token de sesión                                                                | Ninguna                                             | Token y hash válidos                                                       |
| PU-BACK-36 | Validar token de recuperación                                                          | Token válido, alterado y expirado                   | Acepta válido y rechaza inválidos                                          |
| PU-BACK-37 | Verificar el rechazo de solicitudes sin credenciales de autenticación.                 | Credenciales nulas (None).                          | Genera una excepción HTTP 401 indicando ausencia de token Bearer.          |
| PU-BACK-38 | Verificar la resolución correcta del contexto autenticado a partir de un token válido. | Token abc.token y objeto de base de datos simulado. | Retorna el contexto autenticado resuelto por el servicio de autenticación. |

## 6. Módulo de Inicialización y Arranque del Sistema

Se encarga de ejecutar tareas necesarias al iniciar la aplicación, como carga del boostrap de la base de datos, carga de configuraciones y la limpieza o cierre de sesiones obsoletas.

| Código     | Descripción                                                                                                                      | Entrada                                                                                          | Resultado Esperado                                                                              |
|------------|----------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| PU-BACK-39 | Ejecutar bootstrap inicial                                                                                                       | Ejecución de main                                                                                | Llama bootstrap_database()                                                                      |
| PU-BACK-40 | Verificar que la función apply_sqlite_extras() cree correctamente las vistas e índices adicionales requeridos por la aplicación. | Base de datos SQLite en memoria con esquema inicial creado y ejecución de apply_sqlite_extras(). | Los objetos adicionales son creados correctamente y pueden ser consultados desde sqlite_master. |

## 7. Módulo de Manejo de Fecha y Hora

Proporciona funciones para obtener, convertir y calcular fechas y horas, incluyendo soporte para zonas horarias y duraciones.

| Código     | Descripción                            | Entrada                           | Resultado Esperado  |
|------------|----------------------------------------|-----------------------------------|---------------------|
| PU-BACK-41 | Verificar conversiones de fecha y hora | Fechas válidas, inválidas y nulas | Conversión correcta |

## 8. Módulo de Modelo de Usuario

Define la estructura y comportamiento de los usuarios del sistema, incluyendo propiedades y atributos asociados a la entidad usuario.

| Código     | Descripción                                                                                                                                                  | Entrada                                                                                      | Resultado Esperado                                                                 |
|------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| PU-BACK-42 | Verificar que el modelo de usuario calcule correctamente los valores de nombre, apellido, nombre completo y representación textual en diferentes escenarios. | Usuario con id=1, email="a@b.c" y los siguientes nombres: "First Last", "Only" y "" (vacío). | Propiedades first_name, last_name, full_name y representación textual del usuario. |

## 9. Módulo de Dependencias de API

Tiene la responsabilidad de proporcionar información y servicios comunes que los endpoints necesitan antes de ejecutar su lógica principal.

| Código     | Descripción                                                                              | Entrada                                             | Resultado Esperado                                                          |
|------------|------------------------------------------------------------------------------------------|-----------------------------------------------------|-----------------------------------------------------------------------------|
| PU-BACK-43 | Verificar la extracción correcta de IP y User-Agent desde una petición HTTP.             | Request con IP 127.0.0.1 y User-Agent pytest-agent. | Retorna un contexto con ip_address="127.0.0.1" y user_agent="pytest-agent". |
| PU-BACK-44 | Verificar la asignación de valores por defecto cuando no existe información del cliente. | Request sin cliente y sin cabeceras.                | Retorna un contexto con ip_address="0.0.0.0" y user_agent=None.             |

## Alcance de las pruebas

<img width="806" height="431" alt="image" src="https://github.com/user-attachments/assets/2846a8be-8b71-4e0d-8948-0254f711e407" />
