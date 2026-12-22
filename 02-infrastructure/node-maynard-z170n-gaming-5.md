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

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM size, OS, init system, and Docker availability.

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly, confirming no configuration drift. The `code-scout` role is planned but excluded from drift calculations per the homelab's state semantics.

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | (from inventory) | enabled |

The detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, capturing low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers. This file serves as the ground truth for hardware discovery and capacity planning.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift means the node's observed state perfectly matches operator intent. No remediation is required.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP Address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM Port | 8080 (detected) |

All endpoint values are resolved at runtime from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Service

The `llama-server` service is declared with `state: enabled`, meaning it starts on boot via systemd. The unit file name is templated from inventory (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), allowing per-node customization without editing the profile directly.

### GPU Dependency

The NVIDIA GeForce GTX 1080 Ti provides the compute acceleration for inference. The 11 GB VRAM on this card comfortably fits the `qwen2.5-coder-7b` model with context headroom, making this node well-suited for fast code completion workloads.

### Comparison with Cluster Peers

| Node | Role | Model | Port |
|------|------|-------|------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | qwen2.5-coder-7b | 8080 |
| `agx-orin` | tier-2-deep-strategist | Qwen4-35B-A3B | 8080 |

Both nodes expose `llama-server` on port 8080 but serve different model tiers. The maynard node prioritizes speed (7B parameter coder model on desktop GPU), while the AGX Orin handles deeper strategic reasoning with a larger 35B model.

### Inventory Snapshot

The current inventory snapshot timestamp is **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot, ensuring reproducible deployments.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical stick of RAM inserted into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — current mainstream memory standard. |
| **MT/s** | Mega Transfers per second — measures how many times per second memory can move data. |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference buffers. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup. |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | Homelab role designation: a fast, low-latency inference node for quick tasks like code completion. |
| **Bare-metal inference** | Running AI models directly on hardware without containerization overhead. |
| **Code-scout** | Planned future role for automated code review or repository scouting workflows. |
| **llama-server** | The inference runtime (from llama.cpp) that serves GGUF-format language models via an HTTP API. |
| **GGUF** | GPT-Generated Unified Format — the quantized model file format used by llama.cpp. |
| **Systemd** | The init system and service manager on most modern Linux distributions; handles boot-time service startup. |
| **Inventory snapshot** | A point-in-time capture of all node facts, used to resolve template variables reproducibly. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:20 AM EST.*
