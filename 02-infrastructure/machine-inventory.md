# Master Hardware & Machine Inventory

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
| **Control Plane** | `ai-master` (`192.168.1.102`) | Raphael control plane, Ansible controller |
| **Sensory & RAG Hub** | `orin-nano` (`192.168.1.116`) | Triage router, STT/TTS, Qdrant, NFS |
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Bare-metal GPU inference (`llama-server`) |
| **Tier-2 Deep Strategist** | `agx-orin` (`192.168.1.128`) | Deep reasoning, Qdrant/RAG mirror |
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Pi-hole DNS sinkhole |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance role |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Testing & experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | Cluster worker node |

> **Note:** IPs shown are from the latest hardware probe YAML files. `inventory.ini` may hold different static addresses; `inventory.json` is the authoritative runtime source.

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6c/6t | 16 GB DDR4 / 238 GB NVMe | Intel UHD 630 (iGPU) |
| `maynard-Z170N` | i7-6700K 4c/8t | 16 GB DDR4 / 2 TB NVMe + 3×1.8 TB HDD | GTX 1080 Ti 11 GB |
| `orin-nano` | Cortex-A78AE 8c | 465 GB NVMe | Orin nvgpu |
| `agx-orin` | Cortex-A78AE 12c | 59 GB eMMC + 119 GB NVMe | Orin nvgpu |
| `pihole` | Cortex-A72 4c | 30 GB eMMC | — |
| `appliance` | Cortex-A72 4c | — | — |
| `infra-pi-01` | Cortex-A72 4c | — | — |
| `sandbox` | Cortex-A72 4c | 7.4 GB eMMC | — |
| `worker-01` | Cortex-A72 4c | — | — |

### Services & Ports (from `profile_infra.yaml`)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

**Loaded models:** `agx-orin` runs `Qwen4-35B-A3B-UD-IQ4_XS` (GGUF, 2-shard); `maynard-Z170N` runs `qwen2.5-coder-7b`.

### Ansible Groups (`inventory.ini`)

| Group | Members |
|:---|:---|
| `[control]` | `ai-master` (local connection) |
| `[infra]` | `pihole`, `infra-pi-01` |
| `[appliances]` | `appliance`, `sandbox` |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` |
| `[workers]` | `worker-01` |

All hosts use `ansible_user=maynard`. Wake-on-LAN (`wol=true`) is enabled for `z170n` and `thinkpad-p53`. SSH private key and `StrictHostKeyChecking` are configured globally under `[all:vars]`.

## Deployment & Wiring

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` from network scans and MAC address matching.
2. **`hardware_inventory.py`** — SSHes into each node, collects CPU, memory, block devices, NICs, and PCI data. Writes per-host YAML (e.g., `agx-orin.yaml`).
3. **`telemetry_payload.py`** — Reads YAML files + `inventory.json`, renders dashboard JSON with node status, role badges, hardware bars, and service states.

### Drift Detection

`profile_infra.yaml` compares **defined** roles/services against **detected** ones. The `status.drift` field reports `none` when they match. Future-state entries are excluded from drift calculations.

### Network Interfaces (Active)

| Hostname | Interface | Speed | MAC |
|:---|:---|:---|:---|
| `ai-master` | `eno1` | 1 Gb/s | `e8:6a:64:e8:3f:5b` |
| `maynard-Z170N` | `enp9s0` | 1 Gb/s | `1c:1b:0d:06:62:2b` |
| `orin-nano` | `enP8p1s0` | 1 Gb/s | `48:b0:2d:f7:a3:e6` |
| `agx-orin` | `eno1` | 1 Gb/s | `48:b0:2d:78:aa:6a` |
| `

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:52 AM EST.*
