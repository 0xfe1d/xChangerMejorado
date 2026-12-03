# Microservicio `telegram-bot` — Memoria de Integración, Cumplimiento del Contrato y Despliegue en Producción

**Referencia arquitectónica:** `docs/xchanger_escalado.pdf` (v1.0 — *Documento de Escalado Arquitectónico*)  
**Rama:** `feat/telegram-bot` (sincronizada con `origin/main` incluyendo `mfa-service`)  
**Estado de verificación:** `tsc --noEmit` sin errores · 7 suites / **52 tests automatizados en verde** · Build Docker verificado

---

## 1. Resumen Ejecutivo

El microservicio `telegram-bot` se ha implementado como un **adaptador de canal satélite sin estado en memoria** (`ADR-16`), desacoplado de la base de datos del Core (`xchanger_db`) y completamente alineado con los contratos REST (`§9`), eventos asíncronos (`§11`), seguridad (`§5`, `§6.7`) y despliegue (`§12`) especificados en `docs/xchanger_escalado.pdf`.

### Alcance implementado
* **Microservicio `telegram-bot`:** 24 módulos TypeScript en `telegram-bot/src/` (5.559 líneas) y 7 suites de pruebas en `telegram-bot/test/` (3.308 líneas, 52 tests).
* **Contrato completo (`CoreClient`):** 31 métodos tipados en `telegram-bot/src/contracts.ts` con implementación real HTTP (`HttpCoreClient`) y mock en memoria (`MockCoreClient`) seleccionable por variable de entorno (`TG_USE_MOCK_CORE`).
* **Cierre de integración extremo a extremo en el monorepo:**
  * `backend/`: endpoint `EP-C-15` (`GET /api/v1/offers/:id/messages`) y filtrado del catálogo de asignaturas por carrera/curso para el bot.
  * `frontend/`: página de aprobación web `frontend/src/pages/vincular.astro` (`EP-C-04`, `EP-C-05` y reautenticación `EP-C-27`) requerida para `RF-TGB-01` y el escenario de aceptación `CA-18`.
  * Infraestructura: servicios `telegram-bot` y `bot-db` en `docker-compose.yml`, enrutado `POST /telegram/webhook` en Nginx (manteniendo `/api/v1/service-auth` y `/api/v1/internal` cerrados con `404` conforme a `§12.2`), y endpoints 100 % configurables por variables de entorno (`APP_URL`, `TELEGRAM_WEBHOOK_URL`, `CORE_API_URL`).

---

## 2. Arquitectura y Flujos de Comunicación con el Core

Conforme a `§3.1` y `§3.2`, el microservicio mantiene una separación estricta entre **comandos síncronos por REST** (`/api/v1`) y **difusión asíncrona por Redis Streams** (`xchanger:events`).

```mermaid
flowchart LR
    TG["Telegram Bot API"] -- "POST /telegram/webhook\n(X-Telegram-Bot-Api-Secret-Token)" --> NGX["Nginx TLS"]
    NGX -- "proxy_pass :8080" --> BOT["telegram-bot\n(Express + Telegraf + OutboundQueue)"]
    BOT -- "sendMessage\n(rate-limit + retry 429)" --> TG

    BOT -- "REST síncrono (/api/v1)\nS+U + X-Request-Id + Idempotency-Key" --> CORE["Core Backend\n(Express + Prisma)"]
    CORE -- "Outbox -> XADD xchanger:events" --> REDIS[("Redis\nStreams · Estado · Caché · Dedup")]
    REDIS -- "XREADGROUP + XAUTOCLAIM\n(grupo: telegram-bot)" --> BOT

    BOT <--> BOTDB[("PostgreSQL bot-db\nrefresh_token AES-256-GCM")]
    CORE <--> COREDB[("PostgreSQL xchanger_db\nÚnica fuente de verdad")]
```

### 2.1 Flujo síncrono de comandos (`REST /api/v1`)

Cada interacción del usuario que consulta o modifica datos del dominio sigue esta cadena:

