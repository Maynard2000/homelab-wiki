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

| Node | Service | Purpose |
|------|---------|---------|
| `pihole` (`192.168.1.2`) | `tailscaled` + sysctl | Routes LAN subnet over Tailscale mesh |
| `orin-nano` | `raphael-router.service` | Fast local LLM for triage/routing |

**Pi-hole Tailscale Router:** Without this, remote Tailscale clients can only reach the Pi-hole itself. By enabling IP forwarding and advertising `192.168.1.0/24`, every device on the LAN becomes reachable through the mesh VPN via the Pi-hole as a subnet router.

**Raphael Tier-0 Router:** A Qwen2.5-3B-Instruct model served via `llama-server` on port `8085`. It provides sub-second inference for lightweight triage decisions (intent classification, routing hints) without round-tripping to a cloud API. All 99 layers are offloaded to GPU (`--n-gpu-layers 99`) with an 8192-token context window.

---

## 3. How It Is Deployed & Wired Together

### Ports & Endpoints

- **Pi-hole Tailscale:** No new listening port — uses the kernel routing table. Tailscale's `tailscaled` handles WireGuard on UDP/41641 internally.
- **Raphael Router:** `orin-nano:8085` — HTTP API compatible with OpenAI's `/v1/chat/completions` schema.

### Systemd Units

| Unit | Host | Trigger |
|------|------|---------|
| `tailscaled.service.d/advertise-routes.conf` | `pihole` | `ExecStartPost` on every start |
| `raphael-router.service` | `orin-nano` | `multi-user.target`, restart on failure |

### Data Flow

1. **Remote client** connects via Tailscale → reaches `pihole` on the mesh.
2. Pi-hole's kernel forwards traffic to any `192.168.1.x` host on the LAN.
3. Triage requests hit `orin-nano:8085` for fast LLM classification.
4. Results feed back into the ticket/routing engine.

### Key Paths on Disk

- `/etc/sysctl.d/99-tailscale.conf` — forwarding flags
- `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` — route advertisement
- `/opt/llama.cpp/build/bin/llama-server` — inference binary
- `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` — model weights
- `/etc/systemd/system/raphael-router.service` — service definition

### Network Topology Note

Per homelab directive DIR-004, the VLAN toggle on the Goake core switch stays **OFF**. All nodes operate on a flat Layer 2 network — no VLAN segmentation or assumed network isolation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:53 PM EST.*
