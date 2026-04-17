# Requirements Document

## Introduction

API Marketplace es una plataforma centralizada que permite a desarrolladores y equipos descubrir, explorar, contratar y consumir APIs internas y externas de la organización. El sistema provee autenticación segura con múltiples roles, un catálogo navegable de APIs, documentación interactiva con capacidad de prueba (try-out), gestión de API Keys con control de tasa, y un sistema de notificaciones por usuario. El backend se construye en Node.js con Express y PostgreSQL como base de datos, siguiendo una arquitectura modular.

---

## Glossary

- **API_Marketplace**: El sistema completo descrito en este documento.
- **Auth_Service**: Módulo responsable del registro, login, emisión de tokens JWT y gestión de 2FA.
- **Catalog_Service**: Módulo responsable de listar, filtrar y buscar APIs registradas.
- **API_Detail_Service**: Módulo responsable de exponer el detalle, versiones, documentación, try-out, vigencia y contratación de una API.
- **APIKey_Service**: Módulo responsable de generar, revocar y validar API Keys por usuario.
- **Notification_Service**: Módulo responsable de crear, almacenar y entregar notificaciones a usuarios.
- **Rate_Limiter**: Componente que controla la cantidad de peticiones permitidas por API Key en una ventana de tiempo.
- **User**: Persona registrada en el sistema con un rol asignado.
- **Role**: Nivel de acceso de un usuario. Valores posibles: `DEV`, `INTERMEDIO`, `ALIADO`, `ADMIN`.
- **API_Entry**: Registro de una API en el catálogo, compuesto por: dominio, nombre, departamento, versión, URL base y producto asociado.
- **API_Version**: Versión específica de una API_Entry, con su propia documentación y estado de vigencia.
- **API_Key**: Credencial única generada por el sistema para que un usuario consuma una API contratada.
- **JWT**: JSON Web Token emitido por Auth_Service para autenticar sesiones.
- **2FA**: Autenticación de dos factores basada en TOTP (Time-based One-Time Password).
- **Try_Out**: Funcionalidad que permite ejecutar peticiones HTTP a una API directamente desde la plataforma.
- **Curl_Export**: Representación de una petición HTTP en formato cURL lista para copiar y ejecutar en terminal.
- **Subscription**: Relación entre un User y una API_Entry que habilita el uso de la API mediante una API_Key.
- **Notification**: Mensaje dirigido a un User generado por eventos del sistema.

---

## Requirements

### Requirement 1: Registro de usuarios

**User Story:** Como visitante, quiero registrarme en la plataforma, para poder acceder al catálogo y contratar APIs.

#### Acceptance Criteria

1. WHEN un visitante envía nombre, correo electrónico y contraseña válidos, THE Auth_Service SHALL crear una cuenta de usuario con rol `DEV` por defecto y retornar un mensaje de confirmación.
2. WHEN un visitante envía un correo electrónico ya registrado, THE Auth_Service SHALL retornar un error con código HTTP 409 y el mensaje "El correo ya está registrado".
3. WHEN un visitante envía una contraseña con menos de 8 caracteres, THE Auth_Service SHALL retornar un error con código HTTP 400 y el mensaje "La contraseña debe tener al menos 8 caracteres".
4. THE Auth_Service SHALL almacenar la contraseña como hash usando bcrypt con un factor de costo mínimo de 12.

---

### Requirement 2: Login y emisión de JWT

**User Story:** Como usuario registrado, quiero iniciar sesión con mis credenciales, para obtener un token de acceso y usar la plataforma.

#### Acceptance Criteria

1. WHEN un usuario envía correo electrónico y contraseña correctos, THE Auth_Service SHALL retornar un JWT firmado con expiración de 1 hora y un refresh token con expiración de 7 días.
2. WHEN un usuario envía credenciales incorrectas, THE Auth_Service SHALL retornar un error con código HTTP 401 y el mensaje "Credenciales inválidas".
3. WHEN un usuario con 2FA habilitado completa el login con credenciales correctas, THE Auth_Service SHALL requerir el código TOTP antes de emitir el JWT.
4. THE JWT SHALL contener los campos: `userId`, `email`, `role` y `exp`.
5. WHEN un refresh token válido es enviado al endpoint de renovación, THE Auth_Service SHALL emitir un nuevo JWT sin requerir credenciales.
6. WHEN un refresh token expirado o inválido es enviado, THE Auth_Service SHALL retornar un error con código HTTP 401.

---

### Requirement 3: Autenticación de dos factores (2FA)

**User Story:** Como usuario, quiero habilitar 2FA en mi cuenta, para aumentar la seguridad de mi acceso.

#### Acceptance Criteria

1. WHEN un usuario autenticado solicita habilitar 2FA, THE Auth_Service SHALL generar un secreto TOTP y retornar un código QR en formato base64 compatible con aplicaciones TOTP estándar.
2. WHEN un usuario envía un código TOTP válido para confirmar la activación, THE Auth_Service SHALL marcar el 2FA como habilitado en la cuenta del usuario.
3. WHEN un usuario envía un código TOTP inválido o expirado durante el login, THE Auth_Service SHALL retornar un error con código HTTP 401 y el mensaje "Código 2FA inválido".
4. WHEN un usuario autenticado solicita deshabilitar 2FA, THE Auth_Service SHALL requerir el código TOTP actual antes de desactivarlo.