```mermaid
sequenceDiagram
    participant TG as Telegram Bot API
    participant WH as BotHttpServer (/telegram/webhook)
    participant HD as Handlers (command/text/callback)
    participant HT as CoreHttpTransport
    participant SA as ServiceAuthManager
    participant SM as ChannelSessionManager
    participant C as Core (/api/v1)

    TG->>WH: POST /telegram/webhook (Update)
    WH->>WH: Valida X-Telegram-Bot-Api-Secret-Token y dedup update_id (Redis 24 h)
    WH-->>TG: 200 OK inmediato (procesamiento desacoplado)
    WH->>HD: Despacha comando / texto / callback (resuelve cb:* y estado en Redis)
    HD->>HT: Invoca método de CoreClient (con meta.updateId)
    HT->>SA: Obtiene JWT de servicio ES256 (EP-C-01, renovado < 60 s de expirar)
    HT->>SM: Obtiene accessToken de canal (Redis) o rota refreshToken cifrado (bot-db)
    HT->>C: HTTP /api/v1/... + X-Service-Authorization + Authorization + X-Request-Id + Idempotency-Key
    alt 401 TOKEN_EXPIRED
        HT->>SM: Refresco serializado por usuario (EP-C-06 grant_type=refresh_token)
        HT->>C: Reintento único transparente con nuevo accessToken
    end
    C-->>HD: Respuesta JSON tipada (o CoreApiError homogéneo §5.10)
    HD-->>TG: Respuesta al usuario (a través de Telegraf / OutboundQueue)
```

**Garantías implementadas en la capa HTTP (`src/back/core/`):**
* **Doble credencial (`§5.2`, `§9.1`):** `X-Service-Authorization: Bearer <JWT ES256>` + `Authorization: Bearer <accessToken de canal>`.
* **Trazabilidad e idempotencia (`§5.6`, `EP-C-29`):** generación de `X-Request-Id` (ULID) en cada petición y `Idempotency-Key: tg:<update_id>` en todos los `POST` creadores (`createOffer`, `acceptOffer`, `sendOfferMessage`, `addToExpediente`, `registerFromTelegram`), evitando duplicados ante reintentos de Telegram (`CA-19`).
* **Rotación segura de sesión (`ADR-18`):** `ChannelSessionManager` serializa los refrescos por usuario en vuelo para evitar colisiones de `refreshToken` rotatorio; ante `403 ACCOUNT_BLOCKED` o revocación limpia automáticamente las credenciales locales.
* **Cifrado en reposo (`§6.2`):** los `refreshToken` se almacenan en `bot-db` (`telegram_accounts`) cifrados con **AES-256-GCM** y **AAD** vinculado a `telegram_user_id` (`src/back/crypto/token-cipher.ts`).
* **Caché de catálogo (`§6.8`):** `RedisCatalogCache` cachea carreras, cursos, asignaturas y grupos durante 5 minutos y se invalida ante eventos `academic.changed`.

---

### 2.2 Flujo de vinculación Device Flow (`/vincular`, `§6.4`, `CA-18`)

```mermaid
sequenceDiagram
    actor U as Estudiante
    participant B as telegram-bot
    participant C as Core (/api/v1)
    participant W as Frontend (/vincular.astro)
    participant R as Redis (xchanger:events)

    U->>B: /vincular
    B->>C: POST /channel-auth/link-requests (EP-C-03)
    C-->>B: deviceCode, userCode (ABCD-2345), verificationUriComplete
    Note over B: Persiste deviceCode en Redis (pendingLinks, TTL 10 min)
    B-->>U: Muestra userCode y enlace ${APP_URL}/vincular?code=ABCD-2345

    U->>W: Abre enlace (si no tiene sesión, middleware redirige a /login?next=...)
    W->>C: GET /channel-links/ABCD-2345 (EP-C-04)
    C-->>W: displayName, @username, requestedAt, expiresAt
    U->>W: Pulsa "Aprobar vinculación"
    W->>C: POST /channel-links/ABCD-2345/decision { decision: "approve" } (EP-C-05)
    Note over W,C: Si sesión > 15 min (401 REAUTH_REQUIRED), modal ejecuta EP-C-27 y reintenta
    C->>R: Publica channel.link.approved (transaccional vía Outbox)
    R->>B: RedisEventStreamConsumer recibe channel.link.approved
    B->>C: POST /channel-auth/token { grant_type: "link_code", deviceCode } (EP-C-06)
    C-->>B: accessToken + refreshToken + session
    Note over B: Cifra refreshToken en bot-db y guarda accessToken en Redis
    B-->>U: Confirmación inmediata de cuenta vinculada
```

