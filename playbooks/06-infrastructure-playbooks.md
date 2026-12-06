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
A full ML training environment on the GTX 1080 Ti. It clones the Piper repo, builds a Cython extension (`monotonic_align`), downloads a base `en_US-amy-medium` checkpoint, and runs transfer learning on a custom dataset. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU VRAM.

### Alpine Appliance
A minimal edge node running `dnsmasq` for local DNS and `iptables` for firewall rules. Managed via OpenRC services (`sshd`, `acpid`, `syslog`). The `maynard` user and `wheel` group have passwordless sudo for automation.

### Cluster Health
A lightweight playbook (`cluster-health.yml`) that runs against all hosts, collecting uptime, disk usage (`df -h`), and memory usage (`free -h`) for baseline observability.

---

## 3. How It Is Deployed & Wired Together

### Playbook Structure & Execution

All playbooks live under `~/homelab-iac/playbooks/`. They are invoked with:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/<playbook>.yml
```

Dry-run validation uses `--check --diff` before any live apply.

### Pi-hole Node (`pihole.yml`)

| Step | Mechanism | Detail |
|---|---|---|
| Install packages | `apt` | `autossh`, `docker.io`, `docker-compose`, `tailscale` |
| Enable dnsmasq.d loading | `pihole-FTL --config misc.etc_dnsmasq_d true` | Allows drop-in DNS configs |
| Set upstream DNS | `pihole-FTL --config dns.upstreams` | JSON list of upstream resolvers |
| Enable systemd services | `systemd` module | `pihole-FTL`, `docker`, `tailscaled`, `raphael-tunnel` |
| Start Docker Compose stack | `docker-compose up -d --remove-orphans` | Deploys `/opt/infra/docker-compose.yml` |
| Enable IP forwarding | `sysctl` → `/etc/sysctl.d/99-tailscale.conf` | `net.ipv4.ip_forward=1` for Tailscale subnet routing |

### Tier-0 Router (`deploy_tier0_router.yml`)

1. **Download model**: Fetches Qwen2.5-3B-Instruct Q4_K_M GGUF from Hugging Face to `{{ model_dir }}`.
2. **Install systemd unit**: Writes `/etc/systemd/system/raphael-router.service` (starts after `network.target`).
3. **Start service**: The router listens locally and performs fast triage on incoming requests.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

| Step | Detail |
|---|---|
| System deps | `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, `git` |
| Directory structure | `/opt/raphael-train/` with `work/` and `base_ckpt/` subdirs |
| Dataset | Copies `raw_dataset.zip` from control node to z170n |
| Clone Piper | `git clone https://github.com/rhasspy/piper.git` → `/opt/raphael-train/piper` |
| Python venv | Installs `numpy`, `scipy`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime` |
| Build extension | `pip install --no-deps -e .` + `build_monotonic_align.sh` → produces `core.so` |
| Base checkpoint | Downloads `en_US-amy-medium` (epoch=1999, step=164000) via base64-encoded URL |
| Training wrapper | `run_training.sh` pauses `llama-server`, runs training, then resumes inference |

### Alpine Appliance (`appliance.yml`)

- **Package manager**: `community.general.apk` (Alpine's `apk`).
- **Sudoers**: Writes `/etc/sudoers.d/wheel` granting `NOPASSWD: ALL` to `maynard` and `%wheel`.
- **Services**: Enables and starts `sshd`, `acpid`, `syslog` via OpenRC.

### OtterWiki Migration Workflow

When migrating OtterWiki between nodes:

1. Stop container on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `playbooks/otterwiki.yml` and upstream IP in `playbooks/pihole.yml`
4. Verify with `--check --diff`, then apply live
5. Confirm `http://wiki.home` loads correctly before decommissioning old host

### Data Flow Summary

```
Internet → Pi-hole (DNS filtering) → Local network
                                      ↓
                              Tailscale mesh (WireGuard)
                                      ↓
        ┌─────────────────────────────┼─────────────────────────────┐
        ↓                             ↓                             ↓
  Alpine Appliance              z170n (GPU)                  Pi-hole Node
  (dnsmasq, iptables)          (llama-server,               (Docker stack,
                                Piper training)              OtterWiki, etc.)
        ↓                             ↓                             ↓
  Edge routing              Tier-0 Router triage          wiki.home / services
                            → Tier-1/2 execution
```

All configuration is declarative, idempotent, and version-controlled. Changes flow through Git commits → `ansible-playbook --check` → live apply, ensuring the lab state always matches the repository.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:03 UTC.*
