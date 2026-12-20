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
| Unit | `${INVENTORY...services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Model | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port, resolved at deploy time from inventory. The detected state confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no role drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the node's observed reality matches operator-authored intent exactly. This is the target state for all homelab nodes.

## Deployment & Wiring

### Network & Access

| Endpoint | Value |
|----------|-------|
| IP Address | `192.168.1.103` |
| SSH Port | From inventory (`ssh_port`) |
| FQDN | From inventory (`fqdn`) |
| LLM API Port | 8080 |

All endpoint values are templated from `inventory.json`, keeping the profile declarative and environment-agnostic. The node is registered (`registered: true`), meaning discovery and monitoring systems actively track it.

### Systemd Service

The `llama-server` runs as a systemd unit (state: `enabled`), ensuring it starts on boot. The unit name is resolved from inventory at deploy time. The node's init system is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`, supporting flexible init configuration across the fleet.

### Model Serving

The node serves `qwen2.5-coder-7b` via `llama-server` on port 8080. This is a 7-billion parameter Qwen2.5 model fine-tuned for code tasks, running on the GTX 1080 Ti's 11 GB VRAM. The model is loaded and accessible at `:8080` as confirmed by the `loaded_models` status field.

### IaC Integration

The node's hardware details are also captured in a dedicated file at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, which stores low-level system facts (DMI data, memory slot details, BIOS version). This separates raw hardware discovery from the higher-level service and role definitions in `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **VRAM** | Video RAM — memory on a GPU, critical for model inference |
| **Drift** | Mismatch between defined intent and detected reality; zero drift = perfect alignment |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node |
| **Bare-metal inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting workflows |
| **LLM** | Large Language Model — AI model capable of text generation and code completion |
| **Systemd** | Init system and service manager for Linux; handles boot-time service startup |
| **DMI** | Desktop Management Interface — standardized hardware identification data from the BIOS |
| **RAG** | Retrieval-Augmented Generation — technique combining LLMs with external knowledge sources |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:50 PM EST.*
