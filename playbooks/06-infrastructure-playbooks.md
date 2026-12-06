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

All playbooks live under `~/homelab-iac/playbooks/` and are invoked against hosts declared in `inventory.ini`:

```
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/<playbook>.yml
```

Before any live apply, changes are validated with `--check --diff` to preview what would change without touching the target.

### 3.2 Pi-hole Node (`pihole.yml`)

The Pi-hole playbook ensures four core systemd services are enabled and running on boot:

| Service | Role |
|---|---|
| `pihole-FTL` | DNS sinkhole engine |
| `docker` | Container runtime |
| `tailscaled` | VPN mesh daemon |
| `raphael-tunnel` | Reverse SSH tunnel |

After systemd services are up, the playbook runs `docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans` to bring the full container stack online. It also sets `net.ipv4.ip_forward=1` via a sysctl drop-in at `/etc/sysctl.d/99-tailscale.conf` so Tailscale can route subnets through this node.

### 3.3 Appliance Node (`appliance.yml`)

The Alpine appliance is provisioned with a minimal package set (dnsmasq, iptables, openssh, python3, git, sudo, and supporting tools) via `community.general.apk`. It configures passwordless sudo for the `maynard` user and `wheel` group, then enables three OpenRC services: `sshd`, `acpid`, and `syslog`.

### 3.4 Tier-0 Router (`deploy_tier0_router.yml`)

This playbook downloads the Qwen2.5-3B-Instruct Q4_K_M GGUF model from Hugging Face into a designated model directory, then installs a systemd unit at `/etc/systemd/system/raphael-router.service`. The unit is configured to start after `network.target` and runs the llama-server binary for fast local triage.

### 3.5 Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

The z170n training playbook performs a multi-step deployment:

1. **System deps** — installs ffmpeg, espeak-ng, libsndfile, python3-venv, build-essential, git, and friends via `apt`.
2. **Directory scaffold** — creates `/opt/raphael-train/` with `work/` and `base_ckpt/` subdirectories.
3. **Dataset copy** — transfers `raw_dataset.zip` from the control node to z170n.
4. **Repo clone** — pulls `https://github.com/rhasspy/piper.git` into `/opt/raphael-train/piper`.
5. **Python venv** — creates an isolated virtualenv and installs the full ML stack (PyTorch, librosa, faster-whisper, speechbrain, demucs, onnxruntime, etc.).
6. **Cython build** — installs `piper-train` in editable mode and compiles the `monotonic_align` C extension.
7. **Checkpoint download** — fetches the `en_US-amy-medium` base checkpoint for transfer learning.
8. **Runner script** — deploys `run_training.sh`, which pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### 3.6 Cluster Health (`cluster-health.yml`)

A lightweight playbook targeting `hosts: all` that runs `uptime`, `df -h`, and `free -h` on every node and prints the results. This provides a quick baseline snapshot of the fleet's status.

### 3.7 OtterWiki Migration Workflow

When migrating OtterWiki to a new node, the documented procedure is:

1. Stop the container on the source (`docker-compose down`).
2. Rsync `/opt/otterwiki/app-data/` to the target with `rsync -aHAX --numeric-ids`.
3. Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`.
4. Validate with `--check --diff`, apply, then verify `http://wiki.home` loads correctly before cleaning up the old host.

### 3.8 Hardware-Agnostic Design

Playbooks are written to survive hardware changes. They rely on `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) rather than hardcoded device paths or hostnames. The `hardware_inventory` and `discover_nodes` scripts serve as the sole source of truth for live hardware specs.

### 3.9 Data Flow Summary

```
Internet → Pi-hole (DNS filtering) → Local network
                                    ↘ Tailscale mesh → All nodes
Docker Compose stack → OtterWiki (wiki.home) + other services
raphael-tunnel → Reverse SSH → External access
Tier-0 Router (z170n) → Request triage → Tier-1/Tier-2 execution
Piper pipeline (z170n) → Voice model training → Deployed model
```

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:41 UTC.*
