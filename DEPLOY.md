# SwasthFlow — Production Deployment Guide (AWS EC2)

The platform is live at **https://swasthflow.me** (also `https://www.swasthflow.me`).

The app runs on an **Amazon EC2** instance in **ap-southeast-2 (Sydney)**, and the data is stored in **Amazon RDS for PostgreSQL**. **Nginx** on that instance serves the React build, proxies the API and WebSocket traffic to Node.js, and terminates HTTPS with a **Let's Encrypt** certificate.

---

## 1. Architecture Overview

```text
                     Browser / Mobile / Kiosk TV
                                 │
                 https://swasthflow.me  (DNS A record → EC2 Elastic IP)
                                 │
┌────────────────────────────────▼──────────────────────────────────┐
│  Amazon EC2 — Ubuntu (ap-southeast-2)                              │
│                                                                    │
│  Nginx (:80 → 301 to :443, :443 TLS via Let's Encrypt / Certbot)   │
│   ├── /             → frontend/dist  (React + Vite SPA, try_files) │
│   ├── /api/         → http://127.0.0.1:8000  (Node.js Express)     │
│   ├── /socket.io/   → http://127.0.0.1:8000  (WebSocket upgrade)   │
│   └── /uploads/     → http://127.0.0.1:8000                        │
│                                                                    │
│  Node.js API + Socket.IO  (127.0.0.1:8000, PM2)                    │
│        │                          │ REST (X-AI-Internal-Secret)     │
│        │                          ▼                                │
│        │                    Python FastAPI ML (127.0.0.1:8001, PM2)│
│        │                     └── backend/models/*.pkl              │
└────────┼───────────────────────────────────────────────────────────┘
         │ Prisma (PostgreSQL, port 5432, inside the VPC)
         ▼
┌────────────────────────────────────────────┐
│  Amazon RDS for PostgreSQL (ap-southeast-2)│
│   └── Clinical, queue and billing data     │
└────────────────────────────────────────────┘
```

Only ports 22, 80 and 443 are public. Node (8000) and the ML service (8001) listen on localhost; the RDS database is reachable only from the EC2 instance.

---

## 2. AWS Resources

| Resource | Setting |
| :--- | :--- |
| **EC2 instance** | Ubuntu 24.04 LTS, region `ap-southeast-2`. `t3.small` (2 GB RAM) or larger is recommended; the frontend build and scikit-learn need memory. |
| **Elastic IP** | Attach to the instance so the public IP survives stop/start. |
| **EC2 security group** | Inbound `22` (your IP only), `80` and `443` (`0.0.0.0/0`, `::/0`). Do **not** open 8000 or 8001. |
| **EBS volume** | 20 GB+ gp3. Holds the code and trained models in `backend/models/`. |
| **Amazon RDS for PostgreSQL** | Same region and VPC as the EC2 instance, **Public access: No**. Note the endpoint, master username, password and initial database name (e.g. `hospital_db`). Enable automated backups. |
| **RDS security group** | Inbound `5432` with the **EC2 instance's security group** as the source (not `0.0.0.0/0`). |
| **DNS** | At the domain registrar: `A  swasthflow.me → <Elastic IP>` and `CNAME  www → swasthflow.me`. |

---

## 3. Server Setup (one time)

SSH in with your key pair:

```bash
ssh -i ~/.ssh/<key>.pem ubuntu@swasthflow.me
```

Install system packages:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git nginx python3 python3-venv python3-pip build-essential

# Node.js 20 LTS
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g pm2

# PostgreSQL client (psql) for running migrations against RDS
sudo apt install -y postgresql-client
```

Clone the repository:

```bash
cd ~
git clone https://github.com/harshitsingh2007/hospital-management-webside.git
cd hospital-management-webside
```

---

## 4. Environment Variables

### 4.1 Backend — `backend/.env`

Both the Node.js API (via `loadEnv.js`) and the Python ML service read **`backend/.env`**.

```env
NODE_ENV=production
PORT=8000
DATABASE_URL="postgresql://<rds-user>:<rds-password>@<rds-endpoint>.ap-southeast-2.rds.amazonaws.com:5432/hospital_db?sslmode=require"

