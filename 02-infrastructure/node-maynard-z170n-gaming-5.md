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

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly, confirming no role drift. The **future** role `code-scout` is excluded from drift calculations per the schema's state semantics.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | **none** |

Zero drift means the node's observed state matches operator intent exactly. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network & Endpoint

| Property | Source |
|----------|--------|
| IP Address | `192.168.1.103` |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The SSH port and FQDN are managed through `inventory.json` and injected via template variables, keeping sensitive or environment-specific values out of the YAML declaration.

### Systemd Unit

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the unit filename to be managed centrally. The service is set to `enabled`, ensuring it starts automatically on boot.

### IaC Repository Structure

The node's configuration lives across two files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Full node declaration, roles, services, drift status |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware discovery data (DMI, memory slots) |

The hardware YAML is machine-generated from discovery and contains raw DMI/SMBIOS data including vendor strings, BIOS version, and per-slot memory details. The `profile_infra.yaml` is the operator-authored source of truth.

### GPU & Inference

The NVIDIA GeForce GTX 1080 Ti provides GPU acceleration for inference. With 11 GB VRAM, it comfortably fits the `qwen2.5-coder-7b` model (a 7-billion parameter model in quantized form). The GTX 1080 Ti is a Pascal-architecture card, which means it supports CUDA but lacks tensor cores—making it well-suited for inference but not ideal for training workloads.

### Comparison with Homelab Peers

| Node | Role | Model | Drift |
|------|------|-------|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | qwen2.5-coder-7b | none |
| `agx-orin` | tier-2-deep-strategist | Qwen4-35B-A3B | present |

The maynard node handles fast, tactical code tasks while the AGX Orin handles deeper strategic reasoning with a larger model. This tiered approach balances latency against capability.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **DMI** | Desktop Management Interface — standard for reporting hardware info (motherboard, BIOS, memory) |
| **SMBIOS** | System Management BIOS — the data format DMI uses to expose hardware details to the OS |
| **DDR4** | Double Data Rate 4 SDRAM — current-generation RAM standard; operates at 2133–3200+ MT/s |
| **MT/s** | Mega Transfers per second — measures memory data rate (often confused with MHz) |
| **VRAM** | Video RAM — memory on a GPU; determines how large a model can fit entirely on the card |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform for GPU workloads |
| **Pascal** | NVIDIA's GPU microarchitecture generation (GTX 10-series); supports CUDA but no tensor cores |
| **Tensor cores** | Specialized GPU units for matrix math; absent in Pascal, present from Turing (RTX 20xx) onward |
| **Drift** | Mismatch between defined intent and detected reality; zero drift = perfect alignment |
| **FQDN** | Fully Qualified Domain Name — complete domain address (e.g., `maynard.homelab.local`) |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:25 PM EST.*
