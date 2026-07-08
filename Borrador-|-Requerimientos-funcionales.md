# Documentación de Requisitos Funcionales
## Sistema de Rehabilitación ACV Pediátrica (Plataforma Web + Kinect + Unity)

**Versión:** 1.0
**Alcance:** MVP — No incluye integración con Sensing Health ni Emotiv, ni indicadores de conexión de dispositivos en tiempo real. Estas funcionalidades quedan explícitamente fuera de alcance del MVP.

---

## Índice de Módulos

1. Autenticación (AUTH)
2. Gestión de Usuarios (USR) — Superadmin
3. Dashboard de Administración (ADM) — Superadmin
4. Log de Trazabilidad (LOG)
5. Dashboard del Especialista (ESP)
6. Gestión de Pacientes (PAC)
7. Consentimiento Informado (CONS)
8. Configuración y Control de Sesión de Rehabilitación (SES)
9. Resultados de Sesión — Kinect (RES)
10. Historial de Sesiones (HIST)
11. Generación de Reporte PDF (REP)
12. Mi Cuenta (CTA)

---

## 1. Módulo: Autenticación (AUTH)

### RF-AUTH-001 — Inicio de sesión con diferenciación de rol
**Descripción:** El sistema permite a Superadmin y Especialista autenticarse mediante correo electrónico y contraseña. Tras validar las credenciales, el sistema identifica el rol del usuario y lo redirige al dashboard correspondiente.
**Actor:** Superadmin, Especialista, Sistema
**Precondiciones:**
- El usuario cuenta con una cuenta creada y activa en el sistema.
**Postcondiciones:**
- Se crea una sesión autenticada asociada al usuario y su rol.
- Se registra el evento de login en el log de trazabilidad.
**Criterios de aceptación:**
- Dado un correo y contraseña válidos de una cuenta activa, cuando el usuario envía el formulario, entonces el sistema lo redirige al dashboard correspondiente a su rol (Superadmin o Especialista).
- El sistema no debe permitir el acceso a rutas de un rol distinto al autenticado.
- La contraseña debe transmitirse y almacenarse de forma segura (nunca en texto plano).
- El formulario valida que ambos campos (email y contraseña) sean obligatorios antes de enviar la solicitud.

### RF-AUTH-002 — Manejo de error: credenciales inválidas
**Descripción:** Si el correo o la contraseña ingresados no coinciden con un usuario registrado, el sistema muestra un mensaje de error genérico sin especificar cuál de los dos campos es incorrecto.
**Actor:** Sistema
**Precondiciones:**
- El usuario se encuentra en la pantalla de login.
**Postcondiciones:**
- No se crea sesión.
- Se registra el intento fallido en el log de trazabilidad (usuario, IP, timestamp).
**Criterios de aceptación:**
- Dado un correo o contraseña incorrectos, cuando el usuario intenta iniciar sesión, entonces se muestra el mensaje "Credenciales inválidas" sin distinguir el campo erróneo.
- El sistema no revela si el correo existe o no en la base de datos.
- El intento fallido queda registrado en trazabilidad.

### RF-AUTH-003 — Manejo de error: cuenta inactiva
**Descripción:** Si las credenciales son correctas pero la cuenta fue desactivada por un Superadmin, el sistema impide el acceso y muestra un mensaje específico.
**Actor:** Sistema
**Precondiciones:**
- La cuenta existe y está marcada como inactiva.
**Postcondiciones:**
- No se crea sesión.
- Se registra el intento en el log de trazabilidad.
**Criterios de aceptación:**
- Dado un usuario con cuenta inactiva y credenciales correctas, cuando intenta iniciar sesión, entonces el sistema muestra el mensaje "Cuenta inactiva. Contacte al administrador" y no otorga acceso.

### RF-AUTH-004 — Recuperar contraseña
**Descripción:** El usuario puede solicitar el restablecimiento de su contraseña ingresando su correo electrónico. El sistema envía un enlace de recuperación con vigencia limitada.
**Actor:** Superadmin, Especialista, Sistema
**Precondiciones:**
- El usuario tiene una cuenta registrada en el sistema.
**Postcondiciones:**
- Se envía un correo con un enlace único y de un solo uso.
- Se registra la solicitud en el log de trazabilidad.
**Criterios de aceptación:**
- Dado un correo registrado, cuando el usuario solicita recuperación, entonces recibe un correo con un enlace de restablecimiento válido por un tiempo limitado (ej. 1 hora).
- Dado un correo no registrado, el sistema muestra un mensaje neutro (ej. "Si el correo existe, se enviará un enlace") para no revelar existencia de cuentas.
- El enlace expira automáticamente tras su uso o al vencer el tiempo límite.

### RF-AUTH-005 — Cambiar contraseña desde enlace de recuperación
**Descripción:** Al acceder al enlace recibido por correo, el usuario puede definir una nueva contraseña.
**Actor:** Superadmin, Especialista
**Precondiciones:**
- El enlace de recuperación es válido y no ha expirado.
**Postcondiciones:**
- La contraseña del usuario se actualiza.
- El enlace queda invalidado tras su uso.
- Se registra el cambio en trazabilidad.
**Criterios de aceptación:**
- El sistema exige que la nueva contraseña y su confirmación coincidan.
- El sistema valida requisitos mínimos de seguridad de contraseña (longitud mínima, combinación de caracteres).
- Una vez cambiada la contraseña, el enlace no puede reutilizarse.
- Se muestra confirmación de éxito y se redirige al login.

