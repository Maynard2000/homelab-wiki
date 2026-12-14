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

| Property | Defined (Intent) | Detected (Reality) |
|----------|-----------------|-------------------|
| Service | `llama-server` | `llama-server` |
| Port | `${INVENTORY...port}` | `8080` |
| Unit | `${INVENTORY...unit}` | — |
| State | `enabled` | `running` |
| Model | — | `qwen2.5-coder-7b` |

The defined service pulls its port and systemd unit name from inventory variables. Detection confirms the service is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Roles & Drift Status

| Category | Roles |
|----------|-------|
| Defined | `tier-1-fast-tactician`, `bare-metal-inference` |
| Detected | `tier-1-fast-tactician`, `bare-metal-inference` |
| Future | `code-scout` |

Defined and detected roles match exactly. Status is `active` across all dimensions with **drift: none**. The loaded model registry confirms `:8080 -> qwen2.5-coder-7b`.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, capturing low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers. This file serves as the ground truth for hardware discovery and capacity planning.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103` on its configured SSH port (templated from inventory). The FQDN is also inventory-driven, allowing DNS or `/etc/hosts` resolution without hardcoding in the profile.

### Systemd Service

The `llama-server` service is declared with `state: enabled`, meaning it starts on boot via systemd. The unit file name is templated (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), keeping the profile portable across nodes that may use different unit naming conventions. Detection confirms the service is currently `running` on port 8080.

### Model Serving

The node serves `qwen2.5-coder-7b`—a 7-billion parameter code-specialized model that fits comfortably within the GTX 1080 Ti's 11 GB VRAM. This makes it well-suited for the tier-1-fast-tactician role: rapid code completions and short-form generation without the latency cost of larger models.

### Inventory Integration

All node-specific values (IP, SSH port, FQDN, RAM, OS, init, Docker status, service port/unit) are resolved at render time from `~/homelab-iac/inventory.json`. This means:

- Changing the node's IP or port requires only an inventory update, not a profile edit.
- The same `profile_infra.yaml` schema applies uniformly across all homelab nodes (agx-orin, orin-nano, maynard, etc.).
- Drift detection compares defined intent against machine-observed state; future roles are excluded from drift calculations.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum, memory can be doubled or quadrupled without replacing the board. The `code-scout` future role may require additional VRAM or model size, which could drive a GPU upgrade or offload strategy to the tier-2 node (`agx-orin`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|-----------|
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard.homelab.local`) |
| **VRAM** | Video RAM—memory on a GPU, used to hold model weights during inference |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the memory standard used here |
| **MT/s** | Mega Transfers per second—memory speed metric |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **drift** | Mismatch between defined intent (what you declared) and detected reality (what the machine reports) |
| **tier-1-fast-tactician** | Role designation for a node optimized for low-latency, fast-turnaround inference |
| **bare-metal-inference** | Running models directly on hardware without containerization or virtualization |
| **code-scout** | Planned future role for automated code review or scouting tasks |
| **IaC** | Infrastructure as Code—managing systems through declarative config files rather than manual setup |
| **GGUF** | A model file format optimized for llama.cpp-based inference (relevant to loaded model naming) |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:19 AM EST.*
