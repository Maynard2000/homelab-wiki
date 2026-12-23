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

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM size, OS, init system, and Docker availability—all resolved at render time so the profile stays DRY and machine-specific values live in a single inventory file.

### Role Assignment

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly, confirming no configuration drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node declares one service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 (templated via inventory) |
| Unit | Templated via inventory |
| State | enabled |
| Detected model | qwen2.5-coder-7b |

The detected state confirms `llama-server` is **running** on port **8080** with `qwen2.5-coder-7b` loaded. The `loaded_models` field records the mapping `:8080 -> qwen2.5-coder-7b`, providing a machine-readable snapshot of what is actively serving inference requests.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches what discovery has observed on the live machine. This is the healthy state the homelab's reconciliation loop aims for.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103` on the SSH port and FQDN defined in `inventory.json`. The `llama-server` API is exposed on port **8080**, consistent with the homelab-wide convention where `llama-server` instances listen on this port regardless of node.

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it should start automatically on boot via its [systemd](#learning-corner-acronyms-tlas--key-concepts) unit. The unit name is templated through `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile portable. The detected state confirms the service is actively running, so the unit is both enabled and operational.

### Inventory Integration

All node-specific values—IP, SSH port, FQDN, RAM, OS, init system, Docker status, service port, and service unit—are stored in `~/homelab-iac/inventory.json` and referenced via `${INVENTORY.maynard-Z170N-Gaming-5.*}` template expressions. This separation means:

- **`profile_infra.yaml`** defines *what* the node does (roles, services, drift tracking).
- **`inventory.json`** defines *where* and *how* the node connects (addresses, ports, OS details).
- **`hardware/maynard-z170n-gaming-5.yaml`** captures low-level hardware discovery (DIMM slots, BIOS version, board vendor).

### Comparison with Homelab Peers

Unlike `agx-orin` which runs three services (qdrant, raphael-rag, llama-server) with a larger model (`Qwen4-35B-A3B`), `maynard-Z170N-Gaming-5` is purpose-built for fast, lightweight code inference. Its single-service architecture and smaller 7B-parameter model prioritize response speed over breadth of capability.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory standard used on this board. |
| **MT/s** | Mega Transfers per second—a measure of memory bandwidth speed. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware before the OS boots. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name resolving to this node on the network. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Unit** | A systemd unit file describes a service, mount, timer, or other system resource and how to manage it. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift means the node matches its configuration exactly. |
| **IaC** | Infrastructure as Code—managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **tier-1-fast-tactician** | A homelab role designation for a node optimized for low-latency, quick-turnaround inference tasks. |
| **bare-metal-inference** | Running model inference directly on hardware without containerization or virtualization overhead. |
| **code-scout** | A planned future role for automated code review or scouting workflows. |
| **qwen2.5-coder-7b** | A 7-billion-parameter language model from the Qwen family, fine-tuned for code generation and completion. |
| **llama-server** | The inference server binary (from llama.cpp) that loads and serves GGUF-format models via an HTTP API. |
| **GGUF** | A model file format used by llama.cpp for efficient storage and inference of quant

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:14 PM EST.*
