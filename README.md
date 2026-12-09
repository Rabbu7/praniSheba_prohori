# Prohori Dashboard

**Real-time Cowshed IoT Environmental Monitoring & Farm Management Platform**

![Prohori Dashboard Demo](videos/video.gif)

Prohori Dashboard is a full-stack monitoring web application built for the **Prohori** cowshed IoT sensor product by **Adorsho Pranisheba**. It tracks real-time environmental telemetry (**Ammonia**, **Methane**, **Humidity**, and **Temperature**), delivers automated threshold alerts, enables district-level farm oversight, and supports real-time farmer–manager communication.

---

## Table of Contents

- [About the Project](#about-the-project)
- [Screenshots](#screenshots)
- [Architectural Solution](#architectural-solution)
- [Environmental Thresholds](#environmental-thresholds)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Verification & Scripts](#verification--scripts)
- [Documentation](#documentation)
- [License](#license)

---

## About the Project

Livestock environments require continuous air-quality and thermal oversight to prevent respiratory stress, heat stress, and gas hazards. Prohori Dashboard bridges physical shed sensors with a role-based web platform tailored for three user tiers:

- **Farmers:**
  - Live telemetry dashboard with threshold status cards, 7-day / 30-day trend charts, paginated reading logs with CSV export, and an Asia/Dhaka (`UTC+6`) daily min/max calendar.
  - Multi-device management with nicknames, approval workflow requests, and live online/offline indicators.
  - Real-time notification bell for debounced threshold alerts and direct 1-on-1 messaging with their assigned district manager.
- **District Managers:**
  - District-scoped oversight across all registered farmers and their linked devices (read-only telemetry).
  - Device request approval/rejection workflow, device unlinking, and real-time messaging with farmers in their district.
- **Platform Admins:**
  - Platform-wide overview metrics (active managers, farmers, devices, unmanaged districts).
  - Manager lifecycle management (create, soft-delete, restore, reset temporary password) and visibility into each manager's assigned farmers.
  - Strict privacy boundary: Admins have zero access to sensor readings or farmer–manager messages.

### Additional Highlights
- **Bilingual UI (English & বাংলা):** Zero-dependency localization (`LanguageContext`) with 397 paired keys, `Noto Sans Bengali` typography rules, localized Bangladesh divisions/districts (8 divisions, 64 districts), and Latin numerals for sensor metrics.
- **Dark Mode & Accessibility (`/settings`):** Light, Dark, and System themes with an anti-flash inline loader, `rem`-based Normal/Large text scaling, Reduced Motion mode, and a live Threshold Guide.

---

## Screenshots

### Authentication & Onboarding

| View | Preview |
|---|---|
| **Login** | ![Login Page](screenshot/login%20page.png) |
| **Register (Light Mode)** | ![Register Page Light](screenshot/register%20page2.png) |
| **Register (Dark Mode)** | ![Register Page Dark](screenshot/register%20page%20dark%20mode.png) |

### Farmer Portal

| View | Preview |
|---|---|
| **Dashboard & Trend Chart** | ![Farmer Dashboard](screenshot/dashboard.png) |
| **Reading Log** | ![Reading Log](screenshot/reading%20log.png) |
| **Calendar & Daily Min/Max** | ![Calendar](screenshot/calendar.png) |
| **My Devices** | ![My Devices](screenshot/my%20devices.png) |
| **Request Device** | ![Request Device](screenshot/request%20device.png) |
| **Notifications** | ![Notifications](screenshot/notification.png) |
| **Farmer ↔ Manager Messaging** | ![Farmer Messaging](screenshot/message%20customer's%20end.png) |
| **Farmer Profile** | ![Farmer Profile](screenshot/profile.png) |

### District Manager Portal

| View | Preview |
|---|---|
| **Manager Overview** | ![Manager Overview](screenshot/manager%20dashboard.png) |
| **Registered Farmers** | ![Manager Registered Farmers](screenshot/managers%20reg%20farmers.png) |
| **Device Requests** | ![Manager Requests](screenshot/mangers%20requests.png) |
| **Manager Profile** | ![Manager Profile](screenshot/managers%20profile.png) |
| **Manager Settings** | ![Manager Settings](screenshot/managers%20settings.png) |

### Admin Portal

| View | Preview |
|---|---|
| **Admin Overview** | ![Admin Overview](screenshot/admin%20overview.png) |
| **Managers & Assigned Farmers** | ![Admin Managers](screenshot/admins%20managers%20section.png) |
| **Admin Profile** | ![Admin Profile](screenshot/admins%20profile.png) |

### Settings & Accessibility

| View | Preview |
|---|---|
| **Appearance & Language** | ![Settings Appearance](screenshot/settings.png) |
| **Threshold Guide & Reset** | ![Settings Threshold Guide](screenshot/settings%202.png) |

### Data Annotation & Monitoring Context

| View | Preview |
|---|---|
| **Smart PSS Cow Monitoring** | ![Smart PSS Cow Monitoring](screenshot/data%20annotation%20smart%20pss%20cow%20monitoring.jpeg) |
| **Harness Data Export** | ![Harness Data Export](screenshot/data%20annotation%20harness%20data%20export.jpeg) |
| **Data Annotation Sheet** | ![Data Annotation Sheet](screenshot/data%20annotation%20excel%20sheet.jpeg) |

---

## Architectural Solution

Prohori uses an event-driven pipeline separating hardware ingestion from the web API and client delivery:

```mermaid
flowchart LR
    Sensor["Prohori IoT Hardware / mimic-device (Python)"] -->|MQTT Publish| Broker["MQTT Broker"]
    Broker -->|Subscribe| Bridge["mqtt-bridge (Python)"]
    Bridge -->|Insert Reading| Mongo[("MongoDB Atlas\n(iotdb)")]
    Mongo -->|Change Streams| Server["Express + Socket.IO Server\n(Node.js)"]
    Server -->|device:&lt;id&gt; / user:&lt;id&gt;| Client["React + Vite Client\n(Tailwind CSS v4)"]
    Client -->|REST API + JWT| Server
```

### Key Architectural Decisions

1. **Dynamic Per-Device Collections & Change Streams:**
   - Each Prohori unit writes to its own MongoDB collection resolved via a Mongoose model factory (`getReadingModel(deviceId)`).
   - The server watches active device collections using **MongoDB Change Streams** (`changeStream.js`), automatically triggering threshold evaluation and pushing new readings to authorized `device:<deviceId>` Socket.IO rooms.
2. **District-Based RBAC Without Tight Coupling:**
   - Farmers and managers are linked dynamically by `district` rather than storing a `managerId` foreign key on farmers or messages. A MongoDB unique partial index enforces at most one active manager per district.
   - If a manager is replaced, the new manager immediately inherits access to all farmers, pending device requests, and full message history in that district.
3. **Debounced Alert Engine & Isolated Messaging:**
   - Alerts require **2 consecutive readings** in a new non-safe zone before persisting (`alertEngine.js`) and broadcasting to `device:<deviceId>`.
   - Real-time chat messages use isolated per-user Socket.IO rooms (`user:<userId>`) and never leak over device rooms or global broadcasts.
4. **Security & Reliability Hardening:**
   - JWT authentication with periodic socket revalidation, bcrypt password hashing, forced first-login password changes for admin-provisioned managers, `helmet` security headers, rate limiting, Mongo operator-injection sanitization (`sanitizeInput.js`), and standardized `{ error: { code, message, status } }` responses.
5. **Pre-Paint Theme & Preferences Sync:**
   - An inline script in `client/index.html` sets `data-theme`, `data-text-size`, and `data-reduce-motion` on `<html>` before first paint to eliminate theme flicker, kept in sync via `PreferencesContext`.

---

## Environmental Thresholds

All zone classifications (`safe`, `warning`, `danger`) are defined in [`server/src/utils/thresholds.js`](server/src/utils/thresholds.js) and exposed to the client via `GET /api/meta/thresholds`:

| Metric | Unit | Safe | Warning | Danger |
|---|---|---|---|---|
| **Ammonia (NH₃)** | `ppm` | `0 – 10` | `10 – 25` | Above `25` |
| **Methane (CH₄)** | `ppm` | `10 – 1,000` | `1,000 – 12,500` | Above `12,500` |
| **Humidity** | `%` | `50 – 70` | `40 – 50` or `70 – 80` | Below `40` or Above `80` |
| **Temperature** | `°F` | `40 – 68` | `25 – 40` or `68 – 79` | Below `25` or Above `79` |

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite 8, React Router 7, Tailwind CSS v4, Recharts 3, Axios, Socket.IO Client |
| **Backend** | Node.js, Express 5, Socket.IO 4, Mongoose 9, JSON Web Tokens (`jsonwebtoken`), `bcrypt`, `helmet`, `express-rate-limit` |
| **Database** | MongoDB Atlas (Replica Set for Change Streams, Aggregation Pipelines, Partial Indexes) |
| **IoT Ingestion** | Python 3, `paho-mqtt`, `python-dotenv`, Mosquitto (for local testing) |
| **Code Quality** | `oxlint`, custom i18n dictionary & server error-code parity checker (`check-i18n.mjs`) |

---

## Project Structure

```text
praniSheba_prohori/
├── client/                  # React + Vite frontend
│   ├── scripts/             # check-i18n.mjs (dictionary & error code parity guard)
│   └── src/
│       ├── components/      # auth, calendar, common, dashboard, devices, layout, location, messages, profile, settings, views
│       ├── context/         # AuthContext, DeviceContext, LanguageContext, PreferencesContext
│       ├── hooks/           # Data fetching, socket sync, alerts, messaging, thresholds, locations
│       ├── locales/         # en.json, bn.json (397 keys each)
│       ├── pages/           # Farmer, Manager, Admin, Auth, and Settings pages
│       ├── services/        # api.js (Axios), socket.js (Socket.IO)
│       └── utils/           # dateFormatter (Asia/Dhaka), roleHome, error/note helpers
├── server/                  # Express + Socket.IO backend
│   └── src/
│       ├── config/          # db.js, env.js
│       ├── controllers/     # auth, profile, deviceRequest, manager, admin, readings, alerts, messages
│       ├── middleware/      # requireAuth, requireRole, resolveDevice, sanitizeInput, errorHandler
│       ├── models/          # Reading (factory), User, Device, DeviceRequest, Alert, Message
│       ├── routes/          # REST API route definitions
│       ├── seed/            # seedDevices.js, seedAdmin.js, migrateDevices.js, migrateRoles.js
│       ├── sockets/         # changeStream.js, socketAuth.js
│       └── utils/           # thresholds, locations, alertEngine, dhakaTime, validators, logger
├── mqtt-bridge/             # Python MQTT-to-MongoDB ingestion worker
├── mimic-device/            # Python simulated Prohori sensor publisher
├── AGENTS.md                # AI agent guidelines, architecture & API contracts
├── DESIGN.md                # Design system tokens (Light & Dark themes)
└── PAGES.md                 # Screen specifications & route guard matrix
```

---

## Getting Started

### Prerequisites
- **Node.js** (v20+ recommended)
- **Python 3.10+** (for `mqtt-bridge` and `mimic-device`)
- **MongoDB Atlas** or a local MongoDB **Replica Set** (required for Change Streams)

### 1. Server Setup
```bash
cd server
cp .env.example .env
# Fill in MONGO_URI, JWT_SECRET, CLIENT_ORIGIN, and ADMIN_* variables in .env

npm install

# Sync device collection & indexes, and seed the initial admin account
node src/seed/seedDevices.js
node src/seed/seedAdmin.js

# Start the development server (runs on http://localhost:5000)
npm run dev
```

### 2. Client Setup
```bash
cd client
cp .env.example .env
# Ensure VITE_API_URL=http://localhost:5000

npm install
npm run dev
```
The frontend will be available at `http://localhost:5173`.

### 3. MQTT Bridge & Mimic Device (Optional IoT Simulation)
To simulate live sensor telemetry over MQTT:
```bash
# Terminal 1: Start the MQTT-to-MongoDB bridge
cd mqtt-bridge
cp .env.example .env
pip install -r requirements.txt
python bridge.py

# Terminal 2: Start the simulated sensor publisher
cd mimic-device
cp .env.example .env
pip install -r requirements.txt
python publisher.py
```

---

## Verification & Scripts

Run client linting, i18n dictionary validation, and production build checks from the repository root or `client/`:

```bash
# Lint client code (oxlint)
npm run lint --prefix client

# Validate EN/BN dictionary parity, locations, and server error-code coverage
npm run i18n:check --prefix client

# Build client for production
npm run build --prefix client
```

---

## Documentation

- [`DESIGN.md`](DESIGN.md) — Color palette (Light & Dark themes), typography scale, spacing, shapes, and component standards.
- [`PAGES.md`](PAGES.md) — Screen specifications, role permissions, route guard matrix, and phase acceptance checks.
- [`AGENTS.md`](AGENTS.md) — Full architectural decisions, API contracts, database models, and conventions.

---

## License

This project is an internal internship project developed for **Adorsho Pranisheba**. All rights reserved.
