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
A minimal edge node running OpenRC (not systemd). Provides DNS via `dnsmasq`, firewall rules via `iptables`, and remote access via `openssh`. The `maynard` user and `wheel` group are granted passwordless sudo. Essential OpenRC services (`sshd`, `acpid`, `syslog`) are enabled and started on boot.

### z170n — Piper Voice Training Pipeline
A GPU-accelerated machine-learning workstation. The `deploy_raphael_train_z170n.yml` playbook sets up an isolated Python virtualenv at `/opt/raphael-train/.venv` with the full ML/audio stack (PyTorch Lightning, SpeechBrain, faster-whisper, librosa, demucs, onnxruntime). It clones the Piper repository, builds the `monotonic_align` Cython extension, downloads a base `en_US-amy-medium` checkpoint for transfer learning, and deploys a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU VRAM.

### Cluster Health
A lightweight playbook (`cluster-health.yml`) runs against **all** hosts. It collects system uptime, disk usage (`df -h`), and memory usage (`free -h`) and prints them via `debug` output — a quick observability baseline with no external dependencies.

---

## 3. How It Is Deployed & Wired Together

### Service Bring-Up SOP
Every new service follows a standard runbook:

1. **Select target node** from inventory (`appliance`, `pi4-worker-01`, etc.).
2. **Create directory** on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start & enable** the service using systemd or OpenRC.
5. **Verify** — health check, log review, rollback if needed.
6. **Post-deploy hygiene** — commit to `homelab-iac`, update wiki.

### Key Playbook → Node Mapping

| Playbook | Target Hosts | Init System |
|---|---|---|
| `pihole.yml` | Pi-hole node | systemd |
| `appliance.yml` | Appliance | OpenRC |
| `deploy_raphael_train_z170n.yml` | z170n | systemd |
| `cluster-health.yml` | All nodes | N/A (read-only) |

### Data Flows & Wiring

- **Pi-hole → dnsmasq drop-ins:** Ansible copies templated config files to `/etc/dnsmasq.d/`, then notifies a handler to restart `pihole-FTL`.
- **Pi-hole → DNS host entries:** The playbook calls `pihole-FTL --config dns.hosts` with a JSON list, bypassing manual UI edits.
- **Pi-hole → `/opt/infra` structure:** Directories for Caddy and companion containers are created with ownership set to `tunnel_user`.
- **z170n training pipeline:** Raw dataset is copied from the control node (`/tmp/raw_dataset.zip`), cloned into `/opt/raphael-train/piper`, and a base checkpoint is downloaded via a base64-encoded URL. The `run_training.sh` wrapper detects a running `llama-server`, pauses it, runs training, then resumes inference.
- **Appliance sudo config:** `/etc/sudoers.d/wheel` is deployed with `visudo` validation to prevent syntax errors.

### Recent Changes (Git Log Highlights)

- **`reset_sandbox` tool added** — verified immutable overlayroot reset, wired into the mutating-tools confirmation gate with inventory path validation and boot-timestamp verification.
- **`pi4-worker-01` renamed to `worker-01`** across telemetry metadata, triage, and inventory.
- **180s background hang-watchdog** integrated into task heartbeats and the ticket engine.
- **`create_tool` hardened** — fence/think stripping and syntax retry logic improved for reliability.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:19 AM EST.*
