# Infrastructure & Service Playbooks

## Overview

The homelab is managed as code through an Ansible-based Infrastructure-as-Code (IaC) repository at `~/homelab-iac`. Playbooks target specific hosts defined in `inventory.ini` and hardware profiles stored under `hardware/` (e.g., `appliance.yaml`, `maynard-z170n-gaming-5.yaml`, `pihole.yaml`). Every change is committed to Git and applied idempotently via `ansible-playbook`. Playbooks are hardware-agnostic, relying on `ansible_facts`, filesystem UUIDs/labels, and capability checks so they survive hardware upgrades and node migrations without edits.

---

## 1. What Is Installed & Configured

| Host / Group | Key Services & Software | Purpose |
|---|---|---|
| **Pi-hole node** | Pi-hole v6 (FTL), Docker, Docker Compose, Tailscale, raphael-tunnel | DNS sinkhole, container host, VPN mesh, reverse tunnel |
| **Appliance (Alpine)** | dnsmasq, iptables, openssh, python3, git, sudo, bash, curl, openssl | Lightweight network appliance / edge node |
| **z170n (GTX 1080 Ti)** | llama-server, Piper training pipeline, Python ML stack | Local LLM inference & voice model training |
| **Tier-0 Router node** | Qwen2.5-3B-Instruct Q4_K_M GGUF, raphael-router.service | Fast local LLM triage/routing |
| **All nodes** | Cluster-health monitoring (uptime, disk, memory) | Baseline observability |

---

## 2. What Each Service Does (Plain English)

### Pi-hole v6
Network-wide DNS filtering. Blocks ads, trackers, and unwanted domains before they reach any device. Runs as `pihole-FTL` (systemd), with a Docker Compose stack at `/opt/infra/docker-compose.yml` for companion containers. IPv4 forwarding is enabled via sysctl (`/etc/sysctl.d/99-tailscale.conf`) to support Tailscale subnet routing.

### Appliance (Alpine)
A minimal edge node running `dnsmasq` for local DNS and `iptables` for firewall rules. OpenRC services (`sshd`, `acpid`, `syslog`) are enabled at boot. The `maynard` user and `wheel` group have passwordless sudo for remote management.

### z170n — Piper Voice Training Pipeline
Deployed via `deploy_raphael_train_z170n.yml`. Creates `/opt/raphael-train/` with an isolated Python venv, clones the Piper repo, installs the full ML/audio stack (PyTorch, librosa, faster-whisper, speechbrain, demucs, onnxruntime), downloads a base `en_US-amy-medium` checkpoint, and deploys a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU memory.

### Tier-0 Router
Deployed via `deploy_tier0_router.yml`. Downloads the Qwen2.5-3B-Instruct Q4_K_M GGUF model and configures `raphael-router.service` as a systemd unit for fast local LLM triage and request routing.

### Cluster Health
`cluster-health.yml` runs against **all** hosts. It checks uptime, disk usage (`df -h`), and memory (`free -h`), providing a quick observability snapshot without installing any agent.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

1. **Inventory & Hardware Profiles** — `inventory.ini` maps hostnames to IPs; `hardware/*.yaml` files describe each node's capabilities.
2. **Idempotent Application** — `ansible-playbook -i ~/homelab-iac/inventory.ini <playbook>.yml` applies changes. Use `--check --diff` for dry runs.
3. **Git as Source of Truth** — Every change is committed; rollbacks are `git revert` + re-apply.

### Key Systemd Units (Pi-hole Node)

The `pihole.yml` playbook ensures these services are enabled and started:

- `pihole-FTL` — DNS filtering daemon
- `docker` — Container runtime
- `tailscaled` — VPN mesh daemon
- `raphael-tunnel` — Reverse tunnel service

After systemd services are up, the playbook runs `docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans` to start the container stack.

### Appliance Services (OpenRC)

The `appliance.yml` playbook enables and starts:

- `sshd` — Remote access
- `acpid` — Power event handling
- `syslog` — System logging

### Data Flow: OtterWiki Migration

When migrating OtterWiki to a new node:

1. Stop the container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply and confirm `http://wiki.home` loads correctly

### z170n Training Pipeline Wiring

- **Directory**: `/opt/raphael-train/` (work, base_ckpt, piper repo)
- **Venv**: `/opt/raphael-train/.venv` with full ML stack
- **GPU Coordination**: `run_training.sh` pauses `llama-server` before training, resumes after
- **Checkpoint**: Base model downloaded from HuggingFace (`rhasspy/piper-checkpoints`)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-08 11:47 PM EST.*
