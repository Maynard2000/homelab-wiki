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

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a temporary DNS TXT record, which Caddy automates via the API. This is the only way to obtain a wildcard certificate on a private network where HTTP-01 challenges would fail (no public reachability).

### Caddyfile Routing

The Caddyfile defines a single wildcard site block with named matchers for each service:

- `pihole.maynard-homelab.dev` → `host.docker.internal:8080` (Pi-hole admin on the Docker host)
- `jellyfin.maynard-homelab.dev` → `192.168.1.10:8096` (Jellyfin media server)
- `immich.maynard-homelab.dev` → `192.168.1.10:2283` (Immich photo library)
- `raphael.maynard-homelab.dev` → `host.docker.internal:8090` (Raphael AI assistant)
- `wiki.maynard-homelab.dev` → `192.168.1.116:8080` (OtterWiki)

Each matcher uses Caddy's `@name` syntax with a `host` condition, then `handle` routes traffic via `reverse_proxy` to the backend.

### Data Flow

1. A client requests `jellyfin.maynard-homelab.dev`
2. DNS resolves via Pi-hole → wildcard A record → `192.168.1.2`
3. Caddy on `pihole` receives the TLS connection (wildcard cert already issued)
4. Caddy matches the `@jellyfin` host rule and reverse-proxies to `192.168.1.10:8096`

### Deployment Mechanism

The entire setup is driven by a single Ansible playbook (`deploy-cloudflare-https.yml`) with two plays:

1. **Play 1** (`hosts: localhost`) — ensures the Cloudflare DNS record exists via API calls
2. **Play 2** (`hosts: pihole`) — writes the `.env` token file, Dockerfile, and Caddyfile to `/opt/infra/caddy/`, then builds and runs the container

The token is stored at `/opt/infra/.env` with `0600` permissions (owner-read-only) and referenced by Caddy via `{env.CLOUDFLARE_API_TOKEN}`.

## Service Routing Table

| Service | Hostname | Backend |
|---------|----------|---------|
| Pi-hole | `pihole.maynard-homelab.dev` | `host.docker.internal:8080` |
| Jellyfin | `jellyfin.maynard-homelab.dev` | `192.168.1.10:8096` |
| Immich | `immich.maynard-homelab.dev` | `192.168.1.10:2283` |
| Raphael | `raphael.maynard-homelab.dev` | `host.docker.internal:8090` |
| OtterWiki | `wiki.maynard-homelab.dev` | `192.168.1.116:8080` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| **TLS** | Transport Layer Security | Encrypts all traffic between client and homelab services; the wildcard cert covers every subdomain |
| **DNS** | Domain Name System | Resolves hostnames to IPs; the wildcard A record maps all `*.maynard-homelab.dev` to Pi-hole |
| **API** | Application Programming Interface | Used to programmatically create DNS records and manage certificates via Cloudflare |
| **CDN** | Content Delivery Network | Cloudflare's proxy layer; intentionally disabled (`proxied: false`) to keep traffic local |
| **TTL** | Time to Live | DNS cache duration (120s here); short TTL means fast propagation if the IP changes |
| **DNS-01** | DNS Challenge (RFC 8555 / ACME) | Proves domain ownership via a TXT record; the only method that works for wildcard certs on private networks |
| **ACME** | Automated Certificate Management Environment | The protocol Caddy uses to request/renew Let's Encrypt certificates automatically |
| **IaC** | Infrastructure as Code | The entire deployment is declarative Ansible — reproducible, version-controlled, no manual steps |
| **xcaddy** | Extended Caddy Build Tool | Compiles Caddy with custom plugins (here, the Cloudflare DNS provider) from source |
| **reverse_proxy** | Reverse Proxy Directive | Caddy forwards incoming HTTPS requests to the correct internal backend service |
| **idempotent** | (Playbook property) | Running the playbook multiple times produces the same result without duplicates or errors |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:33 PM EST.*
