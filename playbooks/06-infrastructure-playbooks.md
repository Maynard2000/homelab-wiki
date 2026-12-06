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

### Ansible Playbook Structure

All playbooks live under `~/homelab-iac/playbooks/` and are invoked against hosts declared in `inventory.ini`:

```
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/<playbook>.yml
```

Playbooks are written to be **hardware-agnostic**: they use `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades and node migrations without edits.

### Key Playbooks & Their Tasks

| Playbook | Target | What It Does |
|---|---|---|
| `pihole.yml` | Pi-hole node | Enables and starts `pihole-FTL`, `docker`, `tailscaled`, `raphael-tunnel` via systemd. Runs `docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans`. Sets `net.ipv4.ip_forward=1` in `/etc/sysctl.d/99-tailscale.conf`. |
| `appliance.yml` | Alpine appliance | Installs baseline packages (`dnsmasq`, `iptables`, `openssh`, `python3`, `git`, etc.) via `apk`. Configures passwordless sudo for `maynard` and `wheel`. Enables OpenRC services: `sshd`, `acpid`, `syslog`. |
| `deploy_tier0_router.yml` | z170n | Downloads Qwen2.5-3B-Instruct Q4_K_M GGUF model from Hugging Face. Installs `raphael-router.service` systemd unit to `/etc/systemd/system/`. |
| `deploy_raphael_train_z170n.yml` | z170n | Installs system deps (`ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`). Creates `/opt/raphael-train/` directory tree. Clones Piper repo. Creates Python venv with full ML stack (PyTorch, librosa, faster-whisper, speechbrain, demucs, onnxruntime). Builds `monotonic_align` Cython extension. Downloads base `en_US-amy-medium` checkpoint. Deploys `run_training.sh` wrapper that pauses `llama-server` during training to free GPU memory. |
| `cluster-health.yml` | All nodes | Gathers uptime (`uptime`), disk usage (`df -h`), and memory usage (`free -h`) and displays results. Read-only observability. |

### Systemd Units & Service Management

Services are managed through Ansible's `systemd` module with `daemon_reload: true`, `enabled: true`, and `state: started`:

- **Pi-hole node:** `pihole-FTL`, `docker`, `tailscaled`, `raphael-tunnel`
- **Appliance:** `sshd`, `acpid`, `syslog` (via OpenRC `service` module)
- **z170n:** `raphael-router.service` (Tier-0 triage router)

### Data Flow: OtterWiki

OtterWiki runs as a Docker Compose stack. Its data lives at `/opt/otterwiki/app-data/` (auto-committed to the sandbox repository). Migration between nodes follows a documented procedure:

1. **Stop** the container on the source node (`docker-compose down`).
2. **Sync** data with `rsync -aHAX --numeric-ids` to the target.
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`.
4. **Verify** with `--check --diff` before applying live, then confirm `http://wiki.home` loads correctly.

### Data Flow: Tier-0 Triage → Execution

The full runtime pipeline flows as: **Ingress → Tier-0 Triage (Qwen2.5-3B via `raphael-router.service`) → Tier-1/Tier-2 Execution → Tool Loop → Git Commit/Push → Incremental SHA-256 RAG Sync → OtterWiki Curation.** The Tier-0 router performs fast initial classification before heavier models or tools handle the task.

### Idempotency & Safety

All playbooks are designed for repeated application. Tasks use `creates:` guards (e.g., the Cython `.so` file, the checkpoint `.ckpt`), `changed_when` conditions (e.g., Docker Compose only reports change on `Creating`/`Recreating`/`Starting`), and `--check --diff` dry runs before live application. Every change is tracked in Git via `git_sync`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:46 UTC.*
