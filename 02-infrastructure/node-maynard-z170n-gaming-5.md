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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port, resolved at runtime from the inventory. The detected state confirms `llama-server` is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | **none** |
| Loaded models | `:8080` → `qwen2.5-coder-7b` |

Zero drift means the node's observed state perfectly matches operator-defined intent. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network & Access

The node is reachable at `192.168.1.103` via SSH on the port defined in `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`. Its FQDN is resolved from `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`. The node is registered (`registered: true`), meaning it participates in homelab discovery and monitoring.

### Service Management

The `llama-server` service runs as a systemd unit (the init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to `enabled`, ensuring it starts on boot. The service listens on port **8080** and serves the `qwen2.5-coder-7b` GGUF model for code-focused inference.

### Infrastructure as Code

All node configuration lives in two key files within `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Node declaration, roles, services, drift tracking |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware inventory (memory slots, BIOS, board) |

The `inventory.json` file provides runtime values that are injected into templates. The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) records when the last snapshot was taken.

### GPU & Accelerator

The node's inference workload is accelerated by the **NVIDIA GeForce GTX 1080 Ti**. This GPU handles model inference for `llama-server`, offloading computation from the i7-6700K CPU. The 11 GB VRAM on the 1080 Ti is sufficient for the 7B-parameter `qwen2.5-coder-7b` model at quantized precision.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node on the network (e.g., `maynard.local`) |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized language models, used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes |
| **LLM** | Large Language Model — an AI model trained on text data to generate and complete language |
| **MT/s** | Mega Transfers per second — a measure of memory data transfer rate |
| **RAM** | Random Access Memory — volatile memory used for active computations |
| **SSH** | Secure Shell — a protocol for secure remote terminal access to a machine |
| **Systemd** | The init system and service manager for most modern Linux distributions |
| **VRAM** | Video RAM — memory on a GPU, used to hold model weights during inference |
| **x86_64** | 64-bit processor architecture standard used by Intel and AMD desktop CPUs |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node; zero drift means perfect alignment |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference tasks |
| **Bare-metal inference** | Running AI models directly on physical hardware without containerization or virtualization |
| **Code-scout** | A planned future role for automated code review or code quality scouting workflows |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:52 AM EST.*