---

## 2. Módulo: Gestión de Usuarios (USR) — Superadmin

### RF-USR-001 — Listar usuarios con filtros
**Descripción:** El Superadmin visualiza un listado de todos los usuarios del sistema (especialistas y pacientes como entidades administrativas si aplica), con filtros por rol, estado y búsqueda por nombre.
**Actor:** Superadmin
**Precondiciones:**
- El Superadmin ha iniciado sesión.
**Postcondiciones:**
- Ninguna (operación de solo lectura).
**Criterios de aceptación:**
- La tabla muestra al menos: nombre, correo, rol, estado (activo/inactivo).
- El filtro por rol restringe correctamente los resultados mostrados.
- El filtro por estado (activo/inactivo) restringe correctamente los resultados.
- La búsqueda por nombre devuelve coincidencias parciales, no solo exactas.
- Los filtros pueden combinarse entre sí.

### RF-USR-002 — Crear usuario
**Descripción:** El Superadmin registra un nuevo usuario (Especialista) proporcionando nombre, correo, contraseña temporal y rol asignado.
**Actor:** Superadmin
**Precondiciones:**
- El Superadmin ha iniciado sesión.
- El correo ingresado no está previamente registrado.
**Postcondiciones:**
- Se crea un nuevo usuario en estado activo.
- Se registra la acción en el log de trazabilidad.
**Criterios de aceptación:**
- El sistema valida que todos los campos obligatorios (nombre, correo, contraseña temporal, rol) estén completos.
- El sistema valida formato de correo electrónico.
- El sistema impide crear un usuario con un correo ya registrado y muestra un error correspondiente.
- Al crear el usuario exitosamente, se muestra confirmación y el usuario aparece en el listado.
- La creación queda registrada en el log de trazabilidad con usuario responsable, entidad creada y timestamp.

### RF-USR-003 — Editar usuario
**Descripción:** El Superadmin modifica los datos personales y el rol de un usuario existente.
**Actor:** Superadmin
**Precondiciones:**
- El usuario a editar existe en el sistema.
**Postcondiciones:**
- Los datos del usuario se actualizan.
- Se registra la acción y los campos modificados en trazabilidad.
**Criterios de aceptación:**
- El formulario de edición se precarga con los datos actuales del usuario.
- El sistema valida los mismos campos obligatorios que en la creación.
- Al guardar, se muestra confirmación de éxito.
- El log de trazabilidad registra específicamente qué campos fueron modificados.

### RF-USR-004 — Activar / Desactivar cuenta de usuario
**Descripción:** El Superadmin puede cambiar el estado de una cuenta entre activo e inactivo, sin eliminar el registro.
**Actor:** Superadmin
**Precondiciones:**
- El usuario existe en el sistema.
**Postcondiciones:**
- El estado de la cuenta cambia.
- El usuario desactivado pierde la capacidad de iniciar sesión (ver RF-AUTH-003).
- Se registra la acción en trazabilidad.
**Criterios de aceptación:**
- El Superadmin puede desactivar una cuenta activa desde el listado o la ficha del usuario.
- El Superadmin puede reactivar una cuenta inactiva.
- Un usuario con sesión activa al momento de ser desactivado no puede realizar nuevas acciones tras la desactivación (se invalida la sesión o se bloquea en el siguiente request).
- La acción queda registrada con usuario responsable y timestamp.

### RF-USR-005 — Ver log de trazabilidad individual por usuario
**Descripción:** El Superadmin accede al historial de acciones de un usuario específico desde su ficha.
**Actor:** Superadmin
**Precondiciones:**
- El usuario consultado existe en el sistema.
**Postcondiciones:**
- Ninguna (operación de solo lectura).
**Criterios de aceptación:**
- El listado muestra únicamente eventos asociados al usuario seleccionado.
- Se muestran: acción, entidad afectada, fecha y hora.
- El listado está ordenado cronológicamente (más reciente primero) por defecto.

---

## 3. Módulo: Dashboard de Administración (ADM) — Superadmin

### RF-ADM-001 — Conteo de usuarios activos
**Descripción:** El dashboard muestra el número total de especialistas y pacientes activos en el sistema.
**Actor:** Superadmin, Sistema
**Precondiciones:**
- El Superadmin ha iniciado sesión.
**Postcondiciones:**
- Ninguna.
**Criterios de aceptación:**
- El conteo de especialistas activos coincide con el número real de usuarios con rol Especialista y estado activo.
- El conteo de pacientes activos coincide con el número real de pacientes no archivados.
- Los conteos se actualizan al recargar el dashboard.

### RF-ADM-002 — Accesos rápidos del dashboard
**Descripción:** El dashboard ofrece enlaces directos para crear un nuevo usuario y para ver el log de trazabilidad global.
**Actor:** Superadmin
**Precondiciones:**
- El Superadmin ha iniciado sesión.
**Postcondiciones:**
- Ninguna.
**Criterios de aceptación:**
- El acceso rápido "Crear usuario" redirige al formulario de creación (RF-USR-002).
- El acceso rápido "Ver logs" redirige al log de trazabilidad global (RF-LOG-006).

