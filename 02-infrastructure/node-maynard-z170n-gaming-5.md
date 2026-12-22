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

Defined and detected roles match exactly—no drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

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

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery pipeline has confirmed the node is healthy and serving the expected model.

## Deployment & Wiring

### Network & Access

| Parameter | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

All endpoint details are resolved at runtime from `~/homelab-iac/inventory.json`, keeping sensitive or environment-specific values out of the YAML declaration.

### Service Management

The `llama-server` service is configured as **enabled**, meaning it starts automatically on boot. The systemd unit name is templated via inventory, allowing flexibility if the unit file is renamed or reorganized. The service exposes an OpenAI-compatible API on port 8080, serving the `qwen2.5-coder-7b` model for code-focused inference.

### Hardware Declaration File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level hardware discovery data including:

- System vendor and product name (Gigabyte Z170N-Gaming 5)
- [BIOS](/glossary#bios) version and date (F5, 04/25/2016)
- Full memory slot inventory with manufacturer codes, part numbers, and speeds
- CPU and accelerator details

This hardware file feeds into the discovery pipeline that populates the `detected` fields in `profile_infra.yaml`, enabling automated drift detection.

### Integration with Homelab

The node operates as a standalone inference endpoint. Unlike `agx-orin` which runs multiple services (qdrant, raphael-rag, llama-server), `maynard-Z170N-Gaming-5` is purpose-built for a single workload: fast code generation via the 7B parameter Qwen model on dedicated GPU hardware. The GTX 1080 Ti provides sufficient VRAM for the 7B model at Q4 quantization, delivering the low-latency responses expected of a tier-1-fast-tactician.

### Future Expansion

The `code-scout` role is listed under `future` with an empty `future` services array, indicating no additional services are planned yet. The two empty DIMM slots and the node's registration in the infrastructure profile suggest it could absorb additional workloads as the homelab scales.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical stick of RAM that slots into a motherboard. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory standard used on this board. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a memory module performs per second. |
| **VRAM** | Video RAM—dedicated memory on a GPU, critical for loading large language models entirely on-device. |
| **FQDN** | Fully Qualified Domain Name—the complete domain address (e.g., `host.lan`) for a machine on the network. |
| **Drift** | The difference between what the operator declared (intent) and what the machine actually reports (reality). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for speed and low-latency responses, typically handling quick inference tasks. |
| **Bare-metal inference** | Running AI model inference directly on physical hardware rather than inside a container or VM, maximizing performance. |
| **Code-scout** | A planned future role for automated code review or scouting workflows (not yet active). |
| **llama-server** | A lightweight HTTP server that serves GGUF-format language models with an OpenAI-compatible API. |
| **qwen2.5-coder-7b** | A 7-billion parameter language model from Alibaba's Qwen family, fine-tuned for code generation and completion. |
| **GGUF** | A binary file format for storing quantized language models, optimized for

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:31 PM EST.*
