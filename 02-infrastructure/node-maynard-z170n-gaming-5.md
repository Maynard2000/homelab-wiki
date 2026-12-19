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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined as `enabled` in the IaC intent layer and confirmed `running` in the detected layer. The loaded model on port 8080 is `qwen2.5-coder-7b`, matching the node's code-generation purpose.

### Role Assignments

| Layer | Roles |
|-------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | **none** |

Zero drift means the node's observed state matches operator-authored intent exactly. No remediation is required.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103`. SSH port and FQDN are resolved from `inventory.json` via template variables. The node is marked `registered: true`, confirming it is an active participant in the homelab mesh.

### systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is templated from inventory, keeping the profile portable across environments. The service is set to `enabled`, ensuring it starts on boot.

### Inventory & Hardware YAML

Two files govern this node's configuration:

- **`profile_infra.yaml`** — declares roles, services, endpoint, and drift status. Uses `${INVENTORY.*}` templating for environment-specific values.
- **`hardware/maynard-z170n-gaming-5.yaml`** — captures low-level hardware facts: board vendor, BIOS version, memory slot population, DIMM part numbers, and speeds. This file is the source of truth for physical inventory audits.

### GPU & Accelerator

The NVIDIA GeForce GTX 1080 Ti provides GPU acceleration for inference workloads. With 11 GB of VRAM, it comfortably hosts the 7B-parameter `qwen2.5-coder-7b` model entirely in GPU memory, enabling the low-latency responses expected from a tier-1-fast-tactician role.

### Expansion Path

Two empty DIMM slots allow RAM expansion up to 64 GB. The `code-scout` future role may benefit from additional memory if the node takes on larger context windows or multi-model serving. The BIOS (F5, 2016) is well past its release date; a BIOS update could improve memory compatibility and unlock higher DIMM speeds, though this has not been actioned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick plugged into the motherboard. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the RAM standard used on this board. |
| **MT/s** | Mega Transfers per second — measures memory bandwidth; higher is faster. |
| **VRAM** | Video RAM — memory on the GPU, used for model weights during inference. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname (e.g., `host.lan`). |
| **systemd** | The init system and service manager on most modern Linux distros. |
| **drift** | The gap between what IaC says should be true (defined) and what is actually observed (detected). |
| **tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency responses. |
| **bare-metal-inference** | Running AI models directly on hardware without containerization or virtualization. |
| **code-scout** | A planned future role for automated code review and scouting workflows. |
| **llama-server** | The inference server binary (from llama.cpp) that serves GGUF-format language models via an API. |
| **GGUF** | A model file format optimized for llama.cpp inference, supporting quantization. |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from the Qwen family. |
| **7B** | 7 billion parameters — a model size that balances capability with hardware requirements. |
| **x86_64** | The 64-bit CPU architecture used by Intel and AMD desktop processors. |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:00 AM EST.*
