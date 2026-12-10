# Cloudflare HTTPS Deployment

## Overview

This deployment provides **wildcard HTTPS** for all homelab services under the `maynard-homelab.dev` domain using Cloudflare's DNS-01 challenge. It replaces plain `.home` HTTP routes with a proper TLS-secured wildcard certificate, eliminating browser warnings and enabling secure access to every internal service through a single certificate.

## What Is Installed & Configured

| Component | Host | Purpose |
|-----------|------|---------|
| Cloudflare API token | `.env.cloudflare` (repo) | Auth for cert issuance |
| Wildcard DNS record | Cloudflare API | `*.maynard-homelab.dev` → `192.168.1.2` |
| Custom Caddy image | `pihole` (`192.168.1.2`) | DNS-01 TLS challenge |
| Caddyfile | `pihole` (`192.168.1.2`) | Route definitions + TLS |
| API token copy | `/opt/infra/.env` (`0600`) | Runtime env for Caddy |

## How Each Piece Works

### Cloudflare Wildcard DNS Record

The first play runs on `localhost` and uses the Cloudflare API to ensure a wildcard A record exists:

- **Domain:** `*.maynard-homelab.dev`
- **Points to:** `192.168.1.2` (pihole — the DNS resolver and reverse proxy entry point)
- **Proxied:** `false` (direct connection, not through Cloudflare's CDN)
- **TTL:** 120 seconds

The playbook is idempotent — it looks up the zone ID, checks for an existing wildcard record, and performs a `PUT` update or `POST` create as needed.

### Custom Caddy Build

Caddy is built from source with the `caddy-dns/cloudflare` plugin using `xcaddy`:

```dockerfile
FROM caddy:2-builder-alpine AS builder
RUN xcaddy build --with github.com/caddy-dns/cloudflare
FROM caddy:2-alpine
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
```

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a TXT record, so no inbound port 80/443 is needed from the internet.

### Caddyfile Routes

The deployed Caddyfile uses a single wildcard site block with named matchers for each service:

- **`pihole.maynard-homelab.dev`** → `host.docker.internal:8080` (Pi-hole admin)
- **`jellyfin.maynard-homelab.dev`** → `192.168.1.10:8096` (Jellyfin media)
- **`immich.maynard-homelab.dev`** → `192.168.1.10:2283` (Immich photos)
- **`raphael.maynard-homelab.dev`** → Raphael AI assistant (basic auth)
- **`wiki.home`** → `192.168.1.99:8080` (legacy HTTP route retained)

TLS is configured globally in the wildcard block:

```
tls {
    dns cloudflare {env.CLOUDFLARE_API_TOKEN}
}
```

### Docker Compose Wiring

The Caddy container on pihole (`192.168.1.2`) is defined in the infra compose stack with these mounts:

- `/opt/infra/caddy/Caddyfile` → `/etc/caddy/Caddyfile` (read-only)
- `/opt/infra/caddy/data` → `/data` (TLS cert persistence)
- `/opt/infra/caddy/config` → `/config`
- `/opt/infra/pxe` → `/srv/pxe` (read-only)
- `extra_hosts: host.docker.internal:host-gateway` for host-local services

The token is injected via `/opt/infra/.env` (mode `0600`) so Caddy reads `CLOUDFLARE_API_TOKEN` at runtime without baking it into the image.

## Deployment Flow

1. **Play 1** (`hosts: localhost`) — Creates/updates the wildcard DNS A record via Cloudflare API.
2. **Play 2** (`hosts: pihole`) — Writes the `.env` token file, Dockerfile, and Caddyfile to `/opt/infra/caddy/`.
3. **Compose stack** — The `pihole.yml` playbook's "Recreate /opt/infra Compose stack" handler rebuilds the Caddy image and restarts the container, triggering automatic certificate issuance via DNS-01.

## Service Routing Summary

| Subdomain | Backend | Port |
|-----------|---------|------|
| `pihole.maynard-homelab.dev` | `host.docker.internal` | 8080 |
| `jellyfin.maynard-homelab.dev` | `192.168.1.10` | 8096 |
| `immich.maynard-homelab.dev` | `192.168.1.10` | 2283 |
| `raphael.maynard-homelab.dev` | `host.docker.internal` | 8090 |

Legacy `.home` routes (`pihole.home`, `jellyfin.home`, `immich.home`, `raphael.home`, `wiki.home`) remain active for LAN-only access without TLS.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:37 AM EST.*
