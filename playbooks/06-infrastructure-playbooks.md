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

All playbooks live under `~/homelab-iac/playbooks/`. Each targets a host group from `inventory.ini` and runs with `become: true` (root).

| Playbook | Target Host | Key Actions |
|---|---|---|
| `pihole.yml` | Pi-hole node | Enables systemd units (`pihole-FTL`, `docker`, `tailscaled`, `raphael-tunnel`), runs `docker-compose up -d`, sets sysctl for IP forwarding |
| `appliance.yml` | Appliance (Alpine) | Installs packages via `apk`, configures passwordless sudo, enables OpenRC services (`sshd`, `acpid`, `syslog`) |
| `deploy_tier0_router.yml` | z170n | Downloads Qwen2.5-3B GGUF model, installs `raphael-router.service` systemd unit |
| `deploy_raphael_train_z170n.yml` | z170n | Installs build deps, clones Piper repo, creates venv, installs ML stack, builds Cython extension, downloads checkpoint, deploys training wrapper |
| `cluster-health.yml` | All nodes | Gathers uptime, disk usage (`df -h`), and memory usage (`free -h`) |

### 3.2 Systemd Units & Ports

| Unit / Service | Node | Role |
|---|---|---|
| `pihole-FTL.service` | Pi-hole | DNS resolution engine (port 53) |
| `docker.service` | Pi-hole | Container runtime |
| `tailscaled.service` | Pi-hole | WireGuard VPN mesh daemon |
| `raphael-tunnel.service` | Pi-hole | Reverse SSH tunnel via autossh |
| `raphael-router.service` | z170n | Tier-0 LLM triage router (Qwen2.5-3B) |
| `sshd`, `acpid`, `syslog` | Appliance | OpenRC baseline services |

### 3.3 Docker Compose Stack

The Pi-hole node runs a Compose stack at `/opt/infra/docker-compose.yml`. The playbook ensures it is up with `--remove-orphans` and only reports a change when containers are actually created, recreated, or started. OtterWiki is also managed via its own Compose file at `/opt/otterwiki/docker-compose.yml`.

### 3.4 Data Flow: Tier-0 Triage → Execution

The end-to-end pipeline flows as:

**Ingress → Tier-0 Triage (Qwen2.5-3B router) → Tier-1/Tier-2 Execution → Tool Loop → Git Commit/Push → Incremental SHA-256 RAG Sync → OtterWiki Curation**

The Tier-0 router (`router_triage.py`) receives incoming requests and routes them to the appropriate tier or tool. The web interface (`web.py`) serves as the entry point.

### 3.5 Hardware-Agnostic Design

Playbooks use Ansible `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits. The `hardware_inventory` and `discover_nodes` scripts serve as the sole source of truth for live hardware specs.

### 3.6 OtterWiki Migration Workflow

When migrating OtterWiki between nodes:
1. Stop the container on the source node (`docker-compose down`)
2. Sync data with `rsync -aHAX --numeric-ids` to the target
3. Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`
4. Verify with `--check --diff` before applying, then confirm `http://wiki.home` loads correctly

### 3.7 Training Pipeline on z170n

The Piper training pipeline deploys a background runner wrapper (`run_training.sh`) that pauses `llama-server` during training to free GPU memory. The venv at `/opt/raphael-train/.venv` isolates all ML dependencies (PyTorch, librosa, faster-whisper, speechbrain, demucs, onnxruntime). The raw dataset is copied from the control node to `/opt/raphael-train/raw_dataset.zip`, and the base checkpoint (`en_US-amy-medium`) is downloaded from HuggingFace for transfer learning.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:25 AM EST.*
