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
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6C x86_64 | 16 GB DDR4 / 238 GB NVMe | UHD 630 (iGPU) |
| `maynard-Z170N` | i7-6700K 8C x86_64 | 16 GB DDR4 / 2 TB NVMe + 5.4 TB HDD | GTX 1080 Ti 11 GB |
| `orin-nano` | Cortex-A78AE 8C aarch64 | 466 GB NVMe | Orin nvgpu |
| `agx-orin` | Cortex-A78AE 12C aarch64 | 119 GB NVMe + 59 GB eMMC | Orin nvgpu |
| `pihole` | Cortex-A72 4C aarch64 | 30 GB eMMC | — |
| `appliance` | 4C aarch64 (Pi 4B) | — | — |
| `infra-pi-01` | 4C aarch64 (Pi 4B) | — | — |
| `sandbox` | Cortex-A72 4C aarch64 | 7.4 GB eMMC | — |
| `worker-01` | 4C aarch64 (Pi 4B) | — | — |

### Services & Ports (profile_infra.yaml)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

Active models: `agx-orin` runs **Qwen4-35B-A3B-UD-IQ4_XS** (split GGUF); `maynard-Z170N` runs **qwen2.5-coder-7b**.

### Ansible Groups (inventory.ini)

| Group | Members |
|:---|:---|
| `[control]` | `ai-master` (local connection) |
| `[infra]` | `pihole`, `infra-pi-01` |
| `[appliances]` | `appliance`, `sandbox` |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` |
| `[workers]` | `worker-01` |

All hosts use `ansible_user=maynard` with a shared SSH private key. `z170n` and `thinkpad-p53` have WOL (Wake-on-LAN) enabled.

## Deployment & Wiring

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with hostnames, IPs, MACs, and basic metadata.
2. **`hardware_inventory.py`** — SSHes into each node (or reads local data for `ai-master`), collects CPU topology, memory slots, block devices, NIC state, and PCI devices. Writes per-host YAML (e.g., `agx-orin.yaml`) with a `probed_utc` timestamp.
3. **`telemetry_payload.py`** — Reads the YAML files plus `inventory.json`, computes headline metrics (Online / Offline / Tap Scan Nodes), role badges, and service status bars for the dashboard.

### Network & MAC Reference

| Hostname (`IP`) | MAC Address | NIC Interface |
|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | `e8:6a:64:e8:3f:5b` | eno1 (1 Gb/s) |
| `orin-nano` (`192.168.1.116`) | `48:b0:2d:f7:a3:e6` | enP8p1s0 (1 Gb/s) |
| `agx-orin` (`192.168.1.128`) | `48:b0:2d:78:aa:6a` | eno1 (1 Gb/s) |
| `maynard-Z170N` (`192.168.1.103`)

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:43 PM EST.*
