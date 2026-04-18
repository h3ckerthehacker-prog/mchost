# ⛏ MCHost — Free Minecraft Server Hosting Platform

A self-hosted platform that lets anyone create and manage free Minecraft servers from a web browser.

## Features

- **User accounts** — register/login, up to 2 servers per account
- **One-click server creation** — choose version, RAM, gamemode, difficulty
- **Live console** — real-time server logs via WebSocket, send commands from browser
- **Start/Stop control** — full server lifecycle management
- **Copy IP** — one-click address copying for players to join

## Requirements

- **Node.js** 18+
- **Java 17+** (for actually running Minecraft servers)
- A Linux/Mac VPS or server with enough RAM

## Quick Start

### 1. Install dependencies
```bash
npm install
```

### 2. Download a Minecraft server JAR
```bash
# Download the official Mojang server jar (example: 1.20.4)
wget https://piston-data.mojang.com/v1/objects/8dd1a28015f51b1803213892b50b7b4fc76e594d/server.jar -O minecraft_server.jar
```

> **Without a JAR**: The platform runs in demo mode — servers simulate startup but aren't real MC servers.

### 3. Start the platform
```bash
npm start
```

Visit `http://localhost:3000` in your browser.

## Deployment (Public Hosting)

### Recommended: DigitalOcean / Hetzner VPS

For a VPS with 8GB RAM you can comfortably host ~4 Minecraft servers.

```bash
# On your VPS (Ubuntu/Debian):
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs openjdk-17-jre-headless

git clone <your-repo> mchost
cd mchost
npm install

# Download server jar
wget https://... -O minecraft_server.jar

# Run with PM2 (keeps it alive)
npm install -g pm2
pm2 start server.js --name mchost
pm2 save && pm2 startup
```

### Ports to open in firewall
- `3000` — Web dashboard (or 80/443 with nginx reverse proxy)
- `25565–25665` — Minecraft game ports (one per server)

### Nginx reverse proxy (optional)
```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```

## Architecture

```
Browser (Dashboard)
    │
    ├─ HTTP REST API (Express)
    │   ├─ POST /api/register & /api/login
    │   ├─ GET/POST/DELETE /api/servers
    │   └─ POST /api/servers/:id/start|stop|command
    │
    ├─ WebSocket (live console logs)
    │
    └─ Server Manager
        ├─ Spawns Java child processes
        ├─ Assigns unique ports (25565–25665)
        └─ Saves worlds to ./servers/<id>/
```

## Configuration

Edit `server.js` to change:
- `PORT_START` / `PORT_END` — port range for MC servers
- RAM limits in the create server route
- Max servers per user (currently 2)

## Data Storage

- User accounts & server configs: `./data.json`
- Server worlds & files: `./servers/<server-id>/`

For production, replace the JSON file store with SQLite or PostgreSQL.

## Scaling

To host more servers or add more features:
1. Use Docker to isolate each MC server
2. Add a PostgreSQL database instead of JSON
3. Add SFTP access so users can upload plugins/mods
4. Add automated backups with cron jobs
5. Add a reverse proxy per server for custom subdomains
