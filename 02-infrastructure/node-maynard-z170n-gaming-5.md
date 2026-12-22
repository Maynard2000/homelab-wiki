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

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | Templated via inventory | enabled |

Detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery pipeline has confirmed full alignment.

## Deployment & Wiring

### Network & Access

- **IP Address:** `192.168.1.103`
- **SSH Port:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`
- **LLM API Port:** `8080` (llama-server)

### Service Management

The `llama-server` service is managed as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`) with state set to `enabled`, ensuring it starts on boot. The service is detected as actively running.

### IaC Integration

The node's hardware specs are also captured in a dedicated file at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, which stores low-level system data (DMI vendor info, BIOS version, memory slot details). This file feeds the discovery pipeline that populates the `detected` fields in `profile_infra.yaml`.

The inventory snapshot date is **2026-12-03T13:50:21Z**, meaning the current configuration reflects that point-in-time capture.

### Comparison with Homelab Peers

Unlike `agx-orin` (which runs three services including qdrant and raphael-rag on aarch64), maynard is a lean single-service node. Its x86_64 architecture and GTX 1080 Ti GPU make it suited for fast, focused inference—particularly the 7B-parameter coder model it currently hosts.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—a standard form factor for RAM sticks |
| **DDR4** | Fourth-generation Double Data Rate SDRAM; current mainstream memory standard |
| **MT/s** | Mega Transfers per second—measures memory bandwidth speed |
| **FQDN** | Fully Qualified Domain Name—the complete domain name for a host |
| **IaC** | Infrastructure as Code—managing systems via declarative config files |
| **LLM** | Large Language Model—AI model for text generation/completion |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access |
| **x86_64** | 64-bit instruction set architecture used by Intel/AMD CPUs |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node |
| **Bare-metal inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting workflows |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system |
| **DMI** | Desktop Management Interface—hardware identification data exposed by the BIOS |
| **GGUF** | A quantized model file format used by llama.cpp for efficient inference |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:03 AM EST.*
