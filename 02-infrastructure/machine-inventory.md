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
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimental / testing |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker |

### Hardware Specs at a Glance

| Hostname (`IP`) | CPU | RAM / GPU |
|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T @ 2.1 GHz, 6c | 16 GB DDR4 / UHD 630 iGPU |
| `maynard-Z170N` (`192.168.1.103`) | i7-6700K @ 4.0 GHz, 8c | 16 GB DDR4 / GTX 1080 Ti 11 GB |
| `orin-nano` (`192.168.1.116`) | Cortex-A78AE, 8c @ 1.98 GHz | Orin nvgpu (integrated) |
| `agx-orin` (`192.168.1.128`) | Cortex-A78AE, 12c @ 2.2 GHz | Orin nvgpu (integrated) |
| `pihole` (`192.168.1.2`) | Cortex-A72, 4c @ 1.5 GHz | Pi 4B (no GPU) |
| `appliance` (`192.168.1.167`) | 4c @ 1.5 GHz | Pi 4B (no GPU) |
| `sandbox` (`192.168.1.99`) | Cortex-A72, 4c @ 1.8 GHz | Pi 4B (no GPU) |
| `infra-pi-01` (`192.168.1.110`) | 4c @ 1.5 GHz | Pi 4B (no GPU) |
| `worker-01` (`192.168.1.196`) | 4c @ 1.5 GHz | Pi 4B (no GPU) |

### Storage Highlights

| Hostname | Primary Storage | Secondary |
|:---|:---|:---|
| `ai-master` | NVMe 256 GB Lenovo | — |
| `maynard-Z170N` | NVMe 2 TB Samsung 970 EVO+ | 3× 1.8 TB SATA HDD, 112 GB SATA SSD |
| `orin-nano` | NVMe 466 GB FLEXXON | — |
| `agx-orin` | NVMe 119 GB Fanxiang S501 | eMMC 59 GB |
| `pihole` | eMMC 30 GB | zram 2 GB |

### Services & Ports (AI Nodes)

| Hostname | Service | Port | Model / Notes |
|:---|:---|:---|:---|
| `maynard-Z170N` | `llama-server` | 8080 | qwen2.5-coder-7b |
| `agx-orin` | `llama-server` | 8080 | Qwen4-35B-A3B-UD-IQ4_XS |
| `agx-orin` | `qdrant` | 6333 | Vector DB |
| `agx-orin` | `raphael-rag` | 8002 | RAG service |

## Deployment & Wiring

### Ansible Inventory Groups (`inventory.ini`)

Hosts are organized into five groups that control play targeting:

- **`[control]`** — `ai-master` (local connection, Ansible controller).
- **`[infra]`** — `pihole`, `infra-pi-01` (infrastructure services).
- **`[appliances]`** — `appliance`, `sandbox` (dedicated-purpose Pi nodes).
- **`[compute]`** — `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` (GPU/accelerated workloads).
- **`[workers]`** — `worker-01` (general-purpose).

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN (`wol=true`) is enabled on `z170n` and `thinkpad-p53`.

### Hardware Discovery Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live addresses and specs.
2. **`hardware_inventory.py`** — Probes each node (CPU, memory, block devices, NICs, PCI) and writes per-host YAML files (e.g., `agx-orin.yaml`).
3. **`telemetry_payload.py`** — Reads the

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:04 PM EST.*