### RF-ADM-003 — Actividad reciente del sistema
**Descripción:** El dashboard muestra un resumen de las últimas acciones registradas en el sistema, a modo de vista previa del log global.
**Actor:** Superadmin, Sistema
**Precondiciones:**
- El Superadmin ha iniciado sesión.
**Postcondiciones:**
- Ninguna.
**Criterios de aceptación:**
- Se muestran las N acciones más recientes del sistema (ej. últimas 10), ordenadas de más reciente a más antigua.
- Cada entrada muestra al menos usuario, acción y timestamp.
- Un clic sobre la sección redirige al log de trazabilidad completo.

---

## 4. Módulo: Log de Trazabilidad (LOG)

### RF-LOG-001 — Registro automático de login/logout
**Descripción:** El sistema registra automáticamente cada evento de inicio y cierre de sesión, sin intervención del usuario.
**Actor:** Sistema
**Precondiciones:**
- Ninguna (evento disparado por acción del sistema).
**Postcondiciones:**
- Se crea un registro de trazabilidad.
**Criterios de aceptación:**
- Cada login exitoso genera un registro con usuario, rol, timestamp e IP de origen.
- Cada logout genera un registro equivalente.
- El registro se crea de forma inmediata y no requiere ninguna acción manual del usuario.

### RF-LOG-002 — Registro automático de creación/edición/archivado de paciente
**Descripción:** Toda acción sobre la entidad paciente queda registrada automáticamente.
**Actor:** Sistema
**Precondiciones:**
- Un Especialista realiza una acción sobre un paciente (crear, editar, archivar).
**Postcondiciones:**
- Se crea un registro de trazabilidad.
**Criterios de aceptación:**
- El registro incluye usuario responsable, paciente afectado, campos modificados (en caso de edición) y timestamp.
- El archivado de un paciente genera un registro diferenciado de la edición estándar.

### RF-LOG-003 — Registro automático de inicio de sesión de juego
**Descripción:** Cuando un Especialista lanza una sesión de rehabilitación, el sistema registra el evento automáticamente.
**Actor:** Sistema
**Precondiciones:**
- Se ha iniciado una sesión de juego (RF-SES-007).
**Postcondiciones:**
- Se crea un registro de trazabilidad.
**Criterios de aceptación:**
- El registro incluye especialista, paciente, parámetros configurados y timestamp de inicio.

### RF-LOG-004 — Registro automático de fin de sesión de juego
**Descripción:** Cuando finaliza una sesión de rehabilitación, el sistema registra el evento automáticamente.
**Actor:** Sistema
**Precondiciones:**
- Una sesión de juego estaba en curso.
**Postcondiciones:**
- Se crea un registro de trazabilidad.
**Criterios de aceptación:**
- El registro incluye especialista, paciente, duración real de la sesión y timestamp de finalización.
- La duración registrada corresponde al tiempo efectivo transcurrido (excluyendo pausas, si aplica).

### RF-LOG-005 — Registro automático de generación/descarga de reporte PDF
**Descripción:** Cada vez que se genera o descarga un reporte PDF, el sistema lo registra automáticamente.
**Actor:** Sistema
**Precondiciones:**
- Se ha generado o descargado un reporte (RF-REP-002).
**Postcondiciones:**
- Se crea un registro de trazabilidad.
**Criterios de aceptación:**
- El registro incluye especialista, paciente, sesión referenciada y timestamp.

### RF-LOG-006 — Visualización de log de trazabilidad global
**Descripción:** El Superadmin visualiza una tabla con todas las acciones registradas en el sistema, con filtros por usuario, tipo de acción y rango de fechas.
**Actor:** Superadmin
**Precondiciones:**
- El Superadmin ha iniciado sesión.
**Postcondiciones:**
- Ninguna (solo lectura).
**Criterios de aceptación:**
- La tabla muestra: usuario, rol, acción, entidad afectada, fecha y hora.
- El filtro por usuario restringe correctamente los resultados.
- El filtro por tipo de acción restringe correctamente los resultados.
- El filtro por rango de fechas restringe correctamente los resultados (fecha inicio ≤ evento ≤ fecha fin).
- Los filtros son combinables entre sí.
- La tabla soporta paginación cuando el volumen de registros es alto.

### RF-LOG-007 — Exportar log de trazabilidad
**Descripción:** El Superadmin puede exportar el log global (filtrado o completo) en formato CSV o PDF.
**Actor:** Superadmin
**Precondiciones:**
- El Superadmin se encuentra en la vista del log global.
**Postcondiciones:**
- Se genera un archivo descargable.
**Criterios de aceptación:**
- La exportación respeta los filtros activos al momento de exportar.
- El archivo CSV contiene las mismas columnas visibles en pantalla.
- El archivo PDF es legible y conserva la estructura tabular.
- La acción de exportación queda también registrada en trazabilidad.

### RF-LOG-008 — Visualización de log de trazabilidad propio (Especialista)
**Descripción:** El Especialista puede consultar únicamente su propio historial de acciones, sin acceso al log de otros usuarios.
**Actor:** Especialista
**Precondiciones:**
- El Especialista ha iniciado sesión.
**Postcondiciones:**
- Ninguna (solo lectura).
**Criterios de aceptación:**
- El listado muestra exclusivamente acciones realizadas por el Especialista autenticado.
- El sistema impide, mediante control de acceso, que un Especialista consulte el log de otro usuario (incluso manipulando la URL/ID).
- Se muestran las mismas columnas que en el log global (acción, entidad afectada, fecha y hora).

