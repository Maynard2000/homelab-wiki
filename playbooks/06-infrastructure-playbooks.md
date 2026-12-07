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

All playbooks live under `~/homelab-iac/playbooks/`. Each targets a host group from `inventory.ini`:

| Playbook File | Target Host(s) | What It Does |
|---|---|---|
| `pihole.yml` | Pi-hole node | Installs/enables `pihole-FTL`, `docker`, `tailscaled`, `raphael-tunnel`; runs Docker Compose stack; sets sysctl for IP forwarding |
| `appliance.yml` | Appliance (Alpine) | Installs baseline packages via `apk`, configures passwordless sudo, enables OpenRC services (`sshd`, `acpid`, `syslog`) |
| `deploy_tier0_router.yml` | z170n | Downloads Qwen2.5-3B GGUF model, installs `raphael-router.service` systemd unit |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper training pipeline: system deps, venv, ML stack, dataset, checkpoint, training runner |
| `cluster-health.yml` | All nodes | Gathers uptime, disk usage (`df -h`), memory usage (`free -h`) |

### 3.2 Systemd Units & Service Management

Services are enabled and started via `ansible.builtin.systemd` with `daemon_reload: true`:

- **Pi-hole node:** `pihole-FTL`, `docker`, `tailscaled`, `raphael-tunnel`
- **Appliance (Alpine):** Uses OpenRC instead of systemd—services `sshd`, `acpid`, `syslog` are enabled via `ansible.builtin.service`
- **z170n:** `raphael-router.service` is deployed as a unit file at `/etc/systemd/system/raphael-router.service` with `After=network.target`

### 3.3 Docker Compose Stack

The Pi-hole node runs a Docker Compose stack from `/opt/infra/docker-compose.yml`. The playbook invokes:

```
docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans
```

This is idempotent—it only reports "changed" when containers are actually created, recreated, or started. OtterWiki is one of the services in this stack, with its data persisted at `/opt/otterwiki/app-data/` and its repository auto-committed to `sandbox:/opt/otterwiki/app-data/repository`.

### 3.4 Network & Data Flow

```
Internet → Pi-hole (DNS filtering) → Local devices
                ↓
         Tailscale mesh (WireGuard VPN)
                ↓
    ┌───────────────────────────────┐
    │  Appliance (edge/dnsmasq)     │
    │  z170n (LLM inference/training)│
    │  OtterWiki (wiki.home)        │
    └───────────────────────────────┘
```

- **DNS:** All devices point to Pi-hole for DNS resolution. The Appliance runs `dnsmasq` for lightweight local DNS/DHCP.
- **VPN:** Tailscale creates a private mesh. IP forwarding (`net.ipv4.ip_forward=1`) allows the Pi-hole node to route subnets.
- **Reverse tunnel:** `raphael-tunnel` (autossh) provides external access paths.
- **Wiki access:** `http://wiki.home` resolves via Pi-hole DNS to the OtterWiki container.

### 3.5 Hardware-Agnostic Design

Playbooks use Ansible `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits. The `hardware_inventory` and `discover_nodes` skills serve as the sole source of truth for live hardware specs.

### 3.6 Idempotent, Git-Tracked Workflow

Every infrastructure change follows this loop:

1. Edit playbook in `~/homelab-iac`
2. Dry-run: `ansible-playbook -i inventory.ini playbooks/<file>.yml --check --diff`
3. Apply live
4. Commit and push via `git_sync`

This ensures the entire lab state is reproducible, auditable, and recoverable from Git history.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:39 AM EST.*
