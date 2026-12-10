# Tailscale Router Hardening

## Overview

This page documents two Ansible-driven deployments that keep the homelab's network reachable over the Tailscale mesh and provide a fast local LLM for triage/routing decisions. The first hardens Tailscale subnet routing on the Pi-hole node; the second deploys a lightweight Qwen2.5-3B-Instruct model on the Orin Nano edge node.

---

## 1. What Is Installed & Configured

### Tailscale Subnet Routing — Pi-hole (`pihole` `192.168.1.2`)

The playbook `harden-tailscale-router.yml` targets the Pi-hole node and performs two critical tasks:

- **Kernel IP forwarding** — persists `net.ipv4.ip_forward` and `net.ipv6.conf.all.forwarding` set to `1` via `/etc/sysctl.d/99-tailscale.conf`. This allows the Pi-hole box to route packets between the Tailscale interface and the LAN.
- **Systemd drop-in for route advertisement** — creates `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` which appends an `ExecStartPost` command:

```
/usr/bin/tailscale up --advertise-routes=192.168.1.0/24 --accept-dns=false
```

This guarantees that every time `tailscaled` starts, it re-advertises the full `192.168.1.0/24` subnet to the Tailscale coordination server. The `--accept-dns=false` flag prevents Tailscale from overriding Pi-hole's DNS role.

### Tier-0 Router LLM — Orin Nano (`orin-nano`)

The playbook `deploy_tier0_router.yml` is a two-phase deployment:

**Phase 1 — Package binaries from `agx-orin`:**
- Archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 `llama-server` binaries) into `/tmp/llama-bin-orin.tar.gz`.
- Fetches the archive to the Ansible control plane.

**Phase 2 — Deploy on `orin-nano`:**
- Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`).
- Unarchives the precompiled binaries into `/opt/llama.cpp/build/`.
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/`.
- Installs and enables `raphael-router.service` (systemd unit, port **8085**, 8192-token context, all 99 GPU layers offloaded).

---

## 2. What Each Service Does (Plain English)

| Node | Role |
|------|------|
| `pihole` (`192.168.1.2`) | DNS + Tailscale subnet router |
| `orin-nano` | Tier-0 fast triage LLM |
| `agx-orin` | Build host for ARM64 binaries |

**Pi-hole Tailscale Router** — Without this hardening, every reboot or `tailscaled` restart would silently drop the subnet advertisement, cutting off remote access to the entire `192.168.1.0/24` LAN. The sysctl file ensures the kernel forwards packets; the systemd drop-in ensures the route is re-advertised automatically on every start.

**Raphael Tier-0 Router** — A lightweight 3B-parameter model served via `llama-server` on port 8085. It handles fast triage and routing decisions (e.g., classifying incoming service tickets, deciding which heavier model or tool should handle a request) without the latency of calling a large cloud model.

---

## 3. How It Is Deployed & Wired Together

### Ports & Endpoints

| Service | Port | Protocol |
|---------|------|----------|
| `raphael-router` | 8085 | HTTP (OpenAI-compat) |
| Tailscale (Pi-hole) | 41641 | UDP |

### Systemd Units

- **`tailscaled.service`** (Pi-hole) — drop-in at `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` adds `ExecStartPost` to advertise `192.168.1.0/24`.
- **`raphael-router.service`** (Orin Nano) — runs `llama-server` with `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`. Restarts automatically on failure (`Restart=always`, 5s delay).

### Data Flow

1. **Remote device** connects via Tailscale → hits Pi-hole's Tailscale IP → kernel forwards to LAN destination (e.g., `192.168.1.2` for Pi-hole services, `192.168.1.102` for AI master).
2. **Triage requests** hit `orin-nano:8085` → Qwen2.5-3B classifies/routes → result returned to caller (e.g., the ticket RCA engine or homepage Mailbox tab).
3. **Binary pipeline**: `agx-orin` builds once → archive fetched to control plane → unarchived on `orin-nano` during playbook run. No compilation on the edge node.

### Playbook Execution Order

```
ansible-playbook deploy_tier0_router.yml   # Phase 1 + 2
ansible-playbook harden-tailscale-router.yml  # Independent
```

These playbooks are independent and can run in any order. The Tailscale hardening is idempotent (sysctl + file copy with handler reload). The router deployment is also idempotent (directory/file checks, systemd enable/start).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:40 AM EST.*
