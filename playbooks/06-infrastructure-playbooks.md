# Infrastructure & Service Playbooks

## Overview

The homelab is managed as code through an Ansible-based Infrastructure-as-Code (IaC) repository at `~/homelab-iac`. Playbooks target specific hosts defined in `inventory.ini` and hardware profiles stored under `hardware/` (e.g., `appliance.yaml`, `maynard-z170n-gaming-5.yaml`, `pihole.yaml`). Every change is committed to Git and applied idempotently via `ansible-playbook`. Playbooks are hardware-agnostic, relying on `ansible_facts`, filesystem UUIDs/labels, and capability checks so they survive hardware upgrades and node migrations without edits.

---

## 1. What Is Installed & Configured

| Node / Group | Key Services & Software | Purpose |
|---|---|---|
| **Pi-hole node** | Pi-hole v6 (FTL), Docker, Docker Compose, Tailscale, raphael-tunnel | DNS sinkhole, container host, VPN mesh, reverse tunnel |
| **Appliance (Alpine)** | dnsmasq, iptables, openssh, python3, git, sudo, bash, curl, openssl | Lightweight network appliance / edge node |
| **z170n (GTX 1080 Ti)** | llama-server, Piper training pipeline, Python ML stack | Local LLM inference & voice model training |
| **All nodes** | Cluster-health monitoring (uptime, disk, memory) | Baseline observability |

---

## 2. What Each Service Does (Plain English)

### Pi-hole v6
Network-wide DNS filtering. Blocks ads, trackers, and unwanted domains before they reach any device. Runs as `pihole-FTL` (systemd), with a Docker Compose stack at `/opt/infra/docker-compose.yml` for companion containers. IPv4 forwarding is enabled via sysctl (`/etc/sysctl.d/99-tailscale.conf`) to support Tailscale subnet routing. Custom dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/` via Ansible templating, and local DNS host entries are configured through `pihole-FTL --config dns.hosts`.

### Alpine Appliance
A minimal edge node running OpenRC (not systemd). Provides lightweight DNS via `dnsmasq`, firewall rules via `iptables`, and remote access via `openssh`. The `maynard` user and `wheel` group are granted passwordless sudo. Essential OpenRC services (`sshd`, `acpid`, `syslog`) are enabled and started automatically.

### z170n — Piper Voice Training Pipeline
Deployed via `deploy_raphael_train_z170n.yml`. Creates an isolated Python virtualenv at `/opt/raphael-train/.venv` with the full ML/audio stack (PyTorch Lightning, SpeechBrain, faster-whisper, librosa, demucs, onnxruntime). Clones the Piper repository, installs `piper-train`, builds the `monotonic_align` Cython extension, and downloads a base `en_US-amy-medium` checkpoint for transfer learning. A background runner script (`run_training.sh`) pauses `llama-server` during training to free GPU memory.

### Cluster Health
The `cluster-health.yml` playbook runs against **all** hosts. It collects system uptime, disk usage (`df -h`), and memory usage (`free -h`) as a lightweight observability baseline—no agents or exporters required.

---

## 3. How It Is Deployed & Wired Together

### Service Bring-Up SOP

Every new service follows a standard lifecycle:

1. **Select target node** from inventory (`orin`, `appliance`, `pi4-worker-01`, etc.)
2. **Prepare directory** on the node (e.g., `/opt/<service>`)
3. **Deploy via Ansible** playbook (`~/homelab-iac/playbooks/<service>.yml`)
4. **Start & enable** the service via systemd or OpenRC
5. **Verify** with health checks and log review
6. **Commit** changes to `homelab-iac` and update the wiki

### Key Playbook Details

**`pihole.yml`** handles:
- Installing required packages via `apt`
- Configuring local DNS hosts with `pihole-FTL --config dns.hosts`
- Deploying custom dnsmasq drop-in files to `/etc/dnsmasq.d/` (notifies handler to restart `pihole-FTL`)
- Ensuring `/opt/infra` directory structure (including `/opt/infra/caddy`) with correct ownership

**`appliance.yml`** handles:
- Installing baseline Alpine packages via `community.general.apk`
- Configuring sudoers with `#includedir /etc/sudoers.d` and passwordless sudo for `maynard` and `wheel`
- Enabling OpenRC services: `sshd`, `acpid`, `syslog`

**`deploy_raphael_train_z170n.yml`** handles:
- Installing system build/audio dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`)
- Creating `/opt/raphael-train` directory tree (`work/`, `base_ckpt/`)
- Copying raw dataset, cloning Piper repo, building virtualenv
- Deploying `run_training.sh` wrapper that pauses `llama-server` during GPU training

### OtterWiki Migration

When migrating OtterWiki between nodes:
1. Stop the container on the source (`docker-compose down`)
2. Sync data with `rsync -aHAX --numeric-ids` to the target
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff` dry run, then apply and confirm `http://wiki.home` loads correctly

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:16 PM EST.*
