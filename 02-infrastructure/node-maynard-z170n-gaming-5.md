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

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node runs one service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 |
| Unit | Templated via `${INVENTORY...services.llm.unit}` |
| State | enabled |
| Model | qwen2.5-coder-7b |

The detected state confirms `llama-server` is **running** on port 8080 with the `qwen2.5-coder-7b` model loaded. The `loaded_models` field records the binding as `:8080 -> qwen2.5-coder-7b`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery process has confirmed the node is healthy and aligned.

## Deployment & Wiring

### Network Endpoint

The node's network identity is fully templated from inventory:

- **IP Address**: `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → resolves to `192.168.1.103`
- **SSH Port**: `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN**: `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

### Service Port

`llama-server` listens on **port 8080**, the standard inference API port used across the homelab. This matches the convention on `agx-orin`, which also serves `llama-server` on 8080 (though with a different, larger model).

### Systemd Unit

The service unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. The unit is declared as `enabled`, meaning it starts on boot. The detected state confirms it is actively running.

### IaC Repository

All configuration lives in `~/homelab-iac/`. The node-specific hardware YAML is at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, containing detailed system vendor info, BIOS version, and full DIMM slot inventory. The infrastructure profile in `profile_infra.yaml` references this node by its hostname key and pulls runtime values from `inventory.json`.

### Comparison with agx-orin

| Property | maynard | agx-orin |
|----------|---------|----------|
| Arch | x86_64 | aarch64 |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Services | 1 (llama-server) | 3 (qdrant, rag, llama) |
| Port | 8080 | 8080 |

The maynard node is a lean, single-purpose inference box. The AGX Orin carries a heavier multi-service stack with [RAG](/06-learning/how-rag-works) and vector database components.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—a standard RAM stick form factor. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM. |
| **MT/s** | Mega Transfers per second—measures memory bus throughput. |
| **FQDN** | Fully Qualified Domain Name—the complete hostname with domain suffix. |
| **IaC** | Infrastructure as Code—managing servers via declarative config files. |
| **YAML** | YAML Ain't Markup Language—a human-readable data serialization format. |
| **GPU** | Graphics Processing Unit—parallel compute hardware used for AI inference. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot. |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access. |
| **RAG** | Retrieval-Augmented Generation—combining LLM output with document retrieval. |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected). |
| **Systemd** | The init system and service manager on most modern Linux distributions. |
| **Tier-1-fast-tactician** | Homelab role: low-latency, quick-response inference node. |
| **Code-scout** | Planned future role: automated code review/scouting workflows. |
| **GGUF** | A quantized model file format used by llama.cpp for efficient inference. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:11 PM EST.*
