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

### 3.1 Ansible Playbook Structure

All playbooks live under `~/homelab-iac/playbooks/` and are invoked against hosts in `inventory.ini`:

```
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/<playbook>.yml
```

Before any live apply, changes are validated with `--check --diff` to preview idempotent diffs without touching the target.

### 3.2 Pi-hole Node (`pihole.yml`)

The Pi-hole playbook ensures four core systemd services are enabled and started:

| Service | Unit Name | Role |
|---|---|---|
| Pi-hole FTL | `pihole-FTL` | DNS sinkhole engine |
| Docker | `docker` | Container runtime |
| Tailscale | `tailscaled` | VPN mesh daemon |
| Reverse tunnel | `raphael-tunnel` | External connectivity via autossh |

After services are up, the playbook runs `docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans` to ensure the full container stack (OtterWiki, etc.) is running. It also sets `net.ipv4.ip_forward=1` via a sysctl drop-in at `/etc/sysctl.d/99-tailscale.conf` to enable Tailscale subnet routing.

### 3.3 Alpine Appliance (`appliance.yml`)

Targets the `appliance` host group. Uses `community.general.apk` to install a minimal package set (dnsmasq, iptables, openssh, python3, git, sudo, and friends). Configures passwordless sudo for the `maynard` user and `wheel` group via `/etc/sudoers.d/wheel`. Enables OpenRC services: `sshd`, `acpid`, and `syslog`.

### 3.4 Tier-0 Router (`deploy_tier0_router.yml`)

Downloads the Qwen2.5-3B-Instruct Q4_K_M GGUF model from Hugging Face into a configurable `model_dir`, owned by `maynard`. Then installs a systemd unit at `/etc/systemd/system/raphael-router.service` that starts after `network.target`. This service runs `llama-server` locally to provide fast LLM triage.

### 3.5 Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

A multi-step playbook targeting `z170n`:

1. **System deps** — installs ffmpeg, espeak-ng, libsndfile, python3-venv, build-essential, git, etc. via `apt`.
2. **Directory structure** — creates `/opt/raphael-train/` with `work/` and `base_ckpt/` subdirs.
3. **Dataset copy** — copies `raw_dataset.zip` from the control node to z170n.
4. **Piper clone** — clones `https://github.com/rhasspy/piper.git` into `/opt/raphael-train/piper`.
5. **Python venv** — creates `/opt/raphael-train/.venv` and installs the full ML stack (PyTorch, librosa, faster-whisper, speechbrain, demucs, onnxruntime, etc.).
6. **Cython build** — installs `piper-train` in editable mode and compiles the `monotonic_align` C extension.
7. **Checkpoint download** — fetches the `en_US-amy-medium` base checkpoint for transfer learning.
8. **Training wrapper** — deploys `run_training.sh` which pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### 3.6 Cluster Health (`cluster-health.yml`)

Runs on `hosts: all`. Gathers facts, then executes `uptime`, `df -h`, and `free -h` on every node, printing results via `debug`. This provides a quick observability snapshot across the entire fleet.

### 3.7 OtterWiki Migration (`migrate-otterwiki.md`)

Documents the procedure for moving OtterWiki between nodes: stop the container, `rsync -aHAX --numeric-ids` the app-data directory, update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, verify with `--check --diff`, apply, confirm `http://wiki.home` loads, then clean up the old host.

### 3.8 Data Flow Summary

```
Internet → Pi-hole (DNS filtering) → Local network
                                      ↓
                              Tailscale mesh (VPN)
                                      ↓
                    ┌─────────────────────────────────┐
                    │  Pi-hole node                    │
                    │  ├─ Docker Compose stack         │
                    │  │  ├─ OtterWiki (wiki.home)    │
                    │  │  └─ Other services           │
                    │  ├─ raphael-tunnel (autossh)    │
                    │  └─ Tailscale subnet routing    │
                    └─────────────────────────────────┘
                                      ↓
                    ┌─────────────────────────────────┐
                    │  z170n (GTX 1080 Ti)            │
                    │  ├─ raphael-router.service      │
                    │  │  └─ llama-server (Qwen2.5-3B)│
                    │  └─ Piper training pipeline     │
                    └─────────────────────────────────┘
                                      ↓
                    ┌─────────────────────────────────┐
                    │  Alpine Appliance               │
                    │  ├─ dnsmasq (local DNS)         │
                    │  └─ iptables (firewall)         │
                    └─────────────────────────────────┘
```

All configuration is declarative, idempotent, and version-controlled. Changes flow through Git → `ansible-playbook --check --diff` → live apply, ensuring the lab never drifts from its documented state.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:39 UTC.*
