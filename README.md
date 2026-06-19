# 🔒 WiFi Security Monitor & AI Analytics Platform

A **production-grade**, defensive cybersecurity monitoring system for your authorized WiFi network.

Real-time device detection · AI-powered analysis · Security scoring · Alerts · Reports

---

## 📁 Project Structure

```
wifi-monitor/
├── backend/
│   ├── api/
│   │   └── v1/
│   │       ├── endpoints/
│   │       │   ├── auth.py          # JWT auth (register/login/refresh/me)
│   │       │   ├── devices.py       # Device CRUD + trust/block
│   │       │   ├── alerts.py        # Alert management
│   │       │   ├── analytics.py     # Stats, scores, trends
│   │       │   └── other.py         # AI, reports, settings
│   │       ├── deps.py              # Auth dependency injection
│   │       └── router.py            # Route aggregator
│   ├── core/
│   │   ├── config.py                # Pydantic settings (.env loader)
│   │   └── security.py              # JWT + bcrypt
│   ├── db/
│   │   └── session.py               # Async SQLAlchemy engine + get_db
│   ├── models/
│   │   └── models.py                # All ORM models
│   ├── schemas/
│   │   └── schemas.py               # All Pydantic schemas
│   ├── services/
│   │   ├── scanner.py               # ARP/Scapy network scanner
│   │   ├── monitor.py               # Scan processor + security score
│   │   ├── ai_service.py            # OpenAI / Gemini integration
│   │   ├── notifier.py              # Email + Telegram alerts
│   │   └── report_service.py        # PDF + CSV report generator
│   ├── workers/
│   │   └── scheduler.py             # APScheduler background scan
│   ├── main.py                      # FastAPI app entry point
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Login.tsx
│   │   │   ├── Register.tsx
│   │   │   ├── Dashboard.tsx        # Security score, stats, recent alerts
│   │   │   ├── Devices.tsx          # Device table, trust/block actions
│   │   │   ├── Alerts.tsx           # Alert feed with severity colors
│   │   │   ├── Analytics.tsx        # Charts: trend, hourly, pie, score
│   │   │   ├── AIAnalysis.tsx       # Chat interface for AI queries
│   │   │   ├── Reports.tsx          # PDF/CSV report generator
│   │   │   └── Settings.tsx         # Notification + scan config
│   │   ├── components/ui/
│   │   │   └── Layout.tsx           # Sidebar navigation layout
│   │   ├── store/
│   │   │   └── authStore.ts         # Zustand auth state
│   │   ├── utils/
│   │   │   └── api.ts               # Axios client + typed API calls
│   │   ├── App.tsx                  # Router + protected routes
│   │   ├── main.tsx
│   │   └── index.css                # Tailwind + custom cyber theme
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── vite.config.ts
│   └── package.json
│
├── docker-compose.yml               # Production (PostgreSQL)
├── docker-compose.dev.yml           # Dev (SQLite, hot reload)
└── README.md
```

---

## 🗄️ Database Schema

### `users`
| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| email | VARCHAR(255) UNIQUE | |
| username | VARCHAR(100) UNIQUE | |
| hashed_password | VARCHAR(255) | bcrypt |
| is_active | BOOLEAN | default true |
| is_superuser | BOOLEAN | |
| created_at | TIMESTAMP | |

### `devices`
| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| mac_address | VARCHAR(17) UNIQUE INDEX | |
| ip_address | VARCHAR(15) | |
| hostname | VARCHAR(255) | reverse DNS |
| vendor | VARCHAR(255) | MAC OUI lookup |
| device_name | VARCHAR(255) | user-assigned |
| status | ENUM(active, offline, unknown) | |
| trust_status | ENUM(trusted, blocked, unknown) | |
| first_seen | TIMESTAMP | |
| last_seen | TIMESTAMP | |
| is_flagged | BOOLEAN | |
| notes | TEXT | |

### `device_sessions`
| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| device_id | UUID FK → devices | CASCADE DELETE |
| ip_address | VARCHAR(15) | |
| connected_at | TIMESTAMP | |
| disconnected_at | TIMESTAMP | NULL if still active |
| duration_seconds | INT | |

### `alerts`
| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| user_id | UUID FK → users | |
| device_id | UUID FK → devices | |
| alert_type | ENUM(new_device, suspicious, anomaly, blocked_attempt) | |
| severity | ENUM(low, medium, high, critical) | |
| title | VARCHAR(255) | |
| message | TEXT | |
| is_read | BOOLEAN | |
| is_resolved | BOOLEAN | |
| created_at | TIMESTAMP | |

### `security_scores`
| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| score | FLOAT | 0–100 |
| level | VARCHAR(20) | Poor/Average/Good/Excellent |
| unknown_devices | INT | |
| new_devices_24h | INT | |
| active_devices | INT | |
| alerts_24h | INT | |
| calculated_at | TIMESTAMP | |