---

### Requirement 4: Gestión de roles

**User Story:** Como administrador, quiero asignar y modificar roles de usuarios, para controlar el nivel de acceso a la plataforma.

#### Acceptance Criteria

1. THE API_Marketplace SHALL soportar exactamente cuatro roles: `DEV`, `INTERMEDIO`, `ALIADO` y `ADMIN`.
2. WHEN un usuario con rol `ADMIN` envía una solicitud de cambio de rol para otro usuario, THE Auth_Service SHALL actualizar el rol del usuario objetivo y retornar el perfil actualizado.
3. WHEN un usuario sin rol `ADMIN` intenta cambiar el rol de cualquier usuario, THE Auth_Service SHALL retornar un error con código HTTP 403 y el mensaje "Acceso denegado".
4. WHILE un usuario tiene rol `DEV`, THE API_Marketplace SHALL restringir el acceso a funcionalidades exclusivas de roles superiores.

---

### Requirement 5: Catálogo de APIs

**User Story:** Como usuario autenticado, quiero ver el listado de APIs disponibles, para descubrir qué APIs puedo consumir.

#### Acceptance Criteria

1. WHEN un usuario autenticado solicita el catálogo, THE Catalog_Service SHALL retornar una lista paginada de API_Entry con los campos: dominio, nombre, departamento, versión activa, URL base y producto.
2. THE Catalog_Service SHALL soportar paginación mediante los parámetros `page` y `limit`, con un valor máximo de `limit` de 100 registros por página.
3. WHEN un usuario envía el parámetro `search` con un texto, THE Catalog_Service SHALL retornar únicamente las API_Entry cuyo nombre, dominio o departamento contengan el texto (búsqueda insensible a mayúsculas).
4. WHEN un usuario envía filtros por `dominio`, `departamento` o `producto`, THE Catalog_Service SHALL retornar únicamente las API_Entry que coincidan con todos los filtros aplicados.
5. IF no existen API_Entry que coincidan con los filtros o búsqueda, THEN THE Catalog_Service SHALL retornar una lista vacía con código HTTP 200.

---

### Requirement 6: Detalle de API

**User Story:** Como usuario autenticado, quiero ver el detalle completo de una API, para entender cómo usarla y decidir si contratarla.

#### Acceptance Criteria

1. WHEN un usuario autenticado solicita el detalle de una API_Entry por su identificador, THE API_Detail_Service SHALL retornar: nombre, dominio, departamento, producto, lista de API_Version, documentación de la versión activa y estado de vigencia.
2. WHEN un usuario solicita el detalle de una API_Entry con identificador inexistente, THE API_Detail_Service SHALL retornar un error con código HTTP 404 y el mensaje "API no encontrada".
3. THE API_Detail_Service SHALL exponer la documentación de cada API_Version en formato OpenAPI 3.0.
4. WHILE una API_Version tiene estado de vigencia `INACTIVA`, THE API_Detail_Service SHALL incluir una advertencia en la respuesta indicando que la versión no está disponible para contratación.

---

### Requirement 7: Try-Out de API

**User Story:** Como usuario autenticado, quiero probar una API directamente desde la plataforma, para verificar su funcionamiento antes de integrarla.

#### Acceptance Criteria

1. WHEN un usuario autenticado envía una petición de try-out con método HTTP, URL, headers y body, THE API_Detail_Service SHALL ejecutar la petición hacia la URL de la API_Version seleccionada y retornar el código de respuesta, headers y body recibidos.
2. WHEN la petición de try-out no recibe respuesta en 10 segundos, THE API_Detail_Service SHALL cancelar la petición y retornar un error con código HTTP 504 y el mensaje "Tiempo de espera agotado".
3. THE API_Detail_Service SHALL retornar el equivalente en formato Curl_Export de cada petición de try-out ejecutada.
4. WHEN un usuario solicita exportar una petición como Curl_Export sin ejecutarla, THE API_Detail_Service SHALL generar el comando cURL correspondiente a partir de los parámetros proporcionados.

---

### Requirement 8: Contratación de API

**User Story:** Como usuario autenticado, quiero contratar una API, para obtener una API Key y comenzar a consumirla.

#### Acceptance Criteria

1. WHEN un usuario autenticado solicita contratar una API_Entry activa, THE API_Detail_Service SHALL crear una Subscription entre el usuario y la API_Entry, y delegar la generación de la API_Key al APIKey_Service.
2. WHEN un usuario intenta contratar una API_Entry que ya tiene contratada, THE API_Detail_Service SHALL retornar un error con código HTTP 409 y el mensaje "Ya tienes una suscripción activa para esta API".
3. WHEN un usuario intenta contratar una API_Entry cuya única API_Version activa tiene estado `INACTIVA`, THE API_Detail_Service SHALL retornar un error con código HTTP 422 y el mensaje "La API no está disponible para contratación".
4. WHEN una Subscription es creada exitosamente, THE Notification_Service SHALL enviar una notificación al usuario con el detalle de la API contratada y la API_Key generada.

