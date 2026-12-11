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

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a specific TXT record that Caddy requests via the Cloudflare API. This is the only way to obtain a wildcard certificate on a machine that is not publicly reachable from the internet (no inbound port 80/443 needed).

### Caddyfile — Route Definitions

The Caddyfile deployed to `/opt/infra/caddy/Caddyfile` defines a single wildcard site block with named matchers for each service:

| Service | Hostname | Backend |
|---------|----------|---------|
| Pi-hole | `pihole.maynard-homelab.dev` | `host.docker.internal:8080` |
| Jellyfin | `jellyfin.maynard-homelab.dev` | `192.168.1.10:8096` |
| Immich | `immich.maynard-homelab.dev` | `192.168.1.10:2283` |
| Raphael | `raphael.maynard-homelab.dev` | `host.docker.internal:8090` |
| Wiki | `wiki.maynard-homelab.dev` | `192.168.1.116:8080` |

Each service uses a Caddyfile `@matcher` block keyed on the `host` directive, then a `handle` block that reverse-proxies to the appropriate backend. The TLS block at the top instructs Caddy to use the Cloudflare DNS plugin for automatic certificate issuance and renewal.

## How It Is Wired Together

1. **Play 1 (localhost):** The playbook queries the Cloudflare API to look up the zone ID for `maynard-homelab.dev`, checks whether a wildcard A record already exists, and creates or updates it to point at `192.168.1.2` with a 120-second TTL.

2. **Play 2 (pihole):** The playbook SSHes into `pihole` and:
   - Writes the Cloudflare API token to `/opt/infra/.env` with restrictive permissions (`0600`).
   - Writes the custom `Dockerfile` to `/opt/infra/caddy/Dockerfile`.
   - Writes the full `Caddyfile` to `/opt/infra/caddy/Caddyfile`.
   - Builds and runs the Caddy container (via Docker Compose or `docker run`), which reads the token from the `.env` file.

3. **Certificate flow:** When Caddy starts, it contacts the Cloudflare API to create a DNS TXT record for the ACME challenge. Cloudflare propagates it, Let's Encrypt verifies it, and Caddy receives the wildcard certificate. Renewal is automatic — Caddy re-issues before expiry using the same DNS-01 flow.

4. **Traffic flow:** A client resolves `jellyfin.maynard-homelab.dev` → gets `192.168.1.2` from the wildcard DNS record → connects to Caddy on port 443 → Caddy matches the hostname and reverse-proxies to the backend service.

## Key Design Decisions

- **DNS-01 over HTTP-01:** Since the homelab is not publicly exposed, HTTP-01 challenges would fail. DNS-01 works entirely through API calls, requiring no inbound ports.
- **Wildcard certificate:** One cert covers all current and future subdomains — no per-service certificate management.
- **`proxied: false`:** Traffic goes directly to the LAN IP rather than through Cloudflare's CDN, keeping latency low and avoiding Cloudflare's proxy limitations.
- **Idempotent playbook:** Safe to re-run at any time; it checks state before creating or updating records.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| DNS | Domain Name System | Translates hostnames to IP addresses; the wildcard record is the foundation of this setup |
| TLS | Transport Layer Security | Encrypts traffic between client and server; the wildcard cert enables HTTPS everywhere |
| HTTPS | HTTP over TLS | Secure web protocol; eliminates browser warnings for all homelab services |
| ACME | Automatic Certificate Management Environment | The protocol Let's Encrypt uses to issue/renew certificates via challenges |
| DNS-01 | DNS Challenge (type 01) | Proves domain ownership by creating a TXT record; works without public inbound access |
| HTTP-01 | HTTP Challenge (type 01) | Proves ownership via a web file on port 80; not used here because the lab isn't publicly reachable |
| TTL | Time to Live | How long DNS records are cached; set to 120s here for fast propagation on changes |
| CDN | Content Delivery Network | Cloudflare's proxy layer; intentionally disabled (`proxied: false`) to keep direct LAN routing |
| API | Application Programming Interface | The Cloudflare REST API is used for DNS record management and certificate challenges |
| IaC | Infrastructure as Code | The entire deployment is an Ansible playbook — reproducible, version-controlled, no manual steps |
| A record | Address Record | A DNS record mapping a domain to an IPv4 address |
| TXT record | Text Record | A DNS record holding arbitrary text; used by ACME DNS-01 challenges for verification |
| reverse proxy | — | A server that forwards requests to backends; Caddy routes each subdomain to the correct service |
| xcaddy | Extended Caddy | A tool to build custom Caddy binaries with additional plugins (here, the Cloudflare DNS plugin) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:59 AM EST.*
