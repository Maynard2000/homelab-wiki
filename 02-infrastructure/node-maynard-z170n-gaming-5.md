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

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no drift. The **tier-1-fast-tactician** designation positions this node as the low-latency, code-focused responder in the homelab's multi-tier inference architecture, complementing the **tier-2-deep-strategist** role on `agx-orin`.

### Service Definition

The node runs one service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | Templated via inventory | enabled |

Detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. No remediation is needed.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103` via SSH (port templated from inventory). Its FQDN is also resolved from `inventory.json`. The single exposed service port is **8080** for the `llama-server` API.

### Systemd & Init

The init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`, indicating the node uses a templated init reference rather than a hardcoded value. The `llama-server` service is declared with `state: enabled`, meaning it starts on boot. The unit file name is pulled from `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`.

### Infrastructure as Code

All node configuration lives in the `~/homelab-iac` repository. The hardware-specific YAML is stored at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, capturing low-level system details (DMI data, memory slot topology, BIOS version). The service and role declarations live in `profile_infra.yaml`. The inventory snapshot date is **2026-12-03T13:50:21Z**.

### GPU & Model Fit

The GTX 1080 Ti provides 11 GB of VRAM, which comfortably fits the `qwen2.5-coder-7b` model (approximately 4–5 GB at typical quantization). This pairing makes the node well-suited for fast, code-specialized inference without the memory pressure seen on larger models running on other nodes.

### Expansion Path

Two empty DIMM slots allow RAM upgrades up to 64 GB. The future **code-scout** role may benefit from additional memory if expanded model sizes or concurrent workloads are planned. No future services are currently defined (`future: []`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node on the network |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **VRAM** | Video RAM — memory on a GPU, used to load model weights for inference |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Tier-1-fast-tactician** | Role label for the low-latency, code-focused inference node |
| **Tier-2-deep-strategist** | Role label for the deeper, larger-model inference node (agx-orin) |
| **Bare-metal inference** | Running AI models directly on hardware without containerization |
| **Code-scout** | Planned future role for automated code review/scouting |
| **llama-server** | The inference server binary that hosts and serves GGUF-format language models via an API |
| **qwen2.5-coder-7b** | A 7-billion parameter code-specialized language model from the Qwen family |
| **x86_64** | 64-bit Intel/AMD processor architecture |
| **DMI** | Desktop Management Interface — system hardware identification data exposed by the BIOS |
| **GGUF** | A model file format optimized for llama.cpp-based inference |

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:23 PM EST.*