---

## 5. Módulo: Dashboard del Especialista (ESP)

### RF-ESP-001 — Lista de pacientes recientes
**Descripción:** El dashboard del Especialista muestra los pacientes con actividad más reciente asignados a él.
**Actor:** Especialista
**Precondiciones:**
- El Especialista ha iniciado sesión y tiene al menos un paciente asignado.
**Postcondiciones:**
- Ninguna.
**Criterios de aceptación:**
- Solo se muestran pacientes asignados al Especialista autenticado.
- El orden por defecto es por fecha de última actividad (más reciente primero).
- Un clic sobre un paciente redirige a su ficha individual (RF-PAC-005).

### RF-ESP-002 — Resumen de última sesión por paciente
**Descripción:** Para cada paciente listado, el dashboard muestra un resumen breve de su última sesión registrada.
**Actor:** Especialista, Sistema
**Precondiciones:**
- El paciente cuenta con al menos una sesión registrada.
**Postcondiciones:**
- Ninguna.
**Criterios de aceptación:**
- Se muestra al menos fecha y duración de la última sesión.
- Si el paciente no tiene sesiones previas, se muestra un estado equivalente a "Sin sesiones registradas".

### RF-ESP-003 — Accesos rápidos del dashboard
**Descripción:** El dashboard ofrece accesos directos para crear un nuevo paciente y para configurar una nueva sesión.
**Actor:** Especialista
**Precondiciones:**
- El Especialista ha iniciado sesión.
**Postcondiciones:**
- Ninguna.
**Criterios de aceptación:**
- El acceso "Nuevo paciente" redirige al formulario de creación de paciente (RF-PAC-002).
- El acceso "Nueva sesión" redirige a la pantalla de selección de paciente para sesión (RF-SES-001).

---

## 6. Módulo: Gestión de Pacientes (PAC)

### RF-PAC-001 — Listar pacientes asignados con búsqueda y filtro
**Descripción:** El Especialista visualiza el listado de pacientes bajo su cargo, con búsqueda por nombre y filtro por estado (activo/archivado).
**Actor:** Especialista
**Precondiciones:**
- El Especialista ha iniciado sesión.
**Postcondiciones:**
- Ninguna.
**Criterios de aceptación:**
- Solo se listan pacientes asignados al Especialista autenticado.
- La búsqueda por nombre devuelve coincidencias parciales.
- El filtro por estado restringe correctamente los resultados entre activos y archivados.

### RF-PAC-002 — Crear paciente
**Descripción:** El Especialista registra un nuevo paciente con sus datos personales, clínicos y de contacto.
**Actor:** Especialista
**Precondiciones:**
- El Especialista ha iniciado sesión.
**Postcondiciones:**
- Se crea un nuevo paciente en estado activo, asociado al Especialista.
- Se registra la acción en trazabilidad (RF-LOG-002).
**Criterios de aceptación:**
- El formulario exige como mínimo: nombre completo, fecha de nacimiento, diagnóstico y datos de contacto.
- El sistema valida que la fecha de nacimiento corresponda a un rango de edad pediátrico (4 a 17 años) y muestra un error si no aplica.
- El campo de observaciones es opcional.
- Al guardar, el paciente queda visible en el listado del Especialista que lo creó.

### RF-PAC-003 — Editar paciente
**Descripción:** El Especialista modifica los datos de un paciente existente.
**Actor:** Especialista
**Precondiciones:**
- El paciente existe y está asignado al Especialista.
**Postcondiciones:**
- Los datos del paciente se actualizan.
- Se registra la acción y los campos modificados en trazabilidad.
**Criterios de aceptación:**
- El formulario se precarga con los datos actuales del paciente.
- Se aplican las mismas validaciones que en la creación (RF-PAC-002).
- Al guardar, se muestra confirmación de éxito.

### RF-PAC-004 — Archivar paciente
**Descripción:** El Especialista puede archivar un paciente para retirarlo del listado activo sin eliminar su historial clínico.
**Actor:** Especialista
**Precondiciones:**
- El paciente existe y está en estado activo.
**Postcondiciones:**
- El paciente cambia a estado "archivado".
- El historial de sesiones y datos clínicos del paciente se conservan íntegramente.
- Se registra la acción en trazabilidad.
**Criterios de aceptación:**
- El sistema solicita confirmación explícita antes de archivar.
- Un paciente archivado no aparece en el listado por defecto (solo si se filtra explícitamente por "archivado").
- No existe opción de "eliminar" definitivamente al paciente en ninguna pantalla.
- El sistema impide configurar o lanzar nuevas sesiones para un paciente archivado.

### RF-PAC-005 — Ver ficha individual del paciente
**Descripción:** El Especialista accede a una vista consolidada con los datos personales, clínicos y el estado del paciente.
**Actor:** Especialista
**Precondiciones:**
- El paciente existe y está asignado al Especialista.
**Postcondiciones:**
- Ninguna (solo lectura).
**Criterios de aceptación:**
- Se muestran todos los datos capturados en la creación/edición del paciente.
- Se muestra el estado de consentimiento informado del paciente (registrado / no registrado) (ver módulo CONS).
- Desde la ficha se puede acceder a editar o archivar al paciente.

