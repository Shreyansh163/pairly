# Deployment

Pairly is deployed on a single **AWS EC2** instance running Ubuntu, with **Nginx** serving the built React app and reverse-proxying both REST and WebSocket traffic to a **Node + Express + Socket.IO** server managed by **PM2**. The database is hosted on **MongoDB Atlas**.

**Live:** http://65.0.104.105/login

---

## Architecture

```
                ┌────────────────────────────────────────────────┐
                │         AWS EC2 (Ubuntu, t2.micro)              │
                │                                                 │
   Browser ───► │  Nginx :80                                      │
                │   ├── /              → React build (static)     │
                │   ├── /api/*         → localhost:7777 (HTTP)    │
                │   └── /socket.io/*   → localhost:7777 (WS)      │
                │                                                 │
                │  Node + Express + Socket.IO :7777   (PM2)       │
                └─────────────────┬───────────────────────────────┘
                                  │  mongodb+srv://
                                  ▼
                          MongoDB Atlas
```

---

## EC2 setup

| Setting          | Value |
|------------------|-------|
| Region           | `<FILL IN — e.g. ap-south-1>` |
| Instance type    | `<FILL IN — e.g. t2.micro>` |
| OS               | Ubuntu 22.04 LTS |
| Public IP        | 65.0.104.105 |

### Security group (inbound rules)
| Type   | Port | Source     | Purpose |
|--------|------|------------|---------|
| SSH    | 22   | My IP      | Admin access |
| HTTP   | 80   | 0.0.0.0/0  | Public traffic |
| HTTPS  | 443  | 0.0.0.0/0  | (when SSL is added) |

> Port 7777 (Node) is **not** open to the internet — only Nginx talks to it via `localhost`.

---

## One-time server provisioning

```bash
# SSH in
ssh -i pairly.pem ubuntu@65.0.104.105

# System packages
sudo apt update && sudo apt upgrade -y
sudo apt install -y nginx git

# Node.js 20 via NodeSource
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# PM2 globally
sudo npm install -g pm2
```

---

## Application deploy

The frontend and backend live in two separate GitHub repos. Clone each into its own folder under `/home/ubuntu`.

```bash
cd /home/ubuntu

# Backend
git clone <pairly-backend-repo-url> pairly-backend
cd pairly-backend
npm install
# Create .env with DB_CONNECTION_STRING (Atlas), JWT_SECRET, PORT=7777
pm2 start src/app.js --name pairly-api
pm2 save
pm2 startup            # then run the command it prints

# Frontend (build static assets)
cd /home/ubuntu
git clone <pairly-web-repo-url> pairly-web
cd pairly-web
npm install
npm run build          # output goes to dist/
```

---

## Nginx configuration

`/etc/nginx/sites-available/pairly`:

```nginx
server {
    listen 80;
    server_name 65.0.104.105;

    # Serve React build
    root /home/ubuntu/pairly-web/dist;
    index index.html;

    # SPA routing — fall back to index.html
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Proxy REST API to Node
    location /api/ {
        proxy_pass         http://localhost:7777/;
        proxy_http_version 1.1;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }

    # Proxy Socket.IO (HTTP + WebSocket upgrade)
    location /socket.io/ {
        proxy_pass         http://localhost:7777/socket.io/;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade           $http_upgrade;
        proxy_set_header   Connection        "upgrade";
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_read_timeout 60s;
    }
}
```

Enable and reload:

```bash
sudo ln -s /etc/nginx/sites-available/pairly /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

> The `Upgrade` / `Connection: upgrade` headers in the `/socket.io/` block are **required** — without them, the WebSocket handshake fails and Socket.IO silently falls back to long-polling.

---

## MongoDB Atlas

- Free-tier M0 cluster.
- Database user with read/write on the `pairly` DB.
- **Network access:** EC2 instance's public IP added to the Atlas IP allowlist.
- Connection string stored in `pairly-backend/.env` as `DB_CONNECTION_STRING`.

---

## PM2 cheatsheet

```bash
pm2 list                  # running processes
pm2 logs pairly-api       # tail logs
pm2 restart pairly-api    # after pulling new code
pm2 monit                 # live dashboard
```

---

## Redeploy workflow

```bash
ssh ubuntu@65.0.104.105

# Backend
cd ~/pairly-backend
git pull
npm install
pm2 restart pairly-api

# Frontend
cd ~/pairly-web
git pull
npm install
npm run build
# Nginx serves the new dist/ immediately — no reload needed
```

---

## Pending hardening

- [ ] HTTPS via Certbot + Let's Encrypt (requires a domain)
- [ ] Custom domain via Route 53
- [ ] CloudWatch logs / alerting
- [ ] GitHub Actions CI to build + deploy on push to `main`
- [ ] Restrict Atlas IP allowlist further (currently EC2 IP only — good)
