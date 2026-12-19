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
| Model | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port, resolved at deploy time from the inventory. Detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |
| Loaded models | `:8080` → `qwen2.5-coder-7b` |

Zero drift means the node's observed state matches operator intent exactly. The discovery process has confirmed both the service and its loaded model match what `profile_infra.yaml` declares.

## Deployment & Wiring

### Endpoint Configuration

The node's network identity is resolved from `inventory.json`:

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → `192.168.1.103` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

### Service Wiring

`llama-server` listens on port **8080** and is managed as a systemd unit (state: `enabled`, meaning it starts on boot). The unit name is templated from inventory, allowing consistent naming across the IaC pipeline. The service exposes an OpenAI-compatible API endpoint at `:8080` serving the `qwen2.5-coder-7b` GGUF model.

### Hardware Detail File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, per-slot DIMM details (manufacturer, part number, configured speed)—and serves as the ground truth for hardware discovery validation.

### Registration & Discovery

The node is marked `registered: true` in `profile_infra.yaml`, meaning it is actively tracked by the discovery pipeline. The inventory snapshot date is `2026-12-03T13:50:21Z`. Discovery refreshes the `detected` fields automatically; operators only edit the `defined` and `future` sections.

### GPU Considerations

The GTX 1080 Ti (Pascal architecture, 11 GB VRAM) is the sole accelerator. With 16 GB system RAM and the 7B-parameter `qwen2.5-coder-7b` model, the node is well-suited for full GPU offload of this model class. The two empty DIMM slots offer a path to 32–64 GB if larger models or additional services are added later.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream RAM standard |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **GGUF** | GPT-Generated Unified Format — file format for quantized LLMs used by llama.cpp |
| **VRAM** | Video RAM — memory on a GPU, critical for model inference |
| **Drift** | Mismatch between defined intent and detected reality; zero drift = perfect alignment |
| **Bare-metal** | Running directly on hardware without a hypervisor or VM layer |
| **Tier-1-fast-tactician** | Homelab role: low-latency, quick-response inference node |
| **Code-scout** | Planned role: automated code review/scanning agent |
| **Systemd unit** | A service managed by systemd, Linux's init system; `enabled` means auto-start on boot |
| **llama-server** | HTTP server from llama.cpp that serves GGUF models via an API |
| **Qwen2.5-Coder-7B** | A 7-billion-parameter language model fine-tuned for code tasks by Alibaba |
| **Inventory.json** | Central JSON file storing per-node facts (IP, RAM, OS) referenced by templates |
| **Pascal** | NVIDIA GPU microarchitecture (GTX 1080 Ti generation, 2016) |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:30 AM EST.*