### RF-PAC-006 — Historial de sesiones en ficha del paciente
**Descripción:** La ficha del paciente incluye un listado cronológico de sus sesiones anteriores.
**Actor:** Especialista, Sistema
**Precondiciones:**
- El paciente cuenta con al menos una sesión registrada (para mostrar contenido; si no, se muestra estado vacío).
**Postcondiciones:**
- Ninguna.
**Criterios de aceptación:**
- El listado está ordenado de la sesión más reciente a la más antigua.
- Cada ítem muestra al menos fecha y duración, con acceso directo a la vista de resultados (RF-HIST-003).

### RF-PAC-007 — Gráfica de evolución general del paciente
**Descripción:** La ficha del paciente incluye una gráfica que resume la evolución del paciente a lo largo de sus sesiones (basada en datos Kinect).
**Actor:** Sistema
**Precondiciones:**
- El paciente cuenta con al menos dos sesiones registradas con datos válidos.
**Postcondiciones:**
- Ninguna.
**Criterios de aceptación:**
- La gráfica utiliza como eje horizontal la fecha de cada sesión.
- Si el paciente tiene menos de dos sesiones, se muestra un mensaje indicando que aún no hay suficientes datos para mostrar evolución.
- Los datos representados corresponden a los mismos valores capturados en RF-RES-002.

---

## 7. Módulo: Consentimiento Informado (CONS)

### RF-CONS-001 — Subir documento de consentimiento informado
**Descripción:** El Especialista sube un archivo escaneado (PDF/imagen) del consentimiento informado firmado en papel por el tutor o representante legal del paciente.
**Actor:** Especialista
**Precondiciones:**
- El paciente existe en el sistema.
**Postcondiciones:**
- El documento queda almacenado y asociado al paciente.
- Se registra la acción en el log de trazabilidad (usuario, paciente, timestamp).
**Criterios de aceptación:**
- El sistema acepta únicamente formatos definidos (ej. PDF, JPG, PNG) y rechaza otros con un mensaje de error.
- El sistema valida un tamaño máximo de archivo y muestra error si se excede.
- Tras la carga exitosa, el estado de consentimiento del paciente cambia a "Registrado".
- El sistema exige nombre del tutor/representante legal y fecha de firma como metadata obligatoria asociada al archivo.

### RF-CONS-002 — Registrar metadata del consentimiento
**Descripción:** Al subir el documento, el sistema captura y almacena información adicional: quién realizó la carga, nombre del tutor/representante, fecha de firma y fecha de carga.
**Actor:** Sistema
**Precondiciones:**
- Se está ejecutando RF-CONS-001.
**Postcondiciones:**
- La metadata queda asociada de forma permanente al documento y al paciente.
**Criterios de aceptación:**
- La metadata es visible al consultar el documento (RF-CONS-003).
- La fecha de carga se genera automáticamente por el sistema (no editable por el usuario).

### RF-CONS-003 — Visualizar / descargar consentimiento almacenado
**Descripción:** El Especialista puede consultar y descargar el documento de consentimiento vigente de un paciente desde su ficha.
**Actor:** Especialista
**Precondiciones:**
- El paciente cuenta con al menos un documento de consentimiento cargado.
**Postcondiciones:**
- Ninguna (solo lectura/descarga).
**Criterios de aceptación:**
- Se muestra el documento vigente junto con su metadata (tutor, fecha de firma, fecha de carga, usuario que lo registró).
- El botón de descarga entrega el archivo original sin alteraciones.

### RF-CONS-004 — Bloquear inicio de sesión sin consentimiento válido
**Descripción:** El sistema impide lanzar una sesión de rehabilitación (RF-SES-007) para un paciente que no tenga un consentimiento informado registrado.
**Actor:** Sistema
**Precondiciones:**
- Se intenta iniciar una sesión de juego para un paciente.
**Postcondiciones:**
- La sesión no se inicia si no hay consentimiento registrado.
**Criterios de aceptación:**
- Si el paciente no tiene consentimiento registrado, el botón de "Iniciar sesión" (RF-SES-007) se muestra deshabilitado o la acción es rechazada con un mensaje explicativo.
- El mensaje indica claramente al Especialista que debe cargar el consentimiento antes de continuar, con acceso directo a RF-CONS-001.

### RF-CONS-005 — Reemplazar / actualizar documento de consentimiento
**Descripción:** El Especialista puede cargar una nueva versión del consentimiento informado, conservando el historial de versiones anteriores.
**Actor:** Especialista
**Precondiciones:**
- El paciente ya cuenta con al menos un documento de consentimiento previo.
**Postcondiciones:**
- Se almacena la nueva versión como vigente.
- La versión anterior se conserva en el historial, no se elimina.
- Se registra la acción en trazabilidad.
**Criterios de aceptación:**
- Al consultar el historial de consentimientos, se listan todas las versiones cargadas con su fecha de carga y usuario responsable.
- Solo la versión más reciente se considera "vigente" para efectos de RF-CONS-004.

---

## 8. Módulo: Configuración y Control de Sesión de Rehabilitación (SES)

