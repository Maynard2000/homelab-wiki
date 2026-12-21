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
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimental / testing |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker node |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6c/6t x86_64 | 16 GB DDR4 / 238 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE 8c aarch64 | 465 GB NVMe | Orin nvgpu |
| `maynard-Z170N` | i7-6700K 8c/8t x86_64 | 16 GB DDR4 / 5.5 TB mixed | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE 12c aarch64 | 59 GB eMMC + 119 GB NVMe | Orin nvgpu |
| `pihole` | Cortex-A72 4c aarch64 | 30 GB eMMC | — |
| `infra-pi-01` | 4c aarch64 (Pi 4B) | — | — |
| `appliance` | 4c aarch64 (Pi 4B) | — | — |
| `sandbox` | Cortex-A72 4c aarch64 | 7.4 GB eMMC | — |
| `worker-01` | 4c aarch64 (Pi 4B) | — | — |

### Services & Ports (from `profile_infra.yaml`)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

Loaded models: `agx-orin` runs **Qwen4-35B-A3B-UD-IQ4_XS** (GGUF, 2-shard); `maynard-Z170N` runs **qwen2.5-coder-7b**.

### Drift Status

All registered nodes (`agx-orin`, `maynard-Z170N`, `orin-nano`) report **drift: none** — defined roles match detected roles. Future roles (e.g., `vision-inference`, `ml-offload` on `agx-orin`; `code-scout` on `maynard-Z170N`) are excluded from drift calculations.

## Deployment & Wiring

### Ansible Inventory Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/edge compute; `z170n` & `thinkpad-p53` have `wol=true` |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. `ai-master` connects locally (no SSH hop). Wake-on-LAN is enabled for `z170n` and `thinkpad-p53`.

### Hardware Inventory Probing

`hardware_inventory.py` iterates nodes from `inventory.json`, runs system probes (CPU, memory, block devices, NICs, PCI), and writes per-host YAML files. The `run()` function accepts `node="all"` or a specific hostname, with a `refresh` flag to force re-discovery. Output files are consumed by `telemetry_payload.py` for dashboard rendering.

### Telemetry & Dashboard

`telemetry_payload.py` assembles a JSON payload with per-node metadata: `role_badge`, `purpose`, `hardware_status`, `service_status`, and `headline_metric`. The headline metric logic: if the node is live and online → "Online"; if live but not online → "Offline"; otherwise → "Tap Scan Nodes". Bars and specs are loaded from the probed YAML files.

### IP Reconciliation Note

IPs in `inventory.ini` (static Ansible targets) differ

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:26 AM EST.*
