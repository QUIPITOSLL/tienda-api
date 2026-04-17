# Design Document: API Marketplace

## Overview

API Marketplace es una plataforma backend construida en Node.js con Express que expone una API REST bajo el prefijo `/api/v1/`. Permite a usuarios registrados descubrir, explorar, contratar y consumir APIs internas y externas de la organización. El sistema gestiona autenticación con JWT y 2FA, un catálogo navegable de APIs, documentación interactiva con try-out, gestión de API Keys con rate limiting, y un sistema de notificaciones por usuario.

El backend sigue una arquitectura modular donde cada dominio de negocio (auth, catalog, api-detail, api-keys, notifications) es un módulo independiente con su propia capa de rutas, controladores y servicios. La base de datos es PostgreSQL, accedida mediante un ORM (Sequelize o Prisma). Las variables de entorno se gestionan con `dotenv` y nunca se incluyen credenciales en el código fuente.

### Decisiones de diseño clave

- **JWT + Refresh Token**: El access token expira en 1 hora para minimizar el riesgo de robo; el refresh token (7 días) permite renovación sin re-autenticación.
- **Blacklist de tokens (logout real)**: Los JWTs son stateless por naturaleza, por lo que un logout real requiere invalidar el token antes de su expiración. El JTI (JWT ID) de cada access token revocado se almacena en Redis con TTL igual al tiempo restante de expiración del token. El middleware `authenticate` consulta la blacklist en cada petición.
- **Rotación de refresh tokens**: Cada vez que se usa un refresh token para obtener un nuevo access token, el refresh token consumido se invalida y se emite uno nuevo. Si un refresh token ya usado vuelve a presentarse (posible robo), se revocan todos los refresh tokens del usuario (detección de reutilización).
- **2FA con TOTP**: Se usa `speakeasy` o `otplib` para generar secretos TOTP compatibles con Google Authenticator / Authy. El secreto se almacena cifrado en la base de datos.
- **API Keys hasheadas**: Solo se almacena el hash SHA-256 de la API Key. El valor en texto plano se retorna una única vez al momento de la generación.
- **Rate Limiting por API Key**: Se implementa con una ventana deslizante de 60 segundos usando Redis como almacén de contadores, lo que permite escalabilidad horizontal.
- **Notificaciones asíncronas**: Las notificaciones se generan de forma asíncrona (event emitter o cola ligera) para no bloquear las respuestas de los endpoints que las disparan.
- **Manejo de errores centralizado**: Un middleware global de Express captura todos los errores no controlados y retorna respuestas estandarizadas.
- **Scopes en API Keys**: Cada key lleva un array de scopes que restringe las operaciones permitidas. El `apiKeyAuth` middleware verifica el scope requerido por el endpoint antes de continuar.
- **Expiración de keys y suscripciones**: Tanto `ApiKey` como `Subscription` soportan `expiresAt`. Un job periódico (cron) marca como `EXPIRADA` las entidades vencidas y dispara notificaciones `BILLING`. El middleware también hace lazy-expiration en cada petición.
- **Planes de suscripción**: `Subscription.plan` (FREE/BASIC/PRO/ENTERPRISE) permite definir límites diferenciados por nivel de servicio. `customRateLimitPerMinute` y `monthlyQuota` sobreescriben los valores globales de la API para esa suscripción.

---

## Architecture

### Diagrama de capas

```mermaid
graph TD
    Client["Cliente (HTTP)"]
    Router["Express Router /api/v1/"]
    AuthMW["Middleware: authenticate (JWT)"]
    RoleMW["Middleware: authorize (roles)"]
    Controllers["Controllers"]
    Services["Services (lógica de negocio)"]
    Models["Models (ORM)"]
    DB[("PostgreSQL")]
    Redis[("Redis (Rate Limiting)")]
    EventBus["Event Bus (Notificaciones)"]

    Client --> Router
    Router --> AuthMW
    AuthMW --> RoleMW
    RoleMW --> Controllers
    Controllers --> Services
    Services --> Models
    Models --> DB
    Services --> Redis
    Services --> EventBus
    EventBus --> Services
```

### Diagrama de módulos

```mermaid
graph LR
    subgraph Módulos
        Auth["auth\n(register, login, 2FA, refresh)"]
        Catalog["catalog\n(list, search, filter)"]
        ApiDetail["api-detail\n(detail, try-out, subscribe)"]
        ApiKeys["api-keys\n(generate, list, revoke)"]
        Notifications["notifications\n(list, mark-read)"]
    end

    subgraph Shared
        AuthMW["authenticate middleware"]
        RoleMW["authorize middleware"]
        ErrorMW["error handler middleware"]
        RateLimiter["rate limiter middleware"]
        Logger["logger (winston)"]
    end

    Auth --> AuthMW
    Catalog --> AuthMW
    ApiDetail --> AuthMW
    ApiKeys --> AuthMW
    Notifications --> AuthMW
```

### Stack tecnológico

| Capa | Tecnología |
|---|---|
| Runtime | Node.js 20 LTS |
| Framework HTTP | Express 4 |
| Base de datos | PostgreSQL 15 |
| ORM | Prisma |
| Caché / Rate Limit | Redis 7 |
| Autenticación | jsonwebtoken, bcrypt |
| 2FA | otplib, qrcode |
| Validación | Zod |
| Logging | Winston |
| Variables de entorno | dotenv |
| Testing | Jest + Supertest + fast-check |

---

## Components and Interfaces

### Estructura de carpetas

```
src/
├── app.ts                    # Configuración de Express, middlewares globales
├── server.ts                 # Punto de entrada, arranque del servidor
├── config/
│   ├── env.ts                # Carga y validación de variables de entorno
│   ├── database.ts           # Conexión Prisma
│   └── redis.ts              # Conexión Redis
├── modules/
│   ├── auth/
│   │   ├── auth.routes.ts
│   │   ├── auth.controller.ts
│   │   └── auth.service.ts
│   ├── catalog/
│   │   ├── catalog.routes.ts
│   │   ├── catalog.controller.ts
│   │   └── catalog.service.ts
│   ├── api-detail/
│   │   ├── api-detail.routes.ts
│   │   ├── api-detail.controller.ts
│   │   └── api-detail.service.ts
│   ├── api-keys/
│   │   ├── api-keys.routes.ts
│   │   ├── api-keys.controller.ts
│   │   └── api-keys.service.ts
│   └── notifications/
│       ├── notifications.routes.ts
│       ├── notifications.controller.ts
│       └── notifications.service.ts
│   └── api-usage/
│       ├── api-usage.routes.ts
│       ├── api-usage.controller.ts
│       └── api-usage.service.ts
├── middlewares/
│   ├── authenticate.ts       # Verifica JWT y adjunta req.user
│   ├── authorize.ts          # Verifica rol mínimo requerido
│   ├── rateLimiter.ts        # Rate limiting por API Key (Redis)
│   ├── apiKeyAuth.ts         # Valida API Key + rate limit + registra consumo
│   ├── validate.ts           # Validación de body/query con Zod
│   └── errorHandler.ts       # Manejador global de errores
├── shared/
│   ├── errors/
│   │   ├── AppError.ts       # Clase base de errores de aplicación
│   │   └── errorCodes.ts     # Catálogo de códigos de error
│   ├── events/
│   │   └── eventBus.ts       # Event emitter para notificaciones
│   └── utils/
│       ├── hash.ts           # SHA-256 para API Keys
│       ├── jwt.ts            # Firma y verificación de tokens
│       └── pagination.ts     # Helpers de paginación
└── prisma/
    └── schema.prisma         # Definición del esquema de base de datos
```

### Definición de endpoints REST

#### Módulo: auth (`/api/v1/auth`)

| Método | Ruta | Descripción | Auth requerida | Roles |
|---|---|---|---|---|
| POST | `/register` | Registro de nuevo usuario | No | — |
| POST | `/login` | Login con email y contraseña | No | — |
| POST | `/login/2fa` | Verificación del código TOTP tras login | No | — |
| POST | `/refresh` | Renovar access token con refresh token | No | — |
| POST | `/2fa/enable` | Iniciar habilitación de 2FA (genera QR) | Sí | Todos |
| POST | `/2fa/confirm` | Confirmar activación de 2FA con código TOTP | Sí | Todos |
| POST | `/2fa/disable` | Deshabilitar 2FA (requiere código TOTP) | Sí | Todos |

#### Módulo: apis / catálogo (`/api/v1/apis`)

| Método | Ruta | Descripción | Auth requerida | Roles |
|---|---|---|---|---|
| GET | `/` | Listar APIs con paginación, búsqueda y filtros (`status`, `visibility`, `dominio`, `departamento`, `producto`) | Sí | Todos |
| GET | `/:apiId` | Detalle completo de una API | Sí | Todos |
| POST | `/:apiId/subscribe` | Contratar una API (crea Subscription + APIKey) | Sí | Todos |
| GET | `/:apiId/usage` | Historial de consumo de una API para el usuario autenticado | Sí | Todos |
| POST | `/:apiId/tryout` | Ejecutar petición try-out | Sí | Todos |
| GET | `/:apiId/curl` | Generar comando cURL sin ejecutar | Sí | Todos |
| POST | `/` | Registrar nueva API en el catálogo | Sí | ADMIN |
| PUT | `/:apiId` | Actualizar datos de una API | Sí | ADMIN |
| PATCH | `/:apiId/rate-limit` | Actualizar límite de tasa de una API | Sí | ADMIN |

#### Módulo: apikeys (`/api/v1/apikeys`)

| Método | Ruta | Descripción | Auth requerida | Roles |
|---|---|---|---|---|
| GET | `/` | Listar API Keys del usuario autenticado | Sí | Todos |
| DELETE | `/:keyId/revoke` | Revocar una API Key propia | Sí | Todos |
| POST | `/:keyId/regenerate` | Revocar la key actual y emitir una nueva para la misma suscripción | Sí | Todos |

#### Módulo: notifications (`/api/v1/notifications`)

| Método | Ruta | Descripción | Auth requerida | Roles |
|---|---|---|---|---|
| GET | `/` | Listar notificaciones del usuario (paginadas, filtrable por `category` y `status`) | Sí | Todos |
| PATCH | `/:notificationId/read` | Marcar una notificación como leída | Sí | Todos |
| PATCH | `/read-all` | Marcar todas las notificaciones como leídas | Sí | Todos |

#### Módulo: admin — usuarios (`/api/v1/admin/users`)

| Método | Ruta | Descripción | Auth requerida | Roles |
|---|---|---|---|---|
| PATCH | `/:userId/role` | Cambiar rol de un usuario | Sí | ADMIN |

#### Módulo: admin — APIs (`/api/v1/admin/apis`)

| Método | Ruta | Descripción | Auth requerida | Roles |
|---|---|---|---|---|
| GET | `/pending` | Listar APIs en estado PENDING | Sí | ADMIN |
| PATCH | `/:apiId/approve` | Aprobar una API (status → APPROVED) | Sí | ADMIN |
| PATCH | `/:apiId/reject` | Rechazar una API (status → REJECTED) | Sí | ADMIN |
| PATCH | `/:apiId/visibility` | Cambiar visibility (PUBLIC / PRIVATE) | Sí | ADMIN |

#### Módulo: api-usage (`/api/v1/usage`)

| Método | Ruta | Descripción | Auth requerida | Roles |
|---|---|---|---|---|
| GET | `/` | Listar registros de uso del usuario autenticado (paginado) | Sí | Todos |
| GET | `/keys/:keyId` | Historial de uso de una API Key específica | Sí | Todos |
| GET | `/admin` | Vista global de uso de todas las API Keys | Sí | ADMIN |

### Middlewares

#### `authenticate.ts`

Verifica el JWT en el header `Authorization: Bearer <token>`. Si el token es válido, adjunta el payload decodificado (`userId`, `email`, `role`) en `req.user`. Si el token es inválido o está ausente, retorna HTTP 401.

```
Request → [authenticate] → req.user = { userId, email, role } → next()
                         ↓ (fallo)
                         HTTP 401 "Token inválido o ausente"
```

#### `authorize.ts`

Recibe una lista de roles permitidos. Verifica que `req.user.role` esté en la lista. Si no, retorna HTTP 403.

```typescript
// Uso en rutas:
router.patch('/:userId/role', authenticate, authorize(['ADMIN']), controller.changeRole)
```

Jerarquía de roles (de menor a mayor privilegio):

```
DEV < INTERMEDIO < ALIADO < ADMIN
```

#### `rateLimiter.ts`

Middleware aplicado a endpoints de consumo de APIs. Lee la API Key del header `X-API-Key`, consulta el contador en Redis para la ventana actual de 60 segundos, e incrementa el contador. Si supera el límite configurado para la API_Entry asociada, retorna HTTP 429 con el header `Retry-After`.

```
Request → [rateLimiter] → Redis.incr(key:window) → ok → next()
                                                  → supera límite → HTTP 429
```

#### `validate.ts`

Wrapper que recibe un schema Zod y valida `req.body`, `req.query` o `req.params`. Si la validación falla, retorna HTTP 400 con los detalles de los errores de validación.

#### `errorHandler.ts`

Middleware de 4 parámetros `(err, req, res, next)` registrado al final de la cadena de Express. Distingue entre `AppError` (errores controlados con código HTTP y mensaje específico) y errores genéricos (HTTP 500). Registra todos los errores en el logger de Winston.

```
Error → [errorHandler] → AppError? → res.status(err.statusCode).json({ message: err.message })
                                   → Error genérico → log(err) → res.status(500).json({ message: "Error interno del servidor" })
```

#### `apiKeyAuth.ts`

Middleware compuesto que protege los endpoints de consumo de APIs externas. Ejecuta tres responsabilidades en secuencia dentro de un único middleware para garantizar atomicidad del flujo:

1. **Validación de API Key** — Lee el header `X-API-Key`, busca el hash SHA-256 en la base de datos, verifica que el estado sea `ACTIVA`. Si no existe o está `REVOCADA`, retorna HTTP 401.
2. **Rate limiting** — Consulta e incrementa el contador en Redis para la ventana de 60 segundos de esa key. Si supera el límite configurado en la `ApiEntry` asociada, retorna HTTP 429 con `Retry-After`. Adjunta los headers `X-RateLimit-Limit`, `X-RateLimit-Remaining` y `X-RateLimit-Reset` en la respuesta.
3. **Registro de consumo** — Tras completar la petición (usando un hook `res.on('finish')`), escribe un registro `ApiUsage` de forma asíncrona (fire-and-forget) con `endpoint`, `method`, `statusCode`, `latency` y `timestamp`.

```
Request
  → [apiKeyAuth]
      1. X-API-Key header presente?          → No → HTTP 401
      2. hash en DB? estado ACTIVA?          → No → HTTP 401
      3. expiresAt < now?                    → Sí → marcar EXPIRADA → HTTP 401
      4. scope requerido en key.scopes?      → No → HTTP 403
      5. Redis counter < limit?              → No → HTTP 429 + Retry-After
      6. adjunta req.apiKey                  → next()
      7. res.on('finish')                    → ApiUsage.create() [async, no bloquea]
```

Uso en rutas de consumo externo:

```typescript
// Aplicado a cualquier endpoint que proxy-ea hacia una API externa
router.post('/:apiId/tryout', authenticate, apiKeyAuth, controller.tryOut)
```

La separación entre `authenticate` (JWT para usuarios de la plataforma) y `apiKeyAuth` (API Key para consumo de APIs externas) es intencional: son dos flujos de identidad distintos que pueden coexistir en el mismo request.

### Flujo de 2FA

```mermaid
sequenceDiagram
    participant U as Usuario
    participant API as Auth Service
    participant DB as PostgreSQL

    Note over U,DB: Habilitación de 2FA
    U->>API: POST /auth/2fa/enable (JWT)
    API->>API: Genera secreto TOTP (otplib)
    API->>DB: Guarda secreto cifrado (pendiente confirmación)
    API-->>U: { qrCode: "data:image/png;base64,..." }

    U->>API: POST /auth/2fa/confirm { code: "123456" }
    API->>DB: Lee secreto pendiente
    API->>API: Verifica código TOTP
    API->>DB: Marca 2FA como habilitado
    API-->>U: { message: "2FA habilitado" }

    Note over U,DB: Login con 2FA activo
    U->>API: POST /auth/login { email, password }
    API->>DB: Verifica credenciales
    API-->>U: { requires2FA: true, tempToken: "..." }

    U->>API: POST /auth/login/2fa { tempToken, code }
    API->>DB: Lee secreto 2FA del usuario
    API->>API: Verifica código TOTP
    API-->>U: { accessToken: "...", refreshToken: "..." }
```

---

## Data Models

### Diagrama entidad-relación

```mermaid
erDiagram
    User {
        uuid id PK
        string name
        string email UK
        string passwordHash
        enum role "DEV|INTERMEDIO|ALIADO|ADMIN"
        boolean twoFactorEnabled
        string twoFactorSecret "cifrado, nullable"
        timestamp createdAt
        timestamp updatedAt
    }

    ApiEntry {
        uuid id PK
        string name
        string domain
        string department
        string product
        string baseUrl
        integer rateLimitPerMinute
        enum status "PENDING|APPROVED|REJECTED"
        enum visibility "PUBLIC|PRIVATE"
        timestamp createdAt
        timestamp updatedAt
    }

    ApiVersion {
        uuid id PK
        uuid apiEntryId FK
        string version
        text openapiSpec "JSON/YAML OpenAPI 3.0"
        enum status "ACTIVA|INACTIVA"
        timestamp createdAt
        timestamp updatedAt
    }

    Subscription {
        uuid id PK
        uuid userId FK
        uuid apiEntryId FK
        enum plan "FREE|BASIC|PRO|ENTERPRISE"
        integer customRateLimitPerMinute "nullable, sobreescribe el de ApiEntry"
        integer monthlyQuota "nullable, null = ilimitado"
        timestamp subscribedAt
        timestamp expiresAt "nullable, null = sin expiración"
        enum status "ACTIVA|CANCELADA|EXPIRADA"
    }

    ApiKey {
        uuid id PK
        uuid userId FK
        uuid apiEntryId FK
        uuid subscriptionId FK
        string keyHash "SHA-256"
        string keyPrefix "mk_ + primeros 8 chars"
        string[] scopes "ej: read, write, admin"
        enum status "ACTIVA|REVOCADA|EXPIRADA"
        timestamp expiresAt "nullable, null = sin expiración"
        timestamp createdAt
        timestamp revokedAt "nullable"
    }

    Notification {
        uuid id PK
        uuid userId FK
        string type "API_SUBSCRIBED|KEY_REVOKED|ROLE_CHANGED|VERSION_EXPIRING"
        string category "SYSTEM|API_UPDATE|BILLING"
        text message
        jsonb metadata "nullable"
        enum status "NO_LEIDA|LEIDA"
        timestamp createdAt
        timestamp readAt "nullable"
    }

    RefreshToken {
        uuid id PK
        uuid userId FK
        string tokenHash
        timestamp expiresAt
        boolean revoked
        timestamp createdAt
    }

    ApiUsage {
        uuid id PK
        uuid apiKeyId FK
        string endpoint
        string method "GET|POST|PUT|PATCH|DELETE"
        integer statusCode
        integer latency "ms"
        timestamp timestamp
    }

    User ||--o{ Subscription : "tiene"
    User ||--o{ ApiKey : "posee"
    User ||--o{ Notification : "recibe"
    User ||--o{ RefreshToken : "tiene"
    ApiEntry ||--o{ ApiVersion : "tiene"
    ApiEntry ||--o{ Subscription : "recibe"
    ApiEntry ||--o{ ApiKey : "asociada a"
    Subscription ||--|| ApiKey : "genera"
    ApiKey ||--o{ ApiUsage : "registra"
```

### Descripción de entidades

#### User
Representa a una persona registrada en el sistema. El campo `role` determina el nivel de acceso. El `twoFactorSecret` se almacena cifrado con AES-256 usando una clave de entorno; es `null` cuando 2FA no está habilitado.

#### ApiEntry
Registro de una API en el catálogo. `rateLimitPerMinute` es el límite global aplicado a todas las API Keys de esta entrada. Puede tener múltiples versiones (`ApiVersion`).

- **`status`** controla el ciclo de aprobación: una API recién registrada entra en estado `PENDING`. Un `ADMIN` la aprueba (`APPROVED`) o rechaza (`REJECTED`). Solo las APIs en estado `APPROVED` son visibles en el catálogo y contratables.
- **`visibility`** controla el alcance de visibilidad: `PUBLIC` aparece en el catálogo para todos los usuarios autenticados; `PRIVATE` solo es visible para usuarios con rol `ADMIN` o `ALIADO`. La contratación de una API `PRIVATE` también está restringida a esos roles.

#### ApiVersion
Versión específica de una `ApiEntry`. Contiene la especificación OpenAPI 3.0 completa. Solo puede haber una versión `ACTIVA` por `ApiEntry` en un momento dado (restricción a nivel de aplicación).

#### Subscription
Relación entre un `User` y una `ApiEntry`. Se crea al contratar una API. Una suscripción activa es prerequisito para tener una `ApiKey` válida.

- **`plan`** define el nivel de servicio contratado: `FREE`, `BASIC`, `PRO`, `ENTERPRISE`. Cada plan puede tener límites distintos definidos a nivel de configuración de la plataforma.
- **`customRateLimitPerMinute`** permite sobreescribir el `rateLimitPerMinute` de la `ApiEntry` para esta suscripción específica. Si es `null`, se aplica el límite global de la API.
- **`monthlyQuota`** establece un tope de peticiones mensuales. `null` significa ilimitado.
- **`expiresAt`** permite suscripciones con vigencia temporal. Un job periódico marca como `EXPIRADA` las suscripciones vencidas y genera una notificación `BILLING`.

#### ApiKey
Credencial de acceso generada al crear una `Subscription`. Solo se almacena el hash SHA-256; el valor en texto plano se retorna una única vez. El campo `keyPrefix` permite identificar visualmente la key sin exponer el valor completo.

- **`scopes`** es un array de strings que restringe las operaciones permitidas con esta key (ej: `["read"]`, `["read", "write"]`). El `apiKeyAuth` middleware verifica que el scope requerido por el endpoint esté incluido.
- **`expiresAt`** permite keys con vigencia temporal. `null` significa que no expira. El `apiKeyAuth` middleware rechaza con HTTP 401 cualquier key cuyo `expiresAt` sea anterior al momento actual, marcándola como `EXPIRADA` en ese mismo momento.

#### Notification
Mensaje generado por eventos del sistema. El campo `metadata` almacena información adicional en formato JSON (ej: nombre de la API contratada, nueva API Key generada).

- **`type`** identifica el evento específico que originó la notificación: `API_SUBSCRIBED`, `KEY_REVOKED`, `ROLE_CHANGED`, `VERSION_EXPIRING`.
- **`category`** agrupa las notificaciones por dominio funcional, permitiendo al cliente filtrarlas o priorizarlas visualmente:
  - `SYSTEM` — eventos de plataforma (cambio de rol, mantenimiento).
  - `API_UPDATE` — cambios en APIs suscritas (nueva versión, expiración próxima).
  - `BILLING` — eventos relacionados con contratación y API Keys (suscripción creada, key revocada).

#### RefreshToken
Almacena el hash del refresh token emitido durante el login. Permite invalidar tokens específicos (logout) sin necesidad de una lista negra completa.

#### ApiUsage
Registro de cada petición realizada a través de una `ApiKey`. Captura el endpoint invocado, el método HTTP, el código de respuesta, la latencia en milisegundos y el timestamp exacto. Sirve como base para analíticas de consumo, auditoría y detección de anomalías. Se escribe de forma asíncrona (fire-and-forget) para no añadir latencia al flujo principal de la petición.

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Registro con correo duplicado siempre es rechazado

*Para cualquier* correo electrónico ya registrado en el sistema, cualquier intento de registro con ese mismo correo SHALL retornar HTTP 409, independientemente del nombre o contraseña enviados.

**Validates: Requirements 1.2**

---

### Property 2: Contraseñas cortas siempre son rechazadas

*Para cualquier* cadena de texto con menos de 8 caracteres usada como contraseña en el registro, el sistema SHALL rechazar la solicitud con HTTP 400, independientemente del correo o nombre enviados.

**Validates: Requirements 1.3**

---

### Property 3: El hash de contraseña nunca es reversible al valor original

*Para cualquier* contraseña válida registrada, el valor almacenado en la base de datos SHALL ser un hash bcrypt (no el texto plano), y `bcrypt.compare(password, hash)` SHALL retornar `true` mientras que `hash !== password`.

**Validates: Requirements 1.4**

---

### Property 4: El JWT siempre contiene los campos requeridos

*Para cualquier* login exitoso, el JWT emitido SHALL contener exactamente los campos `userId`, `email`, `role` y `exp`, independientemente del usuario o rol.

**Validates: Requirements 2.4**

---

### Property 5: Credenciales incorrectas siempre retornan 401

*Para cualquier* combinación de email y contraseña donde la contraseña no corresponde al hash almacenado para ese email, el sistema SHALL retornar HTTP 401, nunca HTTP 200.

**Validates: Requirements 2.2**

---

### Property 6: El catálogo paginado nunca excede el límite solicitado

*Para cualquier* valor de `limit` entre 1 y 100, la respuesta del catálogo SHALL contener como máximo `limit` registros, independientemente del total de APIs en la base de datos.

**Validates: Requirements 5.2**

---

### Property 7: La búsqueda en catálogo es insensible a mayúsculas

*Para cualquier* texto de búsqueda `q`, el conjunto de resultados retornados con `search=q` SHALL ser idéntico al retornado con `search=Q.toUpperCase()` y con `search=Q.toLowerCase()`.

**Validates: Requirements 5.3**

---

### Property 8: Los filtros del catálogo son conjuntivos

*Para cualquier* combinación de filtros `dominio`, `departamento` y `producto`, todos los registros retornados SHALL satisfacer simultáneamente todos los filtros aplicados (intersección, no unión).

**Validates: Requirements 5.4**

---

### Property 9: La API Key generada siempre tiene el formato correcto

*Para cualquier* solicitud de generación de API Key, el valor retornado SHALL comenzar con el prefijo `mk_` y el hash almacenado SHALL ser el SHA-256 del valor en texto plano retornado.

**Validates: Requirements 9.1, 9.2**

---

### Property 10: Una API Key revocada nunca es aceptada

*Para cualquier* API Key con estado `REVOCADA`, cualquier petición que la use SHALL retornar HTTP 401, independientemente del endpoint o del usuario que la envíe.

**Validates: Requirements 9.5**

---

### Property 11: El rate limiter nunca permite superar el límite configurado

*Para cualquier* API Key y cualquier límite `L` configurado para su API_Entry, si se realizan `L+1` peticiones dentro de una ventana de 60 segundos, la petición número `L+1` SHALL retornar HTTP 429 con el header `Retry-After`.

**Validates: Requirements 10.2**

---

### Property 12: Las notificaciones se almacenan siempre como NO_LEÍDA

*Para cualquier* evento que dispara una notificación (contratación, revocación, cambio de rol, expiración próxima), la notificación creada SHALL tener estado `NO_LEIDA` en el momento de su creación.

**Validates: Requirements 11.2**

---

### Property 13: Marcar todas como leídas es idempotente

*Para cualquier* usuario, ejecutar la operación "marcar todas como leídas" dos veces consecutivas SHALL producir el mismo estado final que ejecutarla una sola vez: todas las notificaciones en estado `LEIDA`.

**Validates: Requirements 11.5**

---

### Property 14: ApiUsage siempre registra la ApiKey correcta

*Para cualquier* petición procesada con una `ApiKey` válida, el registro `ApiUsage` creado SHALL referenciar exactamente el `apiKeyId` de la key usada en esa petición, nunca el de otra key.

**Validates: Data Model — ApiUsage**

---

### Property 15: El catálogo nunca expone APIs no aprobadas

*Para cualquier* usuario autenticado con cualquier rol distinto de `ADMIN`, el listado del catálogo SHALL retornar únicamente `ApiEntry` con `status = APPROVED`, nunca entradas en estado `PENDING` o `REJECTED`.

**Validates: Data Model — ApiEntry.status**

---

### Property 16: Las APIs privadas nunca son visibles para roles no autorizados

*Para cualquier* usuario con rol `DEV` o `INTERMEDIO`, el listado del catálogo SHALL no incluir ninguna `ApiEntry` con `visibility = PRIVATE`, independientemente de los filtros o parámetros de búsqueda enviados.

**Validates: Data Model — ApiEntry.visibility**

---

### Property 17: Una API no aprobada nunca es contratada

*Para cualquier* `ApiEntry` con `status` distinto de `APPROVED`, cualquier intento de contratación SHALL retornar un error HTTP 422, independientemente del usuario o rol que lo intente.

**Validates: Data Model — ApiEntry.status**

---

### Property 18: Una API Key expirada nunca es aceptada

*Para cualquier* `ApiKey` cuyo `expiresAt` sea anterior al timestamp actual, cualquier petición que la use SHALL retornar HTTP 401, independientemente del endpoint o del usuario que la envíe.

**Validates: Data Model — ApiKey.expiresAt**

---

### Property 19: Los scopes de una API Key nunca permiten operaciones no autorizadas

*Para cualquier* `ApiKey` con un conjunto de scopes `S` y cualquier endpoint que requiera un scope `r` donde `r ∉ S`, la petición SHALL retornar HTTP 403, independientemente del estado de la key o del usuario.

**Validates: Data Model — ApiKey.scopes**

---

### Property 20: El rate limit de suscripción sobreescribe siempre al global

*Para cualquier* `Subscription` con `customRateLimitPerMinute` no nulo, el límite efectivo aplicado por el `apiKeyAuth` SHALL ser `customRateLimitPerMinute`, nunca el `rateLimitPerMinute` de la `ApiEntry` asociada.

