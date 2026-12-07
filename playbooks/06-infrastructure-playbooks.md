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

All playbooks live under `~/homelab-iac/playbooks/`. Each targets a host group from `inventory.ini` and runs with `become: true` (root privileges). Key playbooks:

| Playbook | Target | Role |
|---|---|---|
| `pihole.yml` | Pi-hole node | Core services, Docker Compose stack, sysctl tuning |
| `appliance.yml` | Alpine appliance | Baseline packages, sudoers, OpenRC services |
| `deploy_tier0_router.yml` | z170n | Download Qwen2.5-3B GGUF, install `raphael-router.service` |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper training pipeline |
| `cluster-health.yml` | All nodes | Uptime, disk, memory checks |
| `otterwiki.yml` | Pi-hole node | OtterWiki container deployment |

### 3.2 Pi-hole Node — Service Wiring

The `pihole.yml` playbook ensures four systemd units are enabled and started:

```
pihole-FTL · docker · tailscaled · raphael-tunnel
```

After services are up, it runs:

```bash
docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans
```

This brings up the full container stack (OtterWiki, etc.) declaratively. The `--remove-orphans` flag cleans up containers no longer defined in the compose file.

IPv4 forwarding is set via `ansible.posix.sysctl` to `/etc/sysctl.d/99-tailscale.conf`, enabling Tailscale subnet routing so other devices on the LAN can reach services behind the Pi-hole node.

### 3.3 Alpine Appliance — Minimal Edge Node

The `appliance.yml` playbook installs a lean package set via `community.general.apk` (Alpine's package manager): `dnsmasq`, `iptables`, `openssh`, `python3`, `git`, `sudo`, and supporting tools. It configures passwordless sudo for the `maynard` user and `wheel` group, then enables three OpenRC services:

- **sshd** — remote access
- **acpid** — ACPI event handling (power buttons, lid events)
- **syslog** — system logging

No Docker or container runtime is installed here; this node serves as a lightweight network edge.

### 3.4 Tier-0 Router Deployment

The `deploy_tier0_router.yml` playbook downloads the Qwen2.5-3B-Instruct Q4_K_M GGUF model from Hugging Face to a configurable `model_dir`, owned by user `maynard`. It then installs a systemd unit at `/etc/systemd/system/raphael-router.service`:

```ini
[Unit]
Description=Raphael Tier-0 Fast Triage Router (Qwen2.5-3B)
After=network.target
```

This service runs `llama-server` locally, providing fast initial request triage before heavier tier processing.

### 3.5 Piper Training Pipeline (z170n)

The `deploy_raphael_train_z170n.yml` playbook orchestrates a multi-step ML pipeline:

1. **System deps** — installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`, and Python dev headers via `apt`.
2. **Directory structure** — creates `/opt/raphael-train/` with `work/` and `base_ckpt/` subdirectories.
3. **Dataset copy** — transfers `raw_dataset.zip` from the control node to z170n.
4. **Piper clone** — clones `https://github.com/rhasspy/piper.git` (master branch).
5. **Python venv** — creates an isolated virtualenv at `/opt/raphael-train/.venv` and installs the full ML stack: `numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`.
6. **Cython build** — installs `piper-train` in editable mode and compiles the `monotonic_align` C extension (idempotent via `creates:` guard).
7. **Checkpoint download** — fetches the `en_US-amy-medium` base checkpoint (epoch 1999, step 164000) for transfer learning.
8. **Training wrapper** — deploys `run_training.sh`, which pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### 3.6 Cluster Health Monitoring

The `cluster-health.yml` playbook runs against `hosts: all` and gathers three metrics on every node:

| Check | Command | Output |
|---|---|---|
| Uptime | `uptime` | System load and uptime duration |
| Disk usage | `df -h` | Mounted filesystem usage |
| Memory usage | `free -h` | RAM and swap consumption |

All tasks use `changed_when: false` to remain read-only and idempotent.

### 3.7 OtterWiki Migration Workflow

When migrating OtterWiki between nodes, the documented procedure is:

1. Stop the container on the source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data with `rsync -aHAX --numeric-ids` to preserve container UIDs/GIDs
3. Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`
4. Verify with `ansible-playbook --check --diff` before applying live
5. Confirm `http://wiki.home` loads correctly, then clean up the old host

### 3.8 Design Principles

Playbooks are written to be **hardware-agnostic** where possible, using Ansible `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades and node migrations without edits. The `hardware_inventory` and `discover_nodes` modules serve as the sole source of truth for live hardware specs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:47 AM EST.*
