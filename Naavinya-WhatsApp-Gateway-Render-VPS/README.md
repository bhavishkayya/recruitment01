# Naavinya WhatsApp Gateway (Customized OpenWA-OTP)

Self-hosted WhatsApp **OTP + Candidate Alert + Sector Group Broadcast Gateway** with a React 19 Admin Console, customized specifically for **Naavinya Recruitment OS**.

> [!WARNING]
> **Baileys** uses the unofficial WhatsApp Web protocol. Always link a **dedicated secondary WhatsApp number** (never your primary corporate number), respect the built-in hourly/daily anti-ban caps, and only message opted-in candidates or groups you manage.

## Endpoints

All v1 endpoints require your app's SHA-256 API key via `x-api-key: wa_live_...` (called server-side from Naavinya Recruitment PHP — never from browser JavaScript):

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Health status, active sender count, and provider mode |
| `POST` | `/api/v1/apps/<slug>/send-otp` | Send a 4- or 6-digit WhatsApp OTP |
| `POST` | `/api/v1/apps/<slug>/verify-otp` | Timing-safe OTP verification |
| `POST` | `/api/v1/apps/<slug>/send-message` | Send direct text message (`{"phone": "91...", "message": "..."}`) through anti-ban FIFO queue |
| `GET` | `/api/v1/apps/<slug>/groups` | List all WhatsApp groups joined by connected sender(s) (`id`, `subject`, `size`) |
| `POST` | `/api/v1/apps/<slug>/send-group` | Broadcast vacancy alert to a WhatsApp group (`{"groupId": "...@g.us", "message": "..."}`) |

Short alias routes (`/api/v1/send-otp`, `/api/v1/verify-otp`, `/api/v1/send-message`, `/api/v1/send-group`, `/api/v1/groups`) are also enabled and auto-detect the app from `x-api-key`.

## Deploy to Render / VPS

1. Push this folder to a private GitHub repository (or upload to your Node.js 20+ VPS).
2. On **Render**, create a **Web Service** (or Blueprint from `render.yaml`):
   - Build Command: `npm install && npm run build` (or `pnpm install && pnpm build`)
   - Start Command: `npm start` (or `pnpm start`)
   - Set `ADMIN_PASSWORD` to a strong secret and `WHATSAPP_PROVIDER=baileys`.
   - **Recommended:** Attach a **Persistent Disk** mounted to `/opt/render/project/src` (or symlink `auth_info/` & `data/`) and use an always-on instance so your WhatsApp Web pairing session stays connected 24/7.
3. Open your deployed Gateway Dashboard → **Auth** → pair your **dedicated secondary WhatsApp number** via 8-digit pairing code.
4. Go to **Apps** → create an app named **`Naavinya Recruitment`** (slug `naavinya-recruitment`) → copy the generated `wa_live_...` API key.
5. Open **Naavinya Recruitment Command Centre** → **Communications** → **OpenWA Gateway & Groups** → paste your Gateway URL, App Slug, and API Key → click **Test Connection & Sync Groups** → map each sector (Hospitality, Engineering, Healthcare, Logistics) to its WhatsApp group!
