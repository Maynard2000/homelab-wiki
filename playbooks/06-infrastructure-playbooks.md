# Infrastructure & Service Playbooks

## Overview

The homelab is managed as code through an Ansible-based Infrastructure-as-Code (IaC) repository at `~/homelab-iac`. Playbooks target specific hosts defined in `inventory.ini` and hardware profiles stored under `hardware/` (e.g., `appliance.yaml`, `maynard-z170n-gaming-5.yaml`, `pihole.yaml`). Every change is committed to Git and applied idempotently via `ansible-playbook`. Playbooks are hardware-agnostic, relying on `ansible_facts`, filesystem UUIDs/labels, and capability checks so they survive hardware upgrades and node migrations without edits.

---

## 1. What Is Installed & Configured

| Node / Group | Key Services & Software | Purpose |
|---|---|---|
| **Pi-hole node** | Pi-hole v6 (FTL), Docker, Docker Compose, Tailscale, raphael-tunnel | DNS sinkhole, container host, VPN mesh, reverse tunnel |
| **Appliance (Alpine)** | dnsmasq, iptables, openssh, python3, git, sudo, bash, curl, openssl | Lightweight network appliance / edge node |
| **z170n (GTX 1080 Ti)** | llama-server, Piper training pipeline, Python ML stack | Local LLM inference & voice model training |
| **OtterWiki node** | OtterWiki (Docker Compose), app-data at `/opt/otterwiki/` | Self-hosted wiki, synced into RAG |
| **All nodes** | Cluster-health monitoring (uptime, disk, memory) | Baseline observability |

---

## 2. What Each Service Does (Plain English)

### Pi-hole v6
Network-wide DNS filtering. Blocks ads, trackers, and unwanted domains before they reach any device. Runs as `pihole-FTL` (systemd), with a Docker Compose stack at `/opt/infra/docker-compose.yml` for companion containers. IPv4 forwarding is enabled via sysctl (`/etc/sysctl.d/99-tailscale.conf`) to support Tailscale subnet routing. Custom dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/` via Ansible templating, and local DNS host entries are configured through `pihole-FTL --config dns.hosts`.

### Tailscale Subnet Router
The `harden-tailscale-router.yml` playbook persists Tailscale subnet routing on the Pi-hole node. It:
- Sets `net.ipv4.ip_forward` and `net.ipv6.conf.all.forwarding` to `1` via `/etc/sysctl.d/99-tailscale.conf`.
- Creates a systemd drop-in at `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` that enforces route advertisement on every `tailscaled` start, ensuring the LAN subnet (`192.168.1.0/24`) is always reachable over the VPN mesh.

### Alpine Appliance
A minimal edge node configured via `appliance.yml`. Installs a lean package set (dnsmasq, iptables, openssh, python3, git, openssl, etc.) using `apk`. Configures passwordless sudo for the `maynard` user and `wheel` group, and enables essential OpenRC services: `sshd`, `acpid`, and `syslog`.

### OtterWiki
A self-hosted wiki running via Docker Compose at `/opt/otterwiki/docker-compose.yml`. Application data lives in `/opt/otterwiki/app-data/`. OtterWiki content is included in `sync_rag` and synced to Qdrant on every commit, making wiki pages searchable via RAG. Migration between nodes uses `rsync -aHAX --numeric-ids` to preserve container UIDs, followed by playbook updates to `otterwiki.yml` and `pihole.yml`.

### z170n — Piper Voice Training Pipeline
Deployed via `deploy_raphael_train_z170n.yml`, this playbook sets up a full voice-model training environment on the GTX 1080 Ti node:
- Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential).
- Creates an isolated Python venv at `/opt/raphael-train/.venv` with the ML stack: PyTorch Lightning, librosa, demucs, speechbrain, faster-whisper, onnxruntime.
- Clones the Piper repository and installs `piper-train` with a custom `monotonic_align` Cython extension.
- Downloads a base `en_US-amy-medium` checkpoint for transfer learning.
- Deploys a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### Cluster Health
The `cluster-health.yml` playbook runs against all hosts (`hosts: all`), collecting uptime, disk usage (`df -h`), and memory usage (`free -h`) as a quick observability baseline.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

1. **Edit playbooks** in `~/homelab-iac/playbooks/` and commit to Git.
2. **Dry-run** with `--check --diff` to preview changes.
3. **Apply** with `ansible-playbook -i ~/homelab-iac/inventory.ini <playbook>.yml`.

### Key Playbooks

| Playbook | Target | What It Does |
|---|---|---|
| `pihole.yml` | pihole | DNS filtering, Docker stack, Tailscale |
| `appliance.yml` | appliance | Alpine edge node baseline |
| `otterwiki.yml` | otterwiki node | Wiki container + data |
| `harden-tailscale-router.yml` | pihole | Subnet routing persistence |
| `deploy_raphael_train_z170n.yml` | z170n | Voice training pipeline |
| `cluster-health.yml` | all | Uptime/disk/memory check |

### Data Flows

- **DNS**: All devices point to the Pi-hole node for DNS. dnsmasq drop-ins and `pihole-FTL` config resolve local hostnames (e.g., `wiki.home`).
- **VPN**: Tailscale mesh connects all nodes. The Pi-hole node advertises `192.168.1.0/24` as a subnet router, making LAN-only services reachable remotely.
- **RAG Sync**: OtterWiki content is synced via `sync_rag` and indexed in Qdrant on every Git commit, feeding the retrieval-augmented generation pipeline.
- **GPU Coordination**: On z170n, the training wrapper script pauses `llama-server` during Piper training to avoid OOM (out-of-memory) errors on the GTX 1080 Ti, then resumes inference afterward.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All homelab config lives in Git-managed Ansible playbooks — no manual server tweaks. |
| **DNS** | Domain Name System | Pi-hole acts as the network's DNS resolver, filtering ads and resolving local hostnames. |
| **VPN** | Virtual Private Network | Tailscale creates an encrypted mesh so all nodes are reachable regardless of physical network. |
| **RAG** | Retrieval-Augmented Generation | Wiki and doc content is indexed in Qdrant and retrieved at query time to ground LLM answers. |
| **OOM** | Out of Memory | The training script pauses llama-server to prevent GPU OOM crashes during Piper training. |
| **VM** | Virtual Machine | Not used here — all services run natively or in containers, keeping overhead low. |
| **SSH** | Secure Shell | OpenSSH is installed on every node for remote access and Ansible connectivity. |
| **KV-cache** | Key-Value Cache | In LLM inference, caches attention keys/values to speed up token generation on z170n. |
| **MoE** | Mixture of Experts | An LLM

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:44 AM EST.*
