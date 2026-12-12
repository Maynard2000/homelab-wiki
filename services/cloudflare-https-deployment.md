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

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a temporary TXT record via the API, which Caddy then verifies. This is the only way to obtain a wildcard certificate on a private network where HTTP-01 challenges would fail (no public reachability).

### Caddyfile Routing

The Caddyfile defines a single wildcard site block with named matchers for each service:

| Service | Hostname | Backend |
|---------|----------|---------|
| Pi-hole | `pihole.maynard-homelab.dev` | `host.docker.internal:8080` |
| Jellyfin | `jellyfin.maynard-homelab.dev` | `192.168.1.10:8096` |
| Immich | `immich.maynard-homelab.dev` | `192.168.1.10:2283` |
| Raphael | `raphael.maynard-homelab.dev` | `host.docker.internal:8090` |
| Wiki | `wiki.maynard-homelab.dev` | `192.168.1.116:8080` |

Each `@matcher` block uses Caddy's `host` matcher to route by subdomain, then `reverse_proxy` forwards traffic to the internal service. Services on the same host as Caddy use `host.docker.internal` to reach the Docker host network.

### Data Flow

1. A client requests `jellyfin.maynard-homelab.dev`
2. DNS resolves via Pi-hole → wildcard A record → `192.168.1.2`
3. Caddy on `pihole` receives the TLS connection (wildcard cert already issued)
4. Caddy matches the `@jellyfin` host matcher and reverse-proxies to `192.168.1.10:8096`
5. Response flows back through Caddy to the client — fully encrypted end-to-end

### Deployment Mechanics

The entire setup is driven by a single Ansible playbook (`deploy-cloudflare-https.yml`) with two plays:

- **Play 1** (`hosts: localhost`): Configures the Cloudflare DNS record via API calls
- **Play 2** (`hosts: pihole`, `become: true`): Writes the `.env` token file, Dockerfile, and Caddyfile to `/opt/infra/caddy/`, then builds and runs the Caddy container

The token is stored at `/opt/infra/.env` with `0600` permissions (owner-only read/write) and referenced in the Caddyfile via `{env.CLOUDFLARE_API_TOKEN}`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| TLS | Transport Layer Security | Encrypts all traffic between client and homelab services |
| DNS | Domain Name System | Resolves hostnames to IP addresses; Pi-hole serves as the resolver |
| CDN | Content Delivery Network | Cloudflare's proxy layer; disabled here (`proxied: false`) for direct LAN access |
| TTL | Time to Live | How long DNS records are cached (120s here for fast updates) |
| API | Application Programming Interface | Cloudflare's REST API manages DNS records and cert challenges |
| IaC | Infrastructure as Code | The entire deployment is declarative Ansible — reproducible, version-controlled |
| DNS-01 | DNS Challenge (ACME) | Proves domain ownership via TXT record; required for wildcard certs on private networks |
| ACME | Automated Certificate Management Environment | The protocol Caddy uses to request/renew certificates automatically |
| TXT | Text Record (DNS) | Temporary record type used during DNS-01 challenge validation |
| A Record | Address Record (DNS) | Maps a hostname to an IPv4 address |
| HTTP-01 | HTTP Challenge (ACME) | Alternative cert validation that requires public reachability — not used here |
| `xcaddy` | Extended Caddy Builder | Tool to compile Caddy with custom plugins (the Cloudflare DNS module) |
| `reverse_proxy` | Reverse Proxy Directive | Caddy forwards incoming requests to internal backend services |
| `host.docker.internal` | Docker Host Gateway | Special DNS name allowing containers to reach services on the Docker host |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:11 PM EST.*
