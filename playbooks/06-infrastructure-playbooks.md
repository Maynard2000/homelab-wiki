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
A minimal edge node running OpenRC. Provides lightweight DNS via `dnsmasq`, firewall rules via `iptables`, and remote access via `openssh`. The `maynard` user and `wheel` group are granted passwordless sudo. Essential OpenRC services (`sshd`, `acpid`, `syslog`) are enabled and started on boot.

### z170n — Piper Voice Training Pipeline
Deployed to `/opt/raphael-train` on the z170n node (GTX 1080 Ti). This pipeline fine-tunes a Piper TTS voice model using transfer learning from a pre-trained `en_US-amy-medium` checkpoint. It installs a full Python ML stack (PyTorch Lightning, SpeechBrain, faster-whisper, librosa, demucs) inside an isolated virtualenv. A background runner script (`run_training.sh`) pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### Cluster Health
A lightweight playbook (`cluster-health.yml`) runs against **all** inventory hosts. It collects system uptime, disk usage (`df -h`), and memory usage (`free -h`) and prints them via `debug` output—providing a quick observability snapshot without any persistent monitoring stack.

---

## 3. How It Is Deployed & Wired Together

### Service Bring-Up SOP

Every new service follows a standard lifecycle:

1. **Select target node** from inventory (`orin`, `appliance`, `pi4-worker-01`, etc.).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start & enable** the service using systemd or OpenRC.
5. **Verify** with health checks and log review; rollback if needed.
6. **Commit** changes to `homelab-iac` and update the wiki.

### Key Playbook Details

**`pihole.yml`**
- Installs required packages via `apt`.
- Configures local DNS hosts with `pihole-FTL --config dns.hosts`.
- Deploys custom dnsmasq drop-in files to `/etc/dnsmasq.d/` (notifies handler to restart `pihole-FTL`).
- Ensures `/opt/infra` directory structure exists (owned by `tunnel_user`), including `/opt/infra/caddy`.

**`appliance.yml`**
- Installs baseline Alpine packages via `community.general.apk`.
- Configures `/etc/sudoers.d/wheel` for passwordless sudo (`maynard` and `%wheel`).
- Enables and starts OpenRC services: `sshd`, `acpid`, `syslog`.

**`deploy_raphael_train_z170n.yml`**
- Installs system dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`, etc.).
- Creates `/opt/raphael-train` directory tree (`work/`, `base_ckpt/`).
- Copies raw dataset zip, clones the Piper repo, builds a Python virtualenv with the full ML stack.
- Installs `piper-train` and compiles the `monotonic_align` Cython extension.
- Downloads the base `en_US-amy-medium` checkpoint for transfer learning.
- Deploys `run_training.sh` wrapper that pauses `llama-server` during training.

**`cluster-health.yml`**
- Targets `hosts: all` with `gather_facts: yes`.
- Runs `uptime`, `df -h`, `free -h` and displays results via `debug`.

### OtterWiki Migration

When migrating OtterWiki between nodes:

1. Stop the container on the source (`docker-compose down`).
2. Sync app data with `rsync -aHAX --numeric-ids` to the target.
3. Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`.
4. Verify with `--check --diff` dry run, then apply and confirm `http://wiki.home` loads correctly.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:57 AM EST.*
