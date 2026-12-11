# Tailscale Router Hardening

## Overview

This page documents two Ansible-driven deployments that keep the homelab's network reachable over the Tailscale mesh VPN and provide a fast local LLM for triage and routing decisions. The first hardens Tailscale subnet routing on the Pi-hole node; the second deploys a lightweight Qwen2.5-3B-Instruct model on the Orin Nano edge node.

---

## 1. What Is Installed & Configured

### Tailscale Subnet Routing — Pi-hole (`pihole` `192.168..2`)

The playbook `harden-tailscale-router.yml` targets the Pi-hole node and performs two critical tasks:

- **Kernel IP forwarding** — persists `net.ipv4.ip_forward` and `net.ipv6.conf.all.forwarding` set to `1` via `/etc/sysctl.d/99-tailscale.conf`. This allows the Pi-hole box to route packets between the Tailscale interface and the LAN.
- **Systemd drop-in for route advertisement** — creates `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` which appends an `ExecStartPost` command:

```
/usr/bin/tailscale up --advertise-routes=192.168.1.0/24 --accept-dns=false
```

This guarantees that every time `tailscaled` starts, it re-advertises the full `192.168.1.0/24` subnet to the Tailscale coordination server. The `--accept-dns=false` flag prevents Tailscale from overriding Pi-hole's DNS role.

A handler (`Reload systemd`) fires whenever the drop-in file changes, ensuring `systemctl daemon-reload` runs so the new unit configuration takes effect immediately.

### Tier-0 Router LLM — Orin Nano (`orin-nano`)

The playbook `deploy_tier0_router.yml` is a two-phase deployment:

**Phase 1 — Package binaries from `agx-orin`:**
- Archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 `llama-server` binaries) into `/tmp/llama-bin-orin.tar.gz`.
- Fetches the archive to the Ansible control plane.

**Phase 2 — Deploy on `orin-nano`:**
- Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`).
- Unarchives the precompiled ARM64 SM87 binaries into `/opt/llama.cpp/build/`.
- Downloads the `Qwen2.5-3B-Instruct-Q4_K_M.gguf` model (~2 GB) from Hugging Face into `/opt/models/`.
- Installs and enables `raphael-router.service` — a systemd unit that launches `llama-server` on port **8085** with an 8192-token context window and all 99 GPU layers offloaded.

---

## 2. What Each Service Does (Plain English)

| Component | Host | Purpose |
|-----------|------|---------|
| Tailscale subnet router | `pihole` (`192.168.1.2`) | Exposes LAN devices to mesh VPN |
| raphael-router.service | `orin-nano` | Fast local LLM for triage/routing |

**Tailscale Subnet Router (Pi-hole):** Without this, Tailscale devices outside the LAN can only reach the Pi-hole itself. By enabling IP forwarding and advertising `192.168.1.0/24`, any Tailscale peer can reach *every* device on the local network — SSH into nodes, hit dashboards, etc. — as if physically plugged in. The `--accept-dns=false` flag is critical: Pi-hole is the authoritative DNS server for the lab, and we don't want Tailscale's MagicDNS silently overriding it.

**Raphael Tier-0 Router (Orin Nano):** This is the homelab's "fast brain." A 3-billion-parameter Qwen2.5 model running on CUDA-accelerated ARM64 hardware handles quick classification tasks — routing incoming requests, triaging alerts, and making lightweight decisions — without the latency or cost of calling a large cloud model. It listens on `0.0.0.0:8085` and exposes an OpenAI-compatible API via `llama-server`.

---

## 3. How It's Wired Together

### Data Flow

```
Remote Tailscale peer
  → Tailscale coordination server
    → Pi-hole (subnet router, 192.168.1.2)
      → Any LAN device (SSH, HTTP, etc.)
```

For LLM routing:

```
Homelab services / Raphael harness
  → orin-nano:8085 (Qwen2.5-3B, 8K ctx)
    → Fast triage decision returned
```

### Ports & Endpoints

- **Pi-hole:** No new ports opened — Tailscale uses UDP 41641 outbound for its WireGuard tunnel. IP forwarding is the key enabler.
- **Orin Nano:** TCP **8085** — `llama-server` HTTP API (OpenAI-compatible `/v1/completions`, `/v1/chat/completions`).

### Systemd Units

| Unit | File Path | Trigger |
|------|-----------|---------|
| `tailscaled.service.d/advertise-routes.conf` | `/etc/systemd/system/tailscaled.service.d/` | Every `tailscaled` start |
| `raphael-router.service` | `/etc/systemd/system/raphael-router.service` | Boot + manual |

The `raphael-router.service` runs as user `maynard`, sets `LD_LIBRARY_PATH` to include both the llama.cpp build directory and `/usr/local/cuda/lib64`, and restarts automatically after 5 seconds on failure (`Restart=always`, `RestartSec=5`).

### Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` actively checks Tailscale status on the Pi-hole node. If it detects `tailscale: unhealthy` or that the subnet route `192.168.1.0/24` has dropped, it fires a Pushover notification to Raphael with the alert: *"pihole subnet route 192.168.1.0/24 dropped or tailscaled unhealthy."* This provides automated detection of mesh VPN failures before they become silent outages.

### Deployment Method

Both deployments live in `~/homelab-iac` as Ansible playbooks, committed to Git before execution (Infrastructure as Code). The `harden-tailscale-router.yml` uses `become: true` for root-level sysctl and systemd changes. The `deploy_tier0_router.yml` uses a two-play structure — first packaging from `agx-orin`, then deploying to `orin-nano` — avoiding the need to compile ARM64 CUDA binaries on the target device.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The Qwen2.5-3B model on Orin Nano is a small LLM used for fast triage |
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp |
| **IaC** | Infrastructure as Code | Both deployments are declarative Ansible playbooks in Git |
| **sysctl** | System Control | Kernel parameter tuning (IP forwarding) via `/etc/sysctl.d/` |
| **CIDR** | Classless Inter-Domain Routing | `192.168.1.0/24` notation defining the advertised subnet |
| **DNS** | Domain Name System | Pi-hole's role; `--accept-dns=false` protects it |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU platform; Orin Nano offloads all 99 layers |
| **SM87** | Streaming Multiprocessor 8.7 | The ARM64 GPU architecture

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:46 AM EST.*