---

### 2.3 Flujo asíncrono de eventos en tiempo real (`Redis Streams`, `§11`)

```mermaid
flowchart LR
    OUT["Core Outbox Publisher"] -- "XADD xchanger:events" --> STR["Stream xchanger:events"]
    STR -- "XREADGROUP + XAUTOCLAIM\n(recuperación NOGROUP)" --> CON["RedisEventStreamConsumer\n(event-consumer.ts)"]
    CON -- "Dedup 24 h por event.id (ULID)" --> DSP["BotEventDispatcher\n(event-dispatcher.ts)"]
    DSP -- "academic.changed" --> CAC["RedisCatalogCache.invalidate()"]
    DSP -- "channel.link.approved" --> EXG["Canje automático EP-C-06"]
    DSP -- "account.blocked / revoked" --> REV["Limpieza local bot-db + Redis"]
    DSP -- "notification / chat\n(verifica preferencias EP-C-17)" --> HND["handlers/events.ts"]
    HND --> OUTQ["OutboundQueue\n(30 msg/s global · 1 msg/s chat · retry 429)"]
    OUTQ --> TG["Telegram Bot API"]
```

---

## 3. Matriz de Cumplimiento del Contrato (`docs/xchanger_escalado.pdf`)

### 3.1 Requisitos funcionales (`§6.1`) y escenarios de aceptación (`§13.1`)

| Referencia | Requisito / Escenario | Implementación verificada |
|---|---|---|
| **RF-TGB-01 / CA-18** | Vinculación por código web sin contraseña en Telegram | `handlers/command.ts`, `http-core.client.ts`, `event-dispatcher.ts`, `frontend/src/pages/vincular.astro` |
| **RF-TGB-02 / CA-22** | Inicio de sesión por OTP de correo + segundo factor XOTP/recuperación | `handlers/command.ts` (`/entrar`), `handlers/text.ts`, `http-core.client.ts` (`EP-C-07`, `EP-C-06`) |
| **RF-TGB-03 / ADR-29** | Registro desde el bot sin contraseña (`origin=TELEGRAM`) + asignatura inicial | `handlers/command.ts` (`/registro`), `handlers/text.ts`, `handlers/callback.ts` (`EP-C-08`, `EP-C-06`) |
| **RF-TGB-04** | Consulta y modificación del expediente (añadir/quitar asignaturas) | `handlers/command.ts` (`/expediente`), `handlers/callback.ts` (`EP-R-05..07`, `EP-R-03`) |
| **RF-TGB-05 / CA-19** | Búsqueda complementaria, aceptación y publicación idempotente de ofertas | `handlers/command.ts` (`/buscar`, `/ofertar`), `handlers/callback.ts` (`EP-R-08`, `EP-R-10`, `EP-R-11`, `EP-C-14`) |
| **RF-TGB-06** | Listado de ofertas propias/aceptadas y cierre | `handlers/command.ts` (`/misofertas`), `handlers/callback.ts` (`EP-R-09`, `EP-R-12`) |
| **RF-TGB-07** | Chat bidireccional de oferta aceptada (historial paginado + retransmisión) | `handlers/command.ts` (`/chat`, `/salir`), `handlers/text.ts`, `handlers/events.ts` (`EP-C-15`, `EP-R-13`) |
| **RF-TGB-08** | Notificaciones y preferencias del canal Telegram (`enabled`, `chatMessages`) | `handlers/command.ts` (`/notificaciones`), `handlers/callback.ts`, `event-dispatcher.ts` (`EP-R-14..16`, `EP-C-17..18`) |
| **RF-TGB-09** | Desvinculación desde bot y revocación reactiva desde web | `handlers/command.ts` (`/desvincular`, `EP-C-09`), `event-dispatcher.ts` (`channel.session.revoked`) |
| **RF-TGB-10 / CA-20** | Revocación local y aviso al usuario ante bloqueo administrativo | `event-dispatcher.ts` (`account.blocked`), `core-http.ts` (`403 ACCOUNT_BLOCKED`) |
| **RF-TGB-11 / CA-21** | Sin exposición de rutas `/admin` y exigencia de credencial `S+U` | Ausencia de rutas admin en `contracts.ts` y `http-core.client.ts` |
| **RF-TGB-12** | Operación exclusiva en chats privados | Middleware global en `handlers/command.ts` |
| **RF-TGB-13** | Borrado automático de mensajes con códigos OTP y XOTP | `ctx.deleteMessage` en `handlers/text.ts` |

