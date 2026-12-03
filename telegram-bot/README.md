# xChanger — Microservicio `telegram-bot`

Adaptador del canal Telegram para **xChanger**. Opera desacoplado del core: no accede a su base de datos ni replica reglas de negocio; toda la comunicación se realiza mediante `CoreClient` (REST `/api/v1`) y eventos en Redis (`xchanger:events`).

---

## Estructura actual

- [`src/contracts.ts`](src/contracts.ts): Contratos e interfaces compartidas entre la capa de infraestructura y la interfaz conversacional (`CoreClient`, `StateStore`, `CallbackStore`, `BotEventHandlers`, DTOs y `CoreApiError`).
- [`src/index.ts`](src/index.ts): Punto de entrada de servicios (`createBackServices()`), que provee `{ core, state, callbacks }`.
- [`src/back/`](src/back/): Capa de backend e infraestructura (configuración, cifrado AES-256-GCM, repositorio de `bot-db`, almacenes Redis, cliente del Core, consumidor de eventos y servidor webhook).
  - [`src/back/mocks/mock-core.client.ts`](src/back/mocks/mock-core.client.ts): Implementación en memoria de `CoreClient` para desarrollo y pruebas locales sin dependencias externas.
  - [`src/back/state/memory-stores.ts`](src/back/state/memory-stores.ts): Implementación en memoria de `StateStore` (estado conversacional, TTL de 15 min) y `CallbackStore` (claves cortas `< 64 bytes` para `callback_data`).
  - [`src/back/config/env.ts`](src/back/config/env.ts): Validación de variables de entorno con Zod.

---

## Consumo de la API de `https://xchanger-uc.xyz`

El bot es un microservicio más del sistema: **solo habla con el Core mediante su API REST** `/api/v1` (por defecto `CORE_API_URL=https://xchanger-uc.xyz/api/v1`). No toca `xchanger_db` y tiene su propio Redis y su propia `bot-db`.

### Modos de despliegue

| | Externo (microservicio independiente) | Dentro de la red Docker del Core |
|---|---|---|
| `CORE_API_URL` | `https://xchanger-uc.xyz/api/v1` | `http://backend:3000/api/v1` |
| `CORE_EVENTS_MODE` | `polling` (por defecto) | `redis` (lo fija `docker-compose.yml` raíz) |
| Eventos del Core | Sondeo REST (ver abajo) | Redis Streams `xchanger:events` |
| Redis / Postgres | Propios (`docker-compose.standalone.yml`) | `redis` compartido + `bot-db` |
| `TELEGRAM_BOT_MODE` | `polling` (no necesita URL pública) | `webhook` vía Nginx |

### Qué sustituye al bus de eventos en modo `polling`

| Evento del Core (§11) | Sustituto REST |
|---|---|
| `channel.link.approved` / `denied` | `LinkApprovalPoller`: sondea `POST /channel-auth/token` (`grant_type=link_code`) respetando `interval`, `AUTHORIZATION_PENDING` y `SLOW_DOWN` (RFC 8628). |
| `notification.created` | `NotificationPoller`: `GET /notifications?unread=true` por cuenta vinculada, con marca de agua por usuario, deduplicación y preferencias `GET /me/notification-preferences`. |
| `offer.message.created` | Llega como notificación `CHAT_MESSAGE` del Core; se suprime el eco al autor si escribió desde el bot. |
| `channel.session.revoked` / `account.blocked` | Se detectan al recibir `SESSION_REVOKED`, `INVALID_GRANT` o `ACCOUNT_BLOCKED`; se limpia la sesión local y se avisa al usuario. |
| `academic.changed` | La caché de catálogo caduca sola a los 5 min. |

Ambos pollers usan locks en Redis, así que se pueden ejecutar varias réplicas.

### Compatibilidad con la versión desplegada del Core

Comprobado contra producción el 03/12/2026:

