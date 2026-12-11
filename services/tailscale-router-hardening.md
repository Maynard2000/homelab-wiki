# Tailscale Router Hardening

## Overview

This page documents two Ansible-driven deployments that keep the homelab's network reachable over the Tailscale mesh VPN and provide a fast local LLM for triage and routing decisions. The first hardens Tailscale subnet routing on the Pi-hole node; the second deploys a lightweight Qwen2.5-3B-Instruct model on the Orin Nano edge node.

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

A handler (`Reload systemd`) fires whenever the drop-in file changes, ensuring `systemctl daemon-reload` runs so the new unit configuration takes effect immediately.

### Tier-0 Router LLM — Orin Nano (`orin-nano`)

The playbook `deploy_tier0_router.yml` is a two-phase deployment:

**Phase 1 — Package binaries from `agx-orin`:**
- Archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 `llama-server` binaries) into `/tmp/llama-bin-orin.tar.gz`.
- Fetches the archive to the Ansible control plane.

**Phase 2 — Deploy on `orin-nano`:**
- Creates directories `/opt/llama.cpp/build` and `/opt/models` (owned by `maynard`).
- Unarchives the precompiled ARM64 SM87 binaries into `/opt/llama.cpp/build/`.
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/`.
- Installs a systemd unit `raphael-router.service` that launches `llama-server` on port **8085** with `--ctx-size 8192` and `--n-gpu-layers 99` (full GPU offload).
- Enables and starts the service; a handler restarts it on config changes.

---

## 2. What Each Service Does in Plain English

| Node | Service | Purpose |
|------|---------|---------|
| `pihole` (`192.168.1.2`) | `tailscaled` (hardened) | Routes LAN traffic over Tailscale mesh |
| `orin-nano` | `raphael-router.service` | Fast local LLM for triage/routing |

**Tailscale Subnet Routing (Pi-hole):** Without this, you could only reach the Pi-hole itself over Tailscale. By enabling IP forwarding and advertising `192.168.1.0/24`, the Pi-hole acts as a subnet router—any Tailscale client can reach *any* device on the LAN through it. The `--accept-dns=false` flag is critical: Pi-hole is the network's DNS authority, and Tailscale must not hijack DNS resolution.

**Tier-0 Router LLM (Orin Nano):** This is a lightweight Qwen2.5-3B model served via `llama-server` on port 8085. It handles fast triage decisions—classifying incoming requests, routing them to the correct downstream service, and making quick determinations without invoking a larger, slower model. The Q4_K_M quantization keeps the model small enough for the Orin Nano's GPU memory while maintaining sufficient quality for routing tasks.

---

## 3. How It's Deployed & Wired Together

### Ports & Network Flow

| Service | Port | Protocol |
|---------|------|----------|
| `llama-server` (orin-nano) | 8085 | HTTP |
| `tailscaled` (pihole) | 41641 | UDP (WireGuard) |

### Data Flow

1. **Remote access path:** External Tailscale client → Tailscale coordination server → Pi-hole subnet router → LAN device (any `192.168.1.x` host).
2. **LLM triage path:** Internal service → HTTP request to `orin-nano:8085` → Qwen2.5-3B inference → routing decision returned.

### Systemd Units

- **`tailscaled.service.d/advertise-routes.conf`** — A drop-in override on the existing `tailscaled.service`. Uses `ExecStartPost` to run `tailscale up` after the daemon starts, ensuring route advertisement survives reboots without manual intervention.
- **`raphael-router.service`** — A standalone unit with `Restart=always` and `RestartSec=5`. Sets `LD_LIBRARY_PATH` to include both the llama.cpp build directory and `/usr/local/cuda/lib64` for GPU acceleration.

### Ansible Playbook Structure

Both playbooks live in `~/homelab-iac` and follow Infrastructure as Code (IaC) principles:

- `harden-tailscale-router.yml` — targets `hosts: pihole`, uses `become: true` for root privileges, defines `lan_subnet` as a variable for easy modification.
- `deploy_tier0_router.yml` — two plays in one file: first targets `agx-orin` to package binaries, second targets `orin-nano` to deploy. Variables define model path, HF domain, and port for easy reconfiguration.

### Health Monitoring

The `cluster_health.py` tool in the lab-runner monitors Tailscale status on the Pi-hole node. If it detects `tailscale: unhealthy`, it sends a push notification alerting that the subnet route `192.168.1.0/24` has dropped or `tailscaled` is unhealthy—ensuring rapid response to connectivity loss.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | Both deployments are declarative Ansible playbooks—reproducible, version-controlled, and auditable via Git. |
| **LLM** | Large Language Model | The Qwen2.5-3B model on Orin Nano serves as a fast triage brain for routing decisions. |
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; compact and GPU-friendly. |
| **SM87** | Streaming Multiprocessor 8.7 | NVIDIA GPU architecture generation on the Orin Nano; binaries are compiled specifically for this target. |
| **DNS** | Domain Name System | Pi-hole's role as DNS server must be preserved—hence `--accept-dns=false` on Tailscale. |
| **sysctl** | System Control | Linux kernel parameter interface; used here to enable IP forwarding persistently. |
| **systemd** | System Daemon Manager | Linux init system; both services use drop-ins or unit files for lifecycle management. |
| **VPN** | Virtual Private Network | Tailscale creates an encrypted mesh VPN connecting all homelab nodes remotely. |
| **KV-cache** | Key-Value Cache | The `--ctx-size 8192` parameter allocates KV-cache memory for the LLM

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:36 PM EST.*
