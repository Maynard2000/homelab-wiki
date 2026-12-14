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
| State | enabled |
| Model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |
| Loaded models | `:8080` → `qwen2.5-coder-7b` |

Zero drift means the node's observed state matches the operator-authored intent exactly. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network Endpoint

The node's network identity is resolved through inventory templating:

- **Address:** `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → resolves to `192.168.1.103`
- **SSH Port:** `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (the unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The service is set to `enabled`, ensuring it starts automatically on boot. The init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}` in the infrastructure profile.

### Inventory Source

All node-specific values originate from `~/homelab-iac/inventory.json`, referenced at the top of `profile_infra.yaml`:

```yaml
inventory_source: ~/homelab-iac/inventory.json
iac_repo: ~/homelab-iac
```

The inventory snapshot date is `2026-12-03T13:50:21Z`. Hardware-specific details (DIMM slots, BIOS version, board vendor) are captured in the dedicated hardware file at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`.

### Registration

The node is marked `registered: true`, meaning it is actively tracked by the homelab's discovery and drift-detection pipeline. Unregistered nodes (like `agx-orin`) are excluded from active monitoring.

### GPU Accelerator

The NVIDIA GeForce GTX 1080 Ti provides GPU acceleration for inference workloads. This Pascal-architecture card with 11 GB VRAM is well-suited for running 7B-parameter models like `qwen2.5-coder-7b` entirely in GPU memory, enabling the low-latency responses expected from a tier-1-fast-tactician.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, memory can be expanded from 16 GB to 32 GB or 64 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1. This would support larger models or additional concurrent workloads as the node's role evolves toward `code-scout`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `maynard.local`) |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes |
| **LLM** | Large Language Model — an AI model trained on text data to generate and complete language |
| **MT/s** | Mega Transfers per second — measures memory data transfer rate |
| **RAM** | Random Access Memory — volatile working memory used by the CPU during operation |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like RAM, GPU, BIOS |
| **VRAM** | Video RAM — dedicated memory on a GPU, used for graphics and AI inference workloads |
| **Bare-metal inference** | Running AI models directly on physical hardware without a hypervisor or container layer |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node; zero drift means perfect alignment |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency responses |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that plugs into a motherboard slot |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots |
| **x86_64** | A 64-bit processor architecture standard used by Intel and AMD desktop/server CPUs |
| **GPU

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:12 PM EST.*
