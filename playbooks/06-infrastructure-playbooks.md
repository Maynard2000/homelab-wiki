# Infrastructure & Service Playbooks

## Overview

The homelab is managed as code through an Ansible-based Infrastructure-as-Code (IaC) repository at `~/homelab-iac`. Playbooks target specific hosts defined in `inventory.ini` and hardware profiles stored under `hardware/` (e.g., `appliance.yaml`, `maynard-z170n-gaming-5.yaml`, `pihole.yaml`). Every change is committed to Git and applied idempotently via `ansible-playbook`. Playbooks are written to be hardware-agnostic, relying on `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits.

---

## 1. What Is Installed & Configured

| Host / Group | Key Services & Software | Purpose |
|---|---|---|
| **Pi-hole node** | Pi-hole v6 (FTL), Docker, Docker Compose, Tailscale, autossh, raphael-tunnel | DNS sinkhole, container host, VPN mesh, reverse tunnel |
| **Appliance (Alpine)** | dnsmasq, iptables, openssh, python3, git, sudo, bash, curl, openssl, py3-pip, py3-virtualenv | Lightweight network appliance / edge node |
| **z170n (GTX 1080 Ti)** | llama-server, Piper training pipeline, Python ML stack (PyTorch, librosa, faster-whisper, speechbrain, demucs, onnxruntime) | Local LLM inference & voice model training |
| **All nodes** | Cluster-health monitoring (uptime, disk, memory) | Baseline observability |

---

## 2. What Each Service Does (Plain English)

### Pi-hole v6
Network-wide DNS filtering. Blocks ads, trackers, and unwanted domains before they ever reach a device. Configured with custom upstream DNS servers and enabled to load drop-in configs from `/etc/dnsmasq.d`.

### Docker & Docker Compose
Container runtime on the Pi-hole node. Hosts the `/opt/infra/docker-compose.yml` stack (including OtterWiki and other services). Compose manages multi-container apps declaratively. The playbook runs `docker-compose up -d --remove-orphans` to ensure the stack is always current.

### Tailscale
Zero-config WireGuard VPN mesh. Enables secure, private networking between all lab nodes regardless of physical location. IPv4 forwarding is enabled (`net.ipv4.ip_forward=1` via `/etc/sysctl.d/99-tailscale.conf`) to allow subnet routing through the Pi-hole node.

### raphael-tunnel
A systemd-managed reverse tunnel service (via autossh) that exposes lab services to external access or centralises connectivity.

### Raphael Tier-0 Router
A fast local LLM (Qwen2.5-3B-Instruct, Q4_K_M GGUF) running as `raphael-router.service`. It performs initial request triage—routing incoming tasks to the appropriate tier or tool—before heavier processing begins. The model is downloaded from Hugging Face and stored under a configurable `model_dir`, owned by user `maynard`.

### Piper Voice Training Pipeline (z170n)
A full ML training environment on the GTX 1080 Ti. It clones the Piper repo, builds a Cython extension (`monotonic_align`), downloads a base `en_US-amy-medium` checkpoint, and runs transfer learning on a custom dataset. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### Alpine Appliance
A minimal edge node running OpenRC (not systemd). Services like `sshd`, `acpid`, and `syslog` are enabled via `ansible.builtin.service`. The `maynard` user and `wheel` group are granted passwordless sudo for remote management.

### Cluster Health
A lightweight playbook targeting `hosts: all` that runs `uptime`, `df -h`, and `free -h`, then displays results via `debug`—providing a quick snapshot of every node's baseline health.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
~/homelab-iac/
├── inventory.ini          ← host definitions & groups
├── hardware/              ← per-node YAML profiles
└── playbooks/
    ├── pihole.yml
    ├── appliance.yml
    ├── cluster-health.yml
    ├── deploy_tier0_router.yml
    ├── deploy_raphael_train_z170n.yml
    └── otterwiki.yml
```

Every playbook is invoked with `ansible-playbook -i ~/homelab-iac/inventory.ini <playbook>.yml`. Dry-run validation uses `--check --diff` before live application.

### Ports & systemd Units

| Service | Unit / Process | Key Port(s) | Notes |
|---|---|---|---|
| Pi-hole FTL | `pihole-FTL.service` | 53 (DNS), 80 (web) | Enabled & started via systemd loop in `pihole.yml` |
| Docker | `docker.service` | 2376 (API) | Daemon managed by systemd |
| Tailscale | `tailscaled.service` | 41641 (WireGuard UDP) | `net.ipv4.ip_forward=1` enabled via sysctl |
| raphael-tunnel | `raphael-tunnel.service` | Dynamic | autossh reverse tunnel |
| Raphael Router | `raphael-router.service` | Configurable (default 8080) | `After=network.target`; runs llama-server with Qwen2.5-3B |
| OtterWiki | Docker Compose container | 80 (via reverse proxy) | Data at `/opt/otterwiki/app-data/` |
| sshd (Appliance) | OpenRC `sshd` | 22 | Enabled via `ansible.builtin.service` |

### Data Flows

1. **DNS Resolution:** Client → Pi-hole (port 53) → upstream DNS (filtered). Blocked domains return NXDOMAIN.
2. **Wiki Access:** Client → `http://wiki.home` → Pi-hole reverse proxy → OtterWiki container → `/opt/otterwiki/app-data/repository` (Git-backed).
3. **LLM Inference:** Request → `raphael-router.service` (Tier-0 triage) → routes to Tier-1/Tier-2 execution → tool loop → Git commit/push → incremental SHA-256 RAG sync → OtterWiki curation.
4. **VPN Mesh:** All nodes connect via Tailscale WireGuard. The Pi-hole node enables subnet routing (`ip_forward=1`) so other devices on the LAN can reach Tailscale-only services.
5. **ML Training (z170n):** Raw dataset → `/opt/raphael-train/raw_dataset.zip` → Piper training in `.venv` → checkpoint output. `llama-server` is paused during training to avoid GPU contention.

### Playbook Idempotency Patterns

- **systemd services** use `daemon_reload: true`, `enabled: true`, `state: started` in a loop—safe to re-run.
- **Docker Compose** checks stderr for `Creating`/`Recreating`/`Starting` to set `changed_when` accurately.
- **Package installs** (apt, apk) use `state: present` with `update_cache: true`.
- **File copies** use `creates:` guards (e.g., `core.so` for the Cython extension) to skip if already built.
- **Git clones** use `update: false` to avoid overwriting local changes.

### Migration Example (OtterWiki)

When migrating OtterWiki to a new node:
1. Stop the container on the source (`docker-compose down`).
2. `rsync -aHAX --numeric-ids` the app-data directory to the target.
3. Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`.
4. Validate with `--check --diff`, apply, then verify `http://wiki.home` loads correctly before cleaning up the old host.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:05 AM EST.*
