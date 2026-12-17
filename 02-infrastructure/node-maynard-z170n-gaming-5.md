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
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit reference in the profile, while detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly.

## Deployment & Wiring

### Network Endpoints

| Endpoint | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API Port | 8080 |

All endpoint values except the LLM port are templated from `inventory.json`, allowing centralized management of connection details.

### Systemd Service

The `llama-server` service is managed as a systemd unit (the node's init system is referenced via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit file name is templated but the service is declared as `enabled`, meaning it starts on boot. The detected state confirms it is currently `running`.

### IaC Repository Structure

The node's configuration lives across two files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Role, service, and drift declarations |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware inventory (memory, BIOS, board) |
| `inventory.json` | Runtime values (IP, SSH port, RAM, OS) |

The hardware YAML captures low-level details like BIOS version (F5, dated 04/25/2016), board vendor (Gigabyte Technology Co., Ltd.), and per-slot memory specs. The profile YAML handles higher-level orchestration concerns—roles, services, and drift tracking.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, meaning all templated values resolve against this point-in-time capture.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.home.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that slots into the motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the standard RAM type for this platform |
| **MT/s** | Mega Transfers per second — measures memory data rate |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots |
| **x86_64** | 64-bit instruction set architecture used by Intel and AMD desktop CPUs |
| **GPU** | Graphics Processing Unit — a specialized processor used here for accelerating LLM inference |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **Drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment |
| **Defined / Detected / Future** | Three-state model in `profile_infra.yaml`: *defined* = operator intent, *detected* = machine-observed truth, *future* = planned work excluded from drift |
| **tier-1-fast-tactician** | Role label indicating this node handles quick, low-latency inference tasks |
| **bare-metal-inference** | Running LLM inference directly on hardware without containerization or virtualization |
| **code-scout** | Planned future role for automated code review or scouting workflows |
| **llama-server** | The inference server process (from llama.cpp) that serves GGUF-format language models via an API |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from the Qwen family, optimized for programming tasks |
| **GGUF** | A model file format used by llama.cpp for quantized language models |
| **RAG** | Retrieval-Augmented Generation — a technique that combines LLM output with retrieved knowledge |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:35 AM EST.*