### RF-SES-001 — Selección del paciente para nueva sesión
**Descripción:** El Especialista selecciona, desde su listado de pacientes activos, a quién corresponderá la nueva sesión a configurar.
**Actor:** Especialista
**Precondiciones:**
- El Especialista tiene al menos un paciente activo asignado.
**Postcondiciones:**
- Ninguna (avanza al siguiente paso de configuración).
**Criterios de aceptación:**
- Solo se listan pacientes en estado activo (no archivados).
- La selección permite avanzar a la configuración de parámetros (RF-SES-002).

### RF-SES-002 — Configurar parámetros de sesión
**Descripción:** El Especialista define los parámetros de la sesión de rehabilitación: duración, nivel de dificultad y umbrales de movimiento (Kinect).
**Actor:** Especialista
**Precondiciones:**
- Se ha seleccionado un paciente (RF-SES-001).
**Postcondiciones:**
- Los parámetros quedan definidos para ser usados en la sesión a lanzar.
**Criterios de aceptación:**
- El sistema exige valores válidos para duración (numérico, mayor a cero).
- El nivel de dificultad se selecciona de un conjunto predefinido de opciones.
- Los umbrales de movimiento aceptan valores dentro de un rango válido definido por el sistema; valores fuera de rango generan error de validación.

### RF-SES-003 — Guardar configuración como plantilla
**Descripción:** El Especialista puede guardar un conjunto de parámetros como plantilla reutilizable para futuras sesiones.
**Actor:** Especialista
**Precondiciones:**
- Se han definido parámetros válidos (RF-SES-002).
**Postcondiciones:**
- La plantilla queda almacenada y disponible para el Especialista.
**Criterios de aceptación:**
- El sistema exige un nombre único para la plantilla por Especialista.
- La plantilla guardada aparece disponible en RF-SES-004 inmediatamente después de guardarse.

### RF-SES-004 — Cargar plantilla existente
**Descripción:** El Especialista puede seleccionar una plantilla previamente guardada para prellenar los parámetros de una nueva sesión.
**Actor:** Especialista
**Precondiciones:**
- Existe al menos una plantilla guardada por el Especialista.
**Postcondiciones:**
- Los campos de configuración de sesión se completan automáticamente con los valores de la plantilla.
**Criterios de aceptación:**
- Al seleccionar una plantilla, todos los campos correspondientes se prellenan correctamente.
- El Especialista puede modificar los valores prellenados antes de continuar, sin alterar la plantilla original.

### RF-SES-005 — Pantalla de pre-sesión
**Descripción:** Antes de lanzar Unity, el sistema muestra una pantalla de confirmación con los datos del paciente y los parámetros configurados.
**Actor:** Especialista, Sistema
**Precondiciones:**
- Se han definido los parámetros de sesión (RF-SES-002).
**Postcondiciones:**
- Ninguna (avanza al inicio de sesión si se confirma).
**Criterios de aceptación:**
- Se muestran: nombre del paciente, duración, nivel de dificultad y umbrales configurados.
- El Especialista puede regresar a modificar parámetros antes de confirmar.
- El botón "Iniciar" solo está disponible si el paciente cuenta con consentimiento informado vigente (RF-CONS-004).

### RF-SES-006 — Iniciar sesión (lanzar Unity)
**Descripción:** Al confirmar en la pantalla de pre-sesión, el sistema lanza la aplicación Unity con los parámetros configurados.
**Actor:** Especialista, Sistema
**Precondiciones:**
- Se completó RF-SES-005 con confirmación del Especialista.
- El paciente cuenta con consentimiento informado vigente.
**Postcondiciones:**
- Se inicia la sesión de juego terapéutico.
- Se registra el evento en trazabilidad (RF-LOG-003).
**Criterios de aceptación:**
- El sistema envía los parámetros configurados a Unity antes de lanzar la aplicación.
- El sistema transiciona a la pantalla de "sesión en curso" (RF-SES-007) inmediatamente tras el lanzamiento.

### RF-SES-007 — Sesión en curso: temporizador, pausa y término
**Descripción:** Durante la sesión activa, el Especialista visualiza un temporizador y puede pausar o terminar la sesión manualmente.
**Actor:** Especialista, Sistema
**Precondiciones:**
- Una sesión de juego está en curso (RF-SES-006 ejecutado).
**Postcondiciones:**
- La sesión puede quedar pausada o finalizada según la acción del Especialista.
**Criterios de aceptación:**
- El temporizador incrementa en tiempo real reflejando el tiempo transcurrido.
- El botón "Pausar" detiene el conteo y permite reanudar la sesión.
- El botón "Terminar" finaliza la sesión y solicita confirmación antes de ejecutarse.
- El tiempo en pausa no se contabiliza como duración efectiva de la sesión (ver RF-LOG-004).

### RF-SES-008 — Confirmación de fin de sesión
**Descripción:** Al terminar una sesión, el sistema solicita confirmación y muestra un resumen breve antes de redirigir a los resultados.
**Actor:** Especialista, Sistema
**Precondiciones:**
- El Especialista presionó "Terminar" en la sesión en curso.
**Postcondiciones:**
- La sesión queda marcada como finalizada.
- Se registra el evento de fin de sesión (RF-LOG-004).
**Criterios de aceptación:**
- El sistema no finaliza la sesión sin confirmación explícita del Especialista.
- Tras confirmar, el sistema redirige automáticamente a la vista de resultados de la sesión (RF-RES-001).

