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
| Service name | `llama-server` |
| Port | 8080 |
| Unit | `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port, resolved at deploy time from the inventory. The detected state confirms `llama-server` is actively running on port 8080 and serving the `qwen2.5-coder-7b` model.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | **none** |

This node is fully converged. The operator's declared intent matches the machine-observed reality exactly.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103` on the homelab LAN. SSH port and FQDN are resolved from `inventory.json` via template variables. The `llama-server` API is exposed on port **8080**, making it available to other homelab services (such as `raphael-rag` on `agx-orin`) for inference requests.

### Service Management

The `llama-server` service is managed as a systemd unit (state: `enabled`), meaning it starts automatically on boot. The unit file name is templated from inventory, keeping the profile portable across environments. The init system for this node is recorded in `inventory.json` under the `init` key.

### Hardware Inventory File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system details—vendor strings, BIOS version, DIMM slot population, and part numbers—providing a hardware-level source of truth separate from the service-level `profile_infra.yaml`.

### Integration Points

- **Upstream consumers**: Other nodes (e.g., `agx-orin` running `raphael-rag` on port 8002) can route inference requests to this node's `llama-server` endpoint at `192.168.1.103:8080`.
- **Model**: `qwen2.5-coder-7b` — a 7-billion parameter code-focused language model, well-suited to the GTX 1080 Ti's 11 GB VRAM.
- **Expansion path**: Two empty DIMM slots allow RAM upgrades up to 64 GB total, which could support larger models or additional services.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical form factor of RAM sticks that plug into a motherboard. |
| **DDR4** | Double Data Rate 4 Synchronous Dynamic RAM — the current-generation (pre-DDR5) memory standard. |
| **MT/s** | Mega Transfers per second — measures memory bandwidth; 2133 MT/s means 2133 million data transfers per second. |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference buffers. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) identifying a machine on the network. |
| **Drift** | The difference between *defined* (operator intent) and *detected* (machine reality) state. Zero drift means perfect convergence. |
| **Tier-1-fast-tactician** | Homelab role designation for a node optimized for fast, low-latency inference—typically smaller models on dedicated GPUs. |
| **Bare-metal inference** | Running model inference directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review, analysis, or scouting workflows. |
| **Systemd unit** | A service definition file managed by systemd (Linux init system), controlling how a service starts, stops, and restarts. |
| **IaC** | Infrastructure as Code — managing server configurations through declarative files (YAML/JSON) rather than manual setup. |
| **Inventory** | A JSON file (`inventory.json`) holding per-node facts (IP, RAM, OS) referenced by templates in `profile_infra.yaml`. |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models, providing an OpenAI-compatible API. |
| **GGUF** | A model file format optimized for CPU/GPU inference with the llama.cpp ecosystem. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:12 PM EST.*
