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

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker availability.

### Roles

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no role drift.

### Service Definition

The node runs one declared service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | (from inventory) | enabled |

Detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches what discovery has observed on the machine. No reconciliation is needed.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at deploy time from `inventory.json`, keeping the profile portable across environments.

### Service Management

The `llama-server` service is managed as a systemd unit (unit name templated from inventory). It is set to `enabled`, meaning it starts automatically on boot. The service binds to port **8080** and exposes an OpenAI-compatible API endpoint for inference requests.

### Model Loading

The node currently loads a single model:

- **qwen2.5-coder-7b** — a 7-billion parameter code-specialized language model from the Qwen2.5 family, optimized for code generation, completion, and understanding tasks.

This model choice aligns with the node's tier-1-fast-tactician role: a smaller, faster model suitable for rapid code suggestions rather than deep strategic reasoning (which is handled by `agx-orin` with its larger Qwen4-35B model).

### IaC Integration

The node's hardware specs are also captured in a dedicated file at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, which stores low-level system details (board vendor, BIOS version, memory slot topology) separate from the role/service definitions in `profile_infra.yaml`. This separation keeps the infrastructure profile focused on orchestration concerns while hardware inventory remains available for capacity planning and upgrade decisions.

### Comparison with Homelab Peers

| Node | Role | Model | Port |
|------|------|-------|------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | qwen2.5-coder-7b | 8080 |
| `agx-orin` | tier-2-deep-strategist | Qwen4-35B-A3B | 8080 |

Both nodes expose `llama-server` on port 8080 but serve different model tiers. The maynard node prioritizes speed for code tasks; the AGX Orin handles deeper reasoning workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical stick of RAM inserted into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the current standard memory type for this platform. |
| **MT/s** | Mega Transfers per second — measures how many data transfers a memory module performs per second. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to this host on the network. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift = no action needed. |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system, controlling how daemons start/stop. |
| **Tier-1-fast-tactician** | Homelab role designation for a node optimized for fast, low-latency inference on focused tasks. |
| **Bare-metal inference** | Running AI models directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review and scouting workflows. |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models with an OpenAI-compatible API. |
| **GGUF** | A model file format optimized for llama.cpp-based inference engines. |
| **x86_64** | The 64-bit processor architecture used by Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:23 PM EST.*
