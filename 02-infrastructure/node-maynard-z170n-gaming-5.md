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

Defined and detected roles match perfectly—no role drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | Templated via inventory | enabled |

The detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The port and unit name are templated through `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}` and `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` respectively, allowing centralized management from `inventory.json`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | `:8080` → qwen2.5-coder-7b |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery process has confirmed the node is healthy and aligned.

## Deployment & Wiring

### Network Endpoint

The node's network identity is fully templated:

- **Address**: `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → resolves to `192.168.1.103`
- **SSH Port**: `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN**: `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`
- **LLM API Port**: `8080` (confirmed by detection)

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it starts automatically on boot. The systemd unit name is templated via inventory, keeping the unit reference DRY across the infrastructure definition. The service is confirmed running by the discovery layer.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, full DIMM slot inventory with manufacturer codes and part numbers—separate from the role/service declarations in `profile_infra.yaml`. This separation keeps the infrastructure profile focused on orchestration concerns while hardware details live in their own domain.

### Comparison with agx-orin

Unlike `agx-orin` which runs three services (qdrant, raphael-rag, llama-server) and hosts a larger model (`Qwen4-35B-A3B-UD-IQ4_XS`), `maynard-Z170N-Gaming-5` is a lean single-service node. It trades model size for speed—fitting the **tier-1-fast-tactician** role where low-latency code completion matters more than deep reasoning.

### Inventory Snapshot

The current `inventory_snapshot` timestamp is `2026-12-03T13:50:21Z`, meaning all templated values resolve against this snapshot. Any changes to `inventory.json` require a new snapshot to propagate through `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical stick of RAM that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory standard used here. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a RAM module completes per second. |
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard.homelab.local`). |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine. |
| **LLM** | Large Language Model—AI model trained on text that can generate, complete, and reason about language and code. |
| **Drift** | The gap between what the operator declared (intent) and what the machine actually reports (reality). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | Homelab role designation for a node optimized for speed-first inference—quick responses over deep reasoning. |
| **Bare-metal inference** | Running AI models directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review, scanning, or quality scouting workflows. |
| **Templated value** | A `${INVENTORY.*}` placeholder resolved at render time from `inventory.json`, keeping configs DRY. |
| **Systemd unit** | A service definition file managed by systemd (Linux init system) to start/stop/enable services. |
| **GGUF** | A file format for storing quantized language models, commonly used with llama.cpp-based servers. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:25 PM EST.*
