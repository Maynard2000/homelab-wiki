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
| Model | qwen2.5-coder-7b |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |

Zero drift indicates the node's observed state matches the operator-authored intent exactly. This is the ideal state for all homelab nodes.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—discovered via hardware probing. It serves as the ground truth for physical hardware identity and feeds into the templated inventory references used by `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103`. SSH port and FQDN are resolved from `inventory.json` via template variables. The node is marked `registered: true`, confirming it is an active participant in the homelab mesh.

### Service Wiring

The `llama-server` service listens on port **8080**. This is the standard LLM inference port used across the homelab (the `agx-orin` node also uses 8080 for its llama-server instance). The service unit name is templated through `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing per-node customization without hardcoding.

### Init System & Docker

The init system and Docker availability are templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}` and `${INVENTORY.maynard-Z170N-Gaming-5.docker}` respectively. The node is described as **bare-metal inference**, indicating it runs directly on hardware without containerization for the inference workload.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has headroom to double or quadruple its current 16 GB RAM. This would support larger models or additional concurrent inference tasks as the **code-scout** role materializes. The GTX 1080 Ti (11 GB VRAM) currently constrains model size to the 7B parameter range, which aligns with the deployed `qwen2.5-coder-7b`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory standard used on this board. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a RAM module performs per second. |
| **FQDN** | Fully Qualified Domain Name—the complete domain address (e.g., `maynard.homelab.local`). |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware before the OS boots. |
| **VRAM** | Video RAM—memory on the GPU, separate from system RAM, used for model weights during inference. |
| **Drift** | The difference between what the operator *defined* (intent) and what the machine *detected* (reality). Zero drift = perfect alignment. |
| **Bare-metal** | Running software directly on physical hardware without a hypervisor or container layer. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference—first responder for quick tasks. |
| **Code-scout** | A planned future role for automated code review or scouting workflows (not yet active). |
| **llama-server** | The inference server binary (from llama.cpp) that hosts and serves GGUF-format language models via an API. |
| **GGUF** | A model file format optimized for llama.cpp inference—quantized, self-contained, and efficient on CPU/GPU. |
| **IaC** | Infrastructure as Code—declaring server configs in version-controlled files (YAML/JSON) rather than manual setup. |
| **Inventory** | A JSON file (`inventory.json`) holding per-node facts (IP, RAM, OS) that template variables resolve at runtime. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:18 AM EST.*
