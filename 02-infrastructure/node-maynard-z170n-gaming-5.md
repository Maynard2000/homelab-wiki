# Compute Node: maynard-Z170N-Gaming-5

## Purpose & Architecture

`maynard-Z170N-Gaming-5` (`192.168.1.103`) is a bare-metal inference node serving as the homelab's **tier-1-fast-tactician**. It delivers low-latency language model responses optimized for code generation and completion tasks. A planned future role as **code-scout** suggests expansion into automated code review or scouting workflows.

The node runs a single primary service—`llama-server`—on port **8080**, currently serving the `qwen2.5-coder-7b` model. It is registered, active, and shows **zero drift** between defined intent and detected reality.

### Hardware Platform

| Component | Specification |
|-----------|--------------|
| Motherboard | Gigabyte Z170N-Gaming 5 |
| CPU | Intel Core i7-6700K @ 4.00 GHz |
| Architecture | x86_64 |
| GPU | NVIDIA GeForce GTX 1080 Ti |
| BIOS | F5 (04/25/2016) |

### Memory Configuration

The board has 4 [DIMM](#learning-corner-acronyms-tlas--key-concepts) slots with a maximum capacity of 64 GB. Currently populated with 16 GB across two channels:

| Slot | Size | Type | Speed |
|------|------|------|-------|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM1 | Empty | — | — |

Modules are G.Skill F4-3200C16-8GTZ (rated for 3200 [MT/s](/glossary#mt-s) but running at 2133 MT/s due to platform limitations). Two slots remain available for future expansion.

## Configuration & Components

### Infrastructure Definition

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM size, OS, init system, and Docker availability.

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | Templated via inventory | enabled |

The detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The unit name is templated from `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile portable across environments.

### Status & Drift

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | `:8080` → qwen2.5-coder-7b |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery process refreshes the `detected` block; the `defined` block remains authoritative and operator-authored.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, per-slot memory details—separate from the role/service definitions in `profile_infra.yaml`. This separation keeps hardware discovery data cleanly decoupled from infrastructure intent.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are templated from `inventory.json`, allowing the same profile to work across environments without hardcoding addresses.

### Service Wiring

`llama-server` listens on port **8080** and is configured as `enabled` (starts on boot). The systemd unit name is resolved at deploy time from the inventory template. The service exposes an OpenAI-compatible API endpoint at `:8080`, currently loaded with `qwen2.5-coder-7b`.

### Inventory Snapshot

The current `inventory_snapshot` timestamp is `2026-12-03T13:50:21Z`. All `${INVENTORY.*}` references resolve against this snapshot, ensuring consistent state across profile evaluations.

### Drift Detection Model

The homelab uses a three-state model:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

For `maynard-Z170N-Gaming-5`, defined and detected are in perfect alignment. No remediation playbooks are needed.

### Comparison with Peer Node

Unlike `agx-orin` (which runs three services—qdrant, raphael-rag, and llama-server—and hosts a larger 35B model), `maynard` is purpose-built for a single fast inference workload. Its GTX 1080 Ti and 16 GB RAM are sufficient for the 7B coder model, keeping resource contention minimal.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical stick of RAM inserted into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — current mainstream memory standard. |
| **MT/s** | Mega Transfers per second — measures memory bandwidth speed. |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address (e.g., `host.lan`). |
| **Drift** | Discrepancy between declared intent (`defined`) and observed reality (`detected`). |
| **Tier-1-fast-tactician** | Homelab role label for a node optimized for low-latency, quick-turnaround inference. |
| **Bare-metal inference** | Running model inference directly on hardware without containerization overhead. |
| **Code-scout** | Planned future role for automated code review or scouting tasks. |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models with an OpenAI-compatible API. |
| **GGUF** | A model file format optimized for llama.cpp-based inference runtimes. |
| **IaC** | Infrastructure as Code — declaring system configuration in version-controlled files. |
| **Inventory** | A JSON file (`inventory.json`) holding per-node facts that templates reference at deploy time. |
| **Schema version** | A version tag (`1.0`) ensuring profile files are parsed correctly by tooling. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:19 AM EST.*
