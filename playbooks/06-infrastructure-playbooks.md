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

### Playbook Structure & Execution

All playbooks live under `~/homelab-iac/playbooks/` and are invoked with:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/<playbook>.yml
```

Before any live apply, changes are validated with `--check --diff` to preview idempotent deltas.

### Pi-hole Node (`pihole.yml`)

The Pi-hole playbook ensures four core systemd services are enabled and running:

| Service | Unit Name | Role |
|---|---|---|
| Pi-hole FTL | `pihole-FTL` | DNS engine |
| Docker | `docker` | Container runtime |
| Tailscale | `tailscaled` | VPN mesh daemon |
| Reverse tunnel | `raphael-tunnel` | External connectivity |

After services are up, the playbook runs `docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans` to bring the full container stack online. It also sets `net.ipv4.ip_forward=1` via `ansible.posix.sysctl` writing to `/etc/sysctl.d/99-tailscale.conf`, enabling Tailscale subnet routing.

### Appliance (`appliance.yml`)

Targets the `appliance` host group. Uses `community.general.apk` (Alpine package manager) to install a minimal set of packages: `dnsmasq`, `iptables`, `openssh`, `python3`, `git`, `sudo`, and supporting tools. Configures passwordless sudo for `maynard` and the `wheel` group via `/etc/sudoers.d/wheel`. Enables OpenRC services: `sshd`, `acpid`, `syslog`.

### Tier-0 Router (`deploy_tier0_router.yml`)

Downloads the Qwen2.5-3B-Instruct Q4_K_M GGUF model from Hugging Face to a configurable `model_dir`, owned by user `maynard`. Then installs a systemd unit at `/etc/systemd/system/raphael-router.service` that starts after `network.target`. This service runs `llama-server` locally for fast triage.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

A multi-step pipeline targeting the `z170n` host:

1. **System deps** — installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`, `python3-venv`, etc. via `apt`.
2. **Directory structure** — creates `/opt/raphael-train/` with `work/` and `base_ckpt/` subdirectories.
3. **Dataset copy** — transfers `raw_dataset.zip` from the control node.
4. **Clone Piper** — `git clone` from `github.com/rhasspy/piper` (master branch).
5. **Python venv** — creates `/opt/raphael-train/.venv` and installs the full ML stack: `numpy`, `scipy`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`.
6. **Build Cython extension** — runs `build_monotonic_align.sh` to compile `core.so` (idempotent via `creates:` guard).
7. **Download checkpoint** — fetches `en_US-amy-medium` base checkpoint via base64-encoded URL.
8. **Deploy runner script** — writes `run_training.sh` that pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### Cluster Health (`cluster-health.yml`)

Runs on `hosts: all`. Gathers facts, then executes `uptime`, `df -h`, and `free -h` on every node, displaying results via `debug` tasks. Read-only—no changes made.

### OtterWiki Migration (`migrate-otterwiki.md`)

Documents the procedure for moving OtterWiki between nodes: stop the container, `rsync -aHAX --numeric-ids` the app-data directory, update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, verify with `--check --diff`, then confirm `http://wiki.home` loads before cleaning up the old host.

### Design Principles

- **Hardware-agnostic playbooks:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware swaps without edits.
- **Idempotency:** Every task uses `creates:`, `changed_when:`, or state-based modules to ensure repeated runs produce no unintended changes.
- **Git as source of truth:** All playbook changes are committed and pushed via `git_sync` before and after application.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:06 PM EST.*
