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
| **Tier-2 Deep Strategist** | `agx-orin` (`192.168.1.128`) | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror |
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Pi-hole DNS sinkhole |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimental / testing |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker node |

### Hardware Specs (Probed)

| Hostname | CPU | RAM | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T @ 2.1 GHz (6c) | 16 GB DDR4-2666 | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE (8c @ 1.98 GHz) | Soldered (aarch64) | Orin nvgpu |
| `maynard-Z170N` | i7-6700K @ 4.0 GHz (8t) | 16 GB DDR4-2133 | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE (12c @ 2.2 GHz) | Soldered (aarch64) | Orin nvgpu |
| `pihole` | Cortex-A72 (4c @ 1.5 GHz) | Raspberry Pi 4 | — |
| `appliance` | 4c @ 1.5 GHz | Raspberry Pi 4 | — |
| `infra-pi-01` | 4c @ 1.5 GHz | Raspberry Pi 4 | — |
| `sandbox` | Cortex-A72 (4c @ 1.8 GHz) | Raspberry Pi 4 | — |
| `worker-01` | 4c @ 1.5 GHz | Raspberry Pi 4 | — |

### Storage Highlights

| Hostname | Primary Storage | Secondary |
|:---|:---|:---|
| `ai-master` | 238 GB NVMe (Lenovo) | — |
| `orin-nano` | 466 GB NVMe (Flexxon) | — |
| `maynard-Z170N` | 1.8 TB NVMe (970 EVO+) | 3×1.8 TB HDD + 112 GB SSD |
| `agx-orin` | 119 GB NVMe (Fanxiang) | 59 GB eMMC |
| `pihole` | 30 GB eMMC | — |

### Services & Ports (Defined in `profile_infra.yaml`)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

Loaded models: `agx-orin` runs `Qwen4-35B-A3B-UD-IQ4_XS` (split GGUF); `maynard-Z170N` runs `qwen2.5-coder-7b`.

## Deployment & Wiring

### Ansible Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS & infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/edge compute |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN (`wol=true`) is enabled for `z170n` and `thinkpad-p53`.

### Discovery & Telemetry Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live addresses and specs.
2. **`hardware_inventory.py`** — Probes each node (CPU, memory, block devices, NICs, PCI), writes per-host YAML (e.g., `agx-orin.yaml`).
3. **`telemetry_payload.py`** — Reads YAML files + `inventory.json`, renders dashboard JSON with role badges, hardware/service status, and headline metrics.
4. **`profile_infra.yaml`** — Operator edits intent; drift is computed by diffing `defined` vs. `detected` fields.

### IP Reconciliation Note

IPs in `inventory.ini` (static Ansible targets) may differ from live probed IPs in per-host YAML files.

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:04 AM EST.*
