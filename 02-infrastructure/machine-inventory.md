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

### Hardware Specs (Probed Data)

| Hostname | CPU | RAM | GPU; Storage |
| :--- | :--- | :--- | :--- |
| `ai-master` | i5-8500T 6c/6t | 16 GB DDR4 | UHD 630 (iGPU); 238 GB NVMe |
| `orin-nano` | Cortex-A78AE 8c | — | Orin nvgpu; 466 GB NVMe |
| `maynard-Z170N` | i7-6700K 4c/8t | 16 GB DDR4 | GTX 1080 Ti 11 GB; 2 TB NVMe + 3×1.8 TB HDD |
| `agx-orin` | Cortex-A78AE 12c | — | Orin nvgpu; 119 GB NVMe + 59 GB eMMC |
| `pihole` | Cortex-A72 4c | — | —; 30 GB eMMC |
| `appliance` | 4c @ 1.5 GHz | — | —; — |
| `infra-pi-01` | 4c @ 1.5 GHz | — | —; — |
| `sandbox` | Cortex-A72 4c | — | —; 7.4 GB eMMC |
| `worker-01` | 4c @ 1.5 GHz | — | —; — |

### Services & Ports (from `profile_infra.yaml`)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

### Loaded Models

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` (GGUF, 2-part split) on `:8080`
- **`maynard-Z170N`** — `qwen2.5-coder-7b` on `:8080`

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | — |
| `[appliances]` | `appliance`, `sandbox` | — |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | `wol=true` on z170n & p53 |
| `[workers]` | `worker-01` | — |

## Deployment & Wiring

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live host data.
2. **`hardware_inventory.py`** — Reads `inventory.json`, SSHes into each node, collects CPU/memory/storage/NIC/PCI data, and writes per-host YAML files (e.g., `ai-master.yaml`).
3. **`telemetry_payload.py`** — Reads the YAML files and `inventory.json` to produce a dashboard-ready JSON payload with node status, hardware specs, service states, and headline metrics.

### Drift Detection

`profile_infra.yaml` compares **defined** roles/services against **detected** roles/services. When they diverge, drift is flagged. Currently all registered nodes (`agx-orin`, `maynard-Z170N`, `orin-nano`) report `drift: none`.

### Network & MAC Reference

All nodes connect via wired Gigabit Ethernet on the `192.168.1.0/24` subnet. Key MAC addresses from `inventory.ini`:

| Hostname | MAC Address |
|:---|:---|
| `ai-master` | `e8:6a:64:e8:3f:5b` |
| `pihole` | `dc:a6:32:4d:53:a4` |
| `orin-nano` | `48:b0:2d:f7:a3:e

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:45 AM EST.*
