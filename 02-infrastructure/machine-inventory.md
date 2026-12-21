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
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimentation & testing |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker |

### Hardware Specs at a Glance

| Hostname | CPU | RAM | GPU; Storage |
| :--- | :--- | :--- | :--- |
| `ai-master` | i5-8500T 6c/6t | 16 GB DDR4 | UHD 630 (iGPU); 256 GB NVMe |
| `maynard-Z170N` | i7-6700K 4c/8t | 16 GB DDR4 | GTX 1080 Ti 11 GB; 2 TB NVMe + 3×1.8 TB HDD |
| `agx-orin` | Cortex-A78AE 12c | 32 GB (onboard) | Orin nvgpu; 128 GB NVMe + 64 GB eMMC |
| `orin-nano` | Cortex-A78AE 8c | 16 GB (onboard) | Orin nvgpu; 466 GB NVMe |
| `pihole` | Cortex-A72 4c | 4 GB (Pi 4) | —; 32 GB µSD |
| `appliance` | Cortex-A72 4c | 4 GB (Pi 4) | —; µSD |
| `sandbox` | Cortex-A72 4c | 4 GB (Pi 4) | —; 8 GB µSD |
| `worker-01` | Cortex-A72 4c | 4 GB (Pi 4) | —; µSD |
| `infra-pi-01` | Cortex-A72 4c | 4 GB (Pi 4) | —; µSD |

### Services & Ports (AI Nodes)

| Hostname | Service | Port | Unit; Model |
| :--- | :--- | :--- | :--- |
| `agx-orin` | `llama-server` | 8080 | `llama-server.service`; Qwen4-35B-A3B-UD-IQ4_XS |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service`; — |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service`; — |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service`; qwen2.5-coder-7b |

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | Local connection, Ansible controller |
| `[infra]` | `pihole`, `infra-pi-01` | DNS & infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated-purpose Pi nodes |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/accelerated workloads |
| `[workers]` | `worker-01` | General-purpose worker |

## Deployment & Wiring

### Discovery & Probing Pipeline

1. **`discover_nodes`** scans the network and writes `inventory.json` with live addresses, MACs, and specs.
2. **`hardware_inventory.py`** reads `inventory.json`, SSHes into each node, and collects CPU topology, memory slots, block devices, NIC state, and PCI devices. Output is written as per-host YAML files (e.g., `agx-orin.yaml`, `ai-master.yaml`).
3. **`telemetry_payload.py`** ingests the YAML files and renders the dashboard payload with role badges, hardware status, service status, and headline metrics.

### IP Address Reconciliation

IPs in `inventory.ini` (static Ansible targets) may differ from live probed addresses in the YAML files. The canonical live IP is whatever `hardware_inventory.py` last recorded. For example, `inventory.ini` lists `agx-orin` at `192.168.1.42`, but the probed YAML shows `192.168.1.128`. The `profile_infra.yaml` variable `${INVENTORY.agx-orin.ip}` resolves from `inventory.json`, which tracks the current address.

### Wake-on-LAN

Two compute nodes have `wol=true` in `inventory.ini`: `z170n` (`192.168.1.40`) and `thinkpad-p53` (`192.168.1.43`). These machines can be powered on remotely via magic packets.

### SSH Configuration

All hosts use `ansible_user=maynard` with a shared private

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:26 PM EST.*
