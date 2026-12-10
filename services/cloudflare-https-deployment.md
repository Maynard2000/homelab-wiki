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

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a temporary TXT record, allowing Caddy to obtain a wildcard certificate without exposing port 80/443 to the internet.

### Caddyfile Routing

The deployed Caddyfile uses named matchers to route each subdomain to its backing service:

| Subdomain | Backend |
|-----------|---------|
| `pihole.maynard-homelab.dev` | `host.docker.internal:8080` |
| `jellyfin.maynard-homelab.dev` | `192.168.1.10:8096` |
| `immich.maynard-homelab.dev` | `192.168.1.10:2283` |
| `raphael.maynard-homelab.dev` | `host.docker.internal:8090` |

All routes share a single `tls` block that references `{env.CLOUDFLARE_API_TOKEN}` for automated certificate renewal.

### Legacy `.home` Routes (pihole.yml)

The base `pihole.yml` playbook also deploys a Caddyfile with plain HTTP `.home` routes for local-only access:

- `pihole.home` → `host.docker.internal:8080`
- `jellyfin.home` → `family_apps_ip:8096`
- `immich.home` → `family_apps_ip:2283`
- `raphael.home` → `host.docker.internal:8090` (with basic auth)
- `wiki.home` → `192.168.1.99:8080`

These coexist with the HTTPS wildcard routes — the Cloudflare deployment overwrites the Caddyfile to include both sets.

## Deployment & Wiring

### Playbook Execution Flow

1. **Play 1** (`hosts: localhost`) — Configures the wildcard DNS record via Cloudflare's REST API (`/client/v4/zones/{zone_id}/dns_records`).
2. **Play 2** (`hosts: pihole`) — Writes the API token to `/opt/infra/.env` (mode `0600`), deploys the custom Dockerfile, and writes the updated Caddyfile.

### Container Volumes (from pihole.yml)

The Caddy container mounts:

- `/opt/infra/caddy/Caddyfile` → `/etc/caddy/Caddyfile` (read-only)
- `/opt/infra/caddy/data` → `/data`
- `/opt/infra/caddy/config` → `/config`
- `/opt/infra/pxe` → `/srv/pxe` (read-only)

It uses `extra_hosts: host.docker.internal:host-gateway` to reach services on the host network.

### Token Flow

```
.env.cloudflare (repo)
  → Ansible lookup at runtime
    → /opt/infra/.env on pihole (0600)
      → Caddy reads {env.CLOUDFLARE_API_TOKEN}
        → Cloudflare DNS-01 challenge for cert issuance/renewal
```

### Network Path

```
Client → *.maynard-homelab.dev (resolves to 192.168.1.2)
  → Caddy on pihole (TLS termination)
    → reverse_proxy to internal services
```

Since `proxied: false`, traffic goes directly to the LAN IP — Cloudflare is only involved in certificate issuance, not as a reverse proxy in the data path.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:51 PM EST.*