---

## 9. Módulo: Resultados de Sesión — Kinect (RES)

### RF-RES-001 — Resumen general de la sesión
**Descripción:** La vista de resultados muestra un resumen con duración y fecha de la sesión finalizada.
**Actor:** Especialista, Sistema
**Precondiciones:**
- Existe una sesión finalizada (RF-SES-008).
**Postcondiciones:**
- Ninguna (solo lectura).
**Criterios de aceptación:**
- La duración mostrada corresponde a la duración efectiva registrada (excluyendo pausas).
- La fecha mostrada corresponde a la fecha real de ejecución de la sesión.

### RF-RES-002 — Gráfica de centro de masa en el tiempo (Kinect)
**Descripción:** El sistema presenta una gráfica que muestra la evolución del centro de masa del paciente durante la sesión, con base en los datos capturados por el Kinect.
**Actor:** Sistema
**Precondiciones:**
- La sesión cuenta con datos válidos capturados por el Kinect.
**Postcondiciones:**
- Ninguna (solo lectura).
**Criterios de aceptación:**
- El eje horizontal representa el tiempo transcurrido de la sesión.
- El eje vertical representa los valores de centro de masa capturados.
- Si no existen datos válidos para la sesión, se muestra un estado indicando ausencia de datos, en lugar de una gráfica vacía sin contexto.

### RF-RES-003 — Comparativa con sesión anterior del mismo paciente
**Descripción:** El sistema permite comparar visualmente los resultados de la sesión actual con la sesión inmediatamente anterior del mismo paciente.
**Actor:** Sistema
**Precondiciones:**
- El paciente cuenta con al menos una sesión previa a la actual.
**Postcondiciones:**
- Ninguna (solo lectura).
**Criterios de aceptación:**
- La comparativa muestra al menos duración y datos de centro de masa de ambas sesiones en un mismo contexto visual.
- Si no existe sesión anterior, el sistema indica explícitamente que no hay datos previos para comparar.

### RF-RES-004 — Notas clínicas del especialista
**Descripción:** El Especialista puede registrar y editar notas clínicas asociadas a la sesión.
**Actor:** Especialista
**Precondiciones:**
- La sesión está finalizada.
**Postcondiciones:**
- Las notas quedan almacenadas asociadas a la sesión.
**Criterios de aceptación:**
- El campo de notas admite texto libre y permite guardarse de forma independiente al resto de la vista.
- Las notas quedan editables en visitas posteriores a la vista de resultados.
- Un cambio en las notas no altera ni recalcula los datos de la sesión (duración, gráficas).

### RF-RES-005 — Generar reporte PDF desde resultados
**Descripción:** Desde la vista de resultados, el Especialista puede iniciar la generación del reporte PDF de la sesión.
**Actor:** Especialista
**Precondiciones:**
- La sesión está finalizada y cuenta con datos de resultados.
**Postcondiciones:**
- Se inicia el flujo de generación de reporte (ver módulo REP).
**Criterios de aceptación:**
- El botón "Generar reporte" redirige a la previsualización del reporte (RF-REP-001) con los datos de la sesión actual precargados.

---

## 10. Módulo: Historial de Sesiones (HIST)

### RF-HIST-001 — Listar sesiones por paciente
**Descripción:** El Especialista visualiza todas las sesiones registradas de un paciente, ordenadas por fecha.
**Actor:** Especialista
**Precondiciones:**
- El paciente cuenta con al menos una sesión registrada.
**Postcondiciones:**
- Ninguna (solo lectura).
**Criterios de aceptación:**
- El listado por defecto se ordena de la sesión más reciente a la más antigua.
- Cada ítem muestra al menos fecha y duración de la sesión.

### RF-HIST-002 — Filtrar historial por rango de fechas
**Descripción:** El Especialista puede filtrar el historial de sesiones de un paciente indicando una fecha de inicio y una fecha de fin.
**Actor:** Especialista
**Precondiciones:**
- El Especialista se encuentra en el historial de sesiones de un paciente.
**Postcondiciones:**
- Ninguna.
**Criterios de aceptación:**
- El filtro muestra únicamente sesiones cuya fecha esté dentro del rango indicado (inclusive).
- Si no existen sesiones dentro del rango, se muestra un estado vacío explícito.
- El sistema valida que la fecha de inicio no sea posterior a la fecha de fin.

### RF-HIST-003 — Acceso directo a vista de resultados
**Descripción:** Desde cualquier ítem del historial, el Especialista puede acceder directamente a la vista de resultados de esa sesión específica.
**Actor:** Especialista
**Precondiciones:**
- Existe al menos una sesión en el historial.
**Postcondiciones:**
- Ninguna (navegación).
**Criterios de aceptación:**
- Al hacer clic en una sesión del historial, el sistema redirige a la vista de resultados (RF-RES-001) correspondiente exactamente a esa sesión seleccionada.

---

## 11. Módulo: Generación de Reporte PDF (REP)

