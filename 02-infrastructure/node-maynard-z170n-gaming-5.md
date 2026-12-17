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
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port from inventory, while detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

This node is fully converged: operator intent matches machine-observed reality with no discrepancies.

## Deployment & Wiring

### Network & Access

| Parameter | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. SSH access and FQDN are managed through the inventory file. The `llama-server` API is exposed on port 8080 for inference requests.

### Systemd Service

The `llama-server` runs as a systemd unit (defined via the templated unit reference in inventory). The service is set to `enabled`, meaning it starts automatically on boot. The init system is tracked via `${INVENTORY.maynard-Z170N-Gaming-5.init}`.

### IaC Integration

The node's full specification lives in two files:

- **`profile_infra.yaml`** — Declares roles, services, endpoint, hardware specs, and drift status. This is the authoritative intent document.
- **`hardware/maynard-z170n-gaming-5.yaml`** — Stores hardware discovery data (memory slots, BIOS version, board details) captured from the machine itself.

Both files reference `~/homelab-iac/inventory.json` as the single source of truth for templated values. The inventory snapshot date is `2026-12-03T13:50:21Z`.

### Model Serving

The node currently serves one model:

| Model | Port | Status |
|-------|------|--------|
| qwen2.5-coder-7b | 8080 | loaded & running |

This is a 7-billion parameter Qwen2.5 model fine-tuned for code tasks, running on the GTX 1080 Ti's GPU. The model name appears in both the detected services list and the `loaded_models` status field, confirming active inference capability.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, memory can be doubled to 32 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1. This would enable serving larger models or running additional workloads alongside the current inference service. The planned `code-scout` role may drive this expansion.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.homelab.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick inserted into a motherboard slot |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the standard RAM type for this platform |
| **MT/s** | Mega Transfers per second — memory speed metric; higher = faster data throughput |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **drift** | The difference between declared intent (defined) and actual machine state (detected) |
| **tier-1-fast-tactician** | Role designation for a low-latency, quick-response inference node |
| **bare-metal-inference** | Running AI models directly on hardware without containerization or virtualization |
| **code-scout** | Planned future role for automated code review and scouting workflows |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models with an OpenAI-compatible API |
| **qwen2.5-coder-7b** | A 7-billion parameter language model from Alibaba's Qwen family, optimized for code generation |
| **GGUF** | A model file format used by llama.cpp and llama-server for efficient local inference |
| **x86_64** | The 64

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:50 PM EST.*
