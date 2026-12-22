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
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Network-wide DNS filtering and ad-blocking |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Supporting infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing and experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6C x86_64 | 16 GB DDR4 / 238 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE 8C aarch64 | 466 GB NVMe | Orin nvgpu |
| `maynard-Z170N` | i7-6700K 8C x86_64 | 16 GB DDR4 / 3.7 TB+ | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE 12C aarch64 | 59 GB eMMC + 119 GB NVMe | Orin nvgpu |
| `pihole` | Cortex-A72 4C aarch64 | 30 GB eMMC | — |
| `infra-pi-01` | 4C aarch64 | — | — |
| `appliance` | 4C aarch64 | — | — |
| `sandbox` | Cortex-A72 4C aarch64 | 7.4 GB eMMC | — |
| `worker-01` | 4C aarch64 | — | — |

### Services & Ports (Defined)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

### Drift Status

All registered nodes currently report **drift: none** — defined roles and detected roles are in sync. The `agx-orin` has a future role for `vision-inference` and `ml-offload` that is excluded from drift calculations.

## Deployment & Wiring

### Ansible Inventory Groups

`inventory.ini` organizes hosts into five groups:

- **`[control]`** — `ai-master` (local connection, Ansible controller)
- **`[infra]`** — `pihole`, `infra-pi-01`
- **`[appliances]`** — `appliance`, `sandbox`
- **`[compute]`** — `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` (WoL-enabled)
- **`[workers]`** — `worker-01`

All hosts use `ansible_user=maynard` with a shared SSH private key. `z170n` and `thinkpad-p53` have Wake-on-LAN (`wol=true`) configured for power management.

### Hardware Discovery Pipeline

1. **`discover_nodes`** scans the network and writes `inventory.json`.
2. **`hardware_inventory.py`** reads `inventory.json`, SSHes into each node, and probes CPU, memory slots, block devices, NICs, and PCI devices. Output is written as per-host YAML (e.g., `agx-orin.yaml`).
3. **`telemetry_payload.py`** aggregates YAML files into a dashboard payload with `updated_utc`, per-node `bars`, `specs`, `hw_specs`, and `services`.

### Network Interfaces (Active)

| Hostname | Interface | Speed | MAC |
|:---|:---|:---|:---|
| `ai-master` | `eno1` | 1000 Mb/s | `e8:6a:64:e8:3f:5b` |
| `orin-nano` | `enP8p1s0` | 1000 Mb/s | `48:b0:2d:f7:a3:e6` |
| `agx-orin` | `eno1` | 1000 Mb/s | `48:b0:2d:78:aa:6a` |
| `maynard-Z170N` | `enp9s0` | 1000 Mb/s | `1c:1b:0d:06:62:2b` |
| `pihole`

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:21 PM EST.*
