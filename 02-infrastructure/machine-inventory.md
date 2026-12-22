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
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Pi-hole DNS sinkhole |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance role |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Testing & experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker node |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6C/6T | 16 GB DDR4 / 238 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE 8C | 465 GB NVMe | Orin nvgpu |
| `maynard-Z170N` | i7-6700K 4C/8T | 16 GB DDR4 / 2 TB NVMe + 3×1.8 TB HDD | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE 12C | 59 GB eMMC + 119 GB NVMe | Orin nvgpu |
| `pihole` | Cortex-A72 4C | 30 GB eMMC | — |
| `appliance` | 4C @ 1.5 GHz | — | — |
| `sandbox` | Cortex-A72 4C | 7.4 GB eMMC | — |
| `infra-pi-01` | 4C @ 1.5 GHz | — | — |
| `worker-01` | 4C @ 1.5 GHz | — | — |

### Services & Ports (from `profile_infra.yaml`)

| Host | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

Both inference nodes currently report **drift: none** — defined and detected states match. `agx-orin` runs `Qwen4-35B-A3B-UD-IQ4_XS` (GGUF split across 2 shards); `maynard-Z170N` runs `qwen2.5-coder-7b`.

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | Local connection, Ansible controller |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated-purpose Pi nodes |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/accelerated workloads |
| `[workers]` | `worker-01` | General-purpose worker |

Note: `thinkpad-p53` (`192.168.1.43`) is listed in `[compute]` with WOL enabled but has no probed YAML file — it may be offline or not yet inventoried.

## Deployment & Wiring

### Discovery & Probing Pipeline

1. **`discover_nodes`** populates `inventory.json` from `inventory.ini` and network scans.
2. **`hardware_inventory.py`** iterates nodes from `inventory.json`, runs `lscpu`, `lsblk`, `ip addr`, `lspci`, and `dmidecode` on each host, and writes per-node YAML (e.g., `agx-orin.yaml`).
3. **`telemetry_payload.py`** reads those YAML files plus `profile_infra.yaml` to build the dashboard JSON, assigning role badges (`CONTROL PLANE` vs `WORKER`), hardware status, service status, and headline metrics.

### Key Paths & Conventions

- **IaC repo:** `~/homelab-iac` on `ai-master`.
- **Inventory source:** `~/homelab-iac/inventory.json` (referenced by `profile_infra.yaml` via `inventory_source`).
- **SSH:** All hosts use `ansible_user=maynard` with a shared private key. `StrictHostKeyChecking` is relaxed via `ansible_ssh_common_args`.
- **WOL:** `z170n` and `thinkpad-p53` have `wol=true` for wake-on-LAN power management.
- **MAC addresses** are recorded in `inventory.ini` for WOL and static DHCP lease binding.

### Drift Detection

`profile_infra.yaml` compares `roles.defined` vs

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:23 AM EST.*
