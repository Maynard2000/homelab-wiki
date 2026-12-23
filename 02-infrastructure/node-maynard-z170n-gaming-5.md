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

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker availability.

### Role Definitions

Roles follow a three-state model tracked in the profile:

| State | Roles |
|-------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly, confirming **zero drift**. The future `code-scout` role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | Templated via inventory | enabled |

At runtime, discovery confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The loaded model mapping is recorded as `:8080 -> qwen2.5-coder-7b`.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts:

- **System vendor**: Gigabyte Technology Co., Ltd.
- **Board name**: Z170N-Gaming 5
- **[BIOS](/glossary#bios) version**: F5, dated 04/25/2016
- **Memory slots**: Full DIMM population map with manufacturer codes (`0420`), part numbers, and configured speeds

This file serves as the ground truth for hardware discovery and is consumed by the inventory pipeline.

### Status Block

The `status` section in `profile_infra.yaml` tracks four dimensions:

| Field | Value |
|-------|-------|
| defined | active |
| detected | active |
| future | active |
| drift | none |

All states are active with no drift detected. The `loaded_models` array confirms exactly one model in memory.

## Deployment & Wiring

### Network & Access

| Parameter | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| Inference Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. SSH access and FQDN are managed through the inventory template system, keeping sensitive or environment-specific values out of the profile YAML.

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it should start automatically on boot. The systemd unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing per-environment customization without modifying the profile.

Discovery confirms the service is actively running, validating that the enabled state matches reality.

### Drift Monitoring

The homelab's drift detection compares `defined` (operator intent) against `detected` (machine-observed reality). For this node:

- **Roles**: defined and detected match — no drift
- **Services**: `llama-server` defined and detected on port 8080 — no drift
- **Status**: both active — no drift

The `future` array is empty for services, indicating no planned service additions beyond the `code-scout` role expansion.

### Inventory Pipeline

The node's configuration flows through a templating pipeline:

1. **`inventory.json`** — stores raw values (IP, SSH port, RAM, OS, unit names)
2. **`profile_infra.yaml`** — references inventory via `${INVENTORY.*}` templates
3. **`hardware/*.yaml`** — captures discovered hardware facts independently

This separation keeps the profile declarative and portable while allowing hardware discovery to update independently.

### Comparison with Homelab Peers

Unlike `agx-orin` (which runs three services including Qdrant and Raphael-RAG with a 35B parameter model), `maynard` is intentionally lean — a single focused inference endpoint. This aligns with its **tier-1-fast-tactician** role: speed over depth, code completion over broad reasoning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical RAM stick form factor used in desktop/server motherboards |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — current mainstream memory standard |
| **MT/s** | Mega Transfers per second — measures memory bandwidth; higher is faster |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.homelab.local`) |
| **GPU** | Graphics Processing Unit — parallel processor used here for AI inference acceleration |
| **YAML** | Yet Another Markup Language — human-readable config format used throughout the homelab |
| **Drift** | Mismatch between declared intent (`defined`) and observed reality (`detected`); zero drift means perfect alignment |
| **Tier-1-fast-tactician** | Homelab role designation for a node optimized for low-latency, quick-response inference tasks |
| **Bare-metal inference** | Running AI models directly on hardware without containerization or virtualization overhead |
| **Code-scout** | Planned future role for automated code review and scouting workflows |
| **llama-server** | The inference server binary (from llama.cpp) that serves GGUF-format language models via an API |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:08 PM EST.*
