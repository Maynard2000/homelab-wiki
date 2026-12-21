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

The board has 4 [DIMM](/glossary#dimm) slots with a maximum capacity of 64 GB. Currently populated with 16 GB across two channels:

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

Defined and detected roles match exactly—no drift. The future `code-scout` role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node runs one declared service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | (from inventory) | enabled |

Detected state confirms `llama-server` is **running** on port `8080`, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery pipeline has confirmed alignment across roles, services, and operational state.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing the physical inventory layer beneath the service-oriented `profile_infra.yaml` declaration.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103` via SSH on the port defined in `inventory.json`. Its FQDN is also templated from inventory. The `llama-server` API is exposed on port **8080**, consistent with the homelab-wide convention for inference endpoints (the `agx-orin` node also serves `llama-server` on 8080).

### Service Management

The `llama-server` service is declared as `enabled` in the infrastructure profile, meaning it starts automatically on boot. The systemd unit name is templated from inventory (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), keeping the unit reference centralized and DRY across the IaC repository.

### Model Serving

The node currently serves a single model:

- **qwen2.5-coder-7b** — a 7-billion parameter code-focused language model, well-suited to the GTX 1080 Ti's 11 GB VRAM. This model choice aligns with the node's tier-1-fast-tactician role: fast, code-oriented completions rather than deep strategic reasoning (which is handled by the larger `Qwen4-35B-A3B` model on `agx-orin`).

### Inventory Source

All templated values resolve from `~/homelab-iac/inventory.json`. The inventory snapshot date is `2026-12-03T13:50:21Z`. The IaC repository root is `~/homelab-iac`.

### Comparison with agx-orin

| Aspect | maynard | agx-orin |
|--------|---------|----------|
| Role | tier-1-fast-tactician | tier-2-deep-strategist |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Arch | x86_64 | aarch64 |
| Services | 1 (llama-server) | 3 (llama, qdrant, rag) |

The maynard node is intentionally lean—single-purpose, single-model, single-service. This keeps latency low and resource contention minimal for code completion workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical stick of RAM that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — the memory standard used on this board. |
| **MT/s** | Mega Transfers per second — measures how many data transfers a memory module completes per second. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) resolving to this node's IP. |
| **IaC** | Infrastructure as Code — managing servers via declarative YAML/JSON rather than manual configuration. |
| **VRAM** | Video RAM — memory on the GPU, critical for fitting large model weights entirely on-device. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, code-focused inference node. |
| **Bare-metal inference** | Running model inference directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review or scouting workflows. |
| **llama-server** | The inference server binary (from llama.cpp) that loads GGUF models and exposes an OpenAI-compatible API. |
| **GGUF** | A model file format optimized for llama.cpp inference — quantized, self-contained, and CPU/GPU portable. |
| **Inventory snapshot** | A point-in-time capture of all

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:56 PM EST.*
