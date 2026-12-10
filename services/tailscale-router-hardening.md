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
- Installs and enables `raphael-router.service` — a systemd unit that runs `llama-server` on port **8085** with `--ctx-size 8192` and `--n-gpu-layers 99` (full GPU offload).

---

## 2. What Each Service Does in Plain English

| Service / Component | Node | Purpose |
|---|---|---|
| Tailscale subnet router | `pihole` (`192.168.1.2`) | Routes LAN traffic over mesh VPN |
| raphael-router.service | `orin-nano` | Fast local LLM for triage decisions |
| Pi-hole DNS | `pihole` (`192.168.1.2`) | Ad-blocker + local DNS (upstreams: 1.1.1.1, 1.0.0.1) |

**Tailscale Subnet Router** — Without this, remote devices on the Tailscale mesh can only reach the Pi-hole itself. By advertising `192.168.1.0/24`, any mesh peer can reach every device on the LAN through the Pi-hole acting as a gateway. IP forwarding is the kernel-level enabler; the systemd drop-in ensures the advertisement survives reboots.

**Raphael Router (Tier-0 LLM)** — A lightweight Qwen2.5-3B model served via `llama-server` provides sub-second inference for automated triage and routing decisions. Running on the Orin Nano with full GPU offload (`--n-gpu-layers 99`), it handles classification tasks without touching cloud APIs. It listens on `0.0.0.0:8085`, making it reachable over the LAN or Tailscale mesh.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
Control Plane (maynard@ai-master)
  │
  ├─► harden-tailscale-router.yml ──► pihole (192.168.1.2)
  │       • sysctl persistence
  │       • systemd drop-in
  │       • handler: daemon_reload
  │
  └─► deploy_tier0_router.yml
        ├─ Phase 1: agx-orin ──► archive + fetch binaries
        └─ Phase 2: orin-nano ──► unarchive, download model,
                                   install systemd unit, start
```

### Key Ports & Endpoints

| Endpoint | Port | Protocol |
|---|---|---|
| raphael-router (orin-nano) | 8085 | HTTP (OpenAI-compat) |
| Tailscale mesh | 41641 | UDP |

### Systemd Units

- **`tailscaled.service.d/advertise-routes.conf`** — drop-in on `pihole`; `ExecStartPost` re-advertises routes on every start.
- **`raphael-router.service`** — full unit on `orin-nano`; `Type=simple`, `Restart=always`, `RestartSec=5`, runs as user `maynard` with `LD_LIBRARY_PATH` pointing to the llama.cpp build and CUDA libs.

### Data Flow

1. A remote Tailscale peer sends traffic destined for `192.168.1.x` → arrives at `pihole` via Tailscale interface → kernel forwards to LAN.
2. Triage requests hit `orin-nano:8085` → Qwen2.5-3B returns classification JSON → consumed by the Raphael agent for routing decisions.

### Network Context

All nodes sit on a flat Layer 2 network (`192.168.1.0/24`). No VLAN segmentation is in use — the Goalake core switch VLAN toggle remains OFF. Tailscale provides encrypted overlay connectivity; the subnet router extends that overlay to the full LAN.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:24 AM EST.*
