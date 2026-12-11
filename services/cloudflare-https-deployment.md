# Cloudflare HTTPS Deployment

## Overview

This deployment provides **wildcard HTTPS** for all homelab services under the `maynard-homelab.dev` domain using Cloudflare's DNS-01 challenge. It replaces plain `.home` HTTP routes with a proper TLS-secured wildcard certificate, eliminating browser warnings and enabling secure access to every internal service through a single certificate.

## What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| Cloudflare API token | `.env.cloudflare` (repo) | Auth for cert issuance |
| Wildcard DNS record | Cloudflare API | `*.maynard-homelab.dev` → `192.168.1.2` |
| Custom Caddy image | `pihole` (`192.168.1.2`) | DNS-01 TLS challenge |
| Caddyfile | `pihole` (`192.168.1.2`) | Route definitions + TLS |
| API token copy | `/opt/infra/.env` (`0600`) | Runtime env for Caddy |

## How Each Piece Works

### Cloudflare Wildcard DNS Record

The first play in `deploy-cloudflare-https.yml` runs on `localhost` and uses the Cloudflare API to ensure a wildcard A record exists:

- **Domain:** `*.maynard-homelab.dev`
- **Points to:** `192.168.1.2` (`pihole` — the DNS resolver and reverse proxy entry point)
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

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a temporary DNS TXT record that Let's Encrypt verifies. Because the challenge happens via DNS (not HTTP), it works for wildcard certificates and for services that aren't reachable from the public internet.

### Caddyfile Routing

The Caddyfile deployed to `/opt/infra/caddy/Caddyfile` defines wildcard HTTPS with named matchers for each service:

- `pihole.maynard-homelab.dev` → `host.docker.internal:8080`
- `jellyfin.maynard-homelab.dev` → `192.168.1.10:8096`
- `immich.maynard-homelab.dev` → `192.168.1.10:2283`
- `raphael.maynard-homelab.dev` → `host.docker.internal:8090`
- `wiki.maynard-homelab.dev` → `192.168.1.116:8080`

TLS is configured at the wildcard level using the Cloudflare DNS plugin:

```
tls {
    dns cloudflare {env.CLOUDFLARE_API_TOKEN}
}
```

The token is read from the environment variable set in `/opt/infra/.env`, which Caddy picks up at container startup.

### Container Deployment

Caddy runs as a Docker container on `pihole` (`192.168.1.2`) with these mounts:

- `/opt/infra/caddy/Caddyfile` → `/etc/caddy/Caddyfile` (read-only)
- `/opt/infra/caddy/data` → `/data` (certificate storage)
- `/opt/infra/caddy/config` → `/config` (runtime config)

The container uses `host.docker.internal` to reach services on the host network, and `extra_hosts` maps `host.docker.internal:host-gateway` so Docker resolves it correctly.

## Deployment Flow

1. **Play 1** (localhost): Ensures the wildcard DNS A record exists in Cloudflare via API.
2. **Play 2** (pihole): Writes the API token to `/opt/infra/.env`, builds the custom Caddy image from the Dockerfile, deploys the Caddyfile, and restarts the container.
3. **Result:** Caddy automatically requests a wildcard certificate from Let's Encrypt using the DNS-01 challenge, stores it in `/data`, and serves HTTPS for all `*.maynard-homelab.dev` subdomains.

## Service Routing Summary

| Service | Subdomain | Backend |
|---------|-----------|---------|
| Pi-hole | `pihole.maynard-homelab.dev` | `host.docker.internal:8080` |
| Jellyfin | `jellyfin.maynard-homelab.dev` | `192.168.1.10:8096` |
| Immich | `immich.maynard-homelab.dev` | `192.168.1.10:2283` |
| Raphael | `raphael.maynard-homelab.dev` | `host.docker.internal:8090` |
| Wiki | `wiki.maynard-homelab.dev` | `192.168.1.116:8080` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **DNS** | Domain Name System | Resolves domain names to IP addresses; the wildcard record routes all subdomains to pihole |
| **TLS** | Transport Layer Security | Encrypts traffic between browser and server; the wildcard cert secures all services |
| **HTTPS** | HTTP over TLS | Standard secure web protocol; eliminates browser warnings for internal services |
| **API** | Application Programming Interface | Cloudflare's REST API is used to manage DNS records programmatically |
| **CDN** | Content Delivery Network | Cloudflare's proxy mode (disabled here with `proxied: false`) would route traffic through their edge |
| **TTL** | Time to Live | How long DNS records are cached (120s here for fast propagation) |
| **DNS-01** | DNS-based Challenge (ACME) | Proves domain ownership via a TXT record; enables wildcard certs without public HTTP access |
| **ACME** | Automatic Certificate Management Environment | The protocol Let's Encrypt uses to issue/renew certificates automatically |
| **IaC** | Infrastructure as Code | The entire deployment is defined in Ansible playbooks — reproducible, version-controlled |
| **PUT** | HTTP update method | Used when the wildcard record already exists (idempotent update) |
| **POST** | HTTP create method | Used when the wildcard record doesn't exist yet (initial creation) |

**Why this matters:** A single wildcard certificate + DNS-01 challenge means you never have to manage individual certs per service. Adding a new service just requires a new Caddyfile matcher — no new certificates, no new DNS records, no browser warnings.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:42 PM EST.*
