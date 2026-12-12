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

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a temporary DNS TXT record, which Caddy automates via the API. This is the only way to get a wildcard cert on a private network with no public-facing port 80.

### Caddyfile Routing

The Caddyfile defines a single wildcard site block with named matchers for each service:

| Service | Hostname | Backend Target |
|---------|----------|----------------|
| Pi-hole | `pihole.maynard-homelab.dev` | `host.docker.internal:8080` |
| Jellyfin | `jellyfin.maynard-homelab.dev` | `192.168.1.10:8096` |
| Immich | `immich.maynard-homelab.dev` | `192.168.1.10:2283` |
| Raphael | `raphael.maynard-homelab.dev` | `host.docker.internal:8090` |
| Wiki | `wiki.maynard-homelab.dev` | `192.168.1.116:8080` |

Each `@matcher` block uses Caddy's named matcher syntax to route by hostname. The `reverse_proxy` directive forwards traffic to the appropriate internal IP and port. Services on the same host as Caddy use `host.docker.internal` to reach the Docker host network.

### Deployment Flow

1. **Play 1** (localhost): Ensures the wildcard DNS A record exists in Cloudflare's zone.
2. **Play 2** (pihole): Writes the API token to `/opt/infra/.env` (mode `0600`), writes the custom Dockerfile, writes the Caddyfile, then builds and runs the Caddy container.

The token is injected into the container as an environment variable and referenced in the Caddyfile via `{env.CLOUDFLARE_API_TOKEN}`.

## Data Flow Summary

```
Browser → *.maynard-homelab.dev (resolves to 192.168.1.2)
        → Caddy on pihole (TLS termination via wildcard cert)
        → reverse_proxy to internal service IP:port
```

No traffic leaves the LAN. The wildcard cert is issued and renewed entirely via DNS-01, requiring no inbound ports from the internet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|------|-----------|---------------------|
| **TLS** | Transport Layer Security | Encrypts all traffic between browser and homelab services |
| **DNS** | Domain Name System | Resolves hostnames to IPs; Cloudflare hosts the zone |
| **API** | Application Programming Interface | How Ansible talks to Cloudflare to manage DNS records |
| **CDN** | Content Delivery Network | Cloudflare's proxy layer — disabled here (`proxied: false`) for direct LAN access |
| **TTL** | Time to Live | DNS cache duration (120s here); controls how fast record changes propagate |
| **DNS-01** | DNS Challenge (RFC 8555 / ACME) | Proves domain ownership via TXT record — only method for wildcard certs on private networks |
| **ACME** | Automatic Certificate Management Environment | The protocol Caddy uses to request/renew Let's Encrypt certs |
| **IaC** | Infrastructure as Code | The entire deployment is declarative Ansible — reproducible, version-controlled |
| **PUT** | HTTP update method | Used when the DNS record already exists (idempotent update) |
| **POST** | HTTP create method | Used when the DNS record doesn't exist yet (initial creation) |

**Key concept — Why DNS-01 instead of HTTP-01?** HTTP-01 requires Let's Encrypt to reach your server on port 80 from the public internet. Since all homelab services are LAN-only with no port forwarding, DNS-01 is the only viable challenge type. Caddy automates the full cycle: request, validate, issue, and renew — all through the Cloudflare API without any inbound exposure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:17 PM EST.*
