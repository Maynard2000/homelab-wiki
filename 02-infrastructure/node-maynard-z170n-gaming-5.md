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

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker status.

### Roles

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no role drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node runs one declared service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | Templated via inventory | enabled |

The detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery process has confirmed full alignment.

## Deployment & Wiring

### Network Endpoint

The node's network identity is resolved from `inventory.json`:

- **IP Address:** `192.168.1.103`
- **SSH Port:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

### Service Port

`llama-server` listens on **port 8080**, exposing an OpenAI-compatible API endpoint for code generation and completion requests. This is the same port convention used across the homelab's inference nodes (e.g., `agx-orin` also serves on 8080), enabling consistent client configuration.

### Systemd Unit

The service unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. The unit is set to **enabled**, meaning it starts automatically on boot. The init system is declared in inventory and resolved at deploy time.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing the physical inventory layer beneath the infrastructure profile.

### IaC Repository

All configuration lives in `~/homelab-iac`. The inventory snapshot date is **2026-12-03T13:50:21Z**. Changes to the node's declared state are made in `profile_infra.yaml`; changes to hardware facts are made in the hardware YAML. The two files serve distinct purposes: intent vs. physical reality.

### Comparison with agx-orin

| Aspect | maynard | agx-orin |
|--------|---------|----------|
| Role | tier-1-fast-tactician | tier-2-deep-strategist |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Services | llama-server only | llama-server, qdrant, raphael-rag |

The maynard node is purpose-built for fast, focused code inference. The agx-orin carries a heavier multi-service stack including vector database and [RAG](/06-learning/how-rag-works) serving.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—a standard form factor for RAM sticks that plug into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory standard used on this board. |
| **MT/s** | Mega Transfers per second—a measure of memory bandwidth; higher is faster. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name resolving to this host on the network. |
| **IaC** | Infrastructure as Code—managing servers via declarative config files rather than manual setup. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | Homelab role label for a node optimized for low-latency, quick-turnaround inference tasks. |
| **Bare-metal inference** | Running model inference directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review or scouting workflows (not yet active). |
| **llama-server** | A lightweight HTTP server that hosts GGUF-format language models and exposes an OpenAI-compatible API. |
| **GGUF** | A model file format optimized for llama.cpp-based inference engines. |
| **qwen2.5-coder-7b** | A 7-billion-parameter language model fine-tuned for code generation tasks. |
| **x86_64** | The 64-bit processor architecture used by Intel and AMD desktop CPUs. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files for auto-start. |
| **Inventory snapshot** | A timestamped capture of all node facts used to resolve templated variables at deploy

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:01 AM EST.*