### 3.2 Endpoints consumidos y expuestos (`§8`, `§9`)

* **Consumidos del Core (`/api/v1`):** `EP-C-01`, `EP-C-03`, `EP-C-06` (los 5 `grant_type`), `EP-C-07`, `EP-C-08`, `EP-C-09`, `EP-C-12`, `EP-C-13`, `EP-C-14`, `EP-C-15`, `EP-C-16`, `EP-C-17`, `EP-C-18`, `EP-C-20`, `EP-C-29`, `EP-R-01`..`EP-R-16`.
* **Consumidos por el frontend (`/vincular.astro`):** `EP-C-04`, `EP-C-05`, `EP-C-27`.
* **Expuestos por `telegram-bot` (`:8080`):** `EP-B-01` (`POST /telegram/webhook`) y `EP-B-02` (`GET /healthz` con estado de `redis`, `core` y `consumerLagMs`).

---

## 4. Restricciones de Red y Arquitectura de Producción

De acuerdo con `§12.1` y `§12.2` de `docs/xchanger_escalado.pdf`, el microservicio **`telegram-bot` debe ejecutarse dentro de la red Docker privada (`xchanger_net`) junto al Core** y no desde un equipo externo apuntando al dominio público:

1. **Bloqueo perimetral en Nginx (`§12.2`, `AR-02`):** `nginx/https.conf.template` y `nginx/http.conf.template` mantienen `return 404;` para `/api(/v1)?/(service-auth|internal)(/|$)`. En consecuencia, ningún cliente externo a la red Docker puede solicitar un JWT de servicio en `POST /api/v1/service-auth/token`. Dentro de Compose, el bot conecta directamente contra `http://backend:3000/api/v1`.
2. **Aislamiento de Redis (`§12.1`):** el contenedor `xchanger_redis` no publica puertos al exterior; la suscripción al stream `xchanger:events` (notificaciones push, chat en tiempo real, confirmación automática de `/vincular` e invalidación de caché) requiere acceso interno a `redis://redis:6379/0`.
3. **Configurabilidad de endpoint por entorno:** tanto `APP_URL`, `TELEGRAM_WEBHOOK_URL` como `CORE_API_URL` están parametrizados en `docker-compose.yml`, `.env.example` y `telegram-bot/src/back/config/env.ts` (con normalización automática de `/api/v1` si se proporciona únicamente el dominio raíz). Si el despliegue final cambia de `https://xchanger-uc.xyz` a otro dominio o IP, basta con actualizar el `.env` sin modificar código.

---

### 4.1 Alternativa: microservicio externo contra la API pública

Desde la versión con `CORE_EVENTS_MODE=polling` (valor por defecto del bot), el servicio también puede ejecutarse **fuera** de `xchanger_net`, consumiendo solo `https://xchanger-uc.xyz/api/v1` con su propio Redis y `bot-db` (`telegram-bot/docker-compose.standalone.yml`). Los eventos de `xchanger:events` se sustituyen por sondeo REST (aprobación de `/vincular`, notificaciones, revocaciones y bloqueos). La única dependencia que el Nginx público no cubre es `EP-C-01`: hay que dar a `SERVICE_AUTH_URL` una ruta alcanzable hacia `/api/v1/service-auth/token`. Los detalles están en el `README.md` del bot.

El `docker-compose.yml` raíz fija `CORE_EVENTS_MODE=redis`, así que el despliegue descrito en este documento no cambia.

