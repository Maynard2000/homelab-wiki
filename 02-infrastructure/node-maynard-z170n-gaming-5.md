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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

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
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |

Zero drift means the node's observed state matches operator intent exactly. This is the cleanest possible status in the homelab inventory.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—separate from the role/service definitions in `profile_infra.yaml`. This separation keeps infrastructure intent clean from hardware discovery data.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are templated from `inventory.json`, allowing a single source of truth for addressing across playbooks and service configs.

### systemd Unit

The `llama-server` service runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The init system for this node is declared in inventory. The unit is set to `enabled`, ensuring it starts automatically on boot without manual intervention.

### Inference Endpoint

The node exposes an OpenAI-compatible API on port **8080**. Clients route requests to `192.168.1.103:8080` for code-focused completions. The served model (`qwen2.5-coder-7b`) is a 7-billion parameter coder-tuned variant of the Qwen 2.5 family, fitting comfortably within the GTX 1080 Ti's 11 GB VRAM.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot. Any changes to the node's IP, RAM, or service configuration require updating `inventory.json` and re-running discovery to refresh detected state.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin nvgpu | present |

Unlike `agx-orin` (which shows drift and is currently unreachable), `maynard-Z170N-Gaming-5` is fully operational with clean state alignment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard.homelab.local`). |
| **VRAM** | Video Random Access Memory—dedicated memory on a GPU, used for model weights and inference buffers. |
| **DIMM** | Dual In-line Memory Module—a standard RAM stick form factor for desktop/laptop motherboards. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the memory standard used on this platform. |
| **MT/s** | Mega Transfers per second—memory bandwidth metric; 2133 MT/s means 2133 million transfers/second. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages unit files for startup/shutdown. |
| **Unit** | A systemd configuration file defining a service, mount, timer, or other managed resource. |
| **Drift** | The difference between defined (intended) state and detected (actual) state in the IaC inventory. |
| **IaC** | Infrastructure as Code—managing infrastructure through declarative config files rather than manual setup. |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node handling frequent short tasks. |
| **Bare-metal inference** | Running model inference directly on hardware without containerization or virtualization

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:08 PM EST.*
