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

### Roles

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node's sole declared service is `llama-server`:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 (templated via inventory) |
| Unit | Templated via inventory |
| State | enabled |
| Detected model | qwen2.5-coder-7b |

The port and systemd unit name are resolved at runtime from `inventory.json`, keeping the profile portable. The detected state confirms the service is **running** on port 8080 with `qwen2.5-coder-7b` loaded.

### Hardware Detail File

A dedicated hardware file at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` captures low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers, and memory speed telemetry. This file feeds discovery and drift detection.

## Deployment & Wiring

### Network & Access

| Endpoint | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

All endpoint values are templated—no hardcoded IPs in the profile. The inventory snapshot date is **2026-12-03T13:50:21Z**.

### Systemd Service

The `llama-server` service is declared with `state: enabled`, meaning it starts on boot. The unit file name is resolved from `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. The service binds to port 8080 and serves the `qwen2.5-coder-7b` GGUF model via the llama.cpp HTTP API.

### Drift Status

| Field | Defined | Detected | Drift |
|-------|---------|----------|-------|
| Status | active | active | none |
| Service | llama-server | llama-server | none |
| Port | 8080 | 8080 | none |
| Model | — | qwen2.5-coder-7b | — |

Zero drift across all tracked dimensions. The node is operating exactly as declared.

### GPU & Inference

The NVIDIA GeForce GTX 1080 Ti provides CUDA-accelerated inference. With 11 GB VRAM, it comfortably hosts the 7B-parameter `qwen2.5-coder-7b` model. This positions the node as the fast-response tier for code tasks, complementing the larger `agx-orin` node which serves the 35B Qwen4 model for deeper reasoning.

### Playbook Integration

As a registered node in `profile_infra.yaml`, `maynard-Z170N-Gaming-5` is discoverable by Ansible playbooks and the homelab's drift-detection pipeline. The `iac_repo` path `~/homelab-iac` is the single source of truth for all node definitions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—a standard form factor for RAM sticks that plug into a motherboard. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory type used on this board. |
| **MT/s** | Mega Transfers per second—a measure of memory bandwidth speed. |
| **VRAM** | Video RAM—memory on a GPU used for storing model weights during inference. |
| **GGUF** | A file format for quantized language models used by llama.cpp. |
| **CUDA** | Compute Unified Device Architecture—NVIDIA's parallel computing platform and API for GPU acceleration. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name resolving to this host on the network. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for the node handling quick, low-latency inference tasks. |
| **Bare-metal inference** | Running model inference directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role for automated code review or scouting workflows. |
| **IaC** | Infrastructure as Code—managing infrastructure through machine-readable definition files rather than manual processes. |
| **Systemd** | The init system and service manager used on most modern Linux distributions; manages unit files that define how services start. |
| **Ansible** | An automation tool used to configure and manage nodes declaratively via playbooks. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:12 AM EST.*
