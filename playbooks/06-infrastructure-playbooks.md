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

### Playbook Execution Model

All playbooks live under `~/homelab-iac/playbooks/` and are invoked with:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/<playbook>.yml
```

Dry-run validation uses `--check --diff` before any live apply.

### Pi-hole Node (`pihole.yml`)

| Step | Mechanism | Detail |
|---|---|---|
| Package install | `ansible.builtin.apt` | Installs `autossh`, `docker.io`, `docker-compose`, `tailscale` |
| Pi-hole dnsmasq.d | `pihole-FTL --config misc.etc_dnsmasq_d true` | Enables drop-in config loading |
| Upstream DNS | `pihole-FTL --config dns.upstreams` | Sets custom resolvers via JSON list |
| Systemd services | `ansible.builtin.systemd` loop | Enables & starts `pihole-FTL`, `docker`, `tailscaled`, `raphael-tunnel` with `daemon_reload: true` |
| Docker Compose stack | `ansible.builtin.command` | Runs `docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans` |
| IP forwarding | `ansible.posix.sysctl` | Writes `net.ipv4.ip_forward=1` to `/etc/sysctl.d/99-tailscale.conf` and reloads |

### Appliance Node (`appliance.yml`)

| Step | Mechanism | Detail |
|---|---|---|
| Packages | `community.general.apk` | Installs `dnsmasq`, `iptables`, `openssh`, `python3`, `git`, `sudo`, and more |
| Sudoers | `ansible.builtin.copy` | Grants `maynard` and `wheel` group passwordless sudo via `/etc/sudoers.d/wheel` |
| Services | `ansible.builtin.service` (OpenRC) | Enables and starts `sshd`, `acpid`, `syslog` |

### Tier-0 Router (`deploy_tier0_router.yml`)

1. **Model download** — `ansible.builtin.get_url` fetches the Qwen2.5-3B-Instruct Q4_K_M GGUF from HuggingFace into `{{ model_dir }}` (owned by `maynard`, mode `0644`, 300 s timeout).
2. **Systemd unit** — `ansible.builtin.copy` writes `/etc/systemd/system/raphael-router.service` (starts after `network.target`).

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

| Step | Detail |
|---|---|
| System deps | `apt` installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`, etc. |
| Directory structure | Creates `/opt/raphael-train/{work,base_ckpt}` owned by `maynard` |
| Dataset copy | Copies `raw_dataset.zip` from control node to z170n |
| Piper clone | `ansible.builtin.git` clones `rhasspy/piper` at `master` |
| Python venv | Creates `/opt/raphael-train/.venv` with PyTorch, librosa, faster-whisper, speechbrain, demucs, onnxruntime |
| Cython build | Installs `piper-train --no-deps` and compiles `monotonic_align/core.so` |
| Checkpoint | Downloads `en_US-amy-medium` base checkpoint (base64-encoded URL) |
| Training wrapper | Deploys `run_training.sh` that pauses `llama-server` during training to free GPU VRAM |

### Cluster Health (`cluster-health.yml`)

Targets `hosts: all`. Runs `uptime`, `df -h`, and `free -h` on every node and prints results via `debug`—a lightweight observability baseline.

### OtterWiki Migration (`migrate-otterwiki.md`)

When migrating OtterWiki to a new node:

1. Stop the container on the source (`docker-compose down`).
2. `rsync -aHAX --numeric-ids` the `/opt/otterwiki/app-data/` directory to the target.
3. Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`.
4. Validate with `--check --diff`, apply, then verify `http://wiki.home` loads correctly before decommissioning the old host.

### Data Flow Summary

```
Internet → Pi-hole (DNS filtering) → Local network
                                      ↓
                              Tailscale mesh (WireGuard)
                                      ↓
              ┌───────────────────────┼───────────────────────┐
              ↓                       ↓                       ↓
        Appliance (Alpine)      Pi-hole node            z170n (GPU)
        dnsmasq / iptables      Docker Compose          llama-server
        edge routing            OtterWiki               Piper training
                                raphael-tunnel          Tier-0 router
```

All configuration is declarative, idempotent, and version-controlled. Any change—new service, updated DNS upstream, model swap—flows through a Git commit, an `ansible-playbook --check --diff` dry run, and a live apply.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:10 UTC.*
