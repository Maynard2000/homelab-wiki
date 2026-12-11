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
- Installs and enables a systemd unit `raphael-router.service` that runs `llama-server` on port **8085** with `--ctx-size 8192` and `--n-gpu-layers 99` (full GPU offload).

---

## 2. What Each Service Does in Plain English

| Component | Host | Role |
|---|---|---|
| `tailscaled` (hardened) | `pihole` (`192.168.1.2`) | Advertises LAN subnet over Tailscale mesh |
| `raphael-router.service` | `orin-nano` | Fast local LLM for triage/routing |

**Tailscale Subnet Routing (Pi-hole):** Without this, devices on the LAN (`192.168.1.0/24`) are only reachable if you're physically on the network. By enabling IP forwarding and advertising the subnet, any Tailscale-connected device anywhere in the world can reach Pi-hole, Jellyfin, Immich, and every other LAN service via their Tailscale IPs. The `--accept-dns=false` flag is critical — Pi-hole is the homelab's DNS authority (upstreaming to `1.1.1.1` and `1.0.0.1`), and Tailscale must not hijack that role.

**Tier-0 Router LLM (Orin Nano):** This is a lightweight Qwen2.5-3B model served via `llama-server`. It acts as a fast triage brain — routing incoming requests, classifying tasks, or making quick decisions without the latency of calling a larger cloud model. The Q4_K_M quantization keeps the model small enough for edge hardware while the `--n-gpu-layers 99` flag ensures all layers run on the GPU for maximum throughput.

---

## 3. How It's Deployed & Wired Together

### Ports & Endpoints

| Service | Port | Protocol |
|---|---|---|
| `llama-server` (raphael-router) | 8085 | HTTP |
| Tailscale mesh | 41641 | UDP |

### Systemd Units

- **`tailscaled.service.d/advertise-routes.conf`** — drop-in on Pi-hole; fires `ExecStartPost` after `tailscaled` starts to advertise `192.168.1.0/24`.
- **`raphael-router.service`** — runs on `orin-nano` as user `maynard`, working directory `/opt/llama.cpp/build/bin`, with `LD_LIBRARY_PATH` set to include CUDA libraries. Restarts automatically on failure (`RestartSec=5`).

### Data Flow

1. **Remote access path:** External device → Tailscale coordination server → Pi-hole (subnet router) → any LAN host at `192.168.1.x`.
2. **LLM triage path:** Incoming request → `orin-nano:8085` → Qwen2.5-3B inference → routing decision returned.

### Ansible Playbook Structure

- `harden-tailscale-router.yml` — single play, `hosts: pihole`, `become: true`. Uses `ansible.posix.sysctl` for kernel params and `ansible.builtin.copy` for the systemd drop-in. Handler reloads systemd on change.
- `deploy_tier0_router.yml` — two plays: first targets `agx-orin` to archive and fetch binaries; second targets `orin-nano` with `become: true` to deploy, download the model, and enable the service. Handler restarts `raphael-router.service` on change.

### Key Variables

- `lan_subnet: "192.168.1.0/24"` — the subnet advertised over Tailscale.
- `router_port: 8085` — port for the Tier-0 LLM endpoint.
- `model_file: Qwen2.5-3B-Instruct-Q4_K_M.gguf` — the quantized model artifact.
- `llama_dir: /opt/llama.cpp` — installation root on `orin-nano`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **LLM** | Large Language Model | The Qwen2.5-3B model serves as a fast triage brain for routing decisions |
| **GGUF** | GPT-Generated Unified Format | The file format for quantized models that `llama.cpp` can load efficiently |
| **Q4_K_M** | 4-bit K-quant Medium | Quantization level — compresses the model to ~4 bits per weight, trading minimal accuracy for massive size/speed gains |
| **SM87** | Streaming Multiprocessor architecture 8.7 | Refers to the GPU compute capability of the Orin Nano's GPU; binaries are compiled specifically for this architecture |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; `LD_LIBRARY_PATH` includes CUDA libs so `llama-server` can offload to GPU |
| **DNS** | Domain Name System | Pi-hole is the homelab's DNS server; `--accept-dns=false` prevents Tailscale from overriding it |
| **VPN** | Virtual Private Network | Tailscale creates an encrypted mesh VPN connecting all homelab devices regardless of physical location |
| **sysctl** | System Control | Linux kernel parameter interface; used here to enable IP forwarding at the kernel level |
| **systemd** | System Daemon |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:45 PM EST.*
