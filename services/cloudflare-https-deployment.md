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

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a temporary TXT record, which Caddy automates via the API. This is the only way to get a wildcard cert on a private network where HTTP-01 challenges (which require inbound port 80 from the internet) are not possible.

### Caddyfile Routing

The Caddyfile defines a single wildcard site block with named matchers for each service:

- `pihole.maynard-homelab.dev` → `host.docker.internal:8080` (Pi-hole admin on the Docker host)
- `jellyfin.maynard-homelab.dev` → `192.168.1.10:8096` (Jellyfin media server)
- `immich.maynard-homelab.dev` → `192.168.1.10:2283` (Immich photo library)
- `raphael.maynard-homelab.dev` → `host.docker.internal:8090` (Raphael AI assistant)
- `wiki.maynard-homelab.dev` → `192.168.1.116:8080` (OtterWiki)

Each matcher uses Caddy's `@name host` syntax to route by hostname, then `reverse_proxy` to the internal service address.

### Data Flow

1. A client resolves `anything.maynard-homelab.dev` via Pi-hole DNS → gets `192.168.1.2`
2. The request hits Caddy on port 443 (TLS terminated by Caddy)
3. Caddy matches the hostname to the correct `@matcher` block
4. Caddy reverse-proxies to the internal service IP:port
5. For certificate issuance/renewal, Caddy calls the Cloudflare API to create a DNS-01 TXT record

### Deployment Mechanism

The entire setup is driven by a single Ansible playbook (`deploy-cloudflare-https.yml`) with two plays:

- **Play 1** (`hosts: localhost`): Configures the Cloudflare DNS record via API calls
- **Play 2** (`hosts: pihole`, `become: true`): Writes the `.env` token file, Dockerfile, and Caddyfile to `/opt/infra/caddy/` on the Pi-hole node, then builds and runs the custom Caddy container

The token is stored in the repo as `.env.cloudflare` and injected into the playbook at runtime. On the target host it lands at `/opt/infra/.env` with `0600` permissions (owner-only read/write).

## Service Routing Table

| Service | Hostname | Backend |
|---------|----------|---------|
| Pi-hole | `pihole.maynard-homelab.dev` | `host.docker.internal:8080` |
| Jellyfin | `jellyfin.maynard-homelab.dev` | `192.168.1.10:8096` |
| Immich | `immich.maynard-homelab.dev` | `192.168.1.10:2283` |
| Raphael | `raphael.maynard-homelab.dev` | `host.docker.internal:8090` |
| Wiki | `wiki.maynard-homelab.dev` | `192.168.1.116:8080` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| TLS | Transport Layer Security | The encryption protocol that secures all HTTPS traffic between clients and homelab services |
| DNS | Domain Name System | Resolves hostnames to IP addresses; Pi-hole doubles as the DNS resolver |
| CDN | Content Delivery Network | Cloudflare's proxy layer; disabled here (`proxied: false`) since traffic stays local |
| TTL | Time to Live | How long DNS records are cached (120s here for fast propagation) |
| IaC | Infrastructure as Code | The entire deployment is declarative Ansible — reproducible, version-controlled |
| API | Application Programming Interface | Used to programmatically manage DNS records and trigger DNS-01 challenges |
| TXT | Text Record (DNS) | The record type Cloudflare creates temporarily to prove domain ownership during DNS-01 |
| A Record | Address Record (DNS) | Maps a hostname to an IPv4 address; the wildcard A record is the foundation of this setup |
| DNS-01 | DNS Challenge (ACME) | Certificate validation method that works on private networks by proving control via DNS rather than HTTP |
| ACME | Automated Certificate Management Environment | The protocol Caddy uses to automatically obtain and renew TLS certificates |
| Caddy | — | The web server / reverse proxy that terminates TLS and routes requests to internal services |
| xcaddy | — | A tool to build custom Caddy binaries with additional plugins (here, the Cloudflare DNS plugin) |
| VM | Virtual Machine | N/A — not used on this page |
| PUT / POST | HTTP Methods | PUT updates an existing DNS record; POST creates a new one — the playbook uses both for idempotency |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:19 PM EST.*
