# Cloudflare HTTPS Deployment

## Overview

This deployment provides **wildcard HTTPS** for all homelab services under the `maynard-homelab.dev` domain using Cloudflare's DNS-01 challenge. It replaces plain HTTP routes with a proper TLS-secured wildcard certificate, eliminating browser warnings and enabling secure access to every internal service through a single certificate.

## What Is Installed & Configured

| Component | Location | Purpose |
|---------|----------|---------|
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

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a specific TXT record, which Caddy automates via the Cloudflare API. This is the only way to get wildcard certificates on a private network where Let's Encrypt cannot reach the server via HTTP-01.

### Caddyfile Routing

The Caddyfile defines a single wildcard site block (`*.maynard-homelab.dev`) with named matchers for each service:

| Service | Hostname | Backend Target |
|---------|----------|----------------|
| Pi-hole | `pihole.maynard-homelab.dev` | `host.docker.internal:8080` |
| Jellyfin | `jellyfin.maynard-homelab.dev` | `192.168.1.10:8096` |
| Immich | `immich.maynard-homelab.dev` | `192.168.1.10:2283` |
| Raphael | `raphael.maynard-homelab.dev` | `host.docker.internal:8090` |
| Wiki | `wiki.maynard-homelab.dev` | `192.168.1.116:8080` |

Each `@name host` matcher inspects the incoming `Host:` header and routes traffic to the correct backend via `reverse_proxy`. TLS is handled automatically — Caddy requests and renews the wildcard cert using the Cloudflare token from `/opt/infra/.env`.

## Data Flow

1. **Client** resolves `jellyfin.maynard-homelab.dev` → Cloudflare DNS returns `192.168.1.2`
2. **Caddy** on `pihole` receives the HTTPS request on port 443
3. **Caddyfile matcher** identifies the hostname and reverse-proxies to the backend
4. **TLS cert** is issued/renewed via DNS-01 challenge (Cloudflare API creates a TXT record, Let's Encrypt verifies it)

## Deployment Mechanics

The entire setup is driven by a single Ansible playbook (`deploy-cloudflare-https.yml`) with two plays:

- **Play 1** (`hosts: localhost`): Configures the Cloudflare DNS record via API calls
- **Play 2** (`hosts: pihole`, `become: true`): Writes the token, Dockerfile, and Caddyfile to `/opt/infra/caddy/`, then builds and runs the container

The token is stored at `/opt/infra/.env` with `0600` permissions (owner-read only) and referenced in the Caddyfile as `{env.CLOUDFLARE_API_TOKEN}`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| **TLS** | Transport Layer Security | Encrypts all traffic between client and homelab services |
| **DNS** | Domain Name System | Resolves hostnames to IP addresses; wildcard record covers all subdomains |
| **API** | Application Programming Interface | Used to programmatically manage DNS records and trigger cert challenges |
| **CDN** | Content Delivery Network | Cloudflare's proxy layer; disabled here (`proxied: false`) for direct LAN access |
| **TTL** | Time to Live | How long DNS records are cached (120s here for fast updates) |
| **DNS-01** | DNS Challenge Method | Proves domain ownership via TXT record — required for wildcard certs on private networks |
| **HTTP-01** | HTTP Challenge Method | Alternative cert validation that requires public reachability (not usable here) |
| **IaC** | Infrastructure as Code | The entire deployment is declarative Ansible — reproducible, version-controlled |
| **TLS cert** | TLS Certificate | The cryptographic credential that enables HTTPS; wildcard covers all subdomains |
| **reverse_proxy** | Reverse Proxy Directive | Caddy forwards requests to internal backends based on hostname matching |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:56 AM EST.*
