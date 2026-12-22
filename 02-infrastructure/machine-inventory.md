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
| **Sensory & RAG Hub** | `orin-nano` (`192.168.1.116`) | Triage router (`raphael-router`), STT/TTS, Qdrant + `raphael-rag`, NFS |
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Bare-metal GPU inference (`llama-server`) for fast code & ops tasks |
| **Tier-2 Deep Strategist** | `agx-orin` (`192.168.1.128`) | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror |
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Network-wide DNS sinkhole and ad blocking |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Supporting infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing and experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM | GPU; Storage |
| :--- | :--- | :--- | :--- |
| `ai-master` | i5-8500T 6c/6t | 16 GB DDR4 | UHD 630 (iGPU); 238 GB NVMe |
| `maynard-Z170N` | i7-6700K 4c/8t | 16 GB DDR4 | GTX 1080 Ti 11 GB; 2 TB NVMe + 3×1.8 TB HDD |
| `orin-nano` | Cortex-A78AE 8c | — | Orin nvgpu; 466 GB NVMe |
| `agx-orin` | Cortex-A78AE 12c | — | Orin nvgpu; 119 GB NVMe + 59 GB eMMC |
| `pihole` | Cortex-A72 4c | — | —; 30 GB eMMC |
| `appliance` | Cortex-A72 4c | — | —; — |
| `sandbox` | Cortex-A72 4c | — | —; 7.4 GB eMMC |
| `infra-pi-01` | 4c @ 1.5 GHz | — | —; — |
| `worker-01` | 4c @ 1.5 GHz | — | —; — |

### Services & Ports (Detected)

| Hostname | Service | Port | Model / Notes |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | Qwen4-35B-A3B-UD-IQ4_XS |
| `agx-orin` | `raphael-rag` | 8002 | RAG pipeline |
| `agx-orin` | `qdrant` | 6333 | Vector DB |
| `maynard-Z170N` | `llama-server` | 8080 | qwen2.5-coder-7b |

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | Local connection, Ansible controller |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/AI compute; WOL on z170n & p53 |
| `[workers]` | `worker-01` | General worker |

## Deployment & Wiring

### Discovery & Probing

`hardware_inventory.py` reads `inventory.json` to enumerate nodes, SSHes into each host, and collects:

- **CPU** — architecture, core count, model, max MHz
- **Memory** — slot count, size, type, speed
- **Block devices** — NVMe, SATA, eMMC with model and capacity
- **NICs** — interface state, speed, MAC, driver
- **PCI devices** — [GPU](/glossary#gpu), network controllers, SATA controllers

Output is written as per-host YAML (e.g., `agx-orin.yaml`, `ai-master.yaml`) with a `probed_utc` timestamp.

### Telemetry Pipeline

`telemetry_payload.py` consumes the probed YAML files and `inventory.json` to produce a dashboard payload. Each node entry includes:

- **[Role badge](/glossary#role-badge)** — derived from metadata or defaults to "CONTROL PLANE" / "WORKER"
- **Hardware status** — derived from probe recency and reachability
- **Service status** — running/stopped state per service
- **Headline metric** — "Online", "Offline", or "Tap Scan Nodes" (unprobed)
- **Bars & specs** — CPU, memory, storage utilization rendered as dashboard bars

### Drift Detection

`profile_infra.yaml` compares `defined` roles/services against `detected` roles/services. When they diverge, drift is flagged. Currently all registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`) report **drift: none**.

### Wake-on-LAN

Two compute nodes are configured with `wol=true` in `inventory.ini`:

- `z170n` (`192.168.1.40`) — MAC `1c:1b:0d:06:6

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:47 AM EST.*
