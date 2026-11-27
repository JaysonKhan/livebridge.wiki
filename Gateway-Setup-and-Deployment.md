**Run the LiveBridge gateway on your own computer, on a Linux server behind nginx and HTTPS, or in Docker.** The gateway
is a single Node.js process with no database and no disk writes — it holds your provider keys and streams audio between
the app and the AI services.

The project also runs a hosted gateway at `https://bridge.jaysonkhan.com` that the app uses for account and own-keys
connections. You only need your own gateway to keep everything on your own keys and machine, or to fork the project.

---

## Choose where to run it

| Where | Best for | Latency |
|---|---|---|
| **Your own computer** | Trying LiveBridge, personal use, development | Good — 1.03 s median in the hosted-vs-local test |
| **A server near the providers** | Daily use and the lowest latency | Best — **0.81 s** median; every provider hop starts a few ms from the providers |
| **Docker** | Reproducible local runs | Same as the host it runs on |

Because the gateway sits between your computer and the providers, its location matters. Run `npm run bench` from both
places before deciding — measure, don't guess. `ELEVENLABS_BASE_URL` can point at a regional ElevenLabs host.

---

## Who can connect

A gateway starts a session in one of three modes ([protocol details](Realtime-Protocol#session-modes)):

| Mode | Switched on by | For |
|---|---|---|
| **Token** | `GATEWAY_ACCESS_TOKEN` (any non-empty value of 32+ characters) | A self-hosted gateway: the app connects with this token. **This is the only mode a self-hoster needs** |
| **Own keys** | `MAX_KEYS_SESSIONS` above 0 | Letting others use your gateway with their own ElevenLabs and Gemini keys. Off by default, so a stranger cannot hold your only slot |
| **Account** | `SITE_SOCKET_PATH` and `LIVEBRIDGE_GATEWAY_SECRET` | The hosted service: the gateway asks the LiveBridge site to authorise the token and reports usage. Needs the site; not usable on its own |

Concurrent sessions are capped by `MAX_SESSIONS` across all modes. A voiced session holds two realtime speech-to-text
and two speech-synthesis connections, and your ElevenLabs plan limits each kind separately, so size `MAX_SESSIONS` by
the tighter of the two limits divided by two, minus one for reconnects. All settings: [Configuration Reference](Configuration-Reference).

---

## Run it locally

```bash
git clone https://github.com/JaysonKhan/livebridge.git && cd livebridge
npm install
cp .env.example .env           # fill in the keys and GATEWAY_ACCESS_TOKEN (openssl rand -base64 36)
npm run probe                  # verifies every provider call
npm run gateway                # http://127.0.0.1:8201
```

- Requires **Node.js 22.18 or newer** — the gateway runs its TypeScript sources directly (type stripping), no build step.
- To test without keys: `PROVIDER_MODE=fake`.
- To reach it from another computer on your network (e.g. the Windows app talking to a gateway on your Mac):
  `HOST=0.0.0.0 npm run gateway`, then use `http://<address>:8201` in the app.

---

## Deploy to a Linux server

The steps assume a conventional server: systemd services under `/var/www/<name>`, an nginx reverse proxy and Let's
Encrypt certificates.

### What runs where

- One Node.js process listening on `127.0.0.1:8201` (change with `PORT`). Sessions live in memory.
- nginx terminates TLS and proxies `/v1/*` (including the WebSocket upgrade) and `/healthz`.
- Provider keys live only in `/var/www/livebridge/.env` on the server.

### Decide first

1. **Hostname** — a dedicated subdomain (e.g. `bridge.example.com`) with its own DNS record and certificate.
2. **Node.js** — Node ≥ 22.18 (`node -v`). On Ubuntu, the NodeSource repository provides Node 24 LTS at
   `/usr/bin/node`, the path the systemd unit expects. It sits outside automatic security updates, so update it by hand.
3. **Region** — benchmark first (see above).
4. **Keys** — dedicated, limited keys (speech-only for ElevenLabs, with a monthly cap), not keys shared with another
   production service.

### First-time setup

```bash
# 1. Directory, code and environment file
ssh <server> "sudo mkdir -p /var/www/livebridge && sudo chown deploy:deploy /var/www/livebridge && git clone https://github.com/JaysonKhan/livebridge.git /var/www/livebridge"
scp .env <server>:/var/www/livebridge/.env && ssh <server> "chmod 600 /var/www/livebridge/.env"
ssh <server> "cd /var/www/livebridge && npm ci --omit=dev"

# 2. systemd service
ssh <server> "sudo cp /var/www/livebridge/infra/livebridge-gateway.service /etc/systemd/system/ && sudo systemctl daemon-reload && sudo systemctl enable --now livebridge-gateway"
ssh <server> "curl -s http://127.0.0.1:8201/healthz"      # {"ok":true}

# 3. TLS + nginx (after DNS resolves)
ssh <server> "sudo certbot certonly --nginx -d bridge.example.com"
#    copy infra/nginx-livebridge.conf.sample to /etc/nginx/sites-enabled/livebridge.conf with your hostname
ssh <server> "sudo nginx -t && sudo systemctl reload nginx"
curl -s https://bridge.example.com/healthz
```

In the app, press **I have my own API keys** on the start screen, open **Own gateway**, and enter your gateway address
(`https://bridge.example.com`) and `GATEWAY_ACCESS_TOKEN`.

### What the sample nginx vhost does

- HTTPS with HTTP/2, HTTP redirected to HTTPS.
- Proxies `/healthz` and `/v1/` (with WebSocket upgrade), returns `404` for everything else.
- Overwrites `X-Forwarded-For` with the caller's address, so the gateway's per-address rate limit cannot be shared or
  spoofed (the gateway trusts that header only from loopback).
- Long timeouts (3600 s) and `proxy_buffering off` for long, low-latency calls.
- `limit_conn` 4 per address, a 16 KB body limit, and its own access and error logs.

### Every later deploy

```bash
export LIVEBRIDGE_SSH_HOST=<server>
./deploy.sh            # typecheck + tests, push, server reset to origin/main, npm ci, restart, health check
./deploy.sh --status   # service state + /healthz
./deploy.sh --logs     # last 80 log lines
```

`deploy.sh` never edits files on the server by hand — the server always matches `origin/main`.

### Rollback

```bash
./deploy.sh --rollback                                              # previous commit, restart
ssh <server> "sudo systemctl disable --now livebridge-gateway"      # switch the service off
ssh <server> "sudo rm /etc/nginx/sites-enabled/livebridge.conf && sudo nginx -t && sudo systemctl reload nginx"
```

Stopping the service only affects LiveBridge: an active call loses translation and the virtual microphone goes silent.

---

## Docker

```bash
docker compose -f infra/compose.yaml up --build      # reads ../.env, publishes 127.0.0.1:8201
```

The container runs read-only with all capabilities dropped and `no-new-privileges`. Put a TLS reverse proxy in front
for remote use. *Note: the Docker files are provided but have not been built by the project yet.*

---

## Operating notes

- `GET /healthz` needs no credentials and returns only `{"ok":true}`.
- **Logs** (`journalctl -u livebridge-gateway`) contain event names, ids, counts and provider error codes — never
  transcripts, audio or tokens. This is enforced by the logger's types and covered by tests.
- **Session bounds:** `MAX_SESSIONS=1`, `MAX_SESSION_MINUTES=120` and `IDLE_TIMEOUT_MINUTES=10` by default; a second
  client gets `429 session_limit`, and a session with no speech for 10 minutes ends with `idle_timeout`.
- **Rate limit:** 20 requests a minute per address, `POST /v1/sessions` and `GET /v1/voices` together.
- **Startup log:** the `gateway.listening` line says whether accounts are on (`accounts: true`).
- **Voices:** `GET /v1/voices` is cached for 10 minutes and a stale list is served if the provider fails later.
  `502 voices_unavailable` usually means the key lacks the *voices read* permission; sessions still run on the
  configured voices.
- **Restarts** drop the call's connection for a few seconds; the app reconnects automatically (up to five attempts).
  Speech during the gap must be repeated.
- **Check before going live:** the gateway answers `429` and `401` in normal operation. If your server runs fail2ban (or
  similar) on a shared access log, make sure those responses cannot ban your own address — the sample vhost uses its
  own logs for that reason.

**Related:** [Configuration Reference](Configuration-Reference) · [Privacy and Security](Privacy-and-Security) · [Troubleshooting](Troubleshooting)
