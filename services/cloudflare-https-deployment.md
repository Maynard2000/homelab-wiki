# Cloudflare HTTPS Deployment

## Overview

This deployment provides **wildcard HTTPS** for all homelab services under the `maynard-homelab.dev` domain using Cloudflare's DNS-01 challenge. It replaces plain HTTP routes with a proper TLS-secured wildcard certificate, eliminating browser warnings and enabling secure access to every internal service through a single certificate.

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

This plugin enables **DNS-01 challenges** — Cloudflare proves domain ownership by creating a specific TXT record that Let's Encrypt checks before issuing the wildcard certificate. This method works even when port 80 is unreachable from the internet, which is critical for a homelab behind NAT.

### Caddyfile Routing

The Caddyfile defines a single wildcard site block (`*.maynard-homelab.dev`) with named matchers that route traffic to each service:

| Service | Hostname | Backend |
|---------|----------|---------|
| Pi-hole | `pihole.maynard-homelab.dev` | `host.docker.internal:8080` |
| Jellyfin | `jellyfin.maynard-homelab.dev` | `192.168.1.10:8096` |
| Immich | `immich.maynard-homelab.dev` | `192.168.1.10:2283` |
| Raphael | `raphael.maynard-homelab.dev` | `host.docker.internal:8090` |
| Wiki | `wiki.maynard-homelab.dev` | `192.168.1.116:8080` |

Each matcher uses Caddy's `@name host` directive to match on the `Host` header, then `reverse_proxy` forwards to the backend. The TLS block references `{env.CLOUDFLARE_API_TOKEN}` to authenticate DNS-01 challenges automatically.

### Token Management

The Cloudflare API token is stored in two places:

- **`.env.cloudflare`** in the repo — source of truth for Ansible variables
- **`/opt/infra/.env`** on `pihole` (`192.168.1.2`) — runtime file read by the Caddy container at mode `0600` (owner-only read/write)

The playbook copies the token to the target host during deployment, keeping secrets out of the Caddyfile itself.

## Deployment Flow

1. **Play 1 (localhost):** Query Cloudflare API for zone ID → check for existing `*.maynard-homelab.dev` A record → create or update it pointing to `192.168.1.2`.
2. **Play 2 (pihole):** Write `.env` with the API token → write custom `Dockerfile` → write `Caddyfile` with all route matchers → build and run the Caddy container.

The entire deployment is driven by a single Ansible playbook (`deploy-cloudflare-https.yml`) and is fully idempotent — re-running it updates records and configs without duplication.

## Data Flow Summary

```
Browser → *.maynard-homelab.dev (DNS resolves to 192.168.1.2)
        → Caddy on pihole (TLS termination via wildcard cert)
        → reverse_proxy to internal service
```

Let's Encrypt validates ownership by asking Cloudflare to place a TXT record. Caddy's Cloudflare plugin handles this automatically using the API token — no manual DNS editing or port forwarding required.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TLS | Transport Layer Security | Encrypts all traffic between browser and homelab services; the wildcard cert covers every subdomain with one certificate |
| DNS | Domain Name System | Resolves `*.maynard-homelab.dev` to `192.168.1.2` so all services share one entry point |
| TTL | Time to Live | Set to 120s on the wildcard record — short TTL means DNS changes propagate quickly if the IP ever shifts |
| API | Application Programming Interface | The Cloudflare API is used both to manage DNS records and to automate certificate issuance |
| NAT | Network Address Translation | The homelab sits behind NAT; DNS-01 challenges bypass the need for inbound port 80/443 forwarding |
| IaC | Infrastructure as Code | The entire HTTPS setup is declarative Ansible — reproducible, version-controlled, and idempotent |
| CDN | Content Delivery Network | `proxied: false` means traffic goes direct to the homelab, not through Cloudflare's CDN edge servers |
| TXT | Text Record (DNS) | Let's Encrypt's DNS-01 challenge places a TXT record that Cloudflare creates via API to prove domain ownership |
| A Record | Address Record (DNS) | Maps the wildcard hostname to the IPv4 address `192.168.1.2` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:14 AM EST.*
