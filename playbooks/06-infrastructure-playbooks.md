# Infrastructure & Service Playbooks

## Overview

The homelab is managed as code through an Ansible-based Infrastructure-as-Code (IaC) repository at `~/homelab-iac`. Playbooks target specific hosts defined in `inventory.ini` and hardware profiles stored under `hardware/` (e.g., `appliance.yaml`, `maynard-z170n-gaming-5.yaml`, `pihole.yaml`). Every change is committed to Git and applied idempotently via `ansible-playbook`.

---

## 1. What Is Installed & Configured

| Host / Group | Key Services & Software | Purpose |
|---|---|---|
| **Pi-hole node** | Pi-hole v6 (FTL), Docker, Docker Compose, Tailscale, autossh, raphael-tunnel | DNS sinkhole, container host, VPN mesh, reverse tunnel |
| **Appliance (Alpine)** | dnsmasq, iptables, openssh, python3, git, sudo | Lightweight network appliance / edge node |
| **z170n (GTX 1080 Ti)** | llama-server, Piper training pipeline, Python ML stack (PyTorch, librosa, faster-whisper, speechbrain) | Local LLM inference & voice model training |
| **All nodes** | Cluster-health monitoring (uptime, disk, memory) | Baseline observability |

---

## 2. What Each Service Does (Plain English)

### Pi-hole v6
Network-wide DNS filtering. Blocks ads, trackers, and unwanted domains before they ever reach a device. Configured with custom upstream DNS servers and enabled to load drop-in configs from `/etc/dnsmasq.d`.

### Docker & Docker Compose
Container runtime on the Pi-hole node. Hosts the `/opt/infra/docker-compose.yml` stack (including OtterWiki and other services). Compose manages multi-container apps declaratively.

### Tailscale
Zero-config WireGuard VPN mesh. Enables secure, private networking between all lab nodes regardless of physical location. IPv4 forwarding is enabled (`net.ipv4.ip_forward=1` via `/etc/sysctl.d/99-tailscale.conf`) to allow subnet routing through the Pi-hole node.

### raphael-tunnel
A systemd-managed reverse tunnel service (via autossh) that exposes lab services to external access or centralises connectivity.

### Raphael Tier-0 Router
A fast local LLM (Qwen2.5-3B-Instruct, Q4_K_M GGUF) running as `raphael-router.service`. It performs initial request triage—routing incoming tasks to the appropriate tier or tool—before heavier processing begins.

### Piper Voice Training Pipeline (z170n)
A full ML training environment on the GTX 1080 Ti. It clones the Piper repo, builds a Cython extension (`monotonic_align`), downloads a base `en_US-amy-medium` checkpoint, and runs transfer learning on a custom dataset.

---

## 3. How It Is Deployed & Wired Together

### 3.1 Playbook Execution Model

All playbooks live under `~/homelab-iac/playbooks/` and are invoked with:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/<playbook>.yml
```

Playbooks are idempotent—safe to re-run. Use `--check --diff` for dry-run validation before applying live changes.

### 3.2 Pi-hole Node (`pihole.yml`)

The Pi-hole playbook ensures four core systemd services are enabled and running:

| Service | Unit Name | Role |
|---|---|---|
| Pi-hole FTL | `pihole-FTL` | DNS filtering engine |
| Docker | `docker` | Container runtime |
| Tailscale | `tailscaled` | VPN mesh daemon |
| Reverse tunnel | `raphael-tunnel` | External connectivity via autossh |

After services are up, the playbook runs `docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans` to ensure the full container stack (OtterWiki, etc.) is running. It also sets `net.ipv4.ip_forward=1` via a sysctl drop-in at `/etc/sysctl.d/99-tailscale.conf` to enable Tailscale subnet routing.

### 3.3 Alpine Appliance (`appliance.yml`)

Targets the `appliance` host group. Installs baseline packages via `apk` (dnsmasq, iptables, openssh, python3, git, sudo, and utilities). Configures passwordless sudo for the `maynard` user and `wheel` group. Enables and starts OpenRC services: `sshd`, `acpid`, and `syslog`.

### 3.4 Tier-0 Router (`deploy_tier0_router.yml`)

Downloads the Qwen2.5-3B-Instruct Q4_K_M GGUF model from Hugging Face to a designated model directory. Then installs a systemd unit at `/etc/systemd/system/raphael-router.service` that runs `llama-server` with the model, performing fast local triage of incoming requests.

### 3.5 Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

A multi-step deployment targeting the `z170n` host:

1. **System deps:** Installs ffmpeg, espeak-ng, libsndfile, python3-venv, build-essential, git via `apt`.
2. **Directory structure:** Creates `/opt/raphael-train/` with `work/` and `base_ckpt/` subdirectories.
3. **Dataset copy:** Pushes `raw_dataset.zip` from the control node to z170n.
4. **Piper clone:** Clones `https://github.com/rhasspy/piper.git` into `/opt/raphael-train/piper`.
5. **Python venv:** Creates an isolated virtualenv at `/opt/raphael-train/.venv` and installs the full ML stack (PyTorch, librosa, faster-whisper, speechbrain, demucs, onnxruntime, etc.).
6. **Cython build:** Installs `piper-train` in editable mode and compiles the `monotonic_align` C extension.
7. **Checkpoint download:** Fetches the `en_US-amy-medium` base checkpoint for transfer learning.
8. **Training wrapper:** Deploys `run_training.sh` which pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### 3.6 Cluster Health (`cluster-health.yml`)

Runs against `hosts: all`. Gathers facts, then checks system uptime (`uptime`), disk usage (`df -h`), and memory usage (`free -h`), displaying results via `debug` tasks. Provides a quick observability snapshot across the entire fleet.

### 3.7 OtterWiki Migration (`migrate-otterwiki.md`)

Documents the procedure for moving OtterWiki between nodes: stop the container, rsync `/opt/otterwiki/app-data/` with `--numeric-ids`, update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, verify with `--check --diff`, then confirm `http://wiki.home` loads before cleaning up.

### 3.8 Data Flow Summary

```
Internet → Pi-hole (DNS filtering) → Local network
                                      ↓
                              Tailscale mesh (VPN)
                                      ↓
         ┌────────────────────────────┼────────────────────────────┐
         ↓                            ↓                            ↓
   Appliance (edge)          Pi-hole node (Docker)         z170n (GPU)
   dnsmasq/iptables          OtterWiki, services           llama-server (Tier-0)
                             raphael-tunnel                Piper training
```

All nodes are governed by the same IaC repo, ensuring reproducible, version-controlled infrastructure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:36 PM EST.*
