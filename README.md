# SMART PATIENT EMERGENCY MONITORING AND HOSPITAL MANAGEMENT SYSTEM USING RASPBERRY PI PICO W

> **Educational & Safety Notice:** This is a college mini-project prototype using fictional demonstration data. Sensor readings are **not a medical diagnosis** and **do not replace emergency services**. Do not store real patient data or commit real secrets/API keys to source control.

---

## Architecture & Security Overview

- **Frontend:** HTML5, CSS3, Vanilla JavaScript, Leaflet.js (Blue & White responsive hospital theme)
- **Backend:** Node.js (`>=22.5.0`) & Express.js (`npm start` -> `node server.js`)
- **Database:** SQLite via `node:sqlite`, stored on persistent disk (`DB_PATH`)
- **Hardware:** Raspberry Pi Pico W (`pico_w.py`) using MicroPython over Wi-Fi
- **Authentication & RBAC:**
  - **Staff Portal:** `scrypt` password hashing, HMAC-signed `HttpOnly` session cookies stored in SQLite (`staff_sessions`), and Role-Based Access Control (`admin`, `doctor`, `nurse`).
  - **First-Time Setup:** When zero staff accounts exist, visiting the website opens an **Initial Administrator Setup** screen (or set `INITIAL_ADMIN_USERNAME` / `INITIAL_ADMIN_PASSWORD` env vars on first boot). No passwords are stored in source code.
  - **Pico W Device API Separation:** `POST /api/device/readings` is independent of staff login and authenticates strictly via `x-api-key` matching `RP2040_API_KEY`.
- **CORS & Production Hardening:** Explicit `ALLOWED_ORIGINS` allowlist, security headers, rate limiting on auth & telemetry endpoints, `process.env.PORT` binding, and sanitized production error responses.

---

## Role-Based Access Control (RBAC)

| Role | Capabilities |
| --- | --- |
| **`admin`** | Full access: manage staff accounts/roles, load/clear demo data, delete patients/alerts/appointments, and access all clinical & monitoring modules |
| **`doctor`** | View dashboard & history, register/edit patients, manage appointments, trigger simulation mode, acknowledge/resolve emergency alerts, share consented locations |
| **`nurse`** | View dashboard & history, register patients, book appointments, trigger simulation mode, acknowledge/resolve emergency alerts, share consented locations |

---

## Environment Variables

See [`.env.example`](.env.example) for template keys:

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | Auto on Render | Server port (`process.env.PORT`, defaults to `3000` locally) |
| `NODE_ENV` | Yes in prod | Set to `production` on Render |
| `DB_PATH` | Yes in prod | Persistent SQLite file path (e.g., `/var/data/hospital.db`) |
| `SESSION_SECRET` | Yes in prod | Random 64-char hex secret for signing staff session cookies |
| `RP2040_API_KEY` | Yes for hardware | Secret API key sent by Pico W in `x-api-key` header |
| `ALLOWED_ORIGINS` | Yes in prod | Comma-separated allowed browser origins (e.g., `https://your-app.onrender.com`) |
| `INITIAL_ADMIN_USERNAME` | Optional | Headless first-boot admin username (only used when `staff_users` is empty) |
| `INITIAL_ADMIN_PASSWORD` | Optional | Headless first-boot admin password (min 8 characters) |

---

## Deploying to Render

You can deploy either via the included [`render.yaml`](render.yaml) Blueprint or manually in the Render Dashboard:

### Option A: Manual Render Web Service Setup

1. Push the `hospital-management-system` repository to GitHub/GitLab (`.gitignore` excludes `node_modules/`, `.env`, and `db/*.db`).
2. In the **Render Dashboard**, click **New + -> Web Service** and connect your repository.
3. Configure service settings:
   - **Runtime:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Health Check Path:** `/api/health`
4. Attach a **Persistent Disk** (required so SQLite survives deploys/restarts):
   - Go to **Disks -> Add Disk**
   - **Mount Path:** `/var/data`
   - **Size:** `1 GB`
5. Add **Environment Variables**:
   - `NODE_ENV` = `production`
   - `DB_PATH` = `/var/data/hospital.db`
   - `SESSION_SECRET` = *(click Generate or paste a 64-char random hex string)*
   - `RP2040_API_KEY` = *(click Generate or paste a strong device API key)*
   - `ALLOWED_ORIGINS` = `https://<your-render-service>.onrender.com`
6. Click **Create Web Service**.
7. Visit `https://<your-render-service>.onrender.com`:
   - On first visit, complete **Initial Administrator Setup** in the browser to create your Admin login.
   - Update `API_ENDPOINT` and `API_KEY` in `pico_w.py` before flashing your Raspberry Pi Pico W.

### Option B: Render Blueprint (`render.yaml`)

1. Click **New + -> Blueprint** in Render and select the repository containing `render.yaml`.
2. Update `ALLOWED_ORIGINS` in Render Environment Variables to match your assigned `*.onrender.com` URL after creation.

---

## Running Locally

1. Navigate to `hospital-management-system` and install dependencies:
   ```bash
   npm install
   ```
2. Set local environment variables (PowerShell example):
   ```powershell
   $env:RP2040_API_KEY = "replace-with-your-local-test-key"
   ```
3. Start the server:
   ```bash
   npm start
   ```
4. Open **http://localhost:3000** and complete the one-time **Initial Administrator Setup**.

---

## Running Automated Tests

```bash
npm test
```
*(Runs `tests/api.test.js` with ephemeral in-memory test secrets and validates all APIs, RBAC, CORS, Pico W key auth, and SQLite persistence.)*
