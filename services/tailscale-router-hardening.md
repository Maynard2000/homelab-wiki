# Tailscale Router Hardening

## Overview

This page documents two Ansible-driven deployments that keep the homelab's network reachable over the Tailscale mesh VPN and provide a fast local LLM for triage and routing decisions. The first hardens Tailscale subnet routing on the Pi-hole node; the second deploys a lightweight Qwen2.5-3B-Instruct model on the Orin Nano edge node.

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
- Fetches the archive to the Ansible control plane via `ansible.builtin.fetch`.

**Phase 2 — Deploy on `orin-nano`:**
- Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`).
- Unarchives the precompiled ARM64 SM87 binaries into `/opt/llama.cpp/build/`.
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/`.
- Installs a systemd unit `raphael-router.service` that launches `llama-server` with:

| Setting | Value |
|---|---|
| Model | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Port | `8085` |
| Context size | `8192` tokens |
| GPU layers | `99` (full offload) |
| Bind | `0.0.0.0` (all interfaces) |

The service runs as user `maynard`, sets `LD_LIBRARY_PATH` to include the CUDA library path, and is configured with `Restart=always` / `RestartSec=5` for automatic recovery.

---

## 2. What Each Service Does in Plain English

### Tailscale Subnet Router (Pi-hole)

Pi-hole sits on the LAN at `192.168.1.2` and also runs a Tailscale client. By enabling IP forwarding and advertising the `192.168.1.0/24` subnet, any device connected to the Tailscale mesh (laptop, phone, remote server) can reach every machine on the local network without a traditional VPN concentrator. The `--accept-dns=false` flag is critical: it ensures Tailscale does not hijack DNS resolution away from Pi-hole, which is the homelab's authoritative DNS sinkhole.

### Tier-0 Router LLM (Orin Nano)

The `raphael-router.service` runs a small but fast language model (Qwen2.5-3B at 4-bit quantization) that acts as a **triage router**. When a request arrives, this model quickly classifies intent or routes the task to the appropriate downstream handler—avoiding expensive calls to larger models for simple decisions. It exposes an OpenAI-compatible API on port `8085`, making it a drop-in replacement for any client expecting a `/v1/completions` endpoint.

### Health Monitoring Integration

The `cluster_health.py` tool in the lab-runner includes a specific check: if `pihole` reports `tailscale: unhealthy`, it fires a push notification titled *"Raphael // Tailscale Alert"* with the message that the subnet route `192.168.1.0/24` has dropped or `tailscaled` is unhealthy. This closes the loop—hardening ensures the route persists, and monitoring alerts if it ever fails.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
┌─────────────┐       ┌──────────────┐       ┌──────────────┐
│  agx-orin   │──────▶│ Control Plane │──────▶│   orin-nano  │
│ (build host)│ fetch │  (Ansible)    │ push  │  (edge node) │
└─────────────┘       └──────────────┘       └──────────────┘
```

1. **Binary packaging** — `agx-orin` compiles `llama.cpp` for ARM64 SM87 (Jetson Orin GPU architecture). The playbook archives and fetches the binaries to the control plane.
2. **Model download** — `orin-nano` pulls the GGUF model directly from `huggingface.co` (300s timeout).
3. **Service activation** — systemd enables and starts `raphael-router.service` immediately after deployment.

### Port & Data Flow Summary

| Node | Service | Port |
|---|---|---|
| `pihole` (`192.168.1.2`) | `tailscaled` | 41641 (WireGuard) |
| `orin-nano` | `raphael-router.service` | 8085 |

### Key File Paths

- `/etc/sysctl.d/99-tailscale.conf` — kernel forwarding persistence
- `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` — route advertisement drop-in
- `/etc/systemd/system/raphael-router.service` — Tier-0 LLM unit
- `/opt/llama.cpp/build/bin/llama-server` — inference binary
- `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` — model weights

### Idempotency & Drift Prevention

Both playbooks are fully idempotent. Re-running `harden-tailscale-router.yml` will not duplicate the drop-in or re-enable forwarding—it simply confirms the desired state. The `notify: Reload systemd` handler ensures that any change to the drop-in triggers a daemon reload without requiring a manual intervention.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **VPN** | Virtual Private Network | Tailscale creates an encrypted mesh VPN so remote devices reach LAN services without port-forwarding. |
| **LAN** | Local Area Network | The `192.168.1.0/24` subnet that Tailscale advertises into the mesh. |
| **DNS** | Domain Name System | Pi-hole is the DNS sinkhole; `--accept-dns=false` prevents Tailscale from overriding it. |
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by `llama.cpp` for efficient CPU/GPU inference.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:22 PM EST.*
