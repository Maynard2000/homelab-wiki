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

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6C, 3.5 GHz | 16 GB DDR4 / 238 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE 8C, 1.98 GHz | 466 GB NVMe | Orin nvgpu |
| `maynard-Z170N` | i7-6700K 8T, 4.2 GHz | 16 GB DDR4 / 3.6 TB+ | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE 12C, 2.2 GHz | 59 GB eMMC + 119 GB NVMe | Orin nvgpu |
| `pihole` | Cortex-A72 4C, 1.5 GHz | 30 GB eMMC | — |
| `appliance` | 4C, 1.5 GHz (Pi 4B) | — | — |
| `sandbox` | Cortex-A72 4C, 1.8 GHz | 7.4 GB eMMC | — |
| `infra-pi-01` | 4C, 1.5 GHz (Pi 4B) | — | — |
| `worker-01` | 4C, 1.5 GHz (Pi 4B) | — | — |

### Services & Ports (Defined)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

Loaded models: `agx-orin` runs **Qwen4-35B-A3B-UD-IQ4_XS** (split GGUF), `maynard-Z170N` runs **qwen2.5-coder-7b**.

### Drift Status

All registered nodes in `profile_infra.yaml` report `drift: none` — defined roles and detected roles are in sync. Future roles (e.g., `vision-inference` and `ml-offload` on `agx-orin`, `code-scout` on `maynard-Z170N`) are excluded from drift calculations.

## Deployment & Wiring

### Ansible Inventory Groups

`inventory.ini` organizes hosts into five groups:

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/accelerated nodes |
| `[all:vars]` | — | Shared SSH key, Python interpreter |

Wake-on-LAN (`wol=true`) is enabled for `z170n` and `thinkpad-p53`.

### Discovery & Telemetry Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live addresses and specs.
2. **`hardware_inventory.py`** — Probes each node, writes per-host YAML (e.g., `agx-orin.yaml`) with CPU lines, block devices, NIC state, and PCI devices.
3. **`telemetry_payload.py`** — Reads inventory + hardware YAMLs, renders dashboard JSON with `role_badge`, `hardware_status`, `service_status`, and headline metrics.

### IP Reconciliation Note

IPs in `inventory.ini` (static Ansible targets) may differ from probed IPs in per-host YAML files. The authoritative live address is resolved through `inventory.json` via the `${INVENTORY.<host>.ip}` variable pattern in `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
|

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:12 PM EST.*
