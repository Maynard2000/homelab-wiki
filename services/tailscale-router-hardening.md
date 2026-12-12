# Tailscale Router Hardening

## Overview

This page documents two Ansible-driven deployments that keep the homelab's network reachable over the Tailscale mesh VPN and provide a fast local LLM for triage and routing decisions. The first hardens Tailscale subnet routing on the Pi-hole node; the second deploys a lightweight Qwen2.5-3B-Instruct model on the Orin Nano edge node for real-time intent classification.

---

## 1. What Is Installed & Configured

### Tailscale Subnet Routing — Pi-hole (`pihole` `192.168.1.2`)

The playbook `harden-tailscale-router.yml` targets the Pi-hole node and performs three critical tasks:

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
- Fetches the archive to the Ansible control plane so it can be shipped to the target node.

**Phase 2 — Deploy on `orin-nano`:**
- Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`).
- Unarchives the precompiled ARM64 binaries into `/opt/llama.cpp/build/`.
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/`.
- Installs a systemd unit `raphael-router.service` that launches `llama-server` with:
  - `--host 0.0.0.0 --port 8085` — listens on all interfaces, port **8085**
  - `--ctx-size 8192` — 8K token context window
  - `--n-gpu-layers 99` — offloads all layers to GPU (CUDA)
  - `LD_LIBRARY_PATH` includes `/usr/local/cuda/lib64` for GPU acceleration
- Enables and starts the service immediately; a handler restarts it on config changes.

---

## 2. What Each Service Does (Plain English)

| Component | Host | Purpose |
|-----------|------|---------|
| Tailscale subnet router | `pihole` (`192.168.1.2`) | Exposes LAN to mesh VPN |
| raphael-router.service | `orin-nano` | Fast LLM triage on port 8085 |

**Tailscale Subnet Router (Pi-hole):** Without this, devices on the LAN are only reachable if they individually run Tailscale. By advertising `192.168.1.0/24`, the Pi-hole node acts as a gateway — any Tailscale client anywhere in the world can reach any LAN device through it. The `--accept-dns=false` flag is critical: Pi-hole is the homelab's DNS authority, and Tailscale's MagicDNS would otherwise hijack resolution.

**Raphael Tier-0 Router (Orin Nano):** This is the "fast triage brain." When a user query arrives, a small 3B-parameter model classifies intent in under a second — deciding whether to route to a heavier model, a tool, or answer directly. Running it on the Orin Nano's GPU keeps latency minimal and costs nothing in API credits. The Q4_K_M quantization keeps the model at ~2 GB while retaining instruction-following quality.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
Ansible Control Plane
  │
  ├─ harden-tailscale-router.yml ──► pihole (192.168.1.2)
  │     • sysctl forwarding
  │     • systemd drop-in
  │     • daemon-reload
  │
  └─ deploy_tier0_router.yml
        Phase 1: agx-orin ──► archive + fetch binaries
        Phase 2: orin-nano ──► unarchive, download model,
                                install raphael-router.service
```

### Data Flow at Runtime

1. **Tailscale path:** Remote device → Tailscale coordination server → Pi-hole subnet router → LAN device (e.g., SSH, HTTP).
2. **Router LLM path:** Incoming query → orchestrator sends to `orin-nano:8085` (OpenAI-compatible API) → Qwen2.5-3B classifies intent → orchestrator dispatches to appropriate handler.

### Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` actively monitors the Pi-hole node. If it detects `tailscale: unhealthy` in the health output, it fires a push notification via PushSync with the alert: *"pihole subnet route 192.168.1.0/24 dropped or tailscaled unhealthy."* This ensures silent route failures are caught immediately.

### Key Ports & Paths

- **Port 8085** — `llama-server` on `orin-nano` (Tier-0 router API)
- **`/etc/sysctl.d/99-tailscale.conf`** — kernel forwarding persistence
- **`/etc/systemd/system/tailscaled.service.d/advertise-routes.conf`** — route advertisement drop-in
- **`/etc/systemd/system/raphael-router.service`** — router LLM systemd unit
- **`/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`** — model weights on `orin-nano`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The Qwen2.5-3B model powering fast intent classification |
| **GGUF** | GPT-Generated Unified Format | Quantized model file format used by llama.cpp |
| **Q4_K_M** | 4-bit K-quant Medium | Quantization level balancing size (~2 GB) vs. quality |
| **GPU** | Graphics Processing Unit | Orin Nano's GPU accelerates inference via CUDA |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; `LD_LIBRARY_PATH` points to it |
| **DNS** | Domain Name System | Pi-hole's role; `--accept-dns=false` protects it |
| **VPN** | Virtual Private Network | Tailscale provides encrypted mesh connectivity |
| **IaC** | Infrastructure as Code | Both deployments are declarative Ansible playbooks in Git |
| **sysctl** | System Control | Kernel parameter tuning; enables IP forwarding |
| **systemd** | System Daemon (service manager) | Manages tailscaled and raphael-router lifecycle |
| **LAN** | Local Area Network | The `19

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:05 PM EST.*
