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

The service is defined in the infrastructure profile with its port and systemd unit name templated from the inventory file. The detected state confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

The node reports zero drift. Operator-authored intent matches machine-observed reality across all tracked dimensions: registration, service state, and loaded models.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103` on its configured SSH port (templated from inventory). Its FQDN is also resolved from `inventory.json`. The `llama-server` API is exposed on port **8080**, making it available to other homelab nodes for inference requests.

### Systemd Integration

The `llama-server` service runs as a systemd unit (the unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). It is set to `enabled` state, meaning it starts automatically on boot. The init system for this node is tracked in inventory under the `init` key.

### Infrastructure-as-Code Pipeline

1. **Inventory source**: `~/homelab-iac/inventory.json` holds the canonical values for IP, SSH port, FQDN, RAM, OS, init system, Docker status, and service port/unit references.
2. **Hardware manifest**: `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml` captures low-level hardware details—board vendor, BIOS version, DIMM slot population, and module part numbers—discovered from the machine itself.
3. **Profile declaration**: `profile_infra.yaml` ties everything together, declaring the node's roles, services, and status semantics. Template variables resolve at runtime against the inventory snapshot (last taken `2026-12-03T13:50:21Z`).

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node has headroom for memory upgrades. The current 16 GB configuration is sufficient for the 7B-parameter model it serves, but additional RAM would enable larger models or multiple concurrent model loads if the `code-scout` role materializes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical stick of RAM inserted into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — the memory standard used on this board. |
| **MT/s** | Mega Transfers per second — measures how many data transfers a memory module performs per second (often loosely called "MHz"). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to this node on the network. |
| **IaC** | Infrastructure as Code — managing server configuration through declarative files in version control rather than manual setup. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means perfect alignment. |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system, controlling how programs start, stop, and restart. |
| **Tier-1-fast-tactician** | Homelab role designation for a node optimized for fast, low-latency inference responses. |
| **Bare-metal inference** | Running AI model inference directly on physical hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review or code-quality scouting workflows. |
| **x86_64** | The 64-bit processor architecture family (Intel/AMD) — as opposed to ARM-based architectures like aarch64. |
| **GTX 1080 Ti** | NVIDIA's Pascal-architecture GPU with 11 GB VRAM, used here as the accelerator for model inference. |
| **qwen2.5-coder-7b** | A 7-billion-parameter language model from Alibaba's Qwen family, fine-tuned for code generation and completion. |
| **llama-server** | The inference server binary (from llama.cpp) that loads GGUF-format models and exposes an OpenAI-compatible API. |
| **Template variable** | A placeholder like `${INVENTORY.node.key}` resolved at runtime from a JSON inventory file, keeping sensitive or volatile values out of committed YAML. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:27 AM EST.*
