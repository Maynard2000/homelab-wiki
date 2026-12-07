# Infrastructure & Service Playbooks

## Overview

The homelab is managed as code through an Ansible-based Infrastructure-as-Code (IaC) repository at `~/homelab-iac`. Playbooks target specific hosts defined in `inventory.ini` and hardware profiles stored under `hardware/` (e.g., `appliance.yaml`, `maynard-z170n-gaming-5.yaml`, `pihole.yaml`). Every change is committed to Git and applied idempotently via `ansible-playbook`. Playbooks are written to be hardware-agnostic, relying on `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits.

---

## 1. What Is Installed & Configured

| Host / Group | Key Services & Software | Purpose |
|---|---|---|
| **Pi-hole node** | Pi-hole v6 (FTL), Docker, Docker Compose, Tailscale, raphael-tunnel | DNS sinkhole, container host, VPN mesh, reverse tunnel |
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
A systemd-managed reverse SSH tunnel service. Keeps a persistent outbound connection from the Pi-hole node to a remote jump host, enabling external access to lab services without exposing inbound ports on the local network.

### Alpine Appliance (dnsmasq + iptables)
A minimal Alpine Linux edge node. `dnsmasq` provides lightweight DNS/DHCP; `iptables` handles firewall rules. OpenRC services (`sshd`, `acpid`, `syslog`) are enabled at boot. The `maynard` user and `wheel` group are granted passwordless sudo for remote administration.

### Tier-0 Router (raphael-router.service)
A systemd unit running a local Qwen2.5-3B-Instruct Q4_K_M GGUF model via llama-server. This is the fastest LLM in the cluster, used for instant triage and routing decisions before heavier Tier-1/Tier-2 models are invoked. The model is downloaded from Hugging Face and owned by user `maynard`.

### Piper Voice Training Pipeline (z170n)
A full ML training environment on the GTX 1080 Ti node. Installs system audio dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`), clones the Piper repository, creates an isolated Python venv at `/opt/raphael-train/.venv`, and installs the full stack: PyTorch, librosa, demucs, speechbrain, faster-whisper, onnxruntime. A base `en_US-amy-medium` checkpoint is downloaded for transfer learning. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### Cluster Health
A lightweight playbook (`cluster-health.yml`) targeting all hosts. Runs `uptime`, `df -h`, and `free -h`, then displays results via `debug` tasks. Provides baseline observability without requiring a full monitoring stack.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
~/homelab-iac/
├── inventory.ini          # Host definitions & groups
├── hardware/              # Hardware profiles (appliance.yaml, pihole.yaml, etc.)
├── playbooks/
│   ├── pihole.yml
│   ├── appliance.yml
│   ├── deploy_tier0_router.yml
│   ├── deploy_raphael_train_z170n.yml
│   ├── otterwiki.yml
│   └── cluster-health.yml
```

All playbooks are invoked via `ansible-playbook -i ~/homelab-iac/inventory.ini <playbook>`. Changes are verified with `--check --diff` before live application, then committed to Git.

### Ports, Services & Systemd Units

| Component | Systemd Unit | Key Ports / Endpoints |
|---|---|---|
| Pi-hole FTL | `pihole-FTL.service` | 53 (DNS), 80 (web UI) |
| Docker | `docker.service` | 2375/2376 (API, if exposed) |
| Tailscale | `tailscaled.service` | 41641 (WireGuard UDP) |
| raphael-tunnel | `raphael-tunnel.service` | Outbound reverse SSH tunnel |
| Tier-0 Router | `raphael-router.service` | Local llama-server endpoint |
| Appliance SSH | `sshd` (OpenRC) | 22 |
| Appliance DNS | `dnsmasq` (OpenRC) | 53 |

### Data Flows

1. **DNS Resolution:** Client devices → Pi-hole (port 53) → upstream DNS. Blocked domains are sinkholed; allowed domains resolve normally.
2. **Container Stack:** Docker Compose at `/opt/infra/docker-compose.yml` orchestrates OtterWiki and other services. The playbook ensures the stack is up with `--remove-orphans` after every run.
3. **VPN Mesh:** All nodes join the Tailscale network. The Pi-hole node has `ip_forward=1` enabled, allowing it to act as a subnet router for devices behind it.
4. **LLM Triage Pipeline:** Incoming requests hit the Tier-0 router (Qwen2.5-3B) for fast classification. Complex requests are routed to heavier models on z170n or other nodes.
5. **Voice Training:** Raw dataset (`/tmp/raw_dataset.zip`) is copied to z170n → extracted → processed through Piper's training scripts in the isolated venv → checkpoint saved to `/opt/raphael-train/base_ckpt/`.
6. **OtterWiki Migration:** Data is synced via `rsync -aHAX --numeric-ids` between nodes. Ansible playbooks (`otterwiki.yml`, `pihole.yml`) are updated with the new target IP, verified with `--check --diff`, then applied. `http://wiki.home` is the canonical access point.

### Idempotency & Hardware Agnosticism

Every playbook is designed to be re-run safely. Key patterns:

- **Facts over hardcoding:** Network interfaces are referenced via `ansible_default_ipv4.interface`, memory via `ansible_memtotal_mb`, and devices via `ansible_devices`.
- **Capability checks:** GPU-dependent tasks use `command -v nvidia-smi` to detect NVIDIA hardware before proceeding.
- **Filesystem UUIDs/labels:** Mount points and disk references use `UUID=...` rather than device paths like `/dev/sda1`.
- **Conditional execution:** Tasks use `creates:` guards (e.g., the monotonic_align `.so` file) and `when: not ansible_check_mode` to avoid redundant work.
- **Idempotent service management:** `systemd` and `service` modules with `enabled: true, state: started` ensure services are running without restarting them unnecessarily.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:52 PM EST.*