### RF-REP-001 — Previsualización del reporte
**Descripción:** Antes de exportar, el sistema muestra una previsualización del reporte con todo el contenido que incluirá.
**Actor:** Especialista, Sistema
**Precondiciones:**
- Se accede desde una sesión finalizada con resultados disponibles.
**Postcondiciones:**
- Ninguna (previsualización, no genera aún el archivo final).
**Criterios de aceptación:**
- La previsualización incluye: datos del paciente, datos del especialista, parámetros de la sesión, gráfica de centro de masa (Kinect), comparativa con sesión anterior (si existe) y notas clínicas.
- El contenido mostrado en la previsualización coincide exactamente con el contenido del PDF final exportado.

### RF-REP-002 — Exportar / descargar reporte PDF
**Descripción:** El Especialista confirma y descarga el reporte en formato PDF.
**Actor:** Especialista, Sistema
**Precondiciones:**
- Se completó la previsualización (RF-REP-001).
**Postcondiciones:**
- Se genera y descarga un archivo PDF.
- Se registra la acción en trazabilidad (RF-LOG-005).
**Criterios de aceptación:**
- El archivo PDF descargado corresponde exactamente al contenido mostrado en la previsualización.
- El nombre del archivo permite identificar al paciente y la fecha de la sesión.
- Cada descarga genera un nuevo registro en trazabilidad, incluso si se trata del mismo reporte descargado más de una vez.

### RF-REP-003 — Trazabilidad de generación de reporte
**Descripción:** El sistema garantiza que toda generación o descarga de reporte quede vinculada a un registro de trazabilidad verificable.
**Actor:** Sistema
**Precondiciones:**
- Se ejecuta RF-REP-002.
**Postcondiciones:**
- Se crea un registro de trazabilidad inmutable.
**Criterios de aceptación:**
- El registro contiene: especialista que generó el reporte, paciente, sesión referenciada y timestamp exacto.
- El registro es consultable desde el log individual del especialista (RF-LOG-008) y desde el log global (RF-LOG-006).

---

## 12. Módulo: Mi Cuenta (CTA)

### RF-CTA-001 — Ver y editar datos de perfil
**Descripción:** Cualquier usuario autenticado puede consultar y actualizar sus propios datos personales de perfil.
**Actor:** Superadmin, Especialista
**Precondiciones:**
- El usuario ha iniciado sesión.
**Postcondiciones:**
- Los datos de perfil se actualizan.
- Se registra la acción en trazabilidad.
**Criterios de aceptación:**
- El usuario solo puede editar su propio perfil, no el de terceros.
- El formulario valida los mismos campos obligatorios definidos en la creación de usuario (RF-USR-002), donde apliquen.
- El usuario no puede modificar su propio rol desde esta pantalla.

### RF-CTA-002 — Cambiar contraseña (usuario autenticado)
**Descripción:** El usuario autenticado puede cambiar su contraseña ingresando la contraseña actual y la nueva.
**Actor:** Superadmin, Especialista
**Precondiciones:**
- El usuario ha iniciado sesión.
**Postcondiciones:**
- La contraseña se actualiza.
- Se registra la acción en trazabilidad.
**Criterios de aceptación:**
- El sistema exige la contraseña actual correcta antes de permitir el cambio.
- El sistema valida que la nueva contraseña cumpla los requisitos mínimos de seguridad (mismos que RF-AUTH-005).
- Tras el cambio exitoso, se muestra confirmación al usuario.

### RF-CTA-003 — Ver log de trazabilidad propio
**Descripción:** Desde "Mi cuenta", el usuario accede a su propio historial de acciones registradas en el sistema.
**Actor:** Superadmin, Especialista
**Precondiciones:**
- El usuario ha iniciado sesión.
**Postcondiciones:**
- Ninguna (solo lectura).
**Criterios de aceptación:**
- Este acceso reutiliza la misma funcionalidad descrita en RF-LOG-008 (para Especialista) o equivalente para Superadmin.
- El usuario solo visualiza eventos donde él mismo es el actor.

---

## Resumen de Trazabilidad de Eventos (Referencia Cruzada)

| Evento | Requisito que lo genera | Datos registrados |
|---|---|---|
| Login / Logout | RF-AUTH-001, RF-AUTH-002, RF-AUTH-003 | Usuario, rol, timestamp, IP |
| Crear / Editar / Archivar paciente | RF-PAC-002, RF-PAC-003, RF-PAC-004 | Usuario, paciente afectado, campos modificados, timestamp |
| Subir / Reemplazar consentimiento informado | RF-CONS-001, RF-CONS-005 | Usuario, paciente, tutor/representante, fecha de firma, timestamp de carga |
| Inicio de sesión de juego | RF-SES-006 | Especialista, paciente, parámetros configurados, timestamp |
| Fin de sesión de juego | RF-SES-008 | Especialista, paciente, duración real, timestamp |
| Generar / descargar reporte PDF | RF-REP-002 | Especialista, paciente, sesión referenciada, timestamp |

---

## Notas de Alcance (Fuera del MVP)

Las siguientes funcionalidades mencionadas en el documento original **fueron excluidas por completo** del alcance de este MVP y no cuentan con requisitos formales en este documento:
- Integración con dispositivo Sensing Health (Centro de Presión — CoP).
- Integración con dispositivo Emotiv (indicadores de affective computing: atención, engagement, frustración, relajación, excitación).
- Indicador en tiempo real del estado de conexión de dispositivos (conectado / desconectado / error).