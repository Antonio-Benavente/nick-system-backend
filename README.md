# Nick System — Backend

API REST Express 4 + MySQL (`mysql2`) en ESM. Es la fuente de verdad de los endpoints: los **controllers** definen los shapes de request/response.

Despliegue en Render (`render.yaml` + `Dockerfile`, Node 24 Alpine). Requiere Node 24 (LTS) en desarrollo, Docker y Render.

## Desarrollo

```bash
pnpm install
pnpm dev      # nodemon
pnpm start    # node
```

La versión de Node está fijada en **24 LTS** (`.nvmrc`, `.node-version`, `engines`, Dockerfile y Render).

## Contenido

- [Desarrollo](#desarrollo)
- [Variables de Entorno](#variables-de-entorno-env)
- [Arquitectura y Código](#arquitectura-y-código)
  - [Capas](#capas)
  - [Estructura de `src/`](#estructura-de-src)
  - [Roles y autenticación](#roles-y-autenticación)
  - [Rate limiting](#rate-limiting)
  - [Seguridad](#seguridad)
  - [Observabilidad](#observabilidad)
  - [Idempotencia](#idempotencia)
  - [Validación de evidencias](#validación-de-evidencias)
  - [Mantenimiento en segundo plano](#mantenimiento-en-segundo-plano)
  - [Rutas montadas](#rutas-montadas-sin-prefijo-api)
- [Endpoints](#endpoints)
  - [Autenticación](#autenticación)
  - [Sesiones revocables](#sesiones-revocables)
  - [Admin](#admin-requiere-rol-admin)
  - [Categorías](#categorías)
  - [Técnicos](#técnicos-requiere-rol-tecnico)
  - [Clientes](#clientes-requiere-rol-cliente)
  - [Evidencias](#evidencias-requieren-auth-sin-restricción-de-rol)
  - [Notificaciones](#notificaciones)
  - [Tickets (admin)](#tickets-admin)
  - [Tickets (técnico)](#tickets-técnico)
  - [Estados del ticket](#estados-del-ticket)
  - [Paginación](#paginación)
  - [Auditoría de credenciales](#auditoría-de-credenciales)
  - [Webhooks](#webhooks-tickets-entrantes)
  - [Seguimiento público de tickets](#seguimiento-público-de-tickets)
  - [Confirmación del servicio por el cliente](#confirmación-del-servicio-por-el-cliente)
  - [Health Check y readiness](#health-check-y-readiness)
- [Tickets Entrantes (WhatsApp y Correo)](#tickets-entrantes-whatsapp-y-correo)
  - [Código del ticket](#código-del-ticket)
  - [Interacción de WhatsApp](#interacción-de-whatsapp)
  - [Bitácora de webhooks](#bitácora-de-webhooks)
  - [Parseo del mensaje de WhatsApp](#parseo-del-mensaje-de-whatsapp)
  - [Parseo del correo](#parseo-del-correo)
  - [Deduplicación](#deduplicación)
  - [Acuse automático](#acuse-automático)
  - [Notificación interna del ticket](#notificación-interna-del-ticket)
  - [Pruebas locales sin túnel](#pruebas-locales-sin-túnel)
  - [Configuración en Resend](#configuración-en-resend)
  - [Webhook público y túnel](#webhook-público-y-túnel)
- [Base de Datos](#base-de-datos)
  - [Cambios de esquema](#cambios-de-esquema)

---

## Variables de Entorno (`.env`)

`DATABASE_URL` y `JWT_SECRET` hacen que el servidor **no arranque** si faltan. El resto se valida en `src/config/env.js` con zod: en **producción** los grupos de correo, correo entrante y WhatsApp también son obligatorios; en desarrollo solo generan avisos. Los errores se listan todos juntos y nunca imprimen valores secretos. Ningún otro archivo lee `process.env` directamente.

| Variable                                             | Notas                                                                                                                                                                                                                                                                                                                                        |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PORT`                                               | Puerto del servidor (default 4000)                                                                                                                                                                                                                                                                                                           |
| `NODE_ENV`                                           | `development` hace el CORS permisivo y activa logs                                                                                                                                                                                                                                                                                           |
| `TRUST_PROXY`                                        | Saltos de proxy confiables para `req.ip` (default 1, Render)                                                                                                                                                                                                                                                                                 |
| `APP_TIMEZONE`                                       | Zona horaria de presentación (default `America/Lima`). Los `DATETIME` se guardan en UTC y la API los muestra en esta zona; las columnas `DATE` (p. ej. `reportes.fecha`) son días calendario y se devuelven como `YYYY-MM-DD` sin conversión (`dateStrings: ['DATE']` en el pool)                                                            |
| `DATABASE_URL`                                       | URI de pool mysql2 (**obligatoria**)                                                                                                                                                                                                                                                                                                         |
| `JWT_SECRET`                                         | Clave para firmar tokens (**obligatoria**)                                                                                                                                                                                                                                                                                                   |
| `JWT_EXPIRES_IN`                                     | Expiración del token (`1d`, etc.)                                                                                                                                                                                                                                                                                                            |
| `JWT_EXPIRES_IN_APP_TECNICOS`                        | Expiración del token de la app Android: `365d`. Es solo un respaldo; el control real es la revocación por dispositivo                                                                                                                                                                                                                        |
| `TICKET_CODIGO_SECRET`                               | Clave del HMAC con el que se genera el código público del ticket. Si se deja vacía cae a `JWT_SECRET`, así que no es obligatoria. En Render se genera sola                                                                                                                                                                                   |
| `CLAVES_ENCRYPTION_KEY`                              | Clave AES-256-GCM para cifrar las contraseñas de la tabla `claves`. Acepta 32 bytes en base64, 64 hex o 32 caracteres UTF-8. **Obligatoria en producción**; en desarrollo, si falta, se guarda sin cifrar                                                                                                                                    |
| `RESEND_API_KEY`                                     | API key de Resend (envío de emails)                                                                                                                                                                                                                                                                                                          |
| `EMAIL_FROM`                                         | Remitente de los emails                                                                                                                                                                                                                                                                                                                      |
| `FRONTEND_URL`                                       | URL del frontend (se usa en los enlaces de seguimiento de los acuses)                                                                                                                                                                                                                                                                        |
| `ALLOWED_ORIGINS`                                    | Orígenes adicionales permitidos (separados por comas)                                                                                                                                                                                                                                                                                        |
| `RESEND_WEBHOOK_SECRET`                              | Signing secret del webhook de Resend. Vacía en dev (se omite la verificación); **obligatoria en producción**                                                                                                                                                                                                                                 |
| `LOG_LEVEL`                                          | Nivel de pino: `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `silent` (default `info`)                                                                                                                                                                                                                                                 |
| `SENTRY_DSN`                                         | DSN de Sentry. Sin valor no se inicializa                                                                                                                                                                                                                                                                                                    |
| `SENTRY_TRACES_SAMPLE_RATE`                          | Muestreo de trazas de Sentry (default `0.1`)                                                                                                                                                                                                                                                                                                 |
| `FF_INCOMING_EVENTS`                                 | `off`, `observe` o `enforce`. Deduplicación técnica de webhooks (default `observe`)                                                                                                                                                                                                                                                          |
| `FF_ZOD_VALIDATION`                                  | `off`, `observe` o `enforce`. Zod valida y registra; en `enforce` rechaza (default `observe`)                                                                                                                                                                                                                                                |
| `FF_IDEMPOTENCY`                                     | `off` o `enforce`. Activa el header `Idempotency-Key` (default `off` si la variable no existe; en Render/producción: `enforce`)                                                                                                                                                                                                              |
| `FF_PUSH`                                            | `off` o `enforce`. Envío de notificaciones push de la app de técnicos (default `off`). Con `off` no se llama a Expo                                                                                                                                                                                                                          |
| `EXPO_ACCESS_TOKEN`                                  | Opcional. Token de acceso de Expo para el envío de push. Sin él Expo acepta el envío sin autenticación                                                                                                                                                                                                                                       |
| `APP_TECNICOS_VERSION_MINIMA`                        | Versión mínima aceptada por la app Android, formato `1.2.3` (default `1.0.0`)                                                                                                                                                                                                                                                                |
| `APP_TECNICOS_URL_DESCARGA`                          | URL fija del APK (`/descargas/nick-system-tecnicos.apk`). Si está vacía, `/publico/app-tecnicos` responde `url_descarga: null`                                                                                                                                                                                                               |
| `EVIDENCIAS_MAX_MB`                                  | Tamaño máximo por archivo de evidencia, en MB (default 10)                                                                                                                                                                                                                                                                                   |
| `EVIDENCIAS_HOSTS`                                   | Hosts permitidos para las URLs de evidencias, separados por comas. Vacío = `res.cloudinary.com`                                                                                                                                                                                                                                              |
| `WHATSAPP_TOKEN`                                     | Token de acceso de Meta Cloud API                                                                                                                                                                                                                                                                                                            |
| `WHATSAPP_PHONE_NUMBER_ID`                           | ID del número de WhatsApp Business                                                                                                                                                                                                                                                                                                           |
| `WHATSAPP_VERIFY_TOKEN`                              | Token que Meta exige al suscribir el webhook                                                                                                                                                                                                                                                                                                 |
| `WHATSAPP_APP_SECRET`                                | App secret de Meta para validar `x-hub-signature-256`. Vacía en dev; **obligatoria en producción**                                                                                                                                                                                                                                           |
| `WHATSAPP_GRAPH_VERSION`                             | Versión de la Graph API (usada en los envíos)                                                                                                                                                                                                                                                                                                |
| `WHATSAPP_CONVERSACION_MINUTOS`                      | Minutos que se espera la respuesta con los datos antes de volver a pedirla (default 30)                                                                                                                                                                                                                                                      |
| `WHATSAPP_PREFIJO_PAIS`                              | Prefijo que se antepone a un número local de 9 dígitos (default `51`)                                                                                                                                                                                                                                                                        |
| `WHATSAPP_INTENTOS_MAXIMOS`                          | Intentos fallidos que el cliente tiene antes de que se cree el ticket igual, con los valores por defecto (default 2). Evita el bucle infinito de "faltan datos"                                                                                                                                                                              |
| `WHATSAPP_CONSULTA_TICKET_DIAS`                      | Ventana hacia atrás para buscar el ticket en "ya vieron mi caso" (default 90 días). Evita devolver un caso de hace meses                                                                                                                                                                                                                     |
| `WHATSAPP_MENSAJES_DIAS`                             | Días que se conserva el registro de idempotencia del webhook (default 7). Pasado ese plazo Meta ya no reintenta y la fila solo ocupa espacio                                                                                                                                                                                                 |
| `TICKET_EMPRESA_CORREO`                              | `empresa_solicitante` por defecto cuando el correo viene de un proveedor gratuito (Gmail, Hotmail, etc.). Solo importa su inicial para el código                                                                                                                                                                                             |
| `TICKET_EMPRESA_WHATSAPP`                            | `empresa_solicitante` por defecto cuando el mensaje de WhatsApp no incluye empresa                                                                                                                                                                                                                                                           |
| `TICKET_URGENCIA_TELEFONO` / `TICKET_URGENCIA_EMAIL` | Contacto de urgencias que se agrega al acuse de ticket creado. Si ambos están vacíos, la línea no se incluye                                                                                                                                                                                                                                 |
| `TICKET_NOTIFICACION_EMAIL`                          | Destinatarios del correo interno con el detalle de cada ticket entrante (separados por comas). Se dispara con **los dos canales de entrada**: correo y WhatsApp. **Vacía = no se envía nada**, o sea el ticket se crea y nadie se entera. En `render.yaml` está declarada con `sync: false`: hay que rellenarla a mano en el panel de Render |
| `WARMUP_URL`                                         | Destino del ping de mantenimiento. Si se deja vacío se usa `RENDER_EXTERNAL_URL`, que Render define sola en producción                                                                                                                                                                                                                       |
| `WARMUP_MINUTOS`                                     | Cada cuántos minutos se hace el ping (10). `0` lo desactiva                                                                                                                                                                                                                                                                                  |
| `WARMUP_HORARIO`                                     | Franja horaria (hora de Lima) en la que se hace el ping, p. ej. `08:00-22:00`. Fuera de ella no se hace, para no gastar las 750 h/mes del plan gratis de Render                                                                                                                                                                              |

---

## Arquitectura y Código

### Capas

```
routes → validators → controllers → services → MySQL (pool)
```

Los controllers son la **fuente de verdad** de los shapes de request/response: validan, orquestan y responden. El acceso a datos y las reglas de negocio viven en `services/` (`admin`, tickets, técnicos, clientes, claves, categorías, evidencias, gastos, entidades, emails, WhatsApp e ingesta). Los controllers no arman SQL salvo en módulos heredados acotados (`auth`, `tecnico`, `cliente`, `evidencias`, `auditoría` y `dispositivos`).

Criterios aplicados de forma pragmática:

- **SRP**: cada controller delega la persistencia en un servicio; cada servicio agrupa un dominio.
- **OCP**: las limpiezas periódicas se declaran en una lista (`limpieza.service.js`) y los filtros de tickets en un constructor de condiciones; agregar un caso no obliga a tocar el bucle principal.
- **DRY**: helpers compartidos en `utils/` (`soloDefinidos`) en vez de repetir el mismo `reduce` en varios controllers.
- **DIP (pragmático)**: los controllers dependen de servicios de dominio en lugar del pool; la transacción y el cifrado se resuelven dentro de esos servicios.

### Estructura de `src/`

```
src/
├── config/
│   ├── env.js                          # Configuración validada con zod (única lectura de process.env)
│   ├── db.js                           # Pool de conexiones MySQL (mysql2, timezone UTC)
│   ├── logs.js                         # pino + contexto de request + parche de console
│   └── sentry.js                       # Inicialización y captura de excepciones
├── routes/                             # Definición de rutas + middlewares
│   └── webhooks.routes.js              # /webhooks/resend/email y /webhooks/whatsapp
├── validators/
│   ├── validators.js                   # Validación genérica (lanza ValidationError → 400)
│   ├── schemas.js                      # Esquemas zod + validarConZod (observe/enforce)
│   └── ticketValidators.js             # Validadores de tickets y esUUID()
├── controllers/                        # Fuente de verdad de request/response
│   ├── tickets.admin.controller.js     # Tickets: listado, alta y gestión (admin)
│   ├── tickets.tecnico.controller.js   # Tickets asignados al técnico
│   ├── tickets.publico.controller.js   # Seguimiento y conformidad pública
│   ├── tickets.comun.js                # Helpers compartidos de tickets
│   └── webhooks.controller.js          # Handlers de Resend y Meta
├── services/
│   ├── admin.service.js                # Dashboard, reportes y filtros del panel admin
│   ├── tecnicos.service.js             # CRUD de técnicos y credenciales de su usuario
│   ├── clientes.service.js             # CRUD de clientes y credenciales de su usuario
│   ├── claves.service.js               # CRUD de credenciales + duplicados + cifrado
│   ├── categorias.service.js           # Categorías y resolución/creación al vuelo
│   ├── ticketService.js                # crearTicket (genera el código), transiciones, consultas y COLUMNAS_TICKET
│   ├── ticketIngesta.service.js        # Alta de tickets entrantes
│   ├── whatsappParser.service.js       # Parseo y plantillas de WhatsApp (testeable sin BD)
│   ├── incomingEvents.service.js       # Idempotencia técnica de webhooks
│   ├── clavesCifrado.service.js        # AES-256-GCM para credenciales de la tabla claves
│   ├── evidenciasRemotas.service.js    # HEAD a la URL: MIME, host y tamaño de evidencias
│   ├── acceso.service.js               # Quién puede ver cada reporte, ticket o gasto
│   ├── gastos.service.js               # CRUD de ticket_gastos
│   ├── health.service.js               # Liveness/readiness y preflight de MySQL
│   ├── warmup.service.js               # Ping de mantenimiento contra la URL pública
│   ├── limpieza.service.js             # Registro de tareas cron de limpieza
│   ├── email.service.js                # Resend: reportes y acuses
│   ├── whatsapp.service.js             # Meta Cloud API: envío + verificación de firma
│   ├── svix.service.js                 # Verificación de firma Svix (Resend)
│   └── resendInbound.service.js        # Descarga del email recibido
├── middlewares/                        # auth, role, error, requestContext, idempotencia, límites
├── utils/
│   ├── fechas.js                       # Formato único en la zona horaria de la aplicación
│   └── objetos.js                      # Helpers de objetos (soloDefinidos)
├── app.js                              # Express, CORS, rawBody, /health, /ready, montaje de rutas
└── server.js                           # Punto de entrada (escucha en PORT)
```

### Roles y autenticación

JWT en `Authorization: Bearer <token>`. Payload `{ id, uuid, role }`.

- `admin` — acceso total.
- `tecnico` — crear/editar sus reportes, ver clientes.
- `cliente` — ver sus reportes, aprobar/rechazar.

Dos estilos de protección:

- Router completo: `router.use(authMiddleware, roleMiddleware('rol'))` (admin, cliente, tecnicos).
- Por ruta individual (categorias, notificaciones).
- Evidencias solo exige `authMiddleware`, sin restricción de rol.

`validators.js` lanza `ValidationError`; el `errorHandler` de `error.middleware.js` la convierte en respuesta 400.

#### `req.user` trae la entidad resuelta

Además de `{ id, uuid, name, email, role }`, el `authMiddleware` cuelga la fila
del técnico o del cliente:

```js
req.user.tecnico = { id, uuid }; // rol tecnico
req.user.cliente = { id }; // rol cliente
```

El motivo es que el middleware ya hace un `LEFT JOIN` a `tecnicos` / `clientes`
para comprobar que la cuenta esté activa, así que la fila está ahí. **Usa
`req.user.tecnico` en vez de volver a llamar a `getTecnicoByUserId`**: repetirlo
costaba una query extra en cada request de todo el router (un alta de gasto eran
5 consultas donde bastaban 3).

`acceso.service.js` y `notificaciones.service.js` conservan el fallback a la
query para cuando `user` no trae la entidad, que es el caso de las llamadas que
no pasan por el middleware. Los guards de rol no cambian.

### Rate limiting

- Global (router `/`): 1000 requests / 15 min, excluye `/health` y `/ready`.
- Por rol (después de autenticar): `admin` 1500, `tecnico` 600 y `cliente` 300 requests / 15 min. Sin rol cae en el límite público.
- `POST /auth/login`: 15 requests / 15 min (solo cuenta los fallidos).
- `PATCH /auth/password`: 10 requests / 15 min.
- `POST /notificaciones/reporte/:uuid/enviar`: 20 requests / 15 min.
- `GET /publico/tickets/:uuid`: 60 requests / 15 min (limitador propio).
- `PATCH /publico/tickets/:uuid/conformidad`: 10 requests / 15 min (limitador propio, más estricto porque escribe).
- `GET /publico/app-tecnicos`: 120 requests / 15 min (limitador propio).

### Seguridad

- **Helmet** global.
- **Compression** global (se desactiva por request con `x-no-compression`).
- **CORS**: permisivo en desarrollo; en producción permite `nicksystem.com`, `www.nicksystem.com`, `localhost:5173` y los orígenes de `ALLOWED_ORIGINS`.
- **Graceful shutdown**: SIGTERM/SIGINT cierran server + pool.
- **Password hashing**: bcrypt, 10 rounds (máximo 72 caracteres, límite de bcrypt).
- **Sesiones revocables**: ver la sección de autenticación.
- **Auditoría de credenciales**: ver la sección de credenciales.
- **Errores de base de datos mapeados**: `responderError` (`error.middleware.js`) traduce `ER_DUP_ENTRY` → 409, `ER_DATA_TOO_LONG` → 400, `ER_NO_REFERENCED_ROW_2` → 400, etc. Los controllers lo usan en sus `catch` para que esas respuestas sí lleguen al cliente.
- **Webhooks**: firmados con `node:crypto` + `fetch` (sin dependencias extra). `app.js` captura el **cuerpo crudo** con `express.json({ verify })` porque la firma se calcula sobre los bytes originales. **No quitar ese `verify`.**

### Observabilidad

- **pino** (`config/logs.js`) reemplaza `console.*` conservando la firma conocida. Cada petición lleva `X-Request-Id` (se reutiliza si el cliente manda uno válido) y los logs incluyen `requestId`, `userId`, `route`, `status` y `ms`. `password`, `token` y `authorization` se redactan.
- **Sentry** (`config/sentry.js`) solo se inicializa si hay `SENTRY_DSN`; captura excepciones no manejadas con `requestId`, ruta y usuario. Usa `RENDER_GIT_COMMIT` como `release` cuando Render lo inyecta.
- **Bitácora de negocio**: login/logout/cambio de contraseña, ticket creado, transiciones de estado, vinculación de cliente y webhooks procesados.

### Idempotencia

| Mecanismo                              | Dónde              | Qué evita                                       |
| -------------------------------------- | ------------------ | ----------------------------------------------- |
| `tickets.mensaje_externo_id` (UNIQUE)  | Dominio            | Dos tickets para el mismo `wamid` / `email_id`  |
| `incoming_events`                      | Webhooks           | Procesar dos veces el mismo evento entregado    |
| `idempotency_keys` + `Idempotency-Key` | Endpoints mutantes | Repetir una escritura por reintento del cliente |

`FF_INCOMING_EVENTS=observe` registra el evento y deja pasar; `enforce` omite los ya procesados. `FF_IDEMPOTENCY=enforce` activa la clave en crear ticket, conformidad pública, evidencias, transiciones y alta de gastos. Render usa `enforce` en producción para que las `Idempotency-Key` enviadas por la app de técnicos tengan efecto; el default del código sigue siendo `off` cuando la variable no está definida. Sin tabla (despliegue previo a la migración) ambos mecanismos degradan y dejan pasar la petición.

### Cifrado de credenciales (`claves`)

Las columnas `password`, `pc_password` y `anydesk_password` se guardan cifradas con **AES-256-GCM** (`enc:v1:<iv>:<tag>:<ciphertext>`). La API las descifra solo al listarlas para el admin; al crear o actualizar se cifran antes del `INSERT`/`UPDATE`.

- La clave vive en `CLAVES_ENCRYPTION_KEY`, nunca en la base de datos.
- Los valores antiguos en texto plano se siguen leyendo (compatibilidad durante el despliegue).
- Migración de datos existentes: `node scripts/cifrar-claves.js`.
- Rollback: `node scripts/cifrar-claves.js --descifrar` y luego el `ALTER TABLE` inverso correspondiente.
- Si se pierde la clave, las credenciales cifradas no se pueden recuperar.

### Validación de evidencias

La API no confía en el frontend: además de validar URL/tipo/orden, hace un `HEAD` a la URL de Cloudinary (6 s de timeout, 5 en paralelo) y comprueba `Content-Type`, `Content-Length` y que el host esté en `EVIDENCIAS_HOSTS`. Si el `HEAD` falla por red, se registra el aviso y se guarda la evidencia; si responde con un tipo o tamaño inválido, se rechaza con 400. La resolución de la imagen no se comprueba en el backend.

`server.js` corre cada 15 minutos la limpieza de `whatsapp_conversaciones`, `whatsapp_mensajes`, `incoming_events` (procesados/fallidos de más de 30 días), `idempotency_keys` (más de 24 h) y `dispositivos` revocados (solo si `token_vivo_hasta <= NOW()`, copiando antes a `dispositivos_auditoria`) para que esas tablas no crezcan sin control. Las tareas se cancelan en el shutdown.

### Rutas montadas (sin prefijo `/api`)

`/auth`, `/admin`, `/tecnicos`, `/clientes`, `/categorias`, `/evidencias`, `/notificaciones`, `/publico`, `/webhooks`, `/health`, `/ready`.

> `/webhooks` se monta **fuera** del router con rate limit global y **no** lleva autenticación.

---

## Endpoints

### Autenticación

| Método | Ruta             | Acceso      | Descripción                                                                                                         |
| ------ | ---------------- | ----------- | ------------------------------------------------------------------------------------------------------------------- |
| POST   | `/auth/login`    | Público     | Login, devuelve `{ token, user }`                                                                                   |
| GET    | `/auth/me`       | Autenticado | Usuario de la sesión actual                                                                                         |
| POST   | `/auth/logout`   | Autenticado | Revoca **todos** los tokens web del usuario, o **solo el dispositivo** si el token es de la app                     |
| PATCH  | `/auth/password` | Autenticado | Cambia la contraseña propia (`{ password_actual, password_nuevo }`), revoca los tokens web y todos los dispositivos |

### Sesiones revocables

El token web lleva `sv` (`users.sesion_version`). Cada petición autenticada compara ese valor con el de la base:

- `POST /auth/logout` (token web), `PATCH /auth/password`, el cambio de contraseña de un cliente/técnico y su inactivación incrementan `sesion_version` → todos los tokens previos dejan de servir.
- Si el técnico o el cliente está `inactivo`, el middleware responde **401** aunque el token no haya expirado.
- `authMiddleware` hace una consulta indexada por request (`users.id` + `users.uuid`); a cambio, un cambio de rol o un bloqueo surte efecto de inmediato.

#### App de técnicos: sesión por dispositivo

El login de la app envía `X-Cliente: app-tecnicos` y, opcionalmente, `{ dispositivo: { nombre, plataforma, app_version } }`. La cabecera **no concede permisos**: solo selecciona el flujo con dispositivo. El rol se sigue validando y un admin o cliente recibe **403** sin token.

- Cada login crea una fila en `dispositivos` con un `sid` (UUID) y firma el JWT con `{ id, uuid, role, sid }` y `JWT_EXPIRES_IN_APP_TECNICOS`.
- Un token con `sid` es válido solo si su fila existe, pertenece al mismo usuario y tiene `revocado_at IS NULL`. Esa comprobación va en el mismo `LEFT JOIN` del `authMiddleware`.
- Los tokens con `sid` **no** miran `sesion_version`: cerrar sesión en el portal web no debe tumbar el teléfono.
- `POST /auth/logout` con un token de app revoca **solo ese dispositivo** y borra su token de push. El logout web mantiene el comportamiento anterior.
- Cambio de contraseña (propio o por admin), inactivación, restauración, borrado, «cerrar sesiones» y revocación desde el admin llaman a `revocarDispositivos(userId, { sid?, motivo })`.
- `last_seen_at` se actualiza como máximo cada 5 minutos, sin bloquear la respuesta.
- La purga del cron de 15 min elimina solo filas revocadas con `token_vivo_hasta <= NOW()` y antes copia el resumen a `dispositivos_auditoria`. Las revocadas con un JWT aún vigente se conservan hasta que expire.

No existe hoy un endpoint de cambio de rol. Si se añade, debe llamar a `revocarDispositivos` como el resto de acciones de la tabla anterior.

### Admin (requiere rol `admin`)

| Método | Ruta                                     | Descripción                                                                             |
| ------ | ---------------------------------------- | --------------------------------------------------------------------------------------- |
| GET    | `/admin/dashboard`                       | Estadísticas del sistema (reportes + tickets)                                           |
| GET    | `/admin/reportes`                        | Listar reportes (con filtros)                                                           |
| PUT    | `/admin/reportes/:uuid`                  | Editar reporte                                                                          |
| GET    | `/admin/claves`                          | Listar credenciales (**queda auditado**)                                                |
| GET    | `/admin/claves/auditoria`                | Registrar de consultas/ediciones de credenciales                                        |
| POST   | `/admin/claves`                          | Crear credencial                                                                        |
| PUT    | `/admin/claves/:id`                      | Actualizar credencial                                                                   |
| DELETE | `/admin/claves/:id`                      | Inactivar credencial (soft delete)                                                      |
| PATCH  | `/admin/claves/:id/restaurar`            | Restaurar credencial                                                                    |
| GET    | `/admin/tecnicos`                        | Listar técnicos                                                                         |
| GET    | `/admin/tecnicos/:uuid`                  | Detalle de técnico                                                                      |
| POST   | `/admin/tecnicos`                        | Crear técnico (**password obligatorio**)                                                |
| PUT    | `/admin/tecnicos/:uuid`                  | Actualizar técnico (update parcial)                                                     |
| DELETE | `/admin/tecnicos/:uuid`                  | Inactivar técnico                                                                       |
| PATCH  | `/admin/tecnicos/:uuid/restaurar`        | Restaurar técnico                                                                       |
| GET    | `/admin/tecnicos/:uuid/dispositivos`     | Dispositivos de la app (nombre, versión, última actividad, push, revocado)              |
| GET    | `/admin/dispositivos`                    | Listado global paginado de dispositivos de todos los técnicos (filtro `tecnico_uuid`)   |
| DELETE | `/admin/tecnicos/:uuid/dispositivos/:id` | Revocar un dispositivo concreto. Exige `{ motivo }` (obligatorio, máximo 50 caracteres) |
| POST   | `/admin/tecnicos/:uuid/cerrar-sesiones`  | Revocar todos los dispositivos del técnico                                              |

`GET /admin/dispositivos` acepta `pagina`, `por_pagina` y `tecnico_uuid` (opcional). Devuelve un arreglo y el total en `X-Total-Count`, ordenado por nombre de técnico y, dentro de cada técnico, por nombre de dispositivo. Cada fila incluye `tecnico_uuid`, `tecnico_nombre`, `nombre`, `plataforma`, `app_version`, `created_at`, `last_seen_at`, `estado`, `motivo_revocacion` y `tiene_push`.
| GET | `/admin/clientes` | Listar clientes |
| GET | `/admin/clientes/:uuid` | Detalle de cliente |
| POST | `/admin/clientes` | Crear cliente |
| PUT | `/admin/clientes/:uuid` | Actualizar cliente (update parcial) |
| DELETE | `/admin/clientes/:uuid` | Inactivar cliente |
| PATCH | `/admin/clientes/:uuid/restaurar` | Restaurar cliente |

> `PUT /admin/clientes/:uuid` y `PUT /admin/tecnicos/:uuid` son **update parcial**: solo se escriben los campos enviados. Un body vacío responde 400.

### Categorías

El formulario del técnico usa un `datalist`: puede elegir del catálogo o escribir una nueva. Si el nombre no existe, el backend **crea la fila** en `categorias` dentro de la misma transacción y devuelve `categoria_creada: true`. Como el cotejo usa la collation `utf8mb4_unicode_ci`, escribir "servicio de backups" en minúsculas reutiliza la categoría existente y no duplica nada.

Esto evita el problema original (reportes con categorías que no existen en `categorias` y salen duplicadas/partidas en `/admin/reportes/por-categoria`). Para corregir o quitar las que se hayan creado por error: `GET/PUT/DELETE /categorias` y `PATCH /categorias/:id/restaurar`.

### Técnicos (requiere rol `tecnico`)

| Método | Ruta                                       | Descripción                                                                                                                                                  |
| ------ | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| GET    | `/tecnicos/mi-perfil`                      | Perfil del técnico                                                                                                                                           |
| GET    | `/tecnicos/mis-reportes`                   | Listar mis reportes                                                                                                                                          |
| GET    | `/tecnicos/reportes/:uuid`                 | Detalle de un reporte activo propio (misma forma que un elemento de `/mis-reportes`; 404 si es ajeno o no existe)                                            |
| GET    | `/tecnicos/mis-estadisticas`               | Estadísticas propias                                                                                                                                         |
| POST   | `/tecnicos/reportes`                       | Crear nuevo reporte (si la categoría no existe, **se crea automáticamente**). Enviar `ticket_uuid` para vincularlo; los datos del ticket se usan como origen |
| PUT    | `/tecnicos/reportes/:reporteUUID`          | Editar mi reporte                                                                                                                                            |
| POST   | `/tecnicos/reportes/:reporteUUID/reenviar` | Reabrir y re-notificar: si estaba `no_conforme` vuelve a `por_confirmar` (limpia `aprobado_por`) y manda el correo                                           |
| GET    | `/tecnicos/clientes`                       | Listar clientes (para asignar reporte)                                                                                                                       |
| GET    | `/tecnicos/mis-tickets`                    | Tickets asignados                                                                                                                                            |
| GET    | `/tecnicos/avisos`                         | Avisos pendientes de otros tickets                                                                                                                           |
| PATCH  | `/tecnicos/tickets/:uuid/aceptar`          | Aceptar un aviso (asigna solo si el ticket está sin técnico)                                                                                                 |
| PATCH  | `/tecnicos/tickets/:uuid/iniciar-servicio` | Poner en proceso                                                                                                                                             |
| PATCH  | `/tecnicos/tickets/:uuid/atender`          | Marcar atendido (`{ nota, solucion? }`; la nota es obligatoria)                                                                                              |
| PATCH  | `/tecnicos/tickets/:uuid/esperar-cliente`  | Dejar el ticket a la espera de respuesta del cliente                                                                                                         |
| PATCH  | `/tecnicos/tickets/:uuid/reanudar`         | Volver a `en_servicio` tras la respuesta del cliente                                                                                                         |

> **El técnico no marca la conformidad.** `POST /tecnicos/reportes` ignora `cliente_conforme` y `aprobado_por`: guarda `por_confirmar`, o copia la conformidad ya registrada en el ticket si se creó con `ticket_uuid`. `PUT /tecnicos/reportes/:reporteUUID` los descarta del body. La conformidad solo la registra el cliente en `PATCH /clientes/reportes/:uuid/conformidad`.
>
> **Reabrir un reporte rechazado** es la única excepción: `POST /tecnicos/reportes/:reporteUUID/reenviar` pone un reporte `no_conforme` de vuelta en `por_confirmar`, limpia `aprobado_por` y envía la notificación al cliente. El técnico reabre la revisión, nunca la aprueba.

### Clientes (requiere rol `cliente`)

| Método | Ruta                                   | Descripción                              |
| ------ | -------------------------------------- | ---------------------------------------- |
| GET    | `/clientes/mi-perfil`                  | Perfil del cliente                       |
| GET    | `/clientes/mis-reportes`               | Listar mis reportes                      |
| GET    | `/clientes/reportes/:uuid`             | Detalle de un reporte propio             |
| PATCH  | `/clientes/reportes/:uuid/conformidad` | Aprobar/rechazar (solo reportes activos) |

### Categorías

| Método | Ruta                        | Acceso                | Descripción       |
| ------ | --------------------------- | --------------------- | ----------------- |
| GET    | `/categorias`               | Cualquier autenticado | Listar categorías |
| POST   | `/categorias`               | Admin                 | Crear categoría   |
| PUT    | `/categorias/:id`           | Admin                 | Actualizar        |
| DELETE | `/categorias/:id`           | Admin                 | Inactivar         |
| PATCH  | `/categorias/:id/restaurar` | Admin                 | Restaurar         |

### Evidencias (requieren auth, sin restricción de rol)

| Método | Ruta                                          | Descripción    |
| ------ | --------------------------------------------- | -------------- | ------------------------------------------------------------------------- |
| POST   | `/evidencias/reporte/:reporte_uuid`           | Técnico, Admin | Subir evidencia (URL de Cloudinary)                                       |
| POST   | `/evidencias/reporte/:reporte_uuid/batch`     | Técnico, Admin | Subir varias (`{ evidencias: [...] }`, máx. 120)                          |
| GET    | `/evidencias/reporte/:reporte_uuid`           | Autenticado    | Listar evidencias del reporte                                             |
| PUT    | `/evidencias/:uuid`                           | Técnico, Admin | Actualizar evidencia (parcial, valida `url`/`tipo`/`descripcion`/`orden`) |
| DELETE | `/evidencias/:uuid`                           | Técnico, Admin | Eliminar (hard delete)                                                    |
| PATCH  | `/evidencias/reporte/:reporte_uuid/reordenar` | Técnico, Admin | Reordenar (`{ orden: ["uuid1", ...] }`)                                   |

Autorización: además de autenticado, el usuario debe ser propietario del reporte (el técnico dueño, el cliente dueño) o `admin`. Si no, responde **404** para no filtrar la existencia de reportes ajenos. Vive en `src/services/acceso.service.js`.

`PATCH .../reordenar` valida que la lista no tenga UUIDs repetidos, que todos pertenezcan al reporte y los deja en transacción. Las evidencias que no vengan en la lista se van al final, sin huecos.

### Notificaciones

| Método | Ruta                                   | Acceso         | Descripción                                                                        |
| ------ | -------------------------------------- | -------------- | ---------------------------------------------------------------------------------- |
| POST   | `/notificaciones/reporte/:uuid/enviar` | Tecnico, Admin | Email al cliente con el reporte (el técnico solo puede notificar reportes propios) |
| GET    | `/notificaciones/verificar`            | Admin          | Verificar configuración de Resend                                                  |

> Si Resend falla la respuesta es **502** con un mensaje genérico: el detalle del proveedor solo queda en el log del servidor.

### Tickets (admin)

| Método | Ruta                                    | Acceso | Descripción                                                                               |
| ------ | --------------------------------------- | ------ | ----------------------------------------------------------------------------------------- |
| GET    | `/admin/tickets`                        | Admin  | Listar tickets                                                                            |
| POST   | `/admin/tickets`                        | Admin  | Crear ticket manual                                                                       |
| GET    | `/admin/tickets/:uuid`                  | Admin  | Detalle de ticket                                                                         |
| PATCH  | `/admin/tickets/:uuid/datos`            | Admin  | Editar ubicación, categoría, contacto en sitio y solución                                 |
| PATCH  | `/admin/tickets/:uuid/modalidad`        | Admin  | Cambiar modalidad                                                                         |
| PATCH  | `/admin/tickets/:uuid/asignar`          | Admin  | Asignar técnico (`{ tecnico_uuid }`)                                                      |
| POST   | `/admin/tickets/:uuid/avisar`           | Admin  | Avisar a un técnico: crea una invitación visible en su app (`{ tecnico_uuid, mensaje? }`) |
| GET    | `/admin/tickets/:uuid/avisos`           | Admin  | Estado de los avisos de ese ticket                                                        |
| PATCH  | `/admin/tickets/:uuid/esperar-cliente`  | Admin  | Dejar el ticket a la espera de respuesta del cliente                                      |
| PATCH  | `/admin/tickets/:uuid/reanudar`         | Admin  | Volver a `en_servicio` tras la respuesta del cliente                                      |
| PATCH  | `/admin/tickets/:uuid/cancelar`         | Admin  | Cancelar ticket (`{ motivo_cancelacion }`, obligatorio)                                   |
| PATCH  | `/admin/tickets/:uuid/vincular-cliente` | Admin  | Vincular/desvincular cliente (`{ cliente_uuid }` o `null`)                                |
| GET    | `/admin/tickets/:uuid/eventos`          | Admin  | Cronología del ticket para el drawer                                                      |
| GET    | `/admin/tickets/:uuid/adjuntos`         | Admin  | Adjuntos entrantes del ticket                                                             |
| GET    | `/admin/tickets/:uuid/gastos`           | Admin  | Gastos del ticket (**solo lectura**)                                                      |

`POST /admin/tickets` exige `empresa_solicitante`, `nombre_solicitante`, `asunto`, `descripcion` (el mensaje original) y `ubicacion` (dirección completa). Opcionales: `categoria_id` (debe existir y estar activa), `contacto_servicio_nombre`, `contacto_servicio_telefono`, `canal` (`whatsapp` requiere `contacto_origen`; por defecto `correo`) y `modalidad`. El `codigo` se genera con HMAC; no se envía.

El reporte **no se genera al cerrar el ticket**. Desde la app se crea con `POST /tecnicos/reportes` enviando `ticket_uuid`: el ticket debe estar `atendido`, tener cliente vinculado y no tener reporte previo. El vínculo queda en `reportes.ticket_id` y `tickets.reporte_id`. Si el ticket no tenía cliente, `atender` crea automáticamente un cliente con la **`empresa_solicitante`** y el **`nombre_solicitante`** del ticket (si falta empresa, usa `Independiente`) y lo vincula (`cliente_uuid`, `vinculado_por`, `vinculado_at`) antes de cerrar, para que el reporte pueda generarse sin volver a abrir el ticket.

Filtros de `GET /admin/tickets`: `estado`, `tecnico_uuid`, `cliente_uuid`, `sin_cliente=true`, `empresa`, `fecha_desde`, `fecha_hasta`, `cierre_desde`, `cierre_hasta`.

Las fechas de filtro son días de **America/Lima**. Como la base guarda UTC, el SQL convierte con `CONVERT_TZ(..., '+00:00', '-05:00')` antes de comparar. Lima no tiene horario de verano, así que el offset fijo es seguro aunque MySQL no tenga cargadas las tablas de zonas horarias.

### Tickets (técnico)

| Método | Ruta                                         | Acceso                 | Descripción                                                                                |
| ------ | -------------------------------------------- | ---------------------- | ------------------------------------------------------------------------------------------ |
| GET    | `/tecnicos/mis-tickets`                      | Tecnico                | Tickets asignados                                                                          |
| GET    | `/tecnicos/avisos`                           | Tecnico                | Avisos pendientes (ticket + mensaje), sin asignar                                          |
| GET    | `/tecnicos/tickets/:uuid`                    | Tecnico                | Detalle propio o de un ticket avisado; incluye `aviso_estado`, `aviso_mensaje` y `es_tuyo` |
| PATCH  | `/tecnicos/tickets/:uuid/aceptar`            | Tecnico                | Acepta un aviso; asigna solo si `tecnico_uuid` está vacío                                  |
| PATCH  | `/tecnicos/tickets/:uuid/iniciar-servicio`   | Tecnico                | Marcar que el servicio ya empezó (`fecha_inicio_servicio`)                                 |
| PATCH  | `/tecnicos/tickets/:uuid/atender`            | Tecnico                | Marcar atendido (`{ nota }`)                                                               |
| GET    | `/tecnicos/tickets/:uuid/gastos`             | Tecnico                | Listar gastos del ticket                                                                   |
| POST   | `/tecnicos/tickets/:uuid/gastos`             | Tecnico                | Registrar gasto (`{ concepto, detalle?, monto }`)                                          |
| PUT    | `/tecnicos/tickets/:uuid/gastos/:gasto_uuid` | Tecnico                | Editar gasto                                                                               |
| DELETE | `/tecnicos/tickets/:uuid/gastos/:gasto_uuid` | Tecnico                | Borrar gasto                                                                               |
| POST   | `/tecnicos/dispositivos/push`                | Tecnico (token de app) | Registrar el `expo_push_token` del dispositivo actual (idempotente)                        |
| DELETE | `/tecnicos/dispositivos/push`                | Tecnico (token de app) | Quitar el token de push del dispositivo actual                                             |

Los gastos viven en `ticket_gastos` (`concepto`, `detalle`, `monto` en soles). **El rol `cliente` no puede verlos**: el backend los bloquea a propósito porque son coste interno. Solo el técnico asignado al ticket escribe; el admin solo lee.

**Se congelan al cerrar el ticket**: si `estado` es `atendido` o `cancelado`, agregar, editar y borrar devuelven **409** con _"El ticket está cerrado: los gastos ya no se pueden agregar, editar ni borrar"_. Se bloquean las tres operaciones y no solo el alta, para que el total que vio el cliente no pueda cambiar después de terminado el servicio. En la interfaz el bloque queda en solo lectura y muestra ese mismo aviso.

### Push de la app de técnicos

`src/services/push.service.js` habla con `https://exp.host/--/api/v2/push/send` usando `fetch`, en lotes de 100. `FF_PUSH=off` (default) no envía nada; `FF_PUSH=enforce` activa el envío. Si `EXPO_ACCESS_TOKEN` está definido se envía como `Authorization: Bearer`.

Al asignar o reasignar un ticket (`PATCH /admin/tickets/:uuid/asignar`) se avisa al técnico nuevo y, si cambió, al anterior. Los dos envíos son independientes y no bloquean la respuesta; un fallo de Expo solo queda en la bitácora y nunca rompe la asignación. Si se asigna al mismo técnico, no se envía nada.

```json
{
  "title": "Nuevo ticket asignado",
  "body": "Código TK-AJ7ZQVQ",
  "data": { "tipo": "ticket_asignado", "ticket_uuid": "<uuid>" }
}
```

El cuerpo lleva **solo el código**: ni empresa, ni nombre del cliente, ni descripción, porque se ve en la pantalla bloqueada. El aviso de reasignación usa `tipo: "ticket_reasignado"` y la app abre la lista de tickets, no el detalle.

`POST /admin/tickets/:uuid/avisar` avisa a **cualquier técnico activo**, tenga o no el ticket asignado. Guarda una fila en `ticket_avisos` (única por `ticket_uuid` + `tecnico_uuid`; si se repite el aviso vuelve a `pendiente`) con `mensaje` opcional de hasta 200 caracteres, y envía el push `tipo: "ticket_aviso"`, que abre directamente el detalle del ticket en la app. El push es secundario: si está apagado o el técnico no tiene dispositivos, el aviso queda registrado y responde **200** con `push_activo: false` / `dispositivos: 0`.

El técnico ve esos avisos en `GET /tecnicos/avisos` y los acepta con `PATCH /tecnicos/tickets/:uuid/aceptar`. La aceptación corre en transacción con `SELECT ... FOR UPDATE`, primero sobre el ticket y después sobre el aviso (ese orden evita deadlocks cuando dos técnicos aceptan el mismo ticket):

- Si el ticket está **sin técnico**, se asigna al que acepta (`estado = 'asignado'`, `fecha_asignacion = NOW()`) con un `UPDATE ... WHERE tecnico_uuid IS NULL AND estado = 'pendiente'`. Esa condición garantiza **una sola asignación** aunque varios técnicos acepten a la vez.
- Si ya está asignado **al mismo técnico**, responde `asignado: true` + `ya_asignado: true` sin cambiar nada.
- Si está asignado **a otro técnico**, responde `asignado: false` + `motivo: "ya_asignado_otro"`: puede consultarlo, pero **no se reasigna**.
- Al aceptar, los demás avisos pendientes de ese ticket pasan a `cerrada`. No hay acción de rechazo: si el técnico no responde, el aviso sigue pendiente.

`GET /admin/tickets/:uuid/avisos` devuelve `pendiente` / `aceptada` / `cerrada` por técnico para que el admin vea el resultado desde el modal **Avisar**.

Cuando Expo responde `DeviceNotRegistered`, se pone `expo_push_token = NULL` en esa fila; la sesión sigue válida. La verificación de receipts queda como segunda iteración.

Prueba manual contra un token real:

```bash
node scripts/probar-push.mjs "ExponentPushToken[...]" "Prueba" "Mensaje"
```

### Enlace de descarga de la app

```http
GET /publico/app-tecnicos
```

Responde `{ version_minima, url_descarga }` leyendo `APP_TECNICOS_VERSION_MINIMA` y `APP_TECNICOS_URL_DESCARGA`. Es público, con limitador propio de 120/15 min y `Cache-Control: no-store`. Lo consumen el portal web y la app (pantalla de actualización), así que el enlace se cambia en un solo sitio.

### Estados del ticket

```
pendiente → asignado → en_servicio ⇄ esperando_cliente → atendido
     ↘          ↘            ↘
                      cancelado
```

- `en_servicio` — **el técnico ya inició el servicio**. Sella `tickets.fecha_inicio_servicio` y `fecha_primera_respuesta` (si aún no estaba) y aparece como cuarto hito en el seguimiento público.
- `esperando_cliente` — el trabajo está detenido a la espera de que el cliente responda. `reanudar` vuelve a `en_servicio` sin borrar `fecha_inicio_servicio`.
- **Marcar el inicio del servicio sigue siendo obligatorio**: `atender` solo acepta `en_servicio`. Un `atender` desde `asignado` o `esperando_cliente` responde **409**; hay que `reanudar` primero. El único camino a `atendido` es pasando por `en_servicio`.
- `cancelado` se puede aplicar desde los cuatro estados no cerrados y **exige `motivo_cancelacion`** (lo valida `validarCancelacion` y lo confirma un `CHECK` en la BD).
- **La nota de cierre es obligatoria** (`validarAtencion`): sin ella, o solo con espacios, devuelve 400 con _"Describe qué se hizo para poder cerrar el ticket: el cliente lo lee al confirmar el servicio"_. Es lo único que queda escrito del trabajo y lo lee el cliente al confirmar, así que no puede quedar en `NULL`. La interfaz marca el textarea como `required` y deshabilita el botón mientras esté vacío.
- **Cliente automático al cerrar**: al `atender`, si `cliente_uuid` está vacío, se crea un cliente activo con `empresa = empresa_solicitante` y `nombre = nombre_solicitante` del ticket (más email/teléfono/dirección del propio ticket); solo si no hay empresa se usa `Independiente`. Se vincula antes de sellar `atendido`. No cambia el contrato de la API ni requiere nada de la app de técnicos; el cliente queda visible en el listado del admin y sirve para generar el reporte. Cambiar el vínculo una vez cerrado requiere soporte.

#### Si cambias un estado, toca estos sitios

Añadir un estado es fácil; quitarlo **rompe en silencio**. MySQL no da error al
hacer `MODIFY` de un ENUM si hay filas con el valor que se quita: las convierte a
`''`, y `''` no existe en el `ESTADOS` del frontend, así que `ESTADOS[estado].descripcion`
revienta y el portal público —la cara del cliente— se cae entero.

Para añadir:

1. `ENUM` en `schema.sql`.
2. `ESTADOS_TICKET` en `validators/ticketValidators.js` (valida el `?estado=` del admin).
3. `TRANSICIONES` en `ticketService.js`.
4. El `ORDER BY FIELD(...)` de `misTickets` (el orden de la lista del técnico).
5. `ESTADOS` en `estados.ts` del frontend (badge, filtro del admin y descripción del portal público).
6. `TicketEstado` en `core/types/index.ts`.
7. `COLUMNAS_TICKET` y el `SELECT` de `seguimientoPublico` si hay fecha nueva.
8. `TIPOS_EVENTO` en `ticketService.js` para que la cronología del drawer del admin muestre el nuevo estado.

Para quitar: además de lo anterior, **mover primero las filas** que usen el valor
(`UPDATE tickets SET estado = 'asignado' WHERE estado = 'en_proceso'`), porque el
`MODIFY` no avisa.

### Paginación

Todos los listados aceptan `?pagina=N&por_pagina=M` (máx. 500). Cuando se usan, la respuesta trae `X-Total-Count`, `X-Page-Size` y `X-Page-Offset`. **Sin esos params el comportamiento es el de siempre**: se devuelve el listado completo (tope de seguridad 5000), así que el frontend existente no se rompe.

Se puede filtrar por texto con `?buscar=` en `/admin/clientes`, `/admin/tecnicos` y `/admin/claves`.

> **No quitar `exposedHeaders` del CORS** (`app.js`). El navegador solo expone a
> JavaScript las cabeceras CORS seguras, así que sin
> `exposedHeaders: ['X-Total-Count', 'X-Page-Size', 'X-Page-Offset']` esas tres
> cabeceras llegan al panel de red pero **no** a `response.headers`, y el frontend
> lee siempre `total = 0`. El síntoma es silencioso: los paginadores simplemente
> no se dibujan (pasó con el de la auditoría de claves, que se quedaba en 20
> filas sin forma de avanzar).

### Auditoría de credenciales

Cada lectura o escritura de `/admin/claves` deja una fila en `claves_auditoria` (`user_id`, `user_email`, `accion`, `ip`, `user_agent`, `created_at`). No bloquea la respuesta: si el insert falla solo se avisa por consola.

### Webhooks (tickets entrantes)

Sin autenticación. Firmas verificadas con `node:crypto` + `fetch`.

| Método | Ruta                     | Descripción                                                                                   |
| ------ | ------------------------ | --------------------------------------------------------------------------------------------- |
| POST   | `/webhooks/resend/email` | Evento `email.received` de Resend. Firma Svix (`svix-id`, `svix-timestamp`, `svix-signature`) |
| GET    | `/webhooks/whatsapp`     | Verificación de Meta (`hub.mode=subscribe`, `hub.verify_token`, `hub.challenge`)              |
| POST   | `/webhooks/whatsapp`     | Mensajes entrantes de Meta. Firma `x-hub-signature-256` (HMAC SHA-256 sobre el cuerpo crudo)  |

Respuesta típica:

```json
{ "recibido": true }
```

- Duplicado o evento no soportado → `{ "recibido": false }`.
- En **producción**, si falta `RESEND_WEBHOOK_SECRET` o `WHATSAPP_APP_SECRET` responde **503**. En desarrollo se omite la verificación y se avisa por consola.

### Seguimiento público de tickets

```http
GET /publico/tickets/:identificador
```

Acepta **UUID** o **código de ticket** (`TK-AJ7ZQVQ`, o `TK-AJ0001` en los anteriores); se normaliza a mayúsculas.

La respuesta incluye las fechas crudas (UTC) y sus equivalentes en Lima: `created_at_lima`, `fecha_asignacion_lima`, `fecha_inicio_servicio_lima`, `fecha_cierre_lima` y `fecha_conformidad_lima`. Así cualquier cliente puede mostrar la hora correcta sin repetir la conversión.

### Confirmación del servicio por el cliente

```http
PATCH /publico/tickets/:uuid/conformidad
```

```json
{ "conforme": true, "aprobado_por": "Juan Perez" }
```

```json
{
  "conforme": false,
  "aprobado_por": "Juan Perez",
  "motivo": "La impresora sigue sin imprimir"
}
```

Sin autenticación (es público), pero con **limitador propio de 10 intentos / 15 min** y **solo acepta UUID**: el código `TK-...` es adivinable, así que da para leer el seguimiento pero no para escribir la conformidad.

Reglas:

- Solo aplica si el ticket está en `estado = 'atendido'`. Uno `cancelado` no se conforma.
- **Es irreversible.** El `UPDATE` exige `cliente_conforme = 'por_confirmar'`; si ya estaba confirmada responde **409** con un mensaje que remite a soporte para gestionarlo por otro canal.
- `aprobado_por` es **obligatorio**: como la respuesta no se puede editar, tiene que quedar escrito de una vez.
- `motivo` es **obligatorio cuando `conforme` es `false`** (máx. 500 caracteres) y se ignora cuando es `true`. Sin motivo, un "no conforme" no le sirve de nada al técnico.
- Marcar **no conforme** dispara un correo al personal con el motivo (`emailService.enviarAvisoNoConforme`). Si `TICKET_NOTIFICACION_EMAIL` está vacía no se envía nada.

Respuesta: `{ uuid, codigo, empresa_solicitante, nombre_solicitante, asunto, cliente_conforme, aprobado_por, motivo_no_conforme, fecha_conformidad }`.

### Health Check y readiness

```http
GET /health   # liveness: el proceso está vivo. No toca la base.
GET /ready    # readiness: MySQL responde y la configuración es válida.
```

`/health` responde **200** siempre (salvo que el proceso esté caído) y sirve para que Render no reinicie por un problema de base de datos. `render.yaml` usa `healthCheckPath: /ready`.

`/ready` responde **200** cuando MySQL responde (`SELECT 1` con 8 s de timeout) y **503** cuando no. En desarrollo agrega el resumen de `incoming_events` (pendientes, procesando, fallidos, atascados); en producción oculta ese detalle y lo deja en logs/Sentry.

El mismo chequeo de MySQL se ejecuta como **preflight dentro de los dos webhooks**, después de validar la firma y antes de procesar. Si MySQL no responde el webhook devuelve **503** en vez de 500, para que el proveedor reintente la entrega en lugar de darla por perdida.

Aparte, `warmup.service.js` hace ping a `/health` cada `WARMUP_MINUTOS` (10) dentro de `WARMUP_HORARIO` (`08:00-22:00`, hora de Lima) para que la instancia no entre en suspensión. El destino es `WARMUP_URL` o, si no se define, la URL pública que Render inyecta como `RENDER_EXTERNAL_URL` — un ping a `localhost` **no** mantiene viva la instancia, porque el sleep lo decide el tráfico que entra por el proxy de Render. El warmup conserva `/health` a propósito: solo necesita despertar el proceso, no esperar a la base.

```json
{
  "status": "ok",
  "message": "Backend funcionando 🚀",
  "uptime": 120,
  "environment": "production",
  "timestamp": "2026-01-15T10:30:00.000Z"
}
```

```json
{
  "status": "listo",
  "database": "ok",
  "configuration": "ok",
  "timestamp": "2026-01-15T10:30:00.000Z"
}
```

---

## Tickets Entrantes (WhatsApp y Correo)

Flujo: **webhook → parseo → `crearTicket` → acuse automático**. Todo en `src/services/ticketIngesta.service.js`.

### Código del ticket

```
TK-<inicial empresa><inicial cliente><5 caracteres>
TK-AJ7ZQVQ
```

El código **es una columna**: `tickets.codigo` (`VARCHAR(20)`, con `UNIQUE KEY`).

| Empresa | Cliente           | Código       |
| ------- | ----------------- | ------------ |
| Acme    | Juan Perez        | `TK-AJ7ZQVQ` |
| G       | Antonio Benavente | `TK-GA8CXWY` |

Los 5 caracteres salen de un **HMAC-SHA256 del `uuid`** con `TICKET_CODIGO_SECRET` (si falta, cae a `JWT_SECRET`), leyendo 25 bits y traduciéndolos con el alfabeto Crockford base32 (sin `I`, `L`, `O`, `U`, para que no se confundan con `1` y `0`). Se generan en `crearTicket`, en `ticketService.js`.

Se hizo así por dos razones:

- **No es adivinable.** Antes el sufijo era `LPAD(id, 4, '0')`, o sea `TK-AJ0001`, `TK-AJ0002`… consecutivos y recorribles con peticiones. Como el `GET /publico/tickets/:id` devuelve `aprobado_por` (el nombre que escribió el cliente) y `motivo_no_conforme`, eso permite leer el histórico de un cliente. Con el HMAC no.
- **Usa índice.** `WHERE codigo = ?` sobre el `UNIQUE KEY`, en vez de un `CONCAT(...)` que obligaba a escanear la tabla entera en cada consulta pública.

La colisión de código y la deduplicación de webhooks lanzan las dos `ER_DUP_ENTRY`, así que `crearTicket` distingue los dos casos antes de reintentar (hasta 5 intentos). Confundirlas haría que un ticket se perdiera en silencio.

#### Tickets que ya existían

Conservan su código antiguo (`TK-AJ0001`, 4 dígitos) para que no se rompan los que el cliente ya tiene anotados. Por eso el seguimiento público acepta los dos formatos:

```js
REGEX_CODIGO_TICKET = /^TK-[A-Z0-9]{2}(?:[0-9A-HJKMNP-TV-Z]{5}|[0-9]{4})$/i;
```

El regex solo evita consultas inútiles: la columna es la fuente de verdad. El frontend replica el mismo patrón en `TicketSeguimiento.tsx`.

El `PATCH` de conformidad sigue aceptando **solo UUID**. La asimetría es a propósito: quien tiene el código no puede derivar el UUID, y el UUID es el token real (viaja en el enlace del correo y del WhatsApp).

### Interacción de WhatsApp

El canal de WhatsApp pide los cuatro campos (Empresa, Nombre, Asunto y **Descripción**) y **crea el ticket en el mismo mensaje** en cuanto tiene los tres obligatorios. La Descripción es muy recomendada porque ahí el cliente escribe a quién llamar, su celular y la ubicación; si no llega, el ticket se crea igual con los tres campos.

| Situación               | Qué hace el cliente                                                    | Qué hace el sistema                                                                      |
| ----------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Sin datos               | Escribe cualquier mensaje (ej. "hola")                                 | Responde con `mensajeBienvenida()`. **No crea ticket**                                   |
| Datos completos         | Envía Empresa, Nombre, Asunto y Descripción                            | Crea el ticket en el acto y responde con `mensajeTicketCreado()` (código + enlace)       |
| Datos incompletos       | Envía solo algunos campos, con la conversación ya abierta              | Responde con `mensajeFaltanDatos(recibidos, faltantes)`, reconociendo lo que ya llegó    |
| Consulta de estado      | Escribe "ya vieron mi caso", "cómo va mi ticket", "nadie me contesta"… | Busca el último ticket de ese número y responde con `mensajeConsultaEstado(codigo, url)` |
| Consulta sin tickets    | Lo mismo, pero sin tickets en la ventana                               | Responde con `mensajeSinTicket()` y abre la conversación                                 |
| Audio, foto o documento | Manda algo que no es texto                                             | Responde con `mensajeSinTexto(tipo)` y pide los datos escritos                           |
| Se agota la paciencia   | Insiste sin poder con el formato                                       | Crea el ticket igual con `TICKET_EMPRESA_WHATSAPP` y el nombre del perfil                |

El estado pendiente se guarda en `whatsapp_conversaciones` (clave primaria = número, con `intentos`). La fila se borra al crear el ticket.

**Modo estricto vs. libre.** `interpretarMensaje(texto, { permitirLibre })` acepta dos niveles:

- **Estricto** (primera vez que escribe, sin conversación abierta): **solo** el formato con etiquetas. Sin él, "Hola, buenas tardes, mi PC no enciende" se convertiría en empresa="Hola" y crearía un ticket basura.
- **Libre** (ya recibió la bienvenida): además acepta el formato por comas y el de líneas (3 o más).

**Idempotencia del webhook.** Los reintentos de Meta duplicaban respuestas: el ticket queda protegido por `mensaje_externo_id`, pero los mensajes del bot no. La tabla `whatsapp_mensajes` (PK = `mensaje_origen`) registra cada `wamid` **justo antes** de responder, mediante `responder()`. Un reintento sale por `duplicado: true` sin escribir nada. `limpiarMensajesAntiguos()` borra esas filas a los `WHATSAPP_MENSAJES_DIAS`.

> El acuse del ticket usa la clave `acuse:<wamid>`: si el ticket se creó pero el acuse se perdió, el reintento lo recupera con `ticketPorMensajeExterno()` en vez de dejar al cliente sin código.

> **Trade-off del registro previo:** si el proceso muere entre registrar el `wamid` y enviar el mensaje, el reintento de Meta no lo recupera y el cliente queda sin respuesta. Se prefirió eso a duplicar mensajes, que es el defecto que se estaba reportando.

- **Ventana**: `WHATSAPP_CONVERSACION_MINUTOS` (default **30**). Vencida, el siguiente mensaje vuelve a pedir los datos desde cero.
- **Paciencia**: `WHATSAPP_INTENTOS_MAXIMOS` (default **2**). Pasados los intentos, el ticket se crea con valores por defecto en vez de seguir pidiendo.
- La consulta de estado solo se evalúa si el mensaje tiene ≤ `LARGO_CONSULTA_MAXIMO` (120) caracteres **y** no hay conversación abierta.
- `whatsapp_conversaciones` se depura con `limpiarConversacionesVencidas()` (mismo cron de 15 min en `server.js`).
- La búsqueda del ticket usa `ultimosTicketsPorContacto(contacto, { limite, dias })`, acotada por `WHATSAPP_CONSULTA_TICKET_DIAS`.

### Bitácora de webhooks

Cada mensaje entrante deja **una única entrada**. `src/config/logs.js` parchea `console.*` a **pino**: en producción la salida es JSON de una línea con `level`, `time`, `servicio`, `entorno`, `requestId` y `msg`; en local se ve el mismo JSON. Las PII van enmascaradas (`j***@acme.com`, `519****1064`).

```json
{"level":"info","time":"2026-10-17T07:08:11.000Z","servicio":"nick-system-backend","entorno":"production","requestId":"6f1c...","msg":"[whatsapp] Mensaje de 519****1064 → respondí pidiendo los datos"}
{"level":"info","time":"2026-10-17T07:08:32.000Z","servicio":"nick-system-backend","entorno":"production","requestId":"6f1c...","msg":"[whatsapp] Mensaje de 519****1064 → creé el ticket TK-PA0001 y le devolví el código"}
{"level":"info","time":"2026-10-17T07:09:13.000Z","servicio":"nick-system-backend","entorno":"production","requestId":"8a2d...","msg":"[resend] Mensaje de a***@acme.com → ticket TK-AC0002 creado"}
```

Las líneas que emite `bitacora()` llevan el prefijo `[canal]`; el resto (errores, avisos, banners de arranque) no lo llevan. `X-Request-Id` se devuelve al cliente y aparece en todos los logs de esa petición. Los logs HTTP de acceso llevan `http.method`, `http.route`, `http.status` y `http.ms`; `/health` y `/ready` no generan línea.

Canales: `whatsapp` (una línea por mensaje) y `resend` (tres: la entrada, el aviso interno y la respuesta al cliente).

Posibles desenlaces del canal `whatsapp`:

| Línea                                                    | Cuándo                                                                  |
| -------------------------------------------------------- | ----------------------------------------------------------------------- |
| `respondí pidiendo los datos (intento 1)`                | Primer mensaje, sin datos suficientes → bienvenida                      |
| `faltan datos (intento 2)`                               | Mensaje siguiente, con la conversación abierta → `mensajeFaltanDatos()` |
| `2 intentos sin formato, creo el ticket igual`           | Se agotó `WHATSAPP_INTENTOS_MAXIMOS` → ticket con valores por defecto   |
| `le devolví el estado del ticket TK-XX0000`              | Consulta de estado ("¿ya vieron mi caso?") con ticket previo            |
| `preguntó por su caso pero no tiene tickets`             | Consulta de estado sin tickets en la ventana                            |
| `llegó audio, le pedí que lo escriba`                    | Mensaje sin texto (audio, foto, documento…)                             |
| `reenvío de Meta, no respondí otra vez`                  | El `wamid` ya estaba en `whatsapp_mensajes`                             |
| `creé el ticket TK-XX0000 y le devolví el código`        | Datos completos, ticket creado y acuse enviado                          |
| `creé el ticket TK-XX0000 pero el acuse falló: <motivo>` | El ticket se creó, el acuse no salió                                    |
| `ese mensaje ya tenía un ticket`                         | Reenvío del mismo `wamid` con ticket ya creado                          |
| `falló la bienvenida: <motivo>`                          | No se pudo pedir los datos                                              |

Posibles desenlaces del canal `resend`:

| Línea                                                              | Cuándo                                   |
| ------------------------------------------------------------------ | ---------------------------------------- |
| `Mensaje de <correo> → ticket TK-XX0000 creado`                    | Entrada procesada                        |
| `Mensaje de <correo> → ese mensaje ya tenía un ticket`             | Reenvío del mismo `email_id`             |
| `Aviso interno del ticket TK-XX0000 → enviado a <destinatarios>`   | Aviso al equipo entregado                |
| `Aviso interno → omitido, TICKET_NOTIFICACION_EMAIL está vacía`    | Notificación interna desactivada         |
| `Aviso interno → no se pudo enviar: <motivo>`                      | Resend rechazó el aviso interno          |
| `Respuesta a <correo> → le envié el acuse con el código TK-XX0000` | Acuse entregado                          |
| `Respuesta a <correo> → no pude enviar el acuse: <motivo>`         | Resend rechazó el envío                  |
| `Respuesta a <correo> → sin remitente, no pude enviar el acuse`    | El correo llegó sin dirección de retorno |

Fuera de esas líneas solo aparecen **errores**, por `console.error`: rechazos por firma inválida, secreto de webhook ausente en producción, errores de Meta/Resend, `5xx` con su método y ruta, `429` por rate limit y rechazos de token.

Mensajes enviados al cliente:

```
Buenas noches 👋 Te damos la bienvenida a Nick System.

Este canal es solo para registrar tickets de soporte. Aquí no se resuelven consultas técnicas.

Para crear tu ticket, envíame en un solo mensaje:

🏢 Empresa: nombre de tu empresa
👤 Nombre: tu nombre completo
📝 Asunto: resumen del problema o solicitud
📄 Descripción: nombre, número de celular y ubicación de la persona a contactar

Ejemplo 1:
Empresa: Acme
Nombre: Juan Pérez
Asunto: Mi computadora no enciende desde esta mañana
Descripción: llamar a Juanito, 987654321, Av. Larco 123, Miraflores, Lima

Ejemplo 2 (en una sola línea):
Acme, Juan Pérez, Mi computadora no enciende desde esta mañana, llamar a Juanito, 987654321, Av. Larco 123, Miraflores, Lima

✅ Recibirás un código y un enlace para seguir el estado de tu solicitud.
```

> El texto vive en `whatsappParser.service.js` (`mensajeBienvenida()`), no repartido por el código. El saludo se calcula con la hora de Lima.

```
✅ *Tu ticket fue creado correctamente.*

🎫 Código: *TK-AJ7ZQVQ*

📝 Asunto: Mi computadora no enciende desde esta mañana
📄 Descripción: llamar a Juanito 999999999 tienda ate

🔎 Consulta el estado aquí:
http://localhost:5173/ticket/<uuid>

Gracias por contactarnos.

🚨 Si es una *urgencia*, llámanos o escríbenos: 51987654321
```

```
Ya registramos tu ticket *TK-AJ7ZQVQ*. Puedes ver su estado aquí: http://localhost:5173/ticket/<uuid>

Si quieres crear una solicitud nueva, envíame Empresa, Nombre, Asunto y Descripción.
```

```
⚠️ Recibí tu empresa y tu nombre.

Me falta:
• 📝 *Asunto:* resumen del problema o solicitud

Envíame los datos que faltan en un solo mensaje.
```

```
Recibí un *audio* pero por este canal solo puedo leer texto. ✍️

🏢 *Empresa:* nombre de tu empresa
👤 *Nombre:* tu nombre completo
📝 *Asunto:* resumen del problema o solicitud
📄 *Descripción:* Nombre, número de celular y ubicación de la persona a contactar
```

> El saludo se adapta a la hora de **America/Lima**: `Buenos días` (5–11), `Buenas tardes` (12–18), `Buenas noches` (19–4).
> La línea de urgencias solo aparece si hay `TICKET_URGENCIA_TELEFONO` o `TICKET_URGENCIA_EMAIL`.

### Parseo del mensaje de WhatsApp

`interpretarMensaje(texto, { permitirLibre })` acepta cuatro formatos. Los tres últimos solo cuando `permitirLibre` es `true` (es decir, cuando el cliente ya recibió la bienvenida):

```
Empresa: Acme
Nombre: Juan Perez
Asunto: Mi PC no enciende
Descripción: llamar a Juanito 999999999 tienda ate
```

```
Acme, Juan Perez, Mi PC no enciende, llamar a Juanito 999999999 tienda ate
```

```
Acme
Juan Perez
Mi PC no enciende
Llamar a Juanito 999999999
Tienda ate
```

```
Acme, Juan Perez, Mi PC no enciende
```

**Formato por comas.** Se corta solo en las **tres primeras comas**: Empresa, Nombre y Asunto; todo lo que sigue (incluidas más comas) es la Descripción. El Asunto no puede contener comas en este formato; para eso están las etiquetas.

```
Nicksystem, Jose Rios, pc malograda, llamar a julio 995043713 tienda mazda
→ Empresa: Nicksystem | Nombre: Jose Rios | Asunto: pc malograda | Descripción: llamar a julio 995043713 tienda mazda

Acme, Juan, Sin internet, llamar a Ana, 999999999, sede centro
→ Empresa: Acme | Nombre: Juan | Asunto: Sin internet | Descripción: llamar a Ana, 999999999, sede centro
```

**Fuente única de etiquetas.** `ALIAS_ETIQUETA` es el único lugar donde viven los nombres. El regex es genérico (`/\b([a-zA-Z...]{3,12})\s*(?::\s*|\s+[-=]\s+)/g`): matchea cualquier `palabra:` y `ubicarEtiquetas()` descarta las que no son alias. Consecuencias:

- `\b` evita que `username:` active `name:`.
- El separador exige `:` pegado o espacios alrededor de `-`/`=`, así `cliente-servidor` no activa `cliente:`.
- No hay una lista de nombres duplicada que pueda desincronizarse (antes estaba copiada en el regex, en `sinEtiquetas()` y en el mapa de alias).
- `mensaje`, `error` y `errors` se quitaron del mapa: `Mensaje de error: ...` colisionaba con texto libre.

El campo **`descripcion`** llena `tickets.descripcion`:

- Con etiqueta explícita: `Descripción:`, `Desc:`, `Detalle:`, `Detalles:`, `Comentario:`, `Comentarios:`, `Nota:`, `Notas:`. Se guarda **completa, con todas sus líneas**.
- En formato por comas o por líneas: lo que sigue al tercer campo.
- Si el parseo funciona y no hay descripción: `Sin descripción adicional`. El mensaje completo **nunca** se guarda como descripción cuando ya se extrajeron los campos; solo se usa como respaldo si el parseo falla (ticket forzado tras varios intentos).
- Si llegan solo tres campos (formato anterior), el ticket se crea igual y la Descripción queda vacía.

`camposFaltantes(datos)` devuelve los obligatorios que no llegaron (`empresa`, `nombre`,
`asunto`) y esa lista es la que se muestra en `mensajeFaltanDatos(recibidos, faltantes)`.

Las etiquetas se comparan ya **normalizadas** (`normalizarEtiqueta`: sin tildes, sin `ñ`,
en minúsculas), así que `Compañía:`, `Descripción:` y `DESCRIPCION=` funcionan igual que
`empresa:` y `descripcion:`.

Con una sola etiqueta y 2+ comas, el valor se reinterpreta con `porComas()` como
la terna `empresa, nombre, asunto` (y el resto como descripción). Un asunto con comas propias **no** se parte,
porque hay etiqueta explícita.

| Entrada                                                            | Resultado                                   |
| ------------------------------------------------------------------ | ------------------------------------------- |
| `Empresa: Acme\nNombre: Juan\nAsunto: PC\nDescripción: tienda ate` | los cuatro campos                           |
| `EMPRESA: Acme\nNOMBRE: Juan\nASUNTO: PC\nDESCRIPCION: tienda ate` | los cuatro (sin tilde y mayúsculas)         |
| `Acme, Juan, PC, tienda ate` (modo libre)                          | los cuatro; la descripción conserva comas   |
| `Acme, Juan, PC` (modo libre)                                      | tres campos y descripción vacía             |
| `Acme\nJuan\nPC\nTienda ate\n8am` (modo libre)                     | las dos últimas líneas son la descripción   |
| `Acme, Juan, mi PC no prende`                                      | `Acme` / `Juan` / `mi PC no prende`         |
| `hola, necesito ayuda` (modo libre)                                | no crea ticket: pide el formato             |
| `Compañía: Acme\nCliente: Juan\nAsunto: PC`                        | los tres separados (tildes y `ñ`)           |
| `…\nAsunto: PC\nParó a las 8am`                                    | `asunto` + `descripcion` con la línea extra |
| `username: jperez no me deja entrar`                               | nada: `\b` bloquea el alias `name`          |
| `el cliente-servidor no responde`                                  | nada: el `-` sin espacios no es separador   |
| `Hola, buenas tardes, mi PC no enciende`                           | nada en modo estricto (evita ticket basura) |

Si no reconoce ninguno: empresa `TICKET_EMPRESA_WHATSAPP`, nombre del perfil de WhatsApp y asunto = primera línea del mensaje.

### Parseo del correo

- `nombre` y `email` salen del header `From` (soporta `"Nombre" <correo@dominio>`).
- `empresa` = dominio del remitente, salvo proveedores gratuitos (Gmail, Hotmail, Outlook, Yahoo, etc.), donde usa `TICKET_EMPRESA_CORREO`.
- `asunto` = subject; `descripcion` = body en texto (con fallback de HTML a texto plano).
- Se ignoran remitentes automáticos (`noreply`, `no-reply`, `notifications`, etc.).

### Deduplicación

`tickets.mensaje_externo_id` es **UNIQUE**:

- WhatsApp → `wamid.*` (id del mensaje de Meta)
- Correo → `email_id` de Resend

Si el mismo webhook llega dos veces se captura `ER_DUP_ENTRY` y se devuelve `{ duplicado: true }` sin crear un ticket nuevo.

### Acuse automático

Al crear el ticket se envía un acuse con el código y el enlace `{FRONTEND_URL}/ticket/{uuid}`:

- **Correo**: `emailService.enviarAcuseTicket` (HTML con el código en grande).
- **WhatsApp**: `enviarMensajeTexto` con texto libre.

> El acuse de WhatsApp usa **texto libre**, que Meta solo entrega dentro de la **ventana de 24 h** abierta por el cliente. Fuera de esa ventana Meta responde `success: true` pero no entrega. Las plantillas aprobadas siempre funcionan.

Si el acuse falla, el ticket **ya quedó creado** y se registra un `console.warn`.

### Notificación interna del ticket

Además del acuse al cliente, se puede enviar un correo con el detalle del ticket (empresa, nombre, contacto, asunto y descripción) a una o varias direcciones internas:

```env
TICKET_NOTIFICACION_EMAIL=admin@nicksystem.com, tecnico@nicksystem.com
```

- Método: `emailService.enviarNotificacionTicketInterna`. Asunto `Nuevo ticket por correo - TK-GA0006`.
- Si la variable está **vacía** no se envía nada y no se registra ningún error (queda `omitido: true`).
- Si el envío falla, **nunca** interrumpe la ingesta: el ticket ya quedó creado y solo se loguea con `console.error`. Un fallo aquí no hace que el webhook devuelva 500 ni que Resend reintente la entrega.
- Por ahora solo se dispara en el canal **correo**. Para WhatsApp basta llamar al mismo método en `ingestarWhatsapp` con `canal: 'whatsapp'`.
- Cuenta contra la misma cuota de Resend que el acuse: **2 envíos por ticket entrante**.

### Pruebas locales sin túnel

Los scripts llaman a los servicios directamente, así que no requieren webhook, DNS ni túnel:

Los scripts de prueba por canal se eliminaron. Para probar la ingesta hoy hay dos vías:

1. **Llamar a los servicios directamente** desde un `.mjs` propio, importando `ingestarWhatsapp` / `ingestarCorreo` de `src/services/ticketIngesta.service.js`. Necesita `DATABASE_URL` en el `.env`, pero no túnel ni webhook configurado en Meta/Resend.
2. **Configurar el túnel y disparar el webhook de verdad**, que es lo único que valida la firma de Meta y de Resend de punta a punta.

Quedan dos utilidades: `scripts/crear-admin.js` (crea o restablece el admin; **es la forma correcta de tener un admin en producción**) y `scripts/hash.js`.

> Para el admin en local, `schema.sql` siembra una cuenta de ejemplo, pero su contraseña va **en texto plano** y `bcrypt.compare` la rechaza, así que no sirve para iniciar sesión. Usa `crear-admin.js` en cualquier caso:
>
> ```bash
> ADMIN_EMAIL=correo@dominio.com ADMIN_PASSWORD='clave-larga' node scripts/crear-admin.js
> ```

### Configuración en Resend

Resend **no permite dominios públicos gratuitos** (`.onrender.com`, etc.) como dominio de email: hay que usar un dominio propio.

- **Envío**: el dominio raíz debe estar `Verified` con DKIM + SPF. Resend usa registros **CNAME** hacia su infraestructura Forge:
  - `send` → `send.forge.rmta.net`
  - `rsend` → `rsend.forge.rmta.net`
- **Recepción**: requiere un **registro MX**. Si la raíz ya recibe correo (Google Workspace, Microsoft 365, MailBaby, etc.), **no activar Receiving en la raíz**: usar un **subdominio** (por ejemplo `inbound.nicksystem.com`) con su propio MX.

Restricciones de DNS:

- Un **CNAME no puede coexistir** con un MX o un TXT en el mismo nombre. Si existen registros viejos de `send` (MX `feedback-smtp...amazonses.com` y TXT `v=spf1 include:amazonses.com`), hay que **borrarlos** antes de crear el CNAME `send`.
- Borrar y volver a registrar un dominio en Resend genera una **clave DKIM nueva**: hay que actualizar el TXT `resend._domainkey`.
- Un `pending` normalmente es propagación (5–15 min). Si persiste después de varias horas, el registro **no existe** en la zona DNS.

### Webhook público y túnel

Meta y Resend necesitan una URL **HTTPS pública**:

- **Producción**: URL pública de Render (`https://<servicio>.onrender.com`).
- **Pruebas locales**: túnel **solo hacia el backend**, nunca hacia el frontend:

```bash
cloudflared tunnel --url http://localhost:4000
```

El túnel solo reenvía al puerto indicado: `4000` = API/webhooks, `5173` = frontend.

---

## Base de Datos

Tablas:

- `users` — usuarios del sistema (admin, técnicos, clientes). `sesion_version` invalida los JWT emitidos antes de un cambio.
- `dispositivos` — instalaciones de la app Android (`sid` dentro del JWT, nombre, versión, `expo_push_token` UNIQUE, `token_vivo_hasta`, `revocado_at`). La purga espera a que el JWT expire.
- `dispositivos_auditoria` — resumen de los dispositivos que la purga elimina (`sid`, usuario, fechas, motivo).
- `tecnicos` — información de técnicos.
- `clientes` — información de clientes.
- `categorias` — categorías de servicios.
- `reportes` — reportes de servicios técnicos (identificados por UUID). Guarda `ticket_id` (UNIQUE, nullable) y la copia de la conformidad del ticket (`fecha_conformidad`, `motivo_no_conforme`).
- `reporte_evidencias` — evidencias (imágenes, videos, documentos).
- `claves` — credenciales de empresas (`empresa`; `tipo` = `correo` con `usuario`/`password`, o `pc_anydesk` con `pc`, `pc_password`, `anydesk`, `anydesk_password`).
- `claves_auditoria` — quién consultó o editó credenciales, con IP y user-agent.
- `ticket_gastos` — costos que el técnico asignó a un ticket (`concepto`, `detalle`, `monto`). Interna: el cliente no la ve.
- `ticket_avisos` — invitaciones del admin a un técnico (`ticket_uuid` + `tecnico_uuid` ÚNICOS, `mensaje`, `estado` = `pendiente` | `aceptada` | `cerrada`, `avisado_por`, `respondida_at`). Un técnico puede abrir el ticket avisado y aceptarlo; la asignación real sigue viviendo en `tickets.tecnico_uuid`.
- `ticket_eventos` — cronología del ticket (`ticket_uuid`, `usuario_uuid`, `tipo`, `detalle`, `fecha`). La consume el drawer del admin; es distinta de la bitácora de auditoría.
- `ticket_adjuntos` — fotos/archivos entrantes de WhatsApp o correo (`uuid`, `ticket_uuid`, `url`, `tipo`, `created_at`).
- `contactos` — contactos derivados de los tickets para vinculación de clientes (`cliente_uuid`, `nombre`, `teléfono`, `correo`).
- `tickets` — solicitudes entrantes. Campos obligatorios: `codigo` (HMAC público, `TK-<iniciales><5 chars>`), `asunto` (problema), `descripcion` (detalles originales), `ubicacion` (dirección completa), `nombre_solicitante` / `empresa_solicitante`, `canal` (**solo** `whatsapp` | `correo`) con `contacto_origen` (n.º de contacto), `created_at`. `tecnico_uuid` es obligatorio en cuanto se asigna (**FK** a `tecnicos.uuid`), `cliente_uuid` lo vincula el admin a mano, y `reporte_id` (**UNIQUE**, FK a `reportes.uuid`) apunta al reporte generado desde el ticket. También guarda `categoria_id` (FK), contacto en sitio, `solucion`, `motivo_cancelacion`, `fecha_primera_respuesta` y la conformidad (`cliente_conforme`, `aprobado_por`, `fecha_conformidad`, `motivo_no_conforme`). `mensaje_externo_id` sigue siendo **UNIQUE**.
- `whatsapp_conversaciones` — conversación pendiente del canal WhatsApp (`numero` PK, `mensaje_origen` UNIQUE, `intentos`). Se borra al crear el ticket.
- `whatsapp_mensajes` — idempotencia del webhook (`mensaje_origen` PK, `numero`, `created_at`). Se purga a los `WHATSAPP_MENSAJES_DIAS`.
- `incoming_events` — idempotencia técnica de webhooks (`origen` + `evento_externo_id` UNIQUE, `estado`, `payload`, `intentos`, `error`). Se purga a los 30 días.
- `idempotency_keys` — respuestas guardadas por `Idempotency-Key` (`clave` + `endpoint` + `user_id` UNIQUE). Se purga a las 24 h.

Estructura completa en `database/schema.sql` (incluye un usuario admin **solo para desarrollo** `pruebas@nicksystem.com` con contraseña `pruebas123` y 13 categorías por defecto).

### Cambios de esquema

`database/schema.sql` es la **única fuente** para instalaciones nuevas y usa `CREATE TABLE IF NOT EXISTS`, así que no altera bases que ya existen. Para cambiar el esquema hay dos casos:

**Base nueva** — correr `schema.sql` y ya:

```bash
mysql -u root -p nicksystemlocal < database/schema.sql
```

**Base existente** — aplicar a mano los `ALTER TABLE` correspondientes. Cada cambio de código que toca el esquema debe reflejarse también en **`database/schema.sql`**, que es el esquema vigente para instalaciones nuevas. Para los avisos, copiar el `CREATE TABLE IF NOT EXISTS ticket_avisos (...)` desde `database/schema.sql` y ejecutarlo en la base existente:

```bash
mysql -u root -p nicksystemlocal -e "<CREATE TABLE de ticket_avisos copied from database/schema.sql>"
```

```bash
mysql -u root -p nicksystemlocal -e "<SQL del cambio>"
```

Para el cambio de tickets v4 hay un script en `database/migrations/002_tickets_v4.sql`.
Migra `manual`/`web` a `whatsapp`/`correo` antes de reducir el ENUM, rellena
`ubicacion` en las filas históricas y crea `ticket_eventos`, `ticket_adjuntos` y
`contactos`:

```bash
mysql -u root -p nicksystemlocal < database/migrations/002_tickets_v4.sql
```

No es idempotente: ejecutarlo una sola vez. Desplegar el backend nuevo en la misma
ventana, porque el código anterior todavía crea tickets con `canal = 'manual'`.

Al aplicar un cambio, conviene comprobar que no quedaron filas a medias:

```sql
SELECT COUNT(*) FROM tickets
 WHERE estado NOT IN ('pendiente','asignado','en_servicio','atendido','cancelado')
    OR estado IS NULL;                    -- tiene que dar 0

SELECT COUNT(*) FROM tickets WHERE codigo IS NULL OR codigo = '';   -- 0
```

El segundo importa porque `tickets.codigo` es `UNIQUE`: un ticket sin código no se
encuentra en el portal público ni por UUID.

`database/NickSystemLocal.sql` es un **volcado de la base local con datos**, no el esquema. No se aplica; sirve de respaldo.

Administrador con contraseña propia:

```bash
ADMIN_EMAIL=tu-correo@dominio.com ADMIN_PASSWORD='clave-larga' node scripts/crear-admin.js
```

`scripts/hash.js "tu-contraseña"` genera un hash bcrypt suelto.
