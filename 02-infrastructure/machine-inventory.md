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
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Network-wide DNS sinkhole and ad blocking |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Supporting infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimental / disposable testing |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs (Probed)

| Hostname (`IP`) | CPU / Arch | RAM | GPU / Accelerator |
|:---|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T 6C x86_64 | 16 GB DDR4 | Intel UHD 630 (iGPU) |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K 8C x86_64 | 16 GB DDR4 | GTX 1080 Ti 11 GB |
| `orin-nano` (`192.168.1.116`) | Cortex-A78AE 8C aarch64 | — | Orin nvgpu |
| `agx-orin` (`192.168.1.128`) | Cortex-A78AE 12C aarch64 | — | Orin nvgpu |
| `pihole` (`192.168.1.2`) | Cortex-A72 4C aarch64 | — | — |
| `appliance` (`192.168.1.167`) | 4C aarch64 (Pi 4B) | — | — |
| `infra-pi-01` (`192.168.1.110`) | 4C aarch64 (Pi 4B) | — | — |
| `sandbox` (`192.168.1.99`) | Cortex-A72 4C aarch64 | — | — |
| `worker-01` (`192.168.1.196`) | 4C aarch64 (Pi 4B) | — | — |

### Storage Highlights

| Hostname | Primary Storage | Secondary |
|:---|:---|:---|
| `ai-master` | 238.5 GB NVMe (Lenovo) | — |
| `maynard-Z170N-Gaming-5` | 1.8 TB NVMe (Samsung 970 EVO+) | 3× 1.8 TB SATA HDD, 112 GB SATA SSD |
| `orin-nano` | 465.8 GB NVMe (Flexxon) | — |
| `agx-orin` | 119.2 GB NVMe (Fanxiang S501) | 59.3 GB eMMC |

### Services & Ports (from `profile_infra.yaml`)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N-Gaming-5` | `llama-server` | 8080 | `llama-server.service` |

Loaded models: `agx-orin` runs **Qwen4-35B-A3B-UD-IQ4_XS** (GGUF, 2-shard); `maynard-Z170N-Gaming-5` runs **qwen2.5-coder-7b**.

## Deployment & Wiring

### Ansible Inventory Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated-purpose Pi nodes |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/accelerated workloads |
| `[workers]` | `worker-01` | General-purpose worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN (`wol=true`) is enabled on `z170n` and `thinkpad-p53`.

### Discovery & Telemetry Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live addresses, MACs, and specs.
2. **`hardware_inventory

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:02 AM EST.*
