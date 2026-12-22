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
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Network-wide DNS sinkhole and ad blocking |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Supporting infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing and experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specifications

| Hostname | CPU | RAM | GPU / Accelerator |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T @ 2.1 GHz (6c) | 16 GB DDR4-2666 | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE @ 1.98 GHz (8c) | — | Orin nvgpu |
| `maynard-Z170N` | i7-6700K @ 4.0 GHz (8c) | 16 GB DDR4-2133 | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE @ 2.2 GHz (12c) | — | Orin nvgpu |
| `pihole` | Cortex-A72 @ 1.5 GHz (4c) | — | — |
| `appliance` | Cortex-A72 @ 1.5 GHz (4c) | — | — |
| `sandbox` | Cortex-A72 @ 1.8 GHz (4c) | — | — |
| `worker-01` | Cortex-A72 @ 1.5 GHz (4c) | — | — |

### Storage Highlights

| Hostname | Primary Drive | Secondary / Bulk |
|:---|:---|:---|
| `ai-master` | 238 GB NVMe (Lenovo) | — |
| `orin-nano` | 466 GB NVMe (Flexxon) | — |
| `maynard-Z170N` | 1.8 TB NVMe (970 EVO+) | 3× 1.8 TB HDD + 112 GB SSD |
| `agx-orin` | 119 GB NVMe (Fanxiang) | 59 GB eMMC |
| `pihole` | 30 GB eMMC | — |
| `sandbox` | 7.4 GB eMMC | — |

### Services & Ports (profile_infra.yaml)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

`agx-orin` runs model `Qwen4-35B-A3B-UD-IQ4_XS` (GGUF, 2-shard). `maynard-Z170N` runs `qwen2.5-coder-7b`. Both nodes report **drift: none** — defined and detected states are in sync.

### Ansible Inventory Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra support |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/edge compute; `z170n` & `thinkpad-p53` have `wol=true` |
| `[workers]` | `worker-01` | General-purpose worker |

All hosts use `ansible_user=maynard` with a shared SSH private key and `StrictHostKeyChecking` disabled.

## Deployment & Wiring

### Discovery & Probing

`hardware_inventory.py` reads `inventory.json`, SSHes into each node, and collects:

- **CPU** — architecture, core count, model, max/cur MHz
- **Memory** — slot-level detail (size, type, speed, manufacturer)
- **Block devices** — NVMe, SATA, eMMC with model, serial, size
- **NICs** — interface state, speed, [MAC](/glossary#mac), driver
- **PCI devices** — full `lspci` enumeration

Output is written as per-host YAML (e.g., `agx-orin.yaml`) with a `probed_utc` timestamp. The script supports `node="

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:44 PM EST.*