---

### Requirement 9: Gestión de API Keys

**User Story:** Como usuario con suscripción activa, quiero gestionar mis API Keys, para controlar el acceso a las APIs que he contratado.

#### Acceptance Criteria

1. WHEN el APIKey_Service recibe una solicitud de generación, THE APIKey_Service SHALL generar una API_Key con formato UUID v4 prefijado con `mk_`, asociarla al usuario y a la API_Entry, y retornarla en texto plano una única vez.
2. THE APIKey_Service SHALL almacenar únicamente el hash SHA-256 de la API_Key, nunca el valor en texto plano.
3. WHEN un usuario autenticado solicita listar sus API Keys, THE APIKey_Service SHALL retornar la lista de API Keys con los campos: identificador, prefijo visible (`mk_` + primeros 8 caracteres), API_Entry asociada, fecha de creación y estado (`ACTIVA` / `REVOCADA`).
4. WHEN un usuario autenticado solicita revocar una API_Key propia, THE APIKey_Service SHALL marcar la API_Key como `REVOCADA` e impedir su uso en peticiones futuras.
5. WHEN una petición llega con una API_Key revocada, THE APIKey_Service SHALL retornar un error con código HTTP 401 y el mensaje "API Key revocada".

---

### Requirement 10: Rate Limiting

**User Story:** Como administrador, quiero configurar límites de tasa por API Key, para proteger las APIs de un uso excesivo.

#### Acceptance Criteria

1. THE Rate_Limiter SHALL aplicar un límite de peticiones por API_Key configurable a nivel de API_Entry, expresado en número de peticiones por minuto.
2. WHEN una API_Key supera el límite de peticiones configurado en una ventana de 60 segundos, THE Rate_Limiter SHALL retornar un error con código HTTP 429, el mensaje "Límite de peticiones excedido" y el header `Retry-After` con los segundos restantes hasta la renovación de la ventana.
3. WHILE una API_Key está dentro del límite permitido, THE Rate_Limiter SHALL incluir en cada respuesta los headers `X-RateLimit-Limit`, `X-RateLimit-Remaining` y `X-RateLimit-Reset`.
4. WHEN un usuario con rol `ADMIN` actualiza el límite de tasa de una API_Entry, THE Rate_Limiter SHALL aplicar el nuevo límite a todas las API_Keys asociadas a esa API_Entry a partir de la siguiente ventana de tiempo.

---

### Requirement 11: Sistema de notificaciones

**User Story:** Como usuario, quiero recibir notificaciones sobre eventos relevantes de la plataforma, para estar informado sobre el estado de mis suscripciones y API Keys.

#### Acceptance Criteria

1. THE Notification_Service SHALL generar notificaciones para los siguientes eventos: contratación de API, revocación de API_Key, cambio de rol de usuario y expiración próxima de API_Version (con 7 días de anticipación).
2. WHEN el Notification_Service genera una notificación, THE Notification_Service SHALL almacenarla en la base de datos asociada al usuario destinatario con estado `NO_LEÍDA`.
3. WHEN un usuario autenticado solicita su lista de notificaciones, THE Notification_Service SHALL retornar las notificaciones ordenadas por fecha de creación descendente, paginadas con un máximo de 50 por página.
4. WHEN un usuario autenticado marca una notificación como leída, THE Notification_Service SHALL actualizar el estado de la notificación a `LEÍDA`.
5. WHEN un usuario autenticado solicita marcar todas sus notificaciones como leídas, THE Notification_Service SHALL actualizar el estado de todas sus notificaciones `NO_LEÍDA` a `LEÍDA` en una sola operación.

---

### Requirement 12: Estructura del proyecto y arquitectura modular

**User Story:** Como desarrollador del equipo, quiero que el backend siga una arquitectura modular clara, para facilitar el mantenimiento y la escalabilidad del sistema.

#### Acceptance Criteria

1. THE API_Marketplace SHALL organizar el código backend en módulos independientes: `auth`, `catalog`, `api-detail`, `api-keys`, `notifications`, cada uno con sus propios archivos de `controller`, `routes` y `service`.
2. THE API_Marketplace SHALL usar Node.js con Express como framework HTTP y PostgreSQL como base de datos relacional.
3. THE API_Marketplace SHALL gestionar las variables de entorno mediante un archivo `.env` y nunca incluir credenciales en el código fuente.
4. THE API_Marketplace SHALL exponer todos los endpoints bajo el prefijo `/api/v1/`.
5. IF una petición llega a un endpoint no definido, THEN THE API_Marketplace SHALL retornar un error con código HTTP 404 y el mensaje "Ruta no encontrada".
6. IF ocurre un error no controlado en cualquier módulo, THEN THE API_Marketplace SHALL registrar el error en los logs del servidor y retornar un error con código HTTP 500 y el mensaje "Error interno del servidor".