### `network_snapshots`
| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| active_count | INT | |
| total_devices | INT | |
| unknown_count | INT | |
| snapshot_at | TIMESTAMP | |

### `ai_insights`
| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| query | TEXT | user question |
| response | TEXT | AI answer |
| provider | VARCHAR(50) | openai/gemini/rule-based |
| tokens_used | INT | |
| created_at | TIMESTAMP | |

### `user_settings`
| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| user_id | UUID FK → users UNIQUE | |
| email_alerts | BOOLEAN | |
| telegram_alerts | BOOLEAN | |
| scan_interval | INT | seconds |
| alert_new_device | BOOLEAN | |
| alert_suspicious | BOOLEAN | |
| dashboard_refresh | INT | seconds |

---

## 📡 API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Create account |
| POST | `/api/v1/auth/login` | Get JWT tokens |
| POST | `/api/v1/auth/refresh` | Refresh access token |
| GET  | `/api/v1/auth/me` | Current user info |

### Devices
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/devices/` | List all devices (filter: status, trust) |
| GET | `/api/v1/devices/{id}` | Get single device |
| PATCH | `/api/v1/devices/{id}` | Update name, trust, notes, flag |
| POST | `/api/v1/devices/{id}/trust` | Mark as trusted |
| POST | `/api/v1/devices/{id}/block` | Flag as blocked |
| GET | `/api/v1/devices/{id}/sessions` | Get connection history |

### Alerts
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/alerts/` | List alerts (filter: unread_only) |
| PATCH | `/api/v1/alerts/{id}` | Mark read / resolve |
| POST | `/api/v1/alerts/mark-all-read` | Bulk mark read |

### Analytics
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/analytics/stats` | Network overview stats |
| GET | `/api/v1/analytics/security-score` | Latest score |
| GET | `/api/v1/analytics/security-score/history?days=7` | Score trend |
| GET | `/api/v1/analytics/activity/hourly` | Avg devices per hour |
| GET | `/api/v1/analytics/activity/trend?days=14` | Daily device trend |

### AI Analysis
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/ai/query` | Ask AI about network `{"question": "..."}` |
| GET  | `/api/v1/ai/history` | Past AI queries |

### Reports
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/reports/generate?report_type=daily&format=pdf` | Download report |

### Settings
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/settings/` | Get user settings |
| PATCH | `/api/v1/settings/` | Update settings |

---

## ⚙️ Local Setup (No Docker)

### Prerequisites
- Python 3.12+
- Node.js 20+
- Linux/macOS (ARP scanning needs root)
- Optional: PostgreSQL 16

### 1. Backend

```bash
cd wifi-monitor/backend

# Copy env file
cp .env.example .env
# Edit .env — set SECRET_KEY, JWT_SECRET_KEY, optional AI keys

# Create virtual environment
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run (SQLite auto-created on first run)
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

> **Note:** Network scanning requires root on Linux/macOS.
> Run with `sudo` for Scapy ARP scanning, OR run as regular user for ARP table fallback (less accurate).

```bash
# With root for full scanning:
sudo .venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### 2. Frontend

```bash
cd wifi-monitor/frontend

# Install dependencies
npm install

# Start dev server (proxies /api to localhost:8000)
npm run dev
```

Open: **http://localhost:5173**

---

## 🐳 Docker Setup

### Development (SQLite, hot reload)

```bash
cd wifi-monitor

# Copy env
cp backend/.env.example backend/.env
# Edit backend/.env with your API keys

# Start backend only (frontend runs via npm)
docker compose -f docker-compose.dev.yml up --build

# In another terminal — run frontend locally:
cd frontend && npm install && npm run dev
```

### Production (PostgreSQL)

```bash
cd wifi-monitor

# Create .env in project root
cat > .env << 'EOF'
POSTGRES_PASSWORD=your-secure-db-password
SECRET_KEY=your-64-char-random-secret
JWT_SECRET_KEY=your-other-64-char-random-secret
OPENAI_API_KEY=sk-your-key-here
AI_PROVIDER=openai
ALERT_EMAIL=you@example.com
SMTP_HOST=smtp.gmail.com
SMTP_USER=you@gmail.com
SMTP_PASSWORD=your-app-password
EOF

# Build and start everything
docker compose up --build -d

# View logs
docker compose logs -f backend

# Stop
docker compose down
```

Open: **http://localhost** (nginx on port 80)

---

## 🧪 Testing Features Step-by-Step

### 1. Register & Login
```
POST /api/v1/auth/register
{"email": "admin@test.com", "username": "admin", "password": "admin1234"}

POST /api/v1/auth/login
{"email": "admin@test.com", "password": "admin1234"}
# Copy access_token from response
```

### 2. Trigger a manual scan
The scheduler auto-scans every 30 seconds (configurable). Check devices:
```
GET /api/v1/devices/
Authorization: Bearer <token>
```

### 3. Trust a device
```
POST /api/v1/devices/{device_id}/trust
Authorization: Bearer <token>
```

