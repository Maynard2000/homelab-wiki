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

The board has 4 DIMM slots with a maximum capacity of 64 GB. Currently populated with 16 GB across two channels:

| Slot | Size | Type | Speed |
|------|------|------|-------|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM1 | Empty | — | — |

Modules are G.Skill F4-3200C16-8GTZ (rated for 3200 MT/s but running at 2133 MT/s due to platform limitations). Two slots remain available for future expansion.

## Configuration & Components

### Infrastructure Definition

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker status.

### Service Definition

| Property | Value |
|----------|-------|
| Service name | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State (defined) | enabled |
| State (detected) | running |
| Model loaded | qwen2.5-coder-7b |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model is confirmed in the status block: `:8080 -> qwen2.5-coder-7b`.

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is future-planned and excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the operator's intent (defined) matches the machine-observed reality (detected) exactly. No reconciliation is needed.

## Deployment & Wiring

### Network & Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM port | 8080 |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json`. The node is registered (`registered: true`), meaning discovery and monitoring systems actively track it.

### Systemd Service

The `llama-server` service is managed as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). It is set to `enabled`, ensuring it starts automatically on boot. The service listens on port 8080 and serves the `qwen2.5-coder-7b` GGUF model.

### IaC Repository Structure

The node's configuration lives across two key files:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Full node declaration, roles, services, drift status |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware inventory (memory, BIOS, board) |

The `profile_infra.yaml` file uses `schema_version: '1.0'` and references an inventory snapshot dated `2026-12-03T13:50:21Z`. The `iac_repo` is located at `~/homelab-iac`.

### GPU & Accelerator

The node is equipped with an **NVIDIA GeForce GTX 1080 Ti**, which handles model inference acceleration. This Pascal-architecture GPU provides the compute throughput needed for the tier-1-fast-tactician role, delivering quick responses for code generation workloads.

### Expansion Path

With two empty DIMM slots available (ChannelA-DIMM1 and ChannelB-DIMM1), the node can be upgraded from 16 GB to up to 64 GB of DDR4 memory. This would enable serving larger models if workload requirements evolve beyond the current 7B parameter model.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `host.lan`) |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized language models |
| **GPU** | Graphics Processing Unit — a specialized processor used here for accelerating AI inference |
| **DDR4** | Double Data Rate 4 SDRAM — the memory standard used on this motherboard |
| **MT/s** | Mega Transfers per second — measures memory speed (not MHz) |
| **DIMM** | Dual Inline Memory Module — a physical RAM stick that plugs into the motherboard |
| **BIOS** | Basic Input/Output System — low-level firmware that initializes hardware at boot |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **Drift** | The difference between defined intent and detected reality; zero drift = perfect alignment |
| **Tier-1-fast-tactician** | Role designation for a node optimized for fast, low-latency inference responses |
| **Bare-metal** | Running directly on physical hardware without a hypervisor or VM layer |
| **Code-scout** | Future planned role for automated code review or scouting workflows |
| **Schema version** | A versioning tag on config files ensuring parsers handle the structure correctly |
| **Inventory snapshot** | A timestamped capture of all node data used as the source of truth for templating |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:20 AM EST.*
