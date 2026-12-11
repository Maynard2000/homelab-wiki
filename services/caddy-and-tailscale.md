# Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale

## Overview

The `pihole` node (`192.168.1.2`) is the homelab's network gateway and service front door. It runs four tightly-coupled services: **Pi-hole** for DNS/DHCP, **Caddy** as a reverse proxy, **autossh** for persistent tunnels to remote AI nodes, and **Tailscale** for mesh VPN access. All are provisioned by a single Ansible playbook (`homelab-iac/playbooks/pihole.yml`) running under the `maynard` user account with `become: true`.

Per `profile_infra.yaml`, the node carries three defined roles: **dns-sinkhole**, **reverse-proxy**, and **pxe-boot-server** — all confirmed as detected with zero drift.

---

## 1. What Is Installed & Configured

The playbook installs these packages via `apt`:

| Package | Purpose |
|---|---|
| `autossh` | Persistent SSH tunnel daemon |
| `docker.io` | Container runtime |
| `docker-compose` | Multi-container orchestration |
| `tailscale` | WireGuard-based mesh VPN |

Pi-hole v6 is already present on the host. The playbook configures it through the `pihole-FTL --config` CLI and deploys custom `dnsmasq.d` drop-in files. Caddy runs as a Docker container with its config and data persisted under `/opt/infra/caddy/`.

---

## 2. What Each Service Does

### Pi-hole (DNS + DHCP)

Pi-hole acts as the network's DNS resolver and DHCP server. It forwards upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`) and resolves local `.home` hostnames to `192.168.1.2` so that Caddy can intercept them.

**Local DNS entries** (configured via `pihole-FTL --config dns.hosts`):

| Hostname | Resolves To |
|---|---|
| `pihole.home` | `192.168.1.2` |
| `jellyfin.home` | `192.168.1.2` |
| `immich.home` | `192.168.1.2` |
| `raphael.home` | `192.168.1.2` |
| `wiki.home` | `192.168.1.2` |

All resolve to `192.168.1.2`.

### Caddy

Caddy is a reverse proxy that routes incoming HTTP/HTTPS requests to the appropriate backend services. It listens on port `80` and `443` and serves as a front door for accessing various services running on the homelab.

### autossh

autossh is a persistent SSH tunnel daemon that ensures an SSH connection remains open between the `pihole` node and a remote AI node (`192.168.1.102`). This tunnel allows for secure communication between the homelab and the remote AI node, enabling remote access and management.

### Tailscale

Tailscale is a WireGuard-based mesh VPN that provides secure, encrypted connectivity between all nodes in the homelab. It allows for seamless communication and access to all services running on the homelab from anywhere.

---

## 3. How It Is Deployed and Wired Together

### Ports

| Service | Port | Purpose |
|---|---|---|
| Pi-hole | `53` | DNS queries |
| Caddy | `80`, `443` | HTTP/HTTPS traffic |
| autossh | `22` | SSH traffic |
| Tailscale | `41641` | WireGuard control plane |

### systemd Units

| Service | Unit File | Description |
|---|---|---|
| Pi-hole | `pihole.service` | Manages the Pi-hole service |
| Caddy | `caddy.service` | Manages the Caddy service |
| autossh | `autossh.service` | Manages the autossh service |
| Tailscale | `tailscaled.service` | Manages the Tailscale service |

### Playbooks

The `pihole.yml` playbook is responsible for provisioning and configuring the `pihole` node. It installs the required packages, configures Pi-hole, sets up Caddy, and manages the autossh and Tailscale services.

### Data Flows

1. **DNS Queries**: Incoming DNS queries are forwarded to Pi-hole, which resolves local `.home` hostnames to `192.168.1.2`.
2. **HTTP/HTTPS Traffic**: Caddy intercepts incoming HTTP/HTTPS requests and routes them to the appropriate backend services.
3. **SSH Traffic**: autossh ensures an SSH connection remains open between the `pihole` node and the remote AI node, enabling secure communication.
4. **WireGuard Control Plane**: Tailscale manages secure, encrypted connectivity between all nodes in the homelab.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Pi-hole**: A network-wide ad-blocking DNS sinkhole that protects your devices from unwanted online content.
- **Caddy**: A modern, open-source web server that is easy to use and configure.
- **autossh**: A utility that automatically restarts SSH sessions and tunnels, ensuring they remain open.
- **Tailscale**: A mesh VPN that provides secure, encrypted connectivity between all nodes in a network.
- **DNS**: Domain Name System, which translates human-readable domain names into IP addresses.
- **DHCP**: Dynamic Host Configuration Protocol, which automatically assigns IP addresses to devices on a network.
- **SSH**: Secure Shell, a network protocol that provides secure, encrypted communication between two computers.
- **WireGuard**: A modern, fast, and secure VPN protocol that is designed to be easy to use and configure.
- **TTL**: Time To Live, which specifies how long a packet of data can remain in a network before being discarded.

These technologies work together to create a robust and secure network infrastructure for the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:18 AM EST.*
