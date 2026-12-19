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

The service is defined as **enabled** (starts on boot) and detected as **running**, confirming alignment. The loaded model `qwen2.5-coder-7b` is a 7-billion parameter code-specialized language model, well-suited to the GTX 1080 Ti's 11 GB VRAM.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no drift. The future `code-scout` role is excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active

This means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. No remediation is needed.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, per-slot memory details (manufacturer ID `0420`, part numbers, configured speeds)—providing a hardware inventory layer separate from the service-level declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The `llama-server` API is exposed on port 8080, serving OpenAI-compatible endpoints for inference requests.

### Systemd Service

The service unit name is templated from inventory (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), following the homelab convention of `llama-server.service`. The unit is set to **enabled**, ensuring it starts automatically on boot via systemd. The init system is declared in inventory and resolved at deploy time.

### Infrastructure-as-Code Flow

1. **Inventory source:** `~/homelab-iac/inventory.json` holds per-node facts (IP, RAM, OS, ports).
2. **Profile declaration:** `profile_infra.yaml` references inventory via `${INVENTORY.*}` templates, defining roles, services, and expected state.
3. **Hardware inventory:** `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` stores low-level hardware detection data.
4. **Discovery:** Automated discovery refreshes the `detected` fields, comparing them against `defined` to calculate drift.
5. **Snapshot:** The current inventory snapshot is dated `2026-12-03T13:50:21Z`.

### Registration

The node is marked `registered: true`, meaning it is actively tracked in the homelab inventory and included in drift calculations and discovery cycles.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain address of a host (e.g., `maynard.local`). |
| **IaC** | Infrastructure as Code—managing servers via declarative config files rather than manual setup. |
| **LLM** | Large Language Model—a neural network trained on text to generate and complete language. |
| **MT/s** | Mega Transfers per second—memory speed metric; higher is faster. |
| **RAM** | Random Access Memory—volatile working memory for running processes. |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; handles boot-time startup. |
| **VRAM** | Video RAM—dedicated memory on a GPU, used for model weights and inference buffers. |
| **Drift** | The difference between *defined* intent (what you declared) and *detected* reality (what the machine actually reports). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference—typically smaller models on capable GPUs. |
| **Bare-metal inference** | Running model inference directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role for automated code review or code-quality scouting workflows. |
| **qwen2.5-coder-7b** | A 7-billion parameter code-specialized LLM from the Qwen family, fine-tuned for programming tasks. |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick that slots into a

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:15 AM EST.*
