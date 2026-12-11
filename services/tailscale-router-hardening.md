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

### Tier-0 Router LLM — Orin Nano (`orin-nano`)

The playbook `deploy_tier0_router.yml` is a two-phase deployment:

**Phase 1 — Package binaries from `agx-orin`:**
- Archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 `llama-server` binaries) into `/tmp/llama-bin-orin.tar.gz`.
- Fetches the archive to the Ansible control plane.

**Phase 2 — Deploy on `orin-nano`:**
- Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`).
- Unarchives the precompiled binaries into `/opt/llama.cpp/build/`.
- Downloads the `Qwen2.5-3B-Instruct-Q4_K_M.gguf` model from Hugging Face into `/opt/models/`.
- Installs and enables `raphael-router.service` — a systemd unit that runs `llama-server` on port **8085** with `--ctx-size 8192` and `--n-gpu-layers 99` (full GPU offload).

---

## 2. What Each Service Does (Plain English)

| Node | Service | Purpose |
|---|---|---|
| `pihole` (`192.168.1.2`) | `tailscaled` + sysctl | Routes LAN traffic over Tailscale mesh |
| `orin-nano` | `raphael-router.service` | Fast local LLM for triage/routing |
| `agx-orin` | (source only) | Builds ARM64 llama.cpp binaries |

**Pi-hole Tailscale hardening:** Without IP forwarding, the Pi-hole box can't act as a subnet router — it would drop packets arriving on the Tailscale interface destined for LAN hosts. The sysctl settings turn it into a proper router. The `ExecStartPost` drop-in ensures route advertisement survives reboots and `tailscaled` restarts, so remote devices always reach `192.168.1.0/24` through the mesh.

**Raphael Tier-0 Router:** This is a lightweight Qwen2.5-3B model running on the Orin Nano's GPU. It handles fast triage decisions — classifying incoming requests, routing them to the right downstream service, or answering simple queries without hitting a larger model. Port 8085 exposes an OpenAI-compatible API. The `--n-gpu-layers 99` flag forces all layers onto the GPU for minimal latency.

---

## 3. How It's Wired Together

### Ports & Endpoints

- **Pi-hole Tailscale:** No new ports opened — Tailscale uses WireGuard (UDP 41641) internally. The subnet route `192.168.1.0/24` is advertised to the coordination server.
- **Orin Nano Router LLM:** `llama-server` listens on `0.0.0.0:8085`. Accessible via Tailscale from any mesh node.

### Systemd Units

- `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` — drop-in on Pi-hole, triggers `tailscale up` after daemon start.
- `/etc/systemd/system/raphael-router.service` — full unit on Orin Nano, runs as user `maynard`, restarts on failure with 5-second backoff.

### Data Flow

1. Remote device connects via Tailscale → hits Pi-hole subnet router → reaches any LAN host.
2. Homelab services send triage requests to `orin-nano:8085` → Qwen2.5-3B classifies/routes → response returned in <1s.

### Health Monitoring

The `cluster_health.py` tool checks Tailscale status on Pi-hole. If the subnet route drops or `tailscaled` becomes unhealthy, it fires a Pushover alert: *"pihole subnet route 192.168.1.0/24 dropped or tailscaled unhealthy."*

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **LLM** | Large Language Model | The Qwen2.5-3B model powering fast triage on Orin Nano |
| **GGUF** | GPT-Generated Unified Format | Model file format used by llama.cpp; quantized for edge deployment |
| **IaC** | Infrastructure as Code | Both deployments are declarative Ansible playbooks in `homelab-iac` |
| **sysctl** | System Control | Kernel parameter tuning; enables IP forwarding for routing |
| **VPN** | Virtual Private Network | Tailscale provides encrypted mesh VPN connectivity |
| **LAN** | Local Area Network | The `192.168.1.0/24` subnet being advertised over Tailscale |
| **GPU** | Graphics Processing Unit | Orin Nano uses GPU acceleration (`--n-gpu-layers 99`) for fast inference |
| **ARM64** | 64-bit ARM Architecture | Orin Nano's CPU architecture; binaries compiled specifically for SM87 |
| **CIDR** | Classless Inter-Domain Routing | `/24` notation defining the 256-host LAN subnet |
| **DNS** | Domain Name System | Pi-hole's DNS role protected by `--accept-dns=false` |
| **API** | Application Programming Interface | `llama-server` exposes an HTTP API on port 8085 |
| **KV-cache** | Key-Value Cache | GPU memory used to store attention keys/values; `--ctx-size 8192` limits this |
| **SM87** | Streaming Multiprocessor 8.7 | NVIDIA GPU compute capability of the Orin Nano's GPU |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:17 AM EST.*
