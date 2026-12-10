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

The first play in `deploy-cloudflare-https.yml` runs on `localhost` and uses the Cloudflare API to ensure a wildcard A record exists:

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

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a TXT record, so no inbound port 80/443 is needed from the internet. The resulting binary is copied into a minimal Alpine runtime image.

### Caddyfile — Wildcard HTTPS Routes

The second play deploys a Caddyfile to `/opt/infra/caddy/Caddyfile` on pihole. It uses a single wildcard listener with named matchers for each service:

- **`*.maynard-homelab.dev`** — top-level site block with `tls { dns cloudflare {env.CLOUDFLARE_API_TOKEN} }`
- **`@pihole`** → `pihole.maynard-homelab.dev` → `host.docker.internal:8080`
- **`@jellyfin`** → `jellyfin.maynard-homelab.dev` → `192.168.1.10:8096`
- **`@immich`** → `immich.maynard-homelab.dev` → `192.168.1.10:2283`
- **`@raphael`** → `raphael.maynard-homelab.dev` → basic auth + reverse proxy

### Legacy `.home` Routes (pihole.yml)

The main `pihole.yml` playbook also deploys a Caddyfile with plain-HTTP `.home` routes for LAN-only access:

- **`pihole.home`** → `host.docker.internal:8080`
- **`jellyfin.home`** → `family_apps_ip:8096`
- **`immich.home`** → `family_apps_ip:2283`
- **`raphael.home`** → basic auth + `host.docker.internal:8090`
- **`wiki.home`** → `192.168.1.99:8080`
- **`:80`** (catch-all) → `host.docker.internal:8080`

### Container Volumes & Networking

The Caddy container on pihole mounts:

- `/opt/infra/caddy/Caddyfile` → `/etc/caddy/Caddyfile` (read-only)
- `/opt/infra/caddy/data` → `/data` (TLS cert storage)
- `/opt/infra/caddy/config` → `/config`
- `/opt/infra/pxe` → `/srv/pxe` (read-only)

It uses `host.docker.internal:host-gateway` in `extra_hosts` to reach services on the host network.

## Deployment Flow

1. **Play 1** (`hosts: localhost`) — reads `CLOUDFLARE_API_TOKEN` from `.env.cloudflare`, queries the Cloudflare API for the zone ID, then creates/updates the `*.maynard-homelab.dev` A record pointing to `192.168.1.2`.
2. **Play 2** (`hosts: pihole`) — writes the token to `/opt/infra/.env` (mode `0600`), writes the custom Dockerfile, writes the wildcard Caddyfile, then triggers a Docker Compose rebuild via the `Recreate /opt/infra Compose stack` handler.
3. **Caddy starts** — on boot it requests a wildcard certificate via DNS-01 (Cloudflare TXT record), stores it in `/data`, and begins serving HTTPS on port 443 for all subdomains.

## Service Access Summary

| Service | HTTPS Subdomain | LAN `.home` Route |
|---------|----------------|-------------------|
| Pi-hole | `pihole.maynard-homelab.dev` | `pihole.home` |
| Jellyfin | `jellyfin.maynard-homelab.dev` | `jellyfin.home` |
| Immich | `immich.maynard-homelab.dev` | `immich.home` |
| Raphael | `raphael.maynard-homelab.dev` | `raphael.home` |
| Wiki | — | `wiki.home` |

All HTTPS traffic terminates at Caddy on pihole (`192.168.1.2`), which reverse-proxies to the appropriate backend. The wildcard certificate covers every subdomain with a single cert, renewed automatically via DNS-01.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:52 AM EST.*
