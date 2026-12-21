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
| **Control Plane** | `ai-master` (`192.168.1.102`) | Raphael control plane (`raphael-web`), Ansible controller |
| **Sensory & RAG Hub** | `orin-nano` (`192.168.1.116`) | Triage router, STT/TTS, Qdrant, NFS |
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Bare-metal GPU inference (`llama-server`) for fast code & ops tasks |
| **Tier-2 Deep Strategist** | `agx-orin` (`192.168.1.128`) | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, vision/ML offload |
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Network-wide DNS sinkhole |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimental / testing |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker |

### Hardware Specs at a Glance

| Hostname (`IP`) | CPU | RAM / GPU | Storage |
|:---|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T 6c/6t | 16 GB DDR4 | 238 GB NVMe |
| `orin-nano` (`192.168.1.116`) | Cortex-A78AE 8c | Orin nvgpu | 466 GB NVMe |
| `maynard-Z170N` (`192.168.1.103`) | i7-6700K 4c/8t | 16 GB / GTX 1080 Ti 11 GB | 2 TB NVMe + 3×1.8 TB HDD |
| `agx-orin` (`192.168.1.128`) | Cortex-A78AE 12c | Orin nvgpu | 119 GB NVMe + 59 GB eMMC |
| `pihole` (`192.168.1.2`) | Cortex-A72 4c | — | 30 GB eMMC |
| `appliance` (`192.168.1.167`) | Cortex-A72 4c | — | — |
| `infra-pi-01` (`192.168.1.110`) | Cortex-A72 4c | — | — |
| `sandbox` (`192.168.1.99`) | Cortex-A72 4c | — | 7 GB eMMC |
| `worker-01` (`192.168.1.196`) | Cortex-A72 4c | — | — |

### Services & Ports (profile_infra.yaml)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

Both inference nodes run `llama-server` on port 8080. The AGX Orin loads `Qwen4-35B-A3B-UD-IQ4_XS` (deep reasoning); Maynard loads `qwen2.5-coder-7b` (fast code tasks).

### Ansible Inventory Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/edge AI; `wol=true` on z170n & P53 |
| `[workers]` | `worker-01` | General-purpose |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN is enabled on `z170n` and `thinkpad-p53`.

## Deployment & Wiring

### Discovery & Probing Pipeline

1. **`discover_nodes`** populates `inventory.json` with live addresses, SSH ports, FQDNs, RAM, OS, and Docker availability.
2. **`hardware_inventory.py`** reads `inventory.json`, SSHes into each node, and collects CPU topology, memory slots, block devices, NIC state/speed/MAC, and PCI devices. Output is written to per-host YAML files (e.g., `agx-orin.yaml`).
3. **`telemetry_payload.py`** reads the YAML files and renders a JSON payload for the dashboard. Each node gets a `role_badge`, `hardware_status`, `service_status`, and `headline_metric` (Online, Offline, or "Tap Scan Nodes" if never probed).

### Drift Detection

`profile_infra.yaml` compares three arrays per node:

- **`roles.defined`** vs. **`roles.detected`** — Are the intended roles actually running?
- **`services

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:48 PM EST.*
