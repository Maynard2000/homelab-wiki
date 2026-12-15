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
| State | enabled |
| Model | qwen2.5-coder-7b |

The service is defined with `state: enabled`, meaning it starts on boot. Detection confirms it is currently **running** on port 8080, serving the `qwen2.5-coder-7b` model.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | :8080 → qwen2.5-coder-7b |

Zero drift means the node's observed state matches the operator-authored intent exactly. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103` over SSH (port templated via inventory). Its FQDN is also resolved from `inventory.json`. The `llama-server` API is exposed on port **8080**, making it accessible to other homelab services for inference requests.

### Systemd Integration

The service runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The init system is declared in inventory and referenced in the hardware specs block. The unit is set to `enabled`, ensuring automatic startup on reboot without manual intervention.

### Infrastructure-as-Code Pipeline

1. **Inventory source**: `~/homelab-iac/inventory.json` holds the raw hardware and network facts.
2. **Profile declaration**: `profile_infra.yaml` references inventory values via `${INVENTORY.*}` templating.
3. **Hardware detail**: `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` stores low-level hardware discovery data (DIMM slots, BIOS version, board vendor).
4. **Drift detection**: The discovery process compares `defined` vs. `detected` states. Future roles are excluded from drift math.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| maynard-Z170N-Gaming-5 | tier-1-fast-tactician | GTX 1080 Ti | none |
| agx-orin | tier-2-deep-strategist | Orin (nvgpu) | present |

The maynard node is the only compute node currently showing zero drift, making it the most reliable inference endpoint in the cluster.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard-Z170N-Gaming-5.lan`). |
| **IaC** | Infrastructure as Code—managing servers via declarative config files instead of manual setup. |
| **LLM** | Large Language Model—an AI model trained on text to generate or complete language. |
| **MT/s** | Mega Transfers per second—memory speed metric; 2133 MT/s means 2133 million data transfers per second. |
| **RAG** | Retrieval-Augmented Generation—combining a language model with a document retrieval system for better answers. |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; handles starting/stopping services. |
| **Tier-1-fast-tactician** | Homelab role designation for a node optimized for quick, low-latency inference responses. |
| **Bare-metal inference** | Running AI models directly on physical hardware (no VM or container abstraction layer). |
| **Drift** | The difference between what the operator *defined* (intent) and what the machine *detected* (reality). Zero drift = perfect alignment. |
| **DIMM** | Dual In-line Memory Module—the physical RAM stick that plugs into the motherboard. |
| **x86_64** | The 64-bit processor architecture used by Intel and AMD desktop/server CPUs. |
| **GTX 1080 Ti** | NVIDIA's Pascal-architecture GPU (2017); here used for GPU-accelerated model inference with 11 GB VRAM. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:51 PM EST.*
