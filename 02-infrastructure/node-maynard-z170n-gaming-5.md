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
| State | Enabled |
| Model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, ensuring it starts on boot. The detected state confirms it is actively **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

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
| Defined status | active |
| Detected status | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the node's observed runtime state perfectly matches the operator-authored intent. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103` via SSH. The SSH port and FQDN are resolved at runtime from `inventory.json` through the templating system. The node is marked `registered: true`, meaning it is actively tracked by the homelab discovery and monitoring pipeline.

### Systemd Service

The `llama-server` service runs as a systemd unit (the init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit file is referenced through `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the unit name centralized in inventory rather than hardcoded. The service is set to `enabled`, guaranteeing it launches at boot without manual intervention.

### Inventory & IaC Integration

All node-specific values flow through a single source of truth:

```
~/homelab-iac/inventory.json
        ↓ (templated via ${INVENTORY.*})
~/homelab-iac/profile_infra.yaml
        ↓ (consumed by)
Ansible playbooks / discovery scripts
```

This means any change to IP, port, RAM, or service configuration only requires an update in `inventory.json`—`profile_infra.yaml` and downstream playbooks pick it up automatically. The hardware-specific YAML at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml` stores low-level details like DIMM slot population, BIOS version, and board vendor, keeping hardware facts separate from service intent.

### GPU & Model Serving

The NVIDIA GeForce GTX 1080 Ti provides the acceleration for inference. With 11 GB of VRAM, it comfortably hosts the `qwen2.5-coder-7b` model (a 7-billion parameter quantized model). The `llama-server` binary exposes an OpenAI-compatible API on port 8080, allowing other homelab services to route code-generation requests to this node.

### Expansion Path

Two empty DIMM slots allow RAM upgrades up to 64 GB total. While the current 16 GB is sufficient for the 7B model workload, additional memory would benefit future roles like `code-scout` if they require larger context windows or multiple concurrent model instances.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the RAM standard used here |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **VRAM** | Video RAM — memory on a GPU, used for model weights |
| **FQDN** | Fully Qualified Domain Name — the complete hostname (e.g., `maynard.local`) |
| **Drift** | Mismatch between defined intent and detected reality; zero drift = perfect alignment |
| **Tier-1-fast-tactician** | Role label for a low-latency, quick-response inference node |
| **Bare-metal inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting tasks |
| **Systemd** | The init system and service manager on modern Linux; handles boot-time service startup |
| **Templating** | Using `${VARIABLE}` placeholders resolved at runtime from a central inventory file |
| **llama-server** | A lightweight HTTP server that serves GGUF-format language models with an API |
| **qwen2.5-coder-7b** | A 7-billion parameter code-focused language model from the Qwen family |
| **x86_64** | 64-bit processor architecture standard for Intel/AMD CPUs |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:50 AM EST.*
