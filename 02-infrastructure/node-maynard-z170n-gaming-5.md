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

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no role drift exists. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift means the node's observed state matches the operator-authored intent exactly. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103`. SSH port and FQDN are resolved from `inventory.json` via template variables. The node is marked `registered: true`, confirming it is actively tracked by the homelab inventory system.

### systemd Service

The `llama-server` service runs as a systemd unit (the unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The init system for this node is declared in inventory. The service is set to `enabled`, ensuring it starts automatically on boot and survives reboots without manual intervention.

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| llama-server | 8080 | HTTP (inference API) |

Port 8080 is the sole exposed service port. This is the standard port for llama.cpp-based server deployments, providing an OpenAI-compatible API endpoint for code generation and completion requests.

### Hardware Detail File

A dedicated hardware profile exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system information including vendor details, BIOS version, full memory slot topology, and DIMM part numbers. It serves as the authoritative hardware reference for this node.

### GPU Considerations

The NVIDIA GeForce GTX 1080 Ti provides the acceleration for inference workloads. With 11 GB of VRAM, this GPU comfortably fits the `qwen2.5-coder-7b` model with context headroom. The 16 GB system RAM acts as overflow or fallback capacity, though full GPU offload is preferred for latency-sensitive tier-1 work.

### Future Expansion Path

Two empty DIMM slots allow RAM expansion up to 64 GB. The planned **code-scout** role may benefit from additional memory if larger models or multi-model serving is introduced. No additional services are currently planned (`future: []` in the services block).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical RAM stick form factor used in desktop/server motherboards. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — the memory standard used on this board. |
| **MT/s** | Mega Transfers per second — measures memory bandwidth speed (often loosely called MHz). |
| **VRAM** | Video RAM — dedicated memory on a GPU, used for model weights and inference buffers. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to this node's IP. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages unit files for services. |
| **unit** | A systemd unit file — defines how a service starts, stops, and restarts. |
| **drift** | The difference between defined (intended) state and detected (actual) state. Zero drift = perfect alignment. |
| **tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node handling real-time tasks. |
| **bare-metal-inference** | Running AI models directly on physical hardware (no VM or container abstraction layer). |
| **code-scout** | Planned future role for automated code review, analysis, or scouting workflows. |
| **IaC** | Infrastructure as Code — declaring server configuration in version-controlled files rather than manual setup. |
| **llama-server** | The HTTP server component of llama.cpp that serves GGUF-format models via an API. |
| **GGUF** | A model file format optimized for llama.cpp inference, supporting quantization and metadata. |
| **qwen2.5-coder-7b** | A 7-billion parameter code-focused language model from the Qwen 2.5 family, fine-tuned for programming tasks. |
| **x86_64** | The 64-bit CPU architecture family (Intel/AMD), as opposed to ARM-based architectures. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:02 PM EST.*
