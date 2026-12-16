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

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded. The `loaded_models` status field records the binding as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is listed under `future` and is excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed state matches the operator-authored intent exactly.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers, and configured speeds—providing a hardware-level inventory separate from the service-level declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. SSH access and the FQDN are resolved from the inventory file. The `llama-server` API listens on port 8080, making it available to other homelab services and clients.

### Systemd Unit

The service runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`) with state `enabled`, meaning it starts automatically on boot. The init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}` in the inventory.

### IaC Integration

The node participates in the homelab's Infrastructure-as-Code pipeline:

1. **Inventory source:** `~/homelab-iac/inventory.json` provides all templated values.
2. **Profile declaration:** `profile_infra.yaml` defines roles, services, and expected state.
3. **Hardware record:** `hardware/maynard-z170n-gaming-5.yaml` stores physical hardware facts.
4. **Discovery:** Automated detection refreshes the `detected` fields, comparing against `defined` to calculate drift.

The node is marked `registered: true`, confirming it is actively managed within the IaC framework.

### Model Serving

The node currently serves `qwen2.5-coder-7b` via `llama-server` on port 8080. This is a 7-billion-parameter model from the Qwen 2.5 Coder family, optimized for code-related tasks. The GTX 1080 Ti's 11 GB VRAM is sufficient to hold this model entirely in GPU memory, enabling the low-latency responses expected of a tier-1-fast-tactician.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, memory can be doubled or quadrupled without replacing existing modules. This would support larger models or additional concurrent workloads as the node's role evolves toward `code-scout`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.homelab.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick inserted into a motherboard slot |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the standard RAM type for this platform |
| **MT/s** | Mega Transfers per second — memory speed rating; 2133 MT/s means 2133 million data transfers per second |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference buffers |
| **Drift** | The difference between defined (intended) state and detected (actual) state on a node |
| **Bare-metal** | Running directly on physical hardware without a hypervisor or VM layer |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference |
| **Code-scout** | A planned future role for automated code review or

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:40 PM EST.*
