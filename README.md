> **Project overview.** This is a public overview of this project. The full source code is kept in a private repository.

# HoneyBot 🍯🛡️

A self-hosted, multi-module deception platform (Honeypot & Honeytoken Detection System).

## System Overview
HoneyBot acts as an early warning system against attackers by presenting attractive but fake targets (login portals, mail relays, fake databases, and honeytokens). When interacted with, HoneyBot instantly alerts administrators.

## Features
- **Login Honeypot:** Catches automated scanners and brute-force attempts.
- **SMTP Honeypot:** Captures unauthorized mail relay attempts.
- **Database Honeypot:** Fake database listener logging connection payloads.
- **Canary Tokens:** Generates trackable fake API Keys and URLs.
- **Honeyfiles:** Fake configuration files (`.env`, `.sql`, `.json`) that trigger alerts when accessed.
- **Alerting Engine:** Email and Webhook (Slack/Discord) notifications with deduplication.
- **Admin Dashboard:** Real-time UI with attack visualizations, token management, and settings.

## Setup Instructions

### Prerequisites
- Docker & Docker Compose

### Running the System
1. Configure your environment variables in `backend/.env` (optional, defaults are set in docker-compose.yml).
2. Start the system:
   ```bash
   docker-compose up --build -d
   ```
3. Access the Admin Dashboard at `http://localhost`.
   - Default Username: `admin`
   - Default Password: `admin` (Change this in the Settings tab immediately).

## Module Deployment & Configuration

### Login Honeypot (Port 8080)
- Expose this port externally. Any HTTP request to this port will hit the honeypot and capture the payload.
- Try it: `curl -X POST http://localhost:8080 -d "username=admin&password=123"`

### Mail Relay Honeypot (Port 2525)
- Open SMTP relay simulator. Configure your firewall to forward port 25 to 2525 if desired.
- Try it: `telnet localhost 2525`

### Database Honeypot (Port 54320)
- Fake PostgreSQL listener.
- Try it: `psql -h localhost -p 54320 -U postgres`

## Honeytokens

Go to the **Tokens** tab in the dashboard to generate deceptive credentials.
- **Fake API Keys:** Inject these into your application code or config. Any requests containing `Bearer sk-live-xxx` or `?api_key=sk-live-xxx` sent to the Admin API will trigger a High-severity alert.
- **Canary URLs / Honeyfiles:** Add links to these URLs in your `.env`, `robots.txt`, or documentation. Accessing them triggers a Critical alert.

## Alerting
Configure your SMTP and Webhook settings in the **Settings** tab. HoneyBot supports:
- Discord / Slack Webhooks (rich embed format).
- Email notifications.
- Live WebSockets directly to the Admin Dashboard.

## Security Hardening
- **Change Default Password:** Change the admin password via the dashboard upon first login.
- **Separate Network Interfaces:** Bind honeypot ports (8080, 2525, 54320) to public-facing IP addresses, while keeping the Admin Dashboard (Port 80 and 3001) restricted to a private VPN network or management interface.
- **HTTPS & SSL:** We recommend putting an external reverse proxy (like Cloudflare or Traefik) in front of Nginx to handle SSL termination for the Admin Dashboard.
- **Firewall Rules:** Do not expose the PostgreSQL container (port 5432) to the internet.