* `GET /public/subjects/search` devuelve el formato antiguo (array de hasta 20 elementos, sin `carreraId`): el bot pagina y filtra por carrera usando `GET /public/careers/:id/courses`.
* `GET /offers/:id/messages` (EP-C-15) **no existe** todavía en producción: el bot lo detecta (404 genérico `Recurso no encontrado`), deja de pedirlo y abre el chat sin historial. Enviar mensajes (EP-R-13) funciona igual.
* `POST /api/v1/service-auth/token` (EP-C-01) **responde 404 desde Nginx** (§12.2). Todos los endpoints de canal exigen ese JWT de servicio, así que un bot externo necesita `SERVICE_AUTH_URL` apuntando a una ruta que lo exponga. Si no la tiene, al arrancar registra `SERVICE_AUTH_UNREACHABLE` y los comandos que requieren sesión fallan; el catálogo público sigue funcionando.

### Arranque como microservicio externo

```bash
cp .env.example .env    # TELEGRAM_BOT_TOKEN, SERVICE_CLIENT_SECRET, SERVICE_AUTH_URL, TOKEN_ENC_KEY
docker compose -f docker-compose.standalone.yml up -d --build
curl -s localhost:8080/healthz
```

El hash `sha256(SERVICE_CLIENT_SECRET)` tiene que estar dado de alta en `SERVICE_CLIENTS` del backend con el scope `channel:telegram`.

---

## Responsabilidades

### Capa de interfaz conversacional (Oscar)
- Configuración del cliente de Telegram (`grammy`, `telegraf`, etc.), registro de comandos, menús, teclados inline y manejo de flujo conversacional.
- Implementación de `BotEventHandlers` para el formateo y presentación de eventos entrantes.
- Consumo exclusivo de `{ core, state, callbacks }` a través de `createBackServices()` y las interfaces definidas en [`src/contracts.ts`](src/contracts.ts).
- Con `USE_MOCK_CORE=true` en `.env`, todos los flujos pueden probarse en local con datos en memoria.

### Capa de backend e integración (Samuel)
- Implementación de `CoreClient` contra `CORE_API_URL` (JWT de servicio, gestión y rotación de tokens de canal, `Idempotency-Key` y `X-Request-Id`).
- Persistencia de cuentas vinculadas y `refreshToken` cifrado con AES-256-GCM en `bot-db` (`telegram_accounts`).
- Implementación en Redis de `StateStore` y `CallbackStore`.
- Consumidor de Redis Streams (`xchanger:events`), cola de salida con control de *rate limit* y servidor HTTP (`POST /telegram/webhook`, `GET /healthz`).

---

## Catálogo de comandos y contratos

| Comando | Descripción | Métodos de `CoreClient` |
|---|---|---|
| `/start` | Bienvenida, aviso `RA-12` y menú inicial | `isLinked` |
| `/vincular` | Código y enlace de aprobación web | `createLinkRequest`, `exchangeLinkCode` |
| `/entrar` | Inicio de sesión por OTP de correo y MFA | `sendEmailOtp`, `verifyEmailOtp`, `verifyMfa` |
| `/registro` | Alta de cuenta sin contraseña | `listCareers`, `listCourses`, `registerFromTelegram`, `verifyRegistrationOtp` |
| `/perfil` | Consulta de perfil y estado MFA | `getProfile`, `getMfaStatus` |
| `/expediente` | Consulta, búsqueda, alta y baja de asignaturas | `getExpediente`, `searchSubjects`, `addToExpediente`, `removeFromExpediente` |
| `/buscar` | Búsqueda de ofertas complementarias y aceptación/publicación | `getExpediente`, `listSubjectGroups`, `searchOffers`, `acceptOffer`, `createOffer` |
| `/ofertar` | Publicación directa de oferta | `getExpediente`, `listSubjectGroups`, `createOffer` |
| `/misofertas` | Listado de ofertas propias/aceptadas y cierre | `listMyOffers`, `closeOffer` |
| `/chat` | Mensajería en ofertas `ACCEPTED` y comando `/salir` | `getOfferMessages`, `sendOfferMessage` |
| `/notificaciones` | Lectura, marcado y preferencias del canal | `getNotifications`, `markNotificationRead`, `getNotificationPreferences`, `updateNotificationPreferences` |
| `/desvincular` | Revocación de sesión o identidad vinculada | `revoke` |
