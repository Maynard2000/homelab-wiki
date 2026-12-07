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
| **Tier-0 Router node** | Qwen2.5-3B-Instruct Q4_K_M GGUF model, raphael-router.service (systemd) | Fast local LLM triage/routing |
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
A lightweight local LLM (Qwen2.5-3B-Instruct, quantised to Q4_K_M GGUF) deployed as a systemd service (`raphael-router.service`). It performs fast triage of incoming requests, routing them to the appropriate tier or tool before heavier models engage. The model file is downloaded from Hugging Face and served locally.

### Alpine Appliance
A minimal edge node running `dnsmasq` for lightweight DNS/DHCP, `iptables` for firewall rules, and `openssh` for remote access. Uses OpenRC (not systemd) for service management. The `maynard` user and `wheel` group are configured with passwordless sudo for automation.

### Piper Voice Training Pipeline (z170n)
A full ML training environment on the GTX 1080 Ti node. Installs system audio dependencies (ffmpeg, espeak-ng, libsndfile), clones the Piper repository, creates an isolated Python venv at `/opt/raphael-train/.venv`, and installs the full stack: PyTorch, librosa, demucs, speechbrain, faster-whisper, onnxruntime. A base `en_US-amy-medium` checkpoint is downloaded for transfer learning. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### Cluster Health
A lightweight playbook (`cluster-health.yml`) that runs on all hosts, collecting uptime, disk usage (`df -h`), and memory usage (`free -h`) for baseline observability.

---

## 3. How It Is Deployed & Wired Together

### Deployment Model

All playbooks live in `~/homelab-iac/playbooks/` and are invoked via:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/<playbook>.yml
```

Changes are verified with `--check --diff` before live application, then committed to Git.

### Systemd Units & Service Management

| Service | Unit Name | Managed By | Enabled & Started |
|---|---|---|---|
| Pi-hole FTL | `pihole-FTL` | `pihole.yml` | ✅ |
| Docker | `docker` | `pihole.yml` | ✅ |
| Tailscale | `tailscaled` | `pihole.yml` | ✅ |
| Reverse Tunnel | `raphael-tunnel` | `pihole.yml` | ✅ |
| Tier-0 Router | `raphael-router.service` | `deploy_tier0_router.yml` | ✅ |
| SSH (Appliance) | `sshd` | `appliance.yml` (OpenRC) | ✅ |
| ACPID (Appliance) | `acpid` | `appliance.yml` (OpenRC) | ✅ |
| Syslog (Appliance) | `syslog` | `appliance.yml` (OpenRC) | ✅ |

The Pi-hole playbook uses `ansible.builtin.systemd` with `daemon_reload: true` to ensure all four core services are enabled and running in a single loop.

### Data Flows & Wiring

1. **DNS Flow:** Client devices → Pi-hole (DNS sinkhole) → upstream DNS. Blocked domains never resolve.
2. **Container Stack:** `docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans` ensures OtterWiki and other containers are always current. The playbook detects changes by checking for `Creating`, `Recreating`, or `Starting` in stderr output.
3. **VPN Mesh:** All nodes connect via Tailscale. The Pi-hole node has `net.ipv4.ip_forward=1` enabled via `/etc/sysctl.d/99-tailscale.conf` to allow subnet routing.
4. **Tier-0 Routing:** Incoming requests hit `raphael-router.service` (Qwen2.5-3B), which triages and routes to appropriate tiers/tools.
5. **Training Pipeline:** `run_training.sh` on z170n pauses `llama-server`, runs Piper training in the isolated venv, then resumes inference.
6. **OtterWiki Migration:** Data is synced via `rsync -aHAX --numeric-ids`, playbooks are updated with new host IPs, and `http://wiki.home` is verified before cleanup.

### Key Design Principles

- **Idempotency:** Every task uses `creates`, `changed_when`, or state checks to avoid unnecessary changes.
- **Hardware Agnosticism:** Playbooks use `ansible_facts`, UUIDs, and capability checks rather than hardcoded paths or device names.
- **Git as Source of Truth:** All changes are committed and pushed, enabling rollback and audit.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:12 AM EST.*
