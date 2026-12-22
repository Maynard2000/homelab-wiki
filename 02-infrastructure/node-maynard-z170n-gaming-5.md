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

Defined and detected roles match exactly—no drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Configuration

The node runs one declared service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | Templated via inventory | enabled |

The detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The unit name and port are templated through `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}` and `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` respectively, allowing centralized management from `inventory.json`.

### Status & Drift

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | `:8080` → qwen2.5-coder-7b |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery process has confirmed the node is healthy and serving the expected model.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers. It serves as the ground truth for hardware discovery and is separate from the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Parameter | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The `llama-server` API is exposed on port 8080, making it available to other homelab services (such as `raphael-rag` on `agx-orin`) for inference requests.

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it starts automatically on boot. The systemd unit name is templated via inventory, keeping the actual unit file reference centralized. The detected state confirms the service is actively running.

### IaC Integration

The node participates in the homelab's Infrastructure-as-Code pipeline:

- **Inventory source**: `~/homelab-iac/inventory.json` provides all templated values
- **Profile declaration**: `profile_infra.yaml` defines roles, services, and expected state
- **Hardware record**: `hardware/maynard-z170n-gaming-5.yaml` stores discovered hardware facts
- **Inventory snapshot**: Last captured `2026-12-03T13:50:21Z`

### Comparison with Cluster Peers

| Node | Role | GPU | Model |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | qwen2.5-coder-7b |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | Qwen4-35B-A3B |

The tier-1 node prioritizes speed with a smaller 7B parameter model on dedicated GPU hardware, while the tier-2 node on `agx-orin` handles deeper strategic reasoning with a larger model.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick that plugs into the motherboard |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; current standard for this platform |
| **MT/s** | Mega Transfers per second—measures memory bandwidth (how many data transfers happen per second) |
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix |
| **IaC** | Infrastructure-as-Code—managing servers through declarative config files rather than manual setup |
| **LLM** | Large Language Model—the AI model family powering text generation and code completion |
| **GPU** | Graphics Processing Unit—specialized chip optimized for parallel computation, used here for AI inference |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware before the OS boots |
| **x86_64** | 64-bit processor architecture standard for Intel/AMD desktop CPUs |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected); zero drift = perfect alignment |
| **Systemd unit** | A service definition file that tells Linux how to start, stop, and monitor a program |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:37 AM EST.*
