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
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Pi-hole DNS sinkhole |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing environment |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T @ 2.1 GHz (6c) | 16 GB DDR4 / 238 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE (8c) | 466 GB NVMe | Orin nvgpu |
| `maynard-Z170N` | i7-6700K @ 4.0 GHz (8c) | 16 GB DDR4 / 3.6 TB+ | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE (12c) | 59 GB eMMC + 119 GB NVMe | Orin nvgpu |
| `pihole` | Cortex-A72 (4c) | 30 GB eMMC | None |
| `appliance` | 4c @ 1.5 GHz | — | None |
| `infra-pi-01` | 4c @ 1.5 GHz | — | None |
| `sandbox` | Cortex-A72 (4c) | 7.4 GB eMMC | None |
| `worker-01` | 4c @ 1.5 GHz | — | None |

### Services & Ports (profile_infra.yaml)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

### Drift Status

All registered nodes currently report **drift: none** — defined roles match detected roles. Future roles (e.g., `vision-inference`, `ml-offload` on `agx-orin`; `code-scout` on `maynard-Z170N`) are excluded from drift calculations.

## Deployment & Wiring

### Ansible Inventory Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Isolated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/edge compute |
| `[workers]` | `worker-01` | Cluster worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN (`wol=true`) is enabled for `z170n` and `thinkpad-p53`.

### Hardware Discovery Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live host data.
2. **`hardware_inventory.py`** — Probes each node (CPU, memory, block devices, NICs, PCI) and writes per-host YAML (e.g., `agx-orin.yaml`).
3. **`telemetry_payload.py`** — Reads inventory + per-host YAML, renders dashboard JSON with role badges, hardware/service status, and headline metrics.

### IP Reconciliation Note

`inventory.ini` and probed YAML files may show different IPs due to DHCP leases or static reassignment. The authoritative live IP is in `inventory.json` / per-host YAML. For example, `agx-orin` is listed as `192.168.1.42` in `inventory.ini` but probed at `192.168.1.128`. The `profile_infra.yaml` variable `${INVENTORY.agx-orin.ip}` resolves to the current live address.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **NIC** | Network Interface Card — the hardware port that connects a machine to the network. |
| **NVMe** | Non-Volatile Memory Express — a fast storage protocol for SSDs connected directly via PCIe. |
| **eMMC

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:50 AM EST.*
