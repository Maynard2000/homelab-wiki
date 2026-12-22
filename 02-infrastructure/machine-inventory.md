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
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Pi-hole DNS sinkhole and ad-blocking |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | General infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing and experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | Cluster worker node |

### Hardware Specifications

| Hostname | CPU | RAM | GPU / Accelerator |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T @ 2.1 GHz (6c) | 16 GB DDR4-2666 | Intel UHD 630 (iGPU) |
| `maynard-Z170N-Gaming-5` | i7-6700K @ 4.0 GHz (8t) | 16 GB DDR4-2133 | GTX 1080 Ti 11 GB |
| `orin-nano` | Cortex-A78AE (8c @ 1.98 GHz) | Onboard | Orin nvgpu |
| `agx-orin` | Cortex-A78AE (12c @ 2.2 GHz) | Onboard | Orin nvgpu |
| `pihole` | Cortex-A72 (4c @ 1.5 GHz) | Onboard | — |
| `infra-pi-01` | Cortex-A72 (4c @ 1.5 GHz) | Onboard | — |
| `appliance` | Cortex-A72 (4c @ 1.5 GHz) | Onboard | — |
| `sandbox` | Cortex-A72 (4c @ 1.8 GHz) | Onboard | — |
| `worker-01` | Cortex-A72 (4c @ 1.5 GHz) | Onboard | — |

### Storage Highlights

| Hostname | Primary Drive | Secondary / Bulk |
|:---|:---|:---|
| `ai-master` | 256 GB NVMe (Lenovo) | — |
| `maynard-Z170N-Gaming-5` | 2 TB NVMe (Samsung 970 EVO+) | 3× 1.8 TB SATA HDD + 112 GB SATA SSD |
| `orin-nano` | 466 GB NVMe (Flexxon) | — |
| `agx-orin` | 119 GB NVMe (Fanxiang S501) | 59 GB eMMC |

### Services & Ports (Defined in `profile_infra.yaml`)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N-Gaming-5` | `llama-server` | 8080 | `llama-server.service` |

### Drift Status

All registered nodes currently report **drift: none** — defined roles and detected services are in alignment. The `agx-orin` has a future role for `vision-inference` and `ml-offload` that is excluded from drift calculations.

## Deployment & Wiring

### Ansible Inventory Groups

`inventory.ini` organizes hosts into five groups:

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS and infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/AI nodes; `wol=true` on z170n & P53 |
| `[workers]` | `worker-01` | Cluster worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN is enabled for `z170n` and `thinkpad-p53`.

### Hardware Discovery Pipeline

1. **`discover_nodes`** — Scans the network (via MAC addresses in `inventory.ini`) and writes `inventory.json`.
2. **`hardware_inventory.py`** — SSHes into each node, collects CPU/memory/storage/NIC/PCI data, and writes per-host YAML files (e.g., `ai-master.yaml`).
3. **`telemetry_payload.py`** — Reads the YAML files and `inventory.json` to produce a dashboard-ready JSON payload with node status, bars, specs, and service health.

### IP Reconciliation

IPs in

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:27 AM EST.*
