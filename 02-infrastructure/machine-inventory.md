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
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Bare-metal GPU inference (`llama-server`) |
| **Tier-2 Deep Strategist** | `agx-orin` (`192.168.1.128`) | Deep reasoning, Qdrant/RAG mirror, vision/ML |
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Pi-hole DNS sinkhole |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimentation & testing |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker node |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6C x86_64 | 16 GB DDR4 / 256 GB NVMe | UHD 630 (iGPU) |
| `maynard-Z170N` | i7-6700K 8C x86_64 | 16 GB DDR4 / 2 TB NVMe + 3×1.8 TB HDD | GTX 1080 Ti 11 GB |
| `orin-nano` | Cortex-A78AE 8C aarch64 | 465 GB NVMe | Orin nvgpu |
| `agx-orin` | Cortex-A78AE 12C aarch64 | 119 GB NVMe + 59 GB eMMC | Orin nvgpu |
| `pihole` | Cortex-A72 4C aarch64 | 30 GB eMMC | — |
| `appliance` | 4C aarch64 (Pi 4B) | — | — |
| `infra-pi-01` | 4C aarch64 (Pi 4B) | — | — |
| `sandbox` | Cortex-A72 4C aarch64 | 7.4 GB eMMC | — |
| `worker-01` | 4C aarch64 (Pi 4B) | — | — |

### Services & Ports (from `profile_infra.yaml`)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

Loaded models: `agx-orin` runs `Qwen4-35B-A3B-UD-IQ4_XS` (split GGUF); `maynard-Z170N` runs `qwen2.5-coder-7b`.

### Ansible Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS & infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/accelerated |
| `[workers]` | `worker-01` | General-purpose |

All hosts use `ansible_user=maynard` with SSH key auth. Nodes with `wol=true` (`z170n`, `thinkpad-p53`) support Wake-on-LAN.

## Deployment & Wiring

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live addresses, MACs, and basic specs.
2. **`hardware_inventory.py`** — Reads `inventory.json`, SSHes into each node, collects CPU/memory/storage/NIC/PCI data, and writes per-host YAML files (e.g., `ai-master.yaml`).
3. **`telemetry_payload.py`** — Aggregates per-host YAML into a dashboard payload with role badges, hardware status, service status, and headline metrics.

### Drift Detection

`profile_infra.yaml` compares three states per node:

- **Defined** — Operator intent (services, roles, ports).
- **Detected** — Machine-observed reality (running services, loaded models).
- **Future** — Planned additions excluded from drift calculations.

When `defined` ≠ `detected`, drift is flagged. Currently all registered nodes report `drift: none`.

### Network Addresses

IPs are resolved dynamically via `${INVENTORY.<hostname>.ip}` variable references. The `inventory.ini` file contains static `target_ip` values used as Ansible defaults, while `inventory.json` holds the authoritative live addresses. Per-host YAML files record the last probed IP (e.g., `agx-orin` at `192.168.1.128`, `appliance` at `192.168.1.167`).

### SSH & Connectivity

All nodes are reachable via SSH with `Strict

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:47 AM EST.*