FRONTEND_URL=https://swasthflow.me
JWT_SECRET=<random string, at least 32 characters>
JWT_EXPIRES_IN=7d
HOSPITAL_TIMEZONE=Asia/Kolkata

AI_SERVICE_URL=http://127.0.0.1:8001
AI_SERVICE_PORT=8001
AI_INTERNAL_SECRET=<random string, at least 16 characters>

ALLOW_LEGACY_EMAIL_AUTH=false

# Email OTP / notifications
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=<email>
SMTP_PASS=<app password>
SMTP_FROM="SwasthFlow <noreply@swasthflow.me>"

# SMS (optional)
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=
TWILIO_VERIFY_SERVICE_SID=
MSG91_AUTH_KEY=
MSG91_TEMPLATE_ID=
```

Generate secrets with `openssl rand -hex 32`.

> [!IMPORTANT]
> With `NODE_ENV=production` the server runs `validateProductionConfig()` on boot and exits if `JWT_SECRET` (<32 chars), `AI_INTERNAL_SECRET` (<16 chars), `DATABASE_URL` or `FRONTEND_URL` is missing. `FRONTEND_URL` is the CORS allow-list, so it must exactly match `https://swasthflow.me` (no trailing slash).

### 4.2 Frontend — `frontend/.env.production`

Committed in the repo and baked into the bundle at build time. Nginx serves the API on the same domain:

```env
VITE_API_URL=https://swasthflow.me
VITE_SOCKET_URL=https://swasthflow.me
```

---

## 5. Install, Migrate and Build

```bash
cd ~/hospital-management-webside

# Node.js backend
cd backend/node-backend
npm ci
npm run prisma:generate
node scripts/run-prisma.js db push          # sync prisma/schema.prisma to RDS

# Extra SQL migrations (run once, in order)
source <(grep '^DATABASE_URL' ../.env | sed 's/^/export /')
psql "$DATABASE_URL" -f prisma/migrations/01_billing_schema.sql
psql "$DATABASE_URL" -f prisma/migrations/02_continuous_learning_schema.sql
psql "$DATABASE_URL" -f prisma/migrations/03_hospital_requests_schema.sql
psql "$DATABASE_URL" -f prisma/migrations/create_broadcasts_table.sql

# Python ML service
cd ../python-ai
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt -r ../requirements.txt

# Frontend
cd ../../frontend
npm ci
npm run build                               # outputs frontend/dist/
```

> `npx prisma` alone does not see `backend/.env`; always use `node scripts/run-prisma.js …` (or the `npm run prisma:*` scripts).

### Initial platform super admin

Create the first platform administrator (approves hospital registration requests):

```bash
cd ~/hospital-management-webside/backend/node-backend
INITIAL_SUPERADMIN_PASSWORD='<strong-password>' node -r ./loadEnv.js -e "
const { PrismaClient } = require('@prisma/client');
const bcrypt = require('bcrypt');
const prisma = new PrismaClient();
(async () => {
  const hash = await bcrypt.hash(process.env.INITIAL_SUPERADMIN_PASSWORD, 10);
  await prisma.users.upsert({
    where: { email: 'superadmin@hospital-platform.local' },
    update: {},
    create: {
      email: 'superadmin@hospital-platform.local',
      username: 'Platform Admin',
      password_hash: hash,
      role: 'super_admin',
      status: 'active',
      must_change_password: true
    }
  });
  console.log('Platform super admin provisioned');
  await prisma.\$disconnect();
})();
"
```

---

## 6. Run the Services with PM2

```bash
cd ~/hospital-management-webside/backend/node-backend
pm2 start src/server.js --name hospital-api --node-args="-r ./loadEnv.js"

cd ../python-ai
pm2 start .venv/bin/uvicorn --name hospital-ai --interpreter none -- \
  ai_service:app --host 127.0.0.1 --port 8001

pm2 save
pm2 startup systemd      # run the command it prints so services start on reboot
```

Useful commands: `pm2 status`, `pm2 logs hospital-api`, `pm2 restart hospital-api hospital-ai`.

