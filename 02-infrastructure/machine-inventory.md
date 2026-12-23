# Master Hardware & Machine Inventory (Connected, Offline & Auto-Discovered)

## Purpose & Architecture

This page is the single source of truth for every physical machine in the homelab. It consolidates hardware specs, network addresses, assigned roles, and running services into one reference. The inventory is maintained across three layers:

- **`inventory.ini`** — Ansible host definitions grouped by function (control, infra, appliances, compute, workers).
- **`inventory.json`** — Machine-readable snapshot consumed by `profile_infra.yaml` and the Raphael control plane.
- **`profile_infra.yaml`** — Operator-authored intent with three-state semantics: **defined** (what you want), **detected** (what's actually running), and **future** (planned). Drift is calculated by comparing defined vs. detected.

Each node is probed periodically by `hardware_inventory.py`, which writes per-host YAML files (e.g., `ai-master.yaml`, `orin-nano.yaml`) containing CPU, memory, storage, NIC, and PCI device data. The telemetry layer (`telemetry_payload.py`) reads these files and renders live status for the dashboard, including role badges, hardware status, service status, and headline metrics (Online / Offline / Tap Scan Nodes).

Addresses in `profile_infra.yaml` use variable references like `${INVENTORY.agx-orin.ip}` that resolve dynamically from `inventory.json`, so IP changes only need updating in one place.

## Configuration & Components

### Node Roles & Responsibilities

| Node / Role Slot | Hostname (`IP`) | Primary Responsibilities |
|:---|:---|:---|
| **Control Plane** | `ai-master` (`192.168.1.102`) | Raphael control plane (`raphael-web`), Ansible controller (`~/homelab-iac`) |
| **Sensory & RAG Hub** | `orin-nano` (`192.168.1.116`) | Triage router (`raphael-router`), STT/TTS, Qdrant + `raphael-rag`, OtterWiki, NFS |
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Bare-metal GPU inference (`llama-server`) for fast code & ops tasks |
| **Tier-2 Deep Strategist** | `agx-orin` (`192.168.1.128`) | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, vision/ML offload |
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Pi-hole DNS sinkhole |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing environment |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6C/6T @ 2.1 GHz | 16 GB DDR4 / 256 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE 8C @ 1.98 GHz | 8 GB (onboard) / 466 GB NVMe | Orin nvgpu |
| `agx-orin` | Cortex-A78AE 12C @ 2.2 GHz | 32 GB (onboard) / 119 GB NVMe | Orin nvgpu |
| `maynard-Z170N` | i7-6700K 4C/8T @ 4.0 GHz | 16 GB DDR4 / 2 TB NVMe + 3×1.8 TB HDD | GTX 1080 Ti 11 GB |
| `pihole` | Cortex-A72 4C @ 1.5 GHz | 4 GB (Pi 4) / 30 GB eMMC | — |
| `infra-pi-01` | Cortex-A72 4C @ 1.5 GHz | 4 GB (Pi 4) | — |
| `appliance` | Cortex-A72 4C @ 1.5 GHz | 4 GB (Pi 4) | — |
| `sandbox` | Cortex-A72 4C @ 1.8 GHz | 4 GB (Pi 4) / 7.4 GB eMMC | — |
| `worker-01` | Cortex-A72 4C @ 1.5 GHz | 4 GB (Pi 4) | — |

### Services & Ports (Defined)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

### Drift Status

All registered nodes currently report **drift: none** — defined roles and detected services are in alignment. Loaded models:

- `agx-orin` → `Qwen4-35B-A3B-UD-IQ4_XS` (GGUF, 2-part)
- `maynard-Z170N` → `qwen2.5-coder-7b`

## Deployment & Wiring

### Ansible Inventory Groups

`inventory.ini` organizes hosts into five groups:

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Isolated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/accelerated nodes; `wol=true` on z170n & thinkpad |
| `[workers]` | `worker-01` | General-purpose worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN is enabled for `z170n` and `thinkpad-p53`.

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live addresses and specs.
2. **`hardware_inventory.py`** — SSHes into each node, runs `lscpu`, `lsblk`, `ip addr`, `lspci`, `dmidecode`, and writes per-host YAML (e.g., `ai-master.yaml`).
3. **`telemetry_payload.py`** — Reads the YAML files and `inventory.json`, renders a JSON payload with `nodes[]` containing `specs`, `hw_specs`, `services`, `bars`, and `headline_metric` for the dashboard.

### IP Address Reconciliation

IPs in `inventory.ini` (static Ansible targets) may differ from probed IPs in the YAML files (DHCP-assigned). The canonical

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:24 PM EST.*
