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

The service is defined with a templated unit name and port, resolved at runtime from the inventory. Detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment. The `code-scout` role is planned but excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

Zero drift means the node's observed state perfectly matches operator-authored intent. No reconciliation is needed.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103`. SSH port, FQDN, and other endpoint details are templated from `inventory.json` and resolved at deployment time. The node is marked `registered: true`, meaning it is actively tracked by the homelab discovery and monitoring pipeline.

### Systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to `enabled`, ensuring it starts on boot. The service binds to port **8080** and serves the `qwen2.5-coder-7b` GGUF model.

### Inventory & IaC Integration

The node's hardware specs file lives at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml` and captures low-level system details: vendor strings, BIOS version, memory slot population, and DIMM part numbers. This file feeds into the templating system so that `profile_infra.yaml` remains declarative and portable.

The inventory snapshot date is **2026-12-03T13:50:21Z**, and the IaC repo root is `~/homelab-iac`.

### GPU & Inference Stack

The NVIDIA GeForce GTX 1080 Ti provides CUDA-accelerated inference. With 16 GB of system RAM and the GPU's VRAM, the node is sized for 7B-parameter models. The `qwen2.5-coder-7b` model is a good fit—large enough for quality code completion, small enough to run comfortably within the available memory envelope.

### Expansion Path

Two empty DIMM slots allow RAM upgrades up to 64 GB. The `code-scout` future role may benefit from additional memory if the node takes on heavier workloads beyond single-model inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference buffers |
| **GGUF** | A file format for quantized language models used by llama.cpp and llama-server |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that plugs into a motherboard slot |
| **MT/s** | Mega Transfers per second — measures memory bandwidth speed |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the RAM standard used on this board |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform for GPU acceleration |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `host.lan`) |
| **Drift** | The difference between defined (intended) state and detected (actual) state on a node |
| **Systemd** | The init system and service manager on most modern Linux distributions |
| **Bare-metal** | Running directly on physical hardware, not inside a VM or container |
| **Tier-1-fast-tactician** | Homelab role label for a low-latency, quick-response inference node |
| **Code-scout** | Planned future role for automated code review and scouting tasks |
| **7B** | 7 billion parameters — a model size class balancing quality and resource usage |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:11 AM EST.*
