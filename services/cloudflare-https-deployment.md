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

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a temporary DNS TXT record, which Caddy automates via the API. This is the only way to obtain a wildcard certificate on a private network where HTTP-01 challenges would fail.

### Caddyfile Routing

The Caddyfile defines a single wildcard site block with named matchers for each service:

| Service | Hostname | Backend |
|---------|----------|---------|
| Pi-hole | `pihole.maynard-homelab.dev` | `host.docker.internal:8080` |
| Jellyfin | `jellyfin.maynard-homelab.dev` | `192.168.1.10:8096` |
| Immich | `immich.maynard-homelab.dev` | `192.168.1.10:2283` |
| Raphael | `raphael.maynard-homelab.dev` | `host.docker.internal:8090` |
| Wiki | `wiki.maynard-homelab.dev` | `192.168.1.116:8080` |

Each `@matcher` block uses Caddy's `handle` directive to route traffic by hostname. The `tls` block references `{env.CLOUDFLARE_API_TOKEN}` from the `.env` file written at deploy time.

### Data Flow

1. A client resolves `jellyfin.maynard-homelab.dev` → Cloudflare DNS returns `192.168.1.2`
2. Traffic hits Caddy on `pihole` (port 443)
3. Caddy matches the `@jellyfin` host matcher
4. Caddy reverse-proxies to `192.168.1.10:8096`
5. TLS is terminated at Caddy using the wildcard cert

### Deployment Mechanics

The playbook `deploy-cloudflare-https.yml` has two plays:

- **Play 1** (`hosts: localhost`): Configures the Cloudflare DNS record via API calls (zone lookup → record check → create/update)
- **Play 2** (`hosts: pihole`, `become: true`): Writes the `.env` token file, Dockerfile, and Caddyfile to `/opt/infra/caddy/`, then builds and runs the container

The token file is written with mode `0600` (owner-read-only) to protect the API credential. The Dockerfile uses a multi-stage build to keep the final image small — only the compiled binary is copied into the runtime Alpine image.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|------|---------|---------------------|
| **TLS** | Transport Layer Security | Encrypts all traffic between client and Caddy; the wildcard cert covers every subdomain with one certificate |
| **DNS** | Domain Name System | Resolves `*.maynard-homelab.dev` to `192.168.1.2` so all services share one entry point |
| **API** | Application Programming Interface | Cloudflare's REST API is used to create DNS records and manage certificates programmatically |
| **CDN** | Content Delivery Network | Cloudflare's proxy/CDN is intentionally disabled (`proxied: false`) to keep traffic local |
| **TTL** | Time to Live | Set to 120 seconds so DNS changes propagate quickly if the IP ever changes |
| **DNS-01** | DNS Challenge (ACME) | Proves domain ownership via a TXT record — the only method that works for wildcard certs on private networks |
| **ACME** | Automated Certificate Management Environment | The protocol Caddy uses to request/renew certificates from Let's Encrypt via Cloudflare |
| **IaC** | Infrastructure as Code | The entire deployment is an Ansible playbook — reproducible, version-controlled, no manual steps |
| **TLS termination** | SSL offloading at the proxy | Caddy handles encryption/decryption so backend services only need plain HTTP |
| **Reverse proxy** | Forwarding server | Caddy receives HTTPS requests and forwards them to the correct internal service by hostname |
| **Idempotent** | Safe to re-run | Running the playbook multiple times won't create duplicate records or break state |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:46 AM EST.*
