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

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly, confirming no configuration drift. The **future** role `code-scout` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Declaration

The node declares one service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 (templated via inventory) |
| Unit | Templated via inventory |
| State | enabled |

Detected state confirms `llama-server` is **running** on port `8080` with model `qwen2.5-coder-7b` loaded. The `loaded_models` field records the binding as `:8080 -> qwen2.5-coder-7b`.

### Drift Status

The node reports **zero drift** across all dimensions:

| Dimension | Defined | Detected |
|-----------|---------|----------|
| Status | active | active |
| Roles | 2 defined | 2 detected (match) |
| Services | llama-server | llama-server (running) |

This clean state means the operator's intent in `profile_infra.yaml` is fully realized on the physical hardware.

## Deployment & Wiring

### Endpoint Configuration

The node's network identity is resolved through inventory templates:

- **IP Address**: `192.168.1.103`
- **SSH Port**: Templated via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN**: Templated via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

### Service Management

The `llama-server` service is managed as a systemd unit (unit name templated via inventory). It is set to **enabled** state, meaning it starts automatically on boot. The service binds to port **8080** and serves the `qwen2.5-coder-7b` GGUF model.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing the ground truth for hardware discovery and inventory generation.

### Integration with Homelab Topology

This node operates alongside `agx-orin` (the tier-2-deep-strategist running `Qwen4-35B-A3B` on port 8080) and `orin-nano`. The tier-1/tier-2 naming convention reflects a routing hierarchy: `maynard` handles fast, tactical code completions while `agx-orin` handles deeper strategic reasoning tasks. Both expose OpenAI-compatible APIs on port 8080, allowing upstream routing logic to dispatch requests based on task complexity.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, sourced from `~/homelab-iac/inventory.json`. All templated values resolve at playbook execution time from this JSON file.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical stick of RAM inserted into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory standard used here. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a memory module performs each second. |
| **GGUF** | A binary file format for storing quantized language models, used by llama.cpp. |
| **FQDN** | Fully Qualified Domain Name—the complete domain address (e.g., `maynard.homelab.local`). |
| **Drift** | The difference between what is *defined* (operator intent) and what is *detected* (actual machine state). Zero drift means perfect alignment. |
| **Tier-1-fast-tactician** | A role designation for a node optimized for low-latency, quick-response inference tasks. |
| **Tier-2-deep-strategist** | A role for a node handling complex, multi-step reasoning (contrast with tier-1). |
| **Bare-metal inference** | Running model inference directly on physical hardware without containerization overhead. |
| **Code-scout** | A planned future role for automated code review or repository scouting workflows. |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system, controlling how daemons start/stop. |
| **IaC** | Infrastructure as Code—declaring server configuration in version-controlled files rather than manual setup. |
| **Inventory** | A JSON file (`inventory.json`) holding per-node facts (IP, RAM, OS) that template variables resolve against. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:18 PM EST.*