> The API sets `app.set("trust proxy", "loopback")`, so rate limits are keyed on the real client IP from Nginx's `X-Forwarded-For`. Keep Nginx on the same instance; if you put an AWS load balancer in front, update this setting.

> `npm start` uses `node --watch`, which is meant for development; start `src/server.js` directly under PM2 in production.

---

## 7. Nginx Reverse Proxy

Create `/etc/nginx/sites-available/swasthflow`:

```nginx
server {
    listen 80;
    server_name swasthflow.me www.swasthflow.me;

    root /home/ubuntu/hospital-management-webside/frontend/dist;
    index index.html;

    client_max_body_size 25M;   # CSV/Excel uploads for ML training

    location /api/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /socket.io/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_read_timeout 86400;
    }

    location /uploads/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
    }

    location / {
        try_files $uri $uri/ /index.html;   # SPA routes like /kiosk/:hospital/:kiosk
    }
}
```

Enable it (give Nginx read access to the build if needed):

```bash
sudo ln -s /etc/nginx/sites-available/swasthflow /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
chmod o+x /home/ubuntu /home/ubuntu/hospital-management-webside /home/ubuntu/hospital-management-webside/frontend
sudo nginx -t && sudo systemctl reload nginx
```

---

## 8. HTTPS with Let's Encrypt

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d swasthflow.me -d www.swasthflow.me --redirect
sudo certbot renew --dry-run      # auto-renewal is installed as a systemd timer
```

Certbot adds the `listen 443 ssl` block and the HTTP → HTTPS 301 redirect to the Nginx config.

---

## 9. Redeploying Updates

```bash
ssh -i ~/.ssh/<key>.pem ubuntu@swasthflow.me
cd ~/hospital-management-webside
git pull

# Backend changes
cd backend/node-backend && npm ci && npm run prisma:generate && cd ../..
pm2 restart hospital-api

# ML service changes
backend/python-ai/.venv/bin/pip install -r backend/python-ai/requirements.txt
pm2 restart hospital-ai

# Frontend changes
cd frontend && npm ci && npm run build
```

Nginx serves the new `frontend/dist` immediately; no reload is needed.

---

## 10. Post-Deployment Checklist

1. [ ] `https://swasthflow.me` loads and `http://swasthflow.me` redirects to HTTPS.
2. [ ] API is reachable: `curl https://swasthflow.me/api/v1/...` returns JSON (unknown routes return `{"status":"error","detail":"Route ... not found"}`).
3. [ ] On the server, `curl http://127.0.0.1:8000/health` shows `"database":"connected"` and `curl http://127.0.0.1:8001/health` shows `"status":"ok"`.
4. [ ] Browser network tab shows a `wss://swasthflow.me/socket.io/` connection on the live queue page.
5. [ ] Sign in as the platform super admin and approve a pending hospital registration.
6. [ ] First employee login forces a password change (`must_change_password: true`).
7. [ ] Training a model in the ML studio writes `.pkl` files under `backend/models/<tenant>/`.
8. [ ] `pm2 status` shows `hospital-api` and `hospital-ai` online; `sudo certbot renew --dry-run` succeeds.

---

## 11. Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| `502 Bad Gateway` on `/api` | `pm2 logs hospital-api`; usually a missing env var (see §4.1) or Node can't reach RDS. |
| `P1001: Can't reach database server` | RDS security group must allow 5432 from the EC2 security group; check the endpoint in `DATABASE_URL` and that the RDS instance is `Available`. |
| CORS errors in the browser | `FRONTEND_URL` in `backend/.env` must be exactly `https://swasthflow.me`; restart `hospital-api`. |
| Live queue does not update | Check the `/socket.io/` block has the `Upgrade`/`Connection` headers. |
| Wait-time predictions fall back to heuristics | `pm2 logs hospital-ai`; `AI_INTERNAL_SECRET` must match in Node and Python (same `backend/.env`). |
| `npm run build` killed on the instance | Out of memory; add swap (`sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile`) or use a larger instance. |
| OTP emails not sent | Without SMTP credentials the codes are printed to `pm2 logs hospital-api`. |