### 4. Check security score
```
GET /api/v1/analytics/security-score
Authorization: Bearer <token>
```

### 5. AI query
```
POST /api/v1/ai/query
Authorization: Bearer <token>
{"question": "Is my network secure?"}
```

### 6. Download report
```
GET /api/v1/reports/generate?report_type=daily&format=csv
Authorization: Bearer <token>
```

### 7. Interactive API docs
Open: **http://localhost:8000/docs** (Swagger UI)

---

## 🔒 Security Score Algorithm

```
Start: 100 points

Penalties:
  - Unknown devices ratio × 30 pts     (max −30)
  - New devices in 24h × 5 pts         (max −25)
  - Alerts in 24h × 3 pts              (max −20)
  - Blocked devices × 10 pts           (uncapped)

Clamp: 0–100

Levels:
  80–100 → Excellent
  60–79  → Good
  40–59  → Average
  0–39   → Poor
```

---

## 🌐 Network Scanning Methods

Priority order (automatic fallback):

1. **Scapy ARP Scan** (best) — requires root, sends raw ARP packets, discovers all LAN devices
2. **Ping Sweep + ARP Table** — pings all hosts to populate ARP cache, reads `arp -n` output
3. **ARP Table Only** — reads system ARP table, only shows previously contacted devices

Configure custom range in `.env`:
```env
NETWORK_RANGE=192.168.1.0/24
NETWORK_INTERFACE=eth0
```

---

## ☁️ VPS / Cloud Deployment

### Minimum specs
- 1 vCPU, 1GB RAM, 10GB disk
- Ubuntu 22.04 LTS
- Docker + Docker Compose installed

### Deploy steps

```bash
# 1. SSH to server
ssh user@your-server-ip

# 2. Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# 3. Clone project
git clone https://github.com/youruser/wifi-monitor.git
cd wifi-monitor

# 4. Configure environment
cp backend/.env.example .env
nano .env    # Fill in all production values

# 5. Deploy
docker compose up -d --build

# 6. Check status
docker compose ps
docker compose logs backend --tail 50
```

### With domain + SSL (optional)

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate
sudo certbot --nginx -d yourdomain.com

# Update nginx.conf to use SSL, then restart
docker compose restart frontend
```

### Firewall rules

```bash
sudo ufw allow 22     # SSH
sudo ufw allow 80     # HTTP
sudo ufw allow 443    # HTTPS
sudo ufw enable
```

---

## 🤖 AI Provider Setup

### OpenAI
1. Get key: https://platform.openai.com/api-keys
2. Set in `.env`: `OPENAI_API_KEY=sk-...` and `AI_PROVIDER=openai`
3. Uses `gpt-4o-mini` (cheap, fast)

### Google Gemini
1. Get key: https://aistudio.google.com/apikey
2. Set in `.env`: `GEMINI_API_KEY=AIza...` and `AI_PROVIDER=gemini`
3. Uses `gemini-1.5-flash` (free tier available)

### No API key
System falls back to rule-based analysis — still useful, just not LLM-powered.

---

## 📬 Notification Setup

### Email (Gmail)
1. Enable 2FA on Gmail
2. Create App Password: Google Account → Security → App Passwords
3. Set in `.env`:
```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=you@gmail.com
SMTP_PASSWORD=your-16-char-app-password
ALERT_EMAIL=alerts@yourdomain.com
```

### Telegram
1. Message @BotFather → `/newbot` → get token
2. Message @userinfobot → get your chat ID
3. Set in `.env`:
```env
TELEGRAM_BOT_TOKEN=123456:ABC-DEF...
TELEGRAM_CHAT_ID=987654321
```

---

## 📊 Feature Summary

| Feature | Status | Notes |
|---------|--------|-------|
| Real-time device detection | ✅ | ARP + Scapy |
| Device history & sessions | ✅ | Full connect/disconnect log |
| Unknown device alerts | ✅ | Instant notification |
| Trust / Block devices | ✅ | Logical flag (no router changes) |
| Security score (0–100) | ✅ | Calculated each scan |
| AI analysis (chat) | ✅ | OpenAI + Gemini + fallback |
| Email notifications | ✅ | SMTP |
| Telegram notifications | ✅ | Bot API |
| MAC vendor lookup | ✅ | API + local OUI map |
| PDF reports | ✅ | ReportLab |
| CSV reports | ✅ | Built-in |
| Analytics charts | ✅ | Recharts |
| JWT authentication | ✅ | Access + refresh tokens |
| Docker deployment | ✅ | SQLite dev + PostgreSQL prod |
| Rate limiting | ✅ | SlowAPI |
| Password hashing | ✅ | bcrypt |

---

## ⚠️ Legal & Ethical Notice

This tool is for **monitoring your own authorized network only**.
Do not use on networks you do not own or have explicit permission to monitor.
The system performs no hacking, cracking, or unauthorized access — only passive ARP-based device discovery.
