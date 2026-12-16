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
| Unit file | `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |
| State | enabled |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined as `enabled` in the profile and detected as `running` on the live system. The model served is `qwen2.5-coder-7b`, a 7-billion-parameter code-specialized language model well-suited to the node's tier-1-fast-tactician role.

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift confirms the node's live state matches its declared intent exactly.

## Deployment & Wiring

### Network & Access

- **IP Address:** `192.168.1.103`
- **SSH Port:** templated via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** templated via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`
- **Service Port:** `8080` (llama-server HTTP API)

### Systemd Service

The `llama-server` service is managed as a systemd unit (init system templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit file path is resolved from inventory. The service is set to `enabled`, meaning it starts automatically on boot.

### IaC Repository Structure

The node's configuration lives across two key files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Declares roles, services, status, and drift |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware inventory (memory, BIOS, board) |
| `inventory.json` | Runtime values (IP, SSH port, RAM, OS, Docker) |

The `profile_infra.yaml` uses a schema version `1.0` with an inventory snapshot timestamp of `2026-12-03T13:50:21Z`. All templated values resolve at runtime from `inventory.json`, keeping hardware-specific details out of the profile definition.

### GPU & Accelerator

The NVIDIA GeForce GTX 1080 Ti provides GPU acceleration for inference workloads. With 11 GB of VRAM, this card comfortably fits the `qwen2.5-coder-7b` model (approximately 4–5 GB at Q4 quantization) with headroom for context window expansion.

### Expansion Path

Two empty DIMM slots allow memory upgrades up to 64 GB total. The existing G.Skill modules are rated for 3200 MT/s but clock down to 2133 MT/s on the Z170 platform—a known limitation of the Skylake memory controller on this chipset generation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code—managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name—the complete domain address of a host (e.g., `maynard.homelab.local`) |
| **VRAM** | Video RAM—memory on a GPU, used for model weights and inference buffers |
| **DIMM** | Dual In-line Memory Module—a standard RAM stick form factor |
| **MT/s** | Mega Transfers per second—memory speed rating |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the memory standard used here |
| **Skylake** | Intel's 6th-gen Core microarchitecture (i7-6700K belongs to this family) |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) |
| **Tier-1-fast-tactician** | Homelab role designation: a fast, low-latency inference node for quick tasks |
| **Bare-metal-inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting workflows |
| **Q4 quantization** | Compressing model weights to 4-bit precision to reduce memory usage |
| **Systemd** | The init system and service manager on most modern Linux distributions |
| **Unit file** | A `.service` configuration file that tells systemd how to start/stop a program |
| **Schema version** | A version tag on config files ensuring parsers handle structure correctly |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:07 PM EST.*
