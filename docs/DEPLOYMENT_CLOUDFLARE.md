# Deploying NEXSCAN PRO on Cloudflare Pages

This guide covers deploying the **NEXSCAN PRO** frontend SPA (`dist/`) to **Cloudflare Pages** alongside your Node/Express or serverless API backend (`src/server/app.ts`) and PostgreSQL + Firebase stack.

---

## 1. Build Configuration

- **Framework preset**: `Vite` (or `None`)
- **Build command**: `npm run build`
- **Build output directory**: `dist`
- **SPA Routing**: `/public/_redirects` (`/* /index.html 200`) is automatically copied into `dist/_redirects` during `npm run build` so direct deep links (`/services`, `/plans`, `/portal`, `/admin`, `/contact`) load cleanly.

---

## 2. Backend API Proxy & Routing

NEXSCAN PRO exposes server-side endpoints under `/api/*` (`src/server/app.ts`) for:
- Razorpay order creation, HMAC-SHA256 verification, and webhook processing (`/api/razorpay/*`)
- WhatsApp Business Cloud API & Resend Email dispatch (`/api/whatsapp/*`, `/api/email/*`, `/api/notifications/dispatch`, `/api/contact/inquiry`)
- Admin security PIN verification & PostgreSQL backup/restore/ZIP export (`/api/admin/*`, `/api/db/*`)

Choose one of these production API hosting topologies:
1. **Cloudflare Pages + Node/Express Backend (Recommended)**: Host `server.ts` (`npm run start`) on your Node runtime (Render, Railway, Fly.io, Cloud Run, or VPS behind Cloudflare) and forward `/api/*` via a Cloudflare Worker or route rule to your Express origin.
2. **Netlify / Serverless Functions**: Keep `netlify/functions/api.ts` for hybrid deployments where `/api/*` routes through `netlify.toml`.

---

## 3. Environment Variables & Secrets

Configure these secrets on your API backend (never expose secrets with `VITE_*` prefixes):

| Variable | Description |
|---|---|
| `RAZORPAY_TEST_KEY_ID` / `RAZORPAY_KEY_ID` | Razorpay Test key (`rzp_test_...`) |
| `RAZORPAY_TEST_KEY_SECRET` / `RAZORPAY_KEY_SECRET` | Razorpay Test secret |
| `RAZORPAY_LIVE_KEY_ID` | Razorpay Live key (`rzp_live_...`, used only when Admin switches to LIVE mode) |
| `RAZORPAY_LIVE_KEY_SECRET` | Razorpay Live secret |
| `RAZORPAY_WEBHOOK_SECRET` | Razorpay raw-body HMAC webhook secret |
| `WHATSAPP_ACCESS_TOKEN` | Meta Graph API v21.0 permanent token |
| `WHATSAPP_PHONE_NUMBER_ID` | WhatsApp Cloud API phone number ID |
| `WHATSAPP_BUSINESS_ACCOUNT_ID` | WhatsApp Business Account ID |
| `RESEND_API_KEY` | Resend transactional email API key |
| `EMAIL_FROM` | Verified sender address (e.g. `NEXSCAN PRO <support@yourdomain.com>`) |
| `SERVER_SIGNING_SECRET` | HMAC secret for server verification tokens |
| `ADMIN_PASSCODE` | Optional secondary server Admin PIN override |
| `ALLOWED_ORIGINS` | Comma-separated origin allowlist including your `*.pages.dev` & custom domain |
| `SQL_HOST`, `SQL_PORT`, `SQL_USER`, `SQL_PASSWORD`, `SQL_DB_NAME`, `SQL_SSL` | PostgreSQL connection parameters |

---

## 4. Firebase & Razorpay Domain Checklist

1. Open **Firebase Console -> Authentication -> Settings -> Authorized domains** and add both `your-project.pages.dev` and your custom production domain.
2. Deploy Firestore security rules from your local terminal:
   ```bash
   firebase deploy --only firestore:rules
   ```
3. In **Razorpay Dashboard -> Webhooks**, register `https://<your-api-domain>/api/razorpay/webhook` with your `RAZORPAY_WEBHOOK_SECRET`.
4. Verify end-to-end payments in **TEST MODE ONLY** before switching to **LIVE MODE** inside **Admin CRM -> Payments**.
