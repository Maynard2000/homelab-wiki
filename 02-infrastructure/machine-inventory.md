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
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimentation & testing |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker node |

### Hardware Specs (Probed)

| Hostname | CPU | RAM | GPU; Storage |
| :--- | :--- | :--- | :--- |
| `ai-master` | i5-8500T 6c/6t | 16 GB DDR4 | UHD 630 (iGPU); 256 GB NVMe |
| `orin-nano` | Cortex-A78AE 8c | — | Orin nvgpu; 466 GB NVMe |
| `maynard-Z170N` | i7-6700K 4c/8t | 16 GB DDR4 | GTX 1080 Ti 11 GB; 2 TB NVMe + 3×1.8 TB HDD |
| `agx-orin` | Cortex-A78AE 12c | — | Orin nvgpu; 119 GB NVMe + 59 GB eMMC |
| `pihole` | Cortex-A72 4c | — | —; 30 GB eMMC |
| `appliance` | Cortex-A72 4c | — | —; — |
| `infra-pi-01` | Cortex-A72 4c | — | —; — |
| `sandbox` | Cortex-A72 4c | — | —; 7.4 GB eMMC |
| `worker-01` | Cortex-A72 4c | — | —; — |

### Services & Ports (profile_infra.yaml)

| Hostname | Service | Port | Unit; Loaded Model |
| :--- | :--- | :--- | :--- |
| `agx-orin` | llama-server | 8080 | `llama-server.service`; Qwen4-35B-A3B-UD-IQ4_XS |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service`; — |
| `agx-orin` | qdrant | 6333 | `qdrant.service`; — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service`; qwen2.5-coder-7b |

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS & infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/AI nodes; `wol=true` on z170n & thinkpad |
| `[workers]` | `worker-01` | General-purpose worker |

All hosts share `ansible_user=maynard` and a common SSH private key. `ansible_python_interpreter=auto_silent` is set globally.

## Deployment & Wiring

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live node data.
2. **`hardware_inventory.py`** — Reads `inventory.json`, SSHes into each node, collects CPU/memory/storage/NIC/PCI data, and writes per-host YAML files (e.g., `agx-orin.yaml`). Each file includes a `probed_utc` timestamp.
3. **`telemetry_payload.py`** — Reads the YAML files and `inventory.json` to build a dashboard payload with `updated_utc`, per-node `bars`, `specs`, `hw_specs`, `services`, and headline metrics.

### IP Addressing

IPs are resolved dynamically via `${INVENTORY.<hostname>.ip}` in `profile_infra.yaml`. The `inventory.ini` file also carries `target_ip` per host. When a node's IP changes, update `inventory.json` once — all downstream references resolve automatically.

### Drift Detection

`profile_infra.yaml` compares `roles.defined` vs. `roles.detected` and `services.defined` vs. `services.detected`. The `status.drift` field reports `none` when they match. Future-state entries are excluded from drift calculations.

### Wake-on-LAN

Nodes `z170n` and `thinkpad-p53` have `wol=true` in `inventory.ini`, enabling Ansible to wake them before running playbooks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | Automation tool that SSHes into servers to configure and manage them using declarative YAML playbooks and IN

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:28 AM EST.*
