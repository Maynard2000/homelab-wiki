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
- Installs and enables `raphael-router.service` (systemd unit).

---

## 2. What Each Service Does in Plain English

| Service | Node | Purpose |
|---------|------|---------|
| `tailscaled` (hardened) | `pihole` (`192.168.1.2`) | Advertises LAN subnet over mesh VPN |
| `raphael-router.service` | `orin-nano` | Fast local LLM for triage/routing |

**Tailscale subnet routing** turns the Pi-hole into a subnet router. Any device on the Tailscale tailnet can reach `192.168.1.0/24` hosts without a traditional VPN gateway. The `--accept-dns=false` flag ensures Pi-hole remains the sole DNS authority (upstreaming to `1.1.1.1` / `1.0.0.1`).

**Raphael Router** runs `llama-server` with Qwen2.5-3B-Instruct (Q4_K_M quantization) on port `8085`. It uses all 99 GPU layers (`--n-gpu-layers 99`) with an 8192-token context window, providing sub-second inference for automated triage decisions.

---

## 3. How It Is Deployed & Wired Together

### Ports & Endpoints

- **Pi-hole Tailscale:** No new ports — uses the existing Tailscale UDP tunnel. IP forwarding enables L3 routing from tailnet → LAN.
- **Raphael Router:** Listens on `0.0.0.0:8085` (HTTP). Accessible over the LAN or Tailscale mesh.

### Systemd Units

| Unit | File Path | Trigger |
|------|-----------|---------|
| `tailscaled` drop-in | `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` | Every `tailscaled` start |
| `raphael-router.service` | `/etc/systemd/system/raphael-router.service` | Boot (`multi-user.target`) |

### Data Flow

1. **Tailscale path:** Remote device → Tailscale coordination → Pi-hole subnet route → LAN host.
2. **Router LLM path:** Caller (e.g., Raphael agent) → HTTP POST to `orin-nano:8085` → Qwen2.5-3B inference → JSON response.

### Playbook Execution Order

```
harden-tailscale-router.yml   → targets: pihole
deploy_tier0_router.yml       → phase 1: agx-orin (archive + fetch)
                                 phase 2: orin-nano (deploy + enable)
```

Both playbooks use `become: true` where root access is needed (sysctl writes, systemd unit installation). The `raphael-router.service` runs as user `maynard` with `LD_LIBRARY_PATH` pointing to the local CUDA libraries at `/usr/local/cuda/lib64`.

### Network Context

All nodes reside on a flat Layer 2 network (`192.168.1.0/24`). No VLAN segmentation is in use — the Goalake core switch VLAN toggle remains OFF. Tailscale provides encrypted overlay connectivity; the subnet router simply extends that overlay to reach LAN-only devices.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:55 AM EST.*
