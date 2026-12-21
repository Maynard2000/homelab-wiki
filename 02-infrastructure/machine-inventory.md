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
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance role |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Testing & experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6c, x86_64 | 16 GB DDR4 / 238 GB NVMe | UHD 630 (iGPU) |
| `maynard-Z170N` | i7-6700K 8c, x86_64 | 16 GB DDR4 / 2 TB NVMe + 3×1.8 TB HDD | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE 12c, aarch64 | 59 GB eMMC + 119 GB NVMe | Orin nvgpu |
| `orin-nano` | Cortex-A78AE 8c, aarch64 | 466 GB NVMe | Orin nvgpu |
| `pihole` | Cortex-A72 4c, aarch64 | 30 GB eMMC | — |
| `appliance` | 4c, aarch64 (Pi 4B) | — | — |
| `infra-pi-01` | 4c, aarch64 (Pi 4B) | — | — |
| `sandbox` | Cortex-A72 4c, aarch64 | 7.4 GB eMMC | — |
| `worker-01` | 4c, aarch64 (Pi 4B) | — | — |

### Services & Ports (from `profile_infra.yaml`)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

Loaded models: `agx-orin` runs **Qwen4-35B-A3B-UD-IQ4_XS** (2-shard GGUF); `maynard-Z170N` runs **qwen2.5-coder-7b**.

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS & infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated-purpose Pi nodes |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/accelerated workloads |
| `[workers]` | `worker-01` | General-purpose |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN (`wol=true`) is enabled on `z170n` and `thinkpad-p53`.

## Deployment & Wiring

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with hostnames, IPs, MACs, and basic metadata.
2. **`hardware_inventory.py`** — SSHes into each node (or reads `inventory.json` for the node list), runs `lscpu`, `lsblk`, `ip link`, `lspci`, `dmidecode`, and writes per-host YAML (e.g., `agx-orin.yaml`). Each file includes a `probed_utc` timestamp.
3. **`telemetry_payload.py`** — Aggregates per-host YAML + `inventory.json` into a JSON payload for the dashboard. Computes headline metrics: **Online**, **Offline**, or **Tap Scan Nodes** (unprobed).

### Drift Detection

`profile_infra.yaml` compares `roles.defined` vs. `roles.detected` and `services.defined` vs. `services.detected`. When these diverge, `status.drift` is set to a non-`none` value, flagging the node for operator review. The `future` state is excluded from drift calculations by design.

### IP Address Reconciliation

IPs in `inventory.ini` (static Ansible targets) may differ from live probed IPs in per-host YAML files. For example, `inventory.ini` lists `z170n` at `192.168.1.4

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:10 PM EST.*