**Validates: Data Model — Subscription.customRateLimitPerMinute**

---

## Error Handling

### Clase AppError

Todos los errores controlados de la aplicación extienden `AppError`, que encapsula:
- `statusCode`: código HTTP a retornar
- `message`: mensaje legible para el cliente
- `code`: código interno de error (ej: `AUTH_DUPLICATE_EMAIL`)
- `isOperational`: `true` para errores esperados, `false` para bugs

```
AppError
├── ValidationError (400)
├── UnauthorizedError (401)
├── ForbiddenError (403)
├── NotFoundError (404)
├── ConflictError (409)
├── UnprocessableError (422)
├── RateLimitError (429)
└── InternalError (500)
```

### Formato de respuesta de error

Todos los errores retornan un JSON con la siguiente estructura:

```json
{
  "error": {
    "code": "AUTH_DUPLICATE_EMAIL",
    "message": "El correo ya está registrado",
    "statusCode": 409
  }
}
```

### Tabla de errores por módulo

| Módulo | Situación | HTTP | Mensaje |
|---|---|---|---|
| auth | Correo duplicado | 409 | "El correo ya está registrado" |
| auth | Contraseña < 8 chars | 400 | "La contraseña debe tener al menos 8 caracteres" |
| auth | Credenciales inválidas | 401 | "Credenciales inválidas" |
| auth | Código 2FA inválido | 401 | "Código 2FA inválido" |
| auth | Token inválido/ausente | 401 | "Token inválido o ausente" |
| auth | Refresh token inválido | 401 | "Refresh token inválido o expirado" |
| auth | Sin permisos de rol | 403 | "Acceso denegado" |
| catalog | API no encontrada | 404 | "API no encontrada" |
| api-detail | Suscripción duplicada | 409 | "Ya tienes una suscripción activa para esta API" |
| api-detail | API no disponible | 422 | "La API no está disponible para contratación" |
| api-detail | Try-out timeout | 504 | "Tiempo de espera agotado" |
| api-keys | API Key revocada | 401 | "API Key revocada" |
| rate-limiter | Límite excedido | 429 | "Límite de peticiones excedido" |
| global | Ruta no definida | 404 | "Ruta no encontrada" |
| global | Error no controlado | 500 | "Error interno del servidor" |

### Manejo de errores no controlados

El proceso Node.js registra los handlers globales para evitar caídas silenciosas:

```
process.on('uncaughtException', ...)   → log + graceful shutdown
process.on('unhandledRejection', ...) → log + graceful shutdown
```

---

## Testing Strategy

### Enfoque dual

El proyecto usa dos tipos de pruebas complementarias:

1. **Unit tests (Jest + Supertest)**: Verifican comportamientos específicos, casos de borde y condiciones de error con ejemplos concretos. Se usan mocks para aislar dependencias externas (base de datos, Redis, servicios externos).

2. **Property-based tests (Jest + fast-check)**: Verifican propiedades universales que deben cumplirse para cualquier entrada válida. Cada propiedad del diseño se implementa como un test de propiedad con mínimo 100 iteraciones.

### Cobertura por módulo

| Módulo | Unit tests | Property tests |
|---|---|---|
| auth | Login, registro, 2FA, refresh | Props 1–5 |
| catalog | Paginación, filtros, búsqueda | Props 6–8 |
| api-keys | Generación, revocación, listado | Props 9–10 |
| rate-limiter | Ventana de tiempo, headers | Prop 11 |
| notifications | Creación, lectura, mark-all | Props 12–13 |
| middlewares | authenticate, authorize, errorHandler | Ejemplos concretos |

### Configuración de property tests

Cada test de propiedad debe:
- Ejecutar mínimo **100 iteraciones** (`numRuns: 100` en fast-check)
- Incluir un comentario con el tag de referencia al diseño:
  ```
  // Feature: api-marketplace, Property N: <texto de la propiedad>
  ```
- Usar mocks para base de datos y Redis para mantener los tests rápidos y deterministas

### Tests de integración

Para los flujos end-to-end (login completo con 2FA, contratación de API + generación de key + notificación), se usan tests de integración con una base de datos PostgreSQL de prueba (Docker) y Redis de prueba. Estos tests se ejecutan en CI pero no en el ciclo de desarrollo local por defecto.
