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
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 serving the `qwen2.5-coder-7b` model. The `future` services list is empty—no additional services are planned.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment. The `code-scout` role is aspirational and excluded from drift calculations per the homelab's state semantics.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | **none** |

Zero drift means the node's observed state matches the operator-authored intent exactly. No remediation is required.

## Deployment & Wiring

### Network & Access

The node is reachable at `192.168.1.103` via SSH on a templated port (resolved from inventory). Its FQDN is also inventory-managed. The `llama-server` API is exposed on port **8080**, making it accessible to other homelab nodes for inference requests.

### Service Management

The `llama-server` service is managed as a systemd unit (state: `enabled`), ensuring it starts automatically on boot. The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing flexible unit naming without hardcoding.

### Infrastructure as Code

All node metadata lives in two canonical files:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Role, service, and status declarations |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware inventory (DIMMs, BIOS, board) |

The `inventory.json` file at `~/homelab-iac/inventory.json` serves as the single source of truth for templated values. Changes to IP, SSH port, or service configuration propagate through the template system into `profile_infra.yaml` at render time.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node has headroom for memory upgrades. The current 16 GB configuration is sufficient for the 7B-parameter coder model on the GTX 1080 Ti (11 GB VRAM), but larger models or additional services could benefit from additional RAM.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick that slots into a motherboard. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory standard used here. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a RAM module performs per second. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name (e.g., `host.lan`) identifying a machine on the network. |
| **IaC** | Infrastructure as Code—managing servers via declarative config files rather than manual setup. |
| **LLM** | Large Language Model—AI models trained on text to generate, complete, or reason about language. |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; handles boot-time services. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node. |
| **Bare-metal inference** | Running AI models directly on hardware without containerization or virtualization overhead. |
| **VRAM** | Video RAM—dedicated memory on a GPU, critical for loading large model weights. |
| **x86_64** | The 64-bit processor architecture used by Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:35 PM EST.*
