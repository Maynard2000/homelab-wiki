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
| Unit | Templated via inventory |
| State (defined) | enabled |
| State (detected) | running |
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded. The loaded model is recorded in the status block as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is listed under future and is excluded from drift calculations per the schema's state semantics.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

This node is fully converged. The operator's intent matches observed reality with no discrepancies.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103` on the homelab LAN. SSH port and FQDN are resolved from `inventory.json` at runtime via template variables. The `llama-server` API is exposed on port **8080**, making it available to other homelab services and clients for inference requests.

### Systemd Service

The service unit name is templated (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), meaning the actual systemd unit file name is resolved from inventory at provisioning time. The service is set to **enabled** state, ensuring it starts on boot. The init system for this node is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`, indicating the node uses a discoverable init system (likely systemd given the unit-based service definition).

### Hardware Inventory File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system details—board vendor, BIOS version, memory slot population, DIMM part numbers, and speeds—providing a hardware-level source of truth separate from the service-level declarations in `profile_infra.yaml`.

### Docker Status

Docker availability is templated via `${INVENTORY.maynard-Z170N-Gaming-5.docker}`. The node's role as `bare-metal-inference` suggests it runs inference workloads directly on hardware without containerization, though the Docker flag is tracked for completeness.

### Integration Points

- **Model serving**: `llama-server` on port 8080 serves `qwen2.5-coder-7b` for code-focused inference.
- **GPU acceleration**: The GTX 1080 Ti provides CUDA-accelerated inference for the loaded model.
- **Inventory resolution**: All templated values resolve from `~/homelab-iac/inventory.json` at playbook execution time.
- **Drift detection**: Automated discovery compares defined vs. detected state; this node currently reports zero drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `maynard.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like ML inference. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and programming model for GPU-accelerated computing. |
| **DDR4** | Double Data Rate 4 — the fourth generation of synchronous dynamic random-access memory. |
| **DIMM** | Dual In-line Memory Module — the physical form factor of RAM sticks inserted into motherboard slots. |
| **MT/s** | Mega Transfers per second — a measure of memory bandwidth; higher values mean faster data throughput. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and complete language. |
| **Drift** | The difference between defined (intended) configuration and detected (actual) state on a node. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files. |
| **Bare-metal** | Running software directly on physical hardware without a hypervisor or container layer. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference responses. |
| **Code-scout** | A planned future role for automated code review or scouting workflows on this node. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files. |
| **YAML** | YAML Ain't Markup Language — a human-readable data serialization format commonly used for configuration files. |
| **BIOS** | Basic Input/Output System — firmware used to perform hardware initialization during the boot process. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:35 PM EST.*
