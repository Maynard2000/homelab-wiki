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

### 3.1 Ansible Playbook Execution Model

All infrastructure changes flow through `~/homelab-iac`. The workflow is:

1. **Edit playbook** in the Git repo.
2. **Dry-run** with `ansible-playbook -i ~/homelab-iac/inventory.ini <playbook> --check --diff`.
3. **Apply live** (idempotent—safe to re-run).
4. **Commit & push** via `git_sync`.

Playbooks use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades and node migrations without edits.

### 3.2 Pi-hole Node (`pihole.yml`)

The Pi-hole playbook ensures four core systemd services are enabled and running:

| Service | Unit Name | Role |
|---|---|---|
| Pi-hole FTL | `pihole-FTL` | DNS resolution & filtering |
| Docker | `docker` | Container runtime |
| Tailscale | `tailscaled` | VPN mesh |
| Reverse tunnel | `raphael-tunnel` | External connectivity via autossh |

After services are up, the playbook runs:

```
docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans
```

This brings up the full container stack (OtterWiki, etc.) declaratively. The `--remove-orphans` flag cleans up containers no longer defined in the compose file.

Finally, the playbook sets `net.ipv4.ip_forward=1` via `/etc/sysctl.d/99-tailscale.conf` with `reload: true`, enabling Tailscale subnet routing so other devices on the LAN can reach services behind the Pi-hole node.

### 3.3 Alpine Appliance (`appliance.yml`)

The appliance node runs Alpine Linux with OpenRC (not systemd). The playbook installs a minimal package set (`dnsmasq`, `iptables`, `openssh`, `python3`, `git`, `sudo`, etc.) via `community.general.apk`, then:

- Configures passwordless sudo for user `maynard` and the `wheel` group via `/etc/sudoers.d/wheel`.
- Ensures `#includedir /etc/sudoers.d` is present in `/etc/sudoers`.
- Enables and starts three OpenRC services: `sshd`, `acpid`, `syslog`.

This node acts as a lightweight edge device—DNS forwarding via dnsmasq, firewall rules via iptables, and remote access via SSH.

### 3.4 Tier-0 Router (`deploy_tier0_router.yml`)

The router playbook downloads the Qwen2.5-3B-Instruct Q4_K_M GGUF model from Hugging Face to a configurable `model_dir`, owned by user `maynard` with mode `0644`. It then installs a systemd unit at `/etc/systemd/system/raphael-router.service`:

```ini
[Unit]
Description=Raphael Tier-0 Fast Triage Router (Qwen2.5-3B)
After=network.target
```

This service runs `llama-server` locally, performing fast initial triage on incoming requests before routing them to heavier tiers.

### 3.5 Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

This is the most complex playbook, targeting the `z170n` host (default, overridable via `target_worker` variable). It executes in sequence:

1. **System dependencies** — installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, `git`, etc. via `apt`.
2. **Directory structure** — creates `/opt/raphael-train/` with subdirectories `work/` and `base_ckpt/`, owned by the training user.
3. **Dataset copy** — copies `raw_dataset.zip` from the control node to z170n.
4. **Piper clone** — clones `https://github.com/rhasspy/piper.git` (master branch) into `/opt/raphael-train/piper`.
5. **Python venv** — creates `/opt/raphael-train/.venv` and installs the full ML stack: `numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`.
6. **Cython build** — installs `piper-train` with `--no-deps` and runs `build_monotonic_align.sh` to compile the `monotonic_align/core.so` extension (idempotent via `creates:` guard).
7. **Checkpoint download** — fetches the `en_US-amy-medium` base checkpoint (epoch 1999, step 164000) from Hugging Face via a base64-encoded URL.
8. **Training wrapper** — deploys `run_training.sh`, a script that pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### 3.6 Cluster Health (`cluster-health.yml`)

A lightweight playbook targeting `hosts: all`. It runs three commands—`uptime`, `df -h`, `free -h`—and displays results via `debug` tasks. No state is changed (`changed_when: false`), making it safe for frequent polling.

### 3.7 OtterWiki Migration (`migrate-otterwiki.md`)

When migrating OtterWiki to a new node, the documented procedure is:

1. Stop the container on the source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`.
2. Sync data with `rsync -aHAX --numeric-ids` to preserve container UIDs/GIDs.
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`.
4. Verify with `--check --diff`, apply, then confirm `http://wiki.home` loads correctly before cleaning up the old host.

### 3.8 Data Flow Summary

```
Internet / LAN
       │
       ▼
  ┌──────────┐     DNS      ┌─────────────┐
  │ Appliance │────────────▶│  Pi-hole v6  │──▶ Upstream DNS
  │ (Alpine)  │             │  (FTL)       │
  └──────────┘             └──────┬──────┘
       │                          │ Docker Compose
       │ iptables                ▼
       │ firewall          ┌───────────┐    ┌──────────────┐
       │                   │ OtterWiki │    │ Other Svc    │
       └──────────────────▶│ (wiki.home)│   │ Containers   │
         Tailscale mesh    └───────────┘    └──────────────┘
              │
              ▼
       ┌────────────┐         ┌──────────────────┐
       │ z170n      │         │ raphael-router    │
       │ llama-server│        │ (Qwen2.5-3B)     │
       │ Piper train │        │ Tier-0 Triage    │
       └────────────┘         └──────────────────┘
```

All nodes communicate over the Tailscale mesh. The Pi-hole node handles DNS for the entire network and hosts containerised services. The z170n node provides GPU-accelerated inference and training. The Alpine appliance serves as a minimal edge node with DNS forwarding and firewall duties. The Tier-0 router performs fast LLM-based request triage before dispatching to heavier processing tiers.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:32 AM EST.*
