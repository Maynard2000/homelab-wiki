# Cloudflare HTTPS Deployment

## Overview

This deployment provides **wildcard HTTPS** for all homelab services under the `maynard-homelab.dev` domain using Cloudflare's DNS-01 challenge. It replaces plain `.home` HTTP routes with a proper TLS-secured wildcard certificate, eliminating browser warnings and enabling secure access to every internal service through a single certificate.

## What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| Cloudflare DNS plugin | Caddy Docker image (custom build) | DNS-01 TLS challenge |
| Wildcard DNS record | Cloudflare API (`maynard-homelab.dev`) | `*.maynard-homelab.dev` → `192.168.1.2` |
| Caddyfile | `/opt/infra/caddy/Caddyfile` on pihole | Route definitions + TLS config |
| API token | `/opt/infra/.env` on pihole (`0600`) | Cloudflare auth for cert issuance |
| Custom Dockerfile | `/opt/infra/caddy/Dockerfile` | Builds Caddy with Cloudflare module |

## How Each Piece Works

### Cloudflare Wildcard DNS Record

The first play runs on `localhost` and uses the Cloudflare API to ensure a wildcard A record exists:

- **Domain:** `*.maynard-homelab.dev`
- **Points to:** `192.168.1.2` (pihole — the DNS resolver and reverse proxy entry point)
- **Proxied:** `false` (direct connection, not through Cloudflare's CDN)
- **TTL:** 120 seconds

The playbook is idempotent — it checks for an existing record and performs a `PUT` update or `POST` create as needed.

### Custom Caddy Build

Caddy is built from source with the `caddy-dns/cloudflare` plugin using `xcaddy`:

```dockerfile
FROM caddy:2-builder-alpine AS builder
RUN xcaddy build --with github.com/caddy-dns/cloudflare
FROM caddy:2-alpine
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
```

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a TXT record, so no inbound port 80/443 is needed from the internet.

### TLS & Routing (Caddyfile)

The Caddyfile uses a single wildcard block with named matchers for each service:

```
*.maynard-homelab.dev {
    tls {
        dns cloudflare {env.CLOUDFLARE_API_TOKEN}
    }
    ...
}
```

Caddy reads the token from the environment (injected via `/opt/infra/.env`), requests a wildcard certificate from Let's Encrypt using the Cloudflare DNS-01 challenge, and auto-renews it.

## Service Routes

| Subdomain | Backend |
|-----------|---------|
| `pihole.maynard-homelab.dev` | `host.docker.internal:8080` |
| `jellyfin.maynard-homelab.dev` | `192.168.1.10:8096` |
| `immich.maynard-homelab.dev` | `192.168.1.10:2283` |
| `raphael.maynard-homelab.dev` | `host.docker.internal:8090` |

Each route uses a Caddy `@matcher` block to direct traffic by hostname to the correct internal service.

## Deployment Flow

1. **Play 1 — DNS Setup** (`hosts: localhost`):
   - Reads `CLOUDFLARE_API_TOKEN` from `.env.cloudflare`
   - Looks up the zone ID for `maynard-homelab.dev`
   - Creates/updates the `*.maynard-homelab.dev` A record → `192.168.1.2`

2. **Play 2 — Caddy Deploy** (`hosts: pihole`):
   - Writes the API token to `/opt/infra/.env` (mode `0600`)
   - Writes the custom `Dockerfile` with the Cloudflare plugin
   - Writes the updated `Caddyfile` with wildcard TLS + legacy `.home` routes
   - Triggers a Docker Compose rebuild (via the existing `pihole.yml` playbook's compose stack)

## Data Flow

```
Client → *.maynard-homelab.dev (DNS resolves to 192.168.1.2)
       → Caddy on pihole (TLS terminated with wildcard cert)
       → Matcher routes to internal service on LAN
```

The wildcard DNS record means any new subdomain automatically resolves without additional DNS configuration — you only need to add a matcher block in the Caddyfile.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:03 PM EST.*
