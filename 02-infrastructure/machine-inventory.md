# Master Hardware & Machine Inventory

## Purpose & Architecture

This page is the single source of truth for every physical machine in the homelab. It consolidates hardware specs, network addresses, assigned roles, and running services into one reference. The inventory is maintained across three layers:

- **`inventory.ini`** — Ansible host definitions grouped by function (control, infra, appliances, compute, workers).
- **`inventory.json`** — Machine-readable snapshot consumed by `profile_infra.yaml` and the Raphael control plane.
- **`profile_infra.yaml`** — Operator-authored intent with three-state semantics: **defined** (what you want), **detected** (what's actually running), and **future** (planned). Drift is calculated by comparing defined vs. detected.

Each node is probed periodically by `hardware_inventory.py`, which writes per-host YAML files (e.g., `ai-master.yaml`, `orin-nano.yaml`) containing CPU, memory, storage, NIC, and PCI device data. The telemetry layer (`telemetry_payload.py`) reads these files and renders live status for the dashboard.

Addresses in `profile_infra.yaml` use variable references like `${INVENTORY.agx-orin.ip}` that resolve dynamically from `inventory.json`, so IP changes only need updating in one place.

## Configuration & Components

### Full Machine Inventory

| Hostname (`IP`) | Hardware | Arch | Cores; RAM |
| :--- | :--- | :--- | :--- |
| `ai-master` (`192.168.1.102`) | Lenovo ThinkCentre, i5-8500T | x86_64 | 6; 16 GB DDR4 |
| `pihole` (`192.168.1.2`) | Raspberry Pi 4B Rev 1.1 | aarch64 | 4; — |
| `infra-pi-01` (`192.168.1.110`) | Raspberry Pi 4B Rev 1.5 | aarch64 | 4; — |
| `appliance` (`192.168.1.167`) | Raspberry Pi 4B Rev 1.5 | aarch64 | 4; — |
| `sandbox` (`192.168.1.99`) | Raspberry Pi 4B Rev 1.5 | aarch64 | 4; — |
| `worker-01` (`192.168.1.196`) | Raspberry Pi 4B Rev 1.1 | aarch64 | 4; — |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Gigabyte Z170N, i7-6700K | x86_64 | 8; 16 GB DDR4 |
| `orin-nano` (`192.168.1.116`) | NVIDIA Jetson Orin NX | aarch64 | 8; — |
| `agx-orin` (`192.168.1.128`) | NVIDIA Jetson AGX Orin | aarch64 | 12; — |

### Storage Highlights

| Host | Primary Drive | Secondary |
|:---|:---|:---|
| `ai-master` | NVMe Lenovo 256 GB | — |
| `maynard-Z170N` | NVMe Samsung 970 EVO 2 TB | 3× 1.8 TB HDD + 120 GB SSD |
| `orin-nano` | NVMe FLEXXON 466 GB | — |
| `agx-orin` | NVMe Fanxiang S501 128 GB | eMMC 59.3 GB |

### GPU & Accelerators

| Host | GPU | VRAM |
|:---|:---|:---|
| `maynard-Z170N` | NVIDIA GTX 1080 Ti | 11 GB |
| `orin-nano` | Orin (nvgpu) integrated | shared |
| `agx-orin` | Orin (nvgpu) integrated | shared |

### Role Assignments

| Host | Role | Key Services |
|:---|:---|:---|
| `ai-master` | Control Plane | `raphael-web`, Ansible controller |
| `orin-nano` | Sensory & RAG Hub | `raphael-router`, STT/TTS, Qdrant, NFS |
| `maynard-Z170N` | Tier-1 Fast Tactician | `llama-server` (qwen2.5-coder-7b) |
| `agx-orin` | Tier-2 Deep Strategist | `llama-server` (Qwen4-35B), Qdrant |
| `pihole` | DNS / Ad-blocking | Pi-hole |
| `worker-01` | Worker | Cluster node |

## Deployment & Wiring

### Ansible Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | Local connection |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra |
| `[appliances]` | `appliance`, `sandbox` | Pi-based utilities |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/edge AI |
| `[workers]` | `worker-01` | General worker |

### Network & MAC Addresses

All nodes connect via gigabit Ethernet (`1000 Mb/s`) on the `192.168.1.0/24` subnet. Wake-on-LAN (`wol=true`) is enabled for `z170n` and `thinkpad-p53`. SSH uses a shared private key with `StrictHostKeyChecking` disabled for seamless automation.

### Service Ports (Confirmed Running)

| Host | Service | Port |
|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 |
| `agx-orin` | `qdrant` | 6333 |
| `agx-orin` | `raphael-rag` | 8002 |
| `maynard-Z170N` | `llama-server` | 8080 |

### Discovery & Drift Detection

The `hardware_inventory.py` tool reads `inventory.json` and probes each node via SSH. Results are written as per-host YAML files with a `probed_utc` timestamp. The `profile_infra.yaml` state semantics allow you to track three dimensions:

- **Defined** — what you declared in IaC (authoritative).
- **Detected** — what the machine actually reports (read-only, refreshed by discovery).
- **Future** — planned additions excluded from drift calculations.

When defined and detected diverge, drift is flagged. Currently all registered nodes report `drift: none`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|:---|:---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup. |
| **NIC** | Network Interface Card — the physical (or virtual) network port on a machine. |
| **NVMe** | Non-Volatile Memory Express — a fast storage protocol for SSDs connected via PCIe. |
| **eMMC** | Embedded MultiMediaCard — soldered flash storage, common on embedded boards like Jetsons. |
| **SoC** | System on a Chip — all computing components integrated onto a single chip. |
| **DDR4** | Double Data Rate 4 SDRAM — the standard RAM type in current desktop

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:22 AM EST.*