## 5. Checklist de Despliegue en Producción (`https://xchanger-uc.xyz`)

Para poner en marcha el microservicio en el servidor de producción sin afectar la configuración existente de PostgreSQL, HTTPS, SMTP ni MFA:

### Paso 1 — Integrar rama en el servidor
Mergear `feat/telegram-bot` en `main` (la rama ya incorpora los últimos commits de `origin/main`, incluido `mfa-service`) y actualizar el servidor (`git pull`).

### Paso 2 — Añadir variables del bot al `.env` raíz del servidor
Añadir el siguiente bloque al `.env` raíz manteniendo las variables actuales de `APP_URL=https://xchanger-uc.xyz`, `APP_HOST=xchanger-uc.xyz`, `ENABLE_HTTPS=true`, `COOKIE_SECURE=true`, `POSTGRES_*` y `MFA_*`:

```env
# ── Telegram Bot y bot-db (Escalado §12.3) ────────────────────
TELEGRAM_WEBHOOK_URL=https://xchanger-uc.xyz/telegram/webhook
BOT_POSTGRES_USER=xchanger_bot
BOT_POSTGRES_PASSWORD=<contraseña-segura-bot-db>
BOT_POSTGRES_DB=xchanger_bot
TG_USE_MOCK_CORE=false
CORE_API_URL=http://backend:3000/api/v1
TELEGRAM_BOT_MODE=webhook
TELEGRAM_BOT_TOKEN=<token-real-de-BotFather>
TELEGRAM_WEBHOOK_SECRET=<secreto-aleatorio-min-16-chars>
SERVICE_CLIENT_ID=telegram-bot
SERVICE_CLIENT_SECRET=<secreto-aleatorio-min-32-chars>
TOKEN_ENC_KEY=<clave-base64-de-32-bytes>
```

> **Nota sobre cambio de dominio (testlive / profesor):** si cambia la URL del servidor, únicamente se actualizan `APP_URL`, `APP_HOST` y `TELEGRAM_WEBHOOK_URL` en el `.env`. Al arrancar en modo `webhook`, `telegram-bot` registra automáticamente la nueva URL y el `secret_token` ante la API de Telegram (`setWebhook`) y sincroniza el menú de comandos (`setMyCommands`).

### Paso 3 — Verificar `SERVICE_CLIENTS` en `backend/.env`
Comprobar que `backend/.env` contiene el hash SHA-256 (hex) del `SERVICE_CLIENT_SECRET` configurado en el paso anterior:

```bash
printf '%s' "$SERVICE_CLIENT_SECRET" | sha256sum
```

```env
SERVICE_CLIENTS=[{"clientId":"telegram-bot","secretSha256":"<hash-sha256-hex>","scopes":["channel:telegram"]}]
```

*(Verificar igualmente que `JWT_CHANNEL_SECRET` y `SERVICE_JWT_PRIVATE_KEY` estén definidos en `backend/.env`, obligatorios en `NODE_ENV=production`).*

### Paso 4 — Construir, levantar y verificar salud
1. Detener cualquier instancia local del bot en modo `polling` que utilice el mismo `TELEGRAM_BOT_TOKEN` (Telegram no permite `polling` y `webhook` simultáneos sobre un mismo token).
2. En el servidor ejecutar:
   ```bash
   docker compose up -d --build
   ```
3. Verificar contenedores y salud del servicio (`EP-B-02`):
   ```bash
   docker compose ps
   docker exec xchanger_telegram_bot wget -qO- http://127.0.0.1:8080/healthz
   ```
   El servicio debe responder `200 OK` con `redis: "up"` y `core: "up"`.
4. Validación funcional en vivo (`CA-18` a `CA-22`):
   * Ejecutar `/start` y `/vincular` en Telegram → abrir `https://xchanger-uc.xyz/vincular?code=...` → aprobar → comprobar confirmación instantánea en Telegram.
   * Probar `/perfil`, `/expediente`, `/ofertar`, `/buscar`, `/misofertas`, `/chat` y `/notificaciones` verificando sincronización en tiempo real con la web.
