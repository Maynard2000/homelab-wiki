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

All playbooks live under `~/homelab-iac/playbooks/`. Each targets a host group from `inventory.ini` and runs with `become: true` (root privileges).

| Playbook File | Target Host(s) | Key Actions |
|---|---|---|
| `pihole.yml` | Pi-hole node | Enables `pihole-FTL`, `docker`, `tailscaled`, `raphael-tunnel` via systemd; runs `docker-compose up -d`; sets `net.ipv4.ip_forward=1` |
| `appliance.yml` | Appliance (Alpine) | Installs packages via `apk`; configures passwordless sudo for `maynard` and `wheel`; enables `sshd`, `acpid`, `syslog` via OpenRC |
| `deploy_tier0_router.yml` | z170n | Downloads Qwen2.5-3B GGUF model; installs `raphael-router.service` systemd unit |
| `deploy_raphael_train_z170n.yml` | z170n | Installs system deps (ffmpeg, espeak-ng, libsndfile); creates `/opt/raphael-train` venv; clones Piper repo; installs ML stack; builds `monotonic_align`; downloads base checkpoint |
| `cluster-health.yml` | All nodes | Runs `uptime`, `df -h`, `free -h` and displays results (read-only observability) |

### 3.2 Systemd Units & Services

On the **Pi-hole node**, four core services are enabled and started via `ansible.builtin.systemd` with `daemon_reload: true`:

- **`pihole-FTL`** — DNS sinkhole daemon
- **`docker`** — Container runtime
- **`tailscaled`** — Tailscale VPN mesh daemon
- **`raphael-tunnel`** — Reverse SSH tunnel (autossh)

On **z170n**, the `raphael-router.service` is installed at `/etc/systemd/system/raphael-router.service` with `After=network.target`, ensuring the LLM router starts after networking is available.

On the **Alpine appliance**, services are managed via OpenRC (not systemd): `sshd`, `acpid`, and `syslog` are enabled and started.

### 3.3 Docker Compose Stack

The Pi-hole node runs a Docker Compose stack from `/opt/infra/docker-compose.yml`. The playbook invokes:

```
docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans
```

This is idempotent—it only recreates containers when the stderr output contains `Creating`, `Recreating`, or `Starting`. The stack includes **OtterWiki**, whose data lives at `/opt/otterwiki/app-data/` and is served at `http://wiki.home`.

### 3.4 Network & DNS Flow

```
Client Device → Pi-hole (DNS) → Upstream DNS
                  ↓
            Tailscale Mesh (VPN)
                  ↓
         Subnet Routing (ip_forward=1)
                  ↓
         Appliance / Other Nodes
```

Pi-hole acts as the network DNS resolver. Tailscale provides the encrypted overlay network. IPv4 forwarding (`/etc/sysctl.d/99-tailscale.conf`) allows the Pi-hole node to route traffic between subnets, making it the network edge.

### 3.5 ML Training Data Flow (z170n)

The Piper training pipeline follows a strict sequence:

1. **System deps** installed via `apt` (ffmpeg, espeak-ng, libsndfile, build-essential)
2. **Directory structure** created at `/opt/raphael-train/` with `work/` and `base_ckpt/` subdirs
3. **Raw dataset** copied from `ai-master` to `/opt/raphael-train/raw_dataset.zip`
4. **Piper repo** cloned from `https://github.com/rhasspy/piper.git` (master branch)
5. **Python venv** created at `/opt/raphael-train/.venv` with PyTorch, librosa, faster-whisper, speechbrain, and more
6. **monotonic_align** Cython extension built via `build_monotonic_align.sh`
7. **Base checkpoint** (`en_US-amy-medium`) downloaded from HuggingFace
8. **Training runner** (`run_training.sh`) deployed—a wrapper that pauses `llama-server` during training to free GPU memory

### 3.6 Hardware-Agnostic Design

Playbooks use Ansible `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits. The `hardware_inventory` and `discover_nodes` scripts serve as the sole source of truth for live hardware specs.

### 3.7 Verification Workflow

Before applying any change live, playbooks are validated with:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini <playbook>.yml --check --diff
```

This dry-run mode shows exactly what would change without making modifications. After applying, services are verified (e.g., `http://wiki.home` loads pages and logins correctly for OtterWiki migrations).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:52 UTC.*
