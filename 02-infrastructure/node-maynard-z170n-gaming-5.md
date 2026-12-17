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
| Model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |
| Loaded models | `:8080` → `qwen2.5-coder-7b` |

Zero drift means the node's observed state matches operator intent exactly. This is the target state for all homelab nodes.

## Deployment & Wiring

### Network & Access

- **IP Address:** `192.168.1.103`
- **SSH Port:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`
- **LLM API:** Port `8080` (OpenAI-compatible endpoint via `llama-server`)

### Service Management

The node uses a systemd-based init system (templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The `llama-server` service is managed as a systemd unit with `state: enabled`, ensuring it starts automatically on boot. The unit name itself is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`.

### Infrastructure-as-Code Integration

The node's full specification lives in two files:

1. **`profile_infra.yaml`** — Declares roles, services, status tracking, and drift detection. This is the authoritative intent document.
2. **`hardware/maynard-z170n-gaming-5.yaml`** — Captures low-level hardware discovery data (DIMM slots, BIOS version, board vendor). This is machine-observed and read-only.

Both files reference `~/homelab-iac/inventory.json` as the single source of truth for runtime values (IP, RAM, OS, etc.), keeping secrets and environment-specific data out of version-controlled YAML.

### Comparison with Homelab Peers

| Node | Role | GPU | Model |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | qwen2.5-coder-7b |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | Qwen4-35B-A3B |

The maynard node prioritizes speed over depth—serving a smaller, faster model for code tasks, while the AGX Orin handles heavier strategic workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical RAM stick form factor used in desktop/laptop motherboards. |
| **DDR4** | Double Data Rate 4 — the fourth generation of SDRAM, offering higher bandwidth than DDR3. |
| **MT/s** | Mega Transfers per second — measures memory data rate (often loosely called "MHz"). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) resolving to this node. |
| **IaC** | Infrastructure as Code — managing servers via declarative YAML/JSON rather than manual setup. |
| **LLM** | Large Language Model — the AI model class served by `llama-server` for text generation. |
| **SSD** | Solid State Drive — non-volatile storage (not detailed here but implied by the OS install). |
| **Systemd** | The init system and service manager for Linux; manages `llama-server` as a unit. |
| **Drift** | The difference between *defined* intent and *detected* reality. Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | Role label: a fast, low-latency inference node for quick tasks like code completion. |
| **Bare-metal-inference** | Running AI models directly on hardware without containerization overhead. |
| **Code-scout** | Planned future role for automated code review or scouting workflows. |
| **x86_64** | The 64-bit CPU architecture family (Intel/AMD), as opposed to ARM (aarch64). |
| **GGUF** | A model file format used by `llama.cpp` and `llama-server` for quantized LLM weights. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:53 PM EST.*
