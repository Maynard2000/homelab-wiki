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

Each service has a dedicated playbook under `~/homelab-iac/playbooks/`:

| Playbook | Target Host | Key Actions |
|---|---|---|
| `pihole.yml` | Pi-hole node | Enables `pihole-FTL`, `docker`, `tailscaled`, `raphael-tunnel` via systemd; runs `docker-compose up -d`; sets `net.ipv4.ip_forward=1` |
| `appliance.yml` | Alpine appliance | Installs packages via `apk`; configures passwordless sudo for `maynard` and `wheel`; enables `sshd`, `acpid`, `syslog` via OpenRC |
| `deploy_tier0_router.yml` | z170n | Downloads Qwen2.5-3B GGUF model; installs `raphael-router.service` systemd unit |
| `deploy_raphael_train_z170n.yml` | z170n | Installs system deps (ffmpeg, espeak-ng, libsndfile); creates `/opt/raphael-train` venv; clones Piper repo; installs ML stack; builds `monotonic_align`; downloads base checkpoint |
| `cluster-health.yml` | All nodes | Runs `uptime`, `df -h`, `free -h` and displays results |

### 3.2 Systemd Units & Service Management

On the **Pi-hole node**, the `pihole.yml` playbook ensures four core services are enabled and started via `ansible.builtin.systemd` with `daemon_reload: true`:

- `pihole-FTL` — DNS sinkhole daemon
- `docker` — container runtime
- `tailscaled` — VPN mesh daemon
- `raphael-tunnel` — reverse SSH tunnel

On **z170n**, `deploy_tier0_router.yml` installs a systemd unit at `/etc/systemd/system/raphael-router.service` that starts after `network.target` and runs the Qwen2.5-3B model for fast triage.

On the **Alpine appliance**, services are managed via OpenRC (not systemd). The playbook enables `sshd`, `acpid`, and `syslog` using `ansible.builtin.service`.

### 3.3 Docker Compose Stack

The Pi-hole node hosts a Docker Compose stack at `/opt/infra/docker-compose.yml`. The `pihole.yml` playbook runs:

```
docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans
```

This is idempotent—it only recreates containers when the compose file changes. The stack includes **OtterWiki**, a self-hosted wiki whose data lives at `/opt/otterwiki/app-data/` and is accessible at `http://wiki.home`.

### 3.4 Data Flow: Tier-0 Triage → Execution

The full request pipeline flows as follows:

1. **Ingress** — A request arrives at the lab (via Tailscale mesh or reverse tunnel).
2. **Tier-0 Triage** — `raphael-router.service` on z170n runs Qwen2.5-3B-Instruct to classify the request and determine which tier or tool should handle it.
3. **Tier-1/Tier-2 Execution** — Heavier models or tools process the request.
4. **Tool Loop** — Results may invoke registered tools.
5. **Git Commit/Push** — Outputs are committed to the IaC repo.
6. **Incremental SHA-256 RAG Sync** — Changed files are synced for retrieval-augmented generation.
7. **OtterWiki Curation** — Documentation is updated via `wiki_write` into the OtterWiki repository.

### 3.5 Hardware-Agnostic Design

Playbooks are written to survive hardware changes. They use:

- **Ansible facts** (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) instead of hardcoded values.
- **Filesystem UUIDs/labels** (`UUID=...`) for mount references.
- **Capability checks** (`command -v nvidia-smi`) to detect GPU availability before CUDA-dependent tasks.

### 3.6 Key Ports & Network Configuration

| Service | Port / Protocol | Notes |
|---|---|---|
| Pi-hole FTL | 53 (UDP/TCP) | DNS queries |
| Docker Compose (OtterWiki) | 80 (HTTP) | Served at `http://wiki.home` |
| Tailscale | WireGuard (UDP) | VPN mesh; requires `ip_forward=1` for subnet routing |
| raphael-tunnel | SSH (autossh) | Reverse tunnel for external access |
| raphael-router | Local inference | systemd service on z170n |

### 3.7 Migration & Operational Procedures

When migrating OtterWiki to a new node, the documented procedure is:

1. Stop the container on the source (`docker-compose down`).
2. Sync data with `rsync -aHAX --numeric-ids`.
3. Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`.
4. Verify with `ansible-playbook --check --diff` before applying live.
5. Confirm `http://wiki.home` loads correctly, then clean up the old host.

All changes are committed to Git via `git_sync` to maintain a complete audit trail.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:08 PM EST.*
