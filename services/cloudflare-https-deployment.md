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

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a specific TXT record, which Caddy automates via the API. Because the challenge happens at the DNS layer (not HTTP), it works for wildcard certificates without exposing any internal service to the internet.

### Caddyfile Routing

The Caddyfile defines a single wildcard site block (`*.maynard-homelab.dev`) with named matchers for each service:

| Service | Hostname | Upstream |
|---------|----------|----------|
| Pi-hole | `pihole.maynard-homelab.dev` | `host.docker.internal:8080` |
| Jellyfin | `jellyfin.maynard-homelab.dev` | `192.168.1.10:8096` |
| Immich | `immich.maynard-homelab.dev` | `192.168.1.10:2283` |
| Raphael | `raphael.maynard-homelab.dev` | `host.docker.internal:8090` |
| Wiki | `wiki.maynard-homelab.dev` | `192.168.1.116:8080` |

Each `@matcher` block uses Caddy's `host` matcher to route by subdomain, then `reverse_proxy` forwards traffic to the correct internal IP and port. The `host.docker.internal` references indicate services running in Docker containers on the same host as Caddy.

### Token Management

The Cloudflare API token is stored in two places:

1. **`.env.cloudflare`** in the repo — source of truth, used by the Ansible playbook at deploy time
2. **`/opt/infra/.env`** on `pihole` — runtime copy with `0600` permissions, read by Caddy via `{env.CLOUDFLARE_API_TOKEN}`

This separation keeps the token out of Caddy's config file while making it available as an environment variable at runtime.

## Deployment Flow

The Ansible playbook `deploy-cloudflare-https.yml` executes in two plays:

1. **Play 1 (localhost):** Ensures the wildcard DNS A record exists in Cloudflare's zone. Idempotent — checks before creating.
2. **Play 2 (pihole):** Writes the token file, Dockerfile, and Caddyfile to `/opt/infra/caddy/`, then builds and starts the custom Caddy container.

After deployment, Caddy automatically requests a wildcard certificate from Let's Encrypt using the DNS-01 challenge via Cloudflare's API. The certificate covers all subdomains under `maynard-homelab.dev` and renews automatically before expiry.

## Data Flow Summary

```
Client → *.maynard-homelab.dev (DNS resolves to 192.168.1.2)
       → Caddy on pihole (TLS termination)
       → reverse_proxy to internal service
```

No traffic leaves the local network. The wildcard DNS record is `proxied: false`, meaning Cloudflare only handles DNS resolution — it does not intercept or proxy traffic through its CDN.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TLS | Transport Layer Security | Encrypts all traffic between client and homelab services; the wildcard cert covers every subdomain |
| DNS | Domain Name System | Resolves `*.maynard-homelab.dev` to `192.168.1.2` so all subdomain requests reach Caddy |
| TTL | Time to Live | Set to 120s on the DNS record — short TTL means fast propagation if the IP ever changes |
| CDN | Content Delivery Network | Cloudflare's proxy layer; explicitly disabled (`proxied: false`) to keep traffic local |
| API | Application Programming Interface | Used to programmatically manage DNS records and issue certificates |
| IaC | Infrastructure as Code | The entire deployment is an Ansible playbook — reproducible, version-controlled, idempotent |
| DNS-01 | DNS Challenge (ACME) | Certificate validation method that creates a TXT record instead of serving over HTTP — enables wildcard certs without exposing internal services |
| ACME | Automated Certificate Management Environment | The protocol Let's Encrypt uses to issue/renew certificates; Caddy handles this automatically |
| TXT | Text Record (DNS) | The record type used during DNS-01 challenge validation |
| A Record | Address Record (DNS) | Maps a domain name to an IPv4 address; the wildcard A record is the foundation of this setup |
| CDN Proxy | Cloudflare Proxy Mode | When enabled, Cloudflare sits in front of your server; here it's disabled for direct LAN access |
| `xcaddy` | Extended Caddy Build Tool | Compiles Caddy with custom plugins (here, the Cloudflare DNS provider) from source |
| `reverse_proxy` | Reverse Proxy Directive | Caddy instruction that forwards incoming requests to an internal upstream service |
| `host.docker.internal` | Docker Host Gateway | Special DNS name inside containers that resolves to the Docker host's IP — used for co-located services |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:43 AM EST.*
