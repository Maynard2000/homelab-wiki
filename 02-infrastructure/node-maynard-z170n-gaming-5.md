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
| Service name | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State (defined) | enabled |
| State (detected) | running |
| Model | qwen2.5-coder-7b |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is listed under `future`, meaning it is planned work excluded from drift calculations.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |

This node is the homelab's gold standard for configuration hygiene. Every declared intent matches observed reality.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—discovered via hardware probing. It serves as the ground-truth reference for physical inventory and feeds into the templated inventory values.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM Port | 8080 |

All endpoint values are resolved at runtime from `inventory.json`. The node is reachable on the local network at `192.168.1.103`.

### Service Management

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile DRY and allowing unit naming conventions to change centrally.

The service is set to `enabled` state, ensuring it starts automatically on boot. Detection confirms the service is in `running` state with the `qwen2.5-coder-7b` model loaded.

### GPU Dependency

The NVIDIA GeForce GTX 1080 Ti provides the acceleration for inference workloads. The 11 GB VRAM on this card is sufficient for the 7B-parameter `qwen2.5-coder-7b` model at typical quantization levels, making this node well-suited for its tier-1-fast-tactician role—low-latency, code-focused completions without the overhead of larger models.

### Registration & Discovery

The node is marked `registered: true` in `profile_infra.yaml`, meaning it is actively tracked by the homelab's discovery and drift-detection pipeline. The inventory snapshot timestamp (`2026-12-03T13:50:21Z`) reflects the last full sync.

### Comparison with Homelab Peers

Unlike `agx-orin` (which shows drift—defined as active but detected as unreachable), `maynard-Z170N-Gaming-5` maintains perfect alignment. It serves a complementary role: where `agx-orin` targets tier-2-deep-strategist workloads with larger models, this node handles fast, tactical code inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a specific host (e.g., `maynard.local`) |
| **VRAM** | Video RAM—memory on a GPU, used for model weights and inference buffers |
| **DIMM** | Dual In-line Memory Module—a standard RAM stick form factor |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the memory standard used on this board |
| **MT/s** | Mega Transfers per second—memory speed rating |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) in the IaC state model |
| **IaC** | Infrastructure as Code—managing infrastructure through declarative, version-controlled files |
| **tier-1-fast-tactician** | A homelab role designation for nodes optimized for low-latency, quick-turnaround inference |
| **bare-metal-inference** | Running AI models directly on hardware without containerization or virtualization overhead |
| **code-scout** | A planned future role for automated code review or scouting workflows |
| **qwen2.5-coder-7b** | A 7-billion-parameter language model from the Qwen family, specialized for code generation |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models, providing an OpenAI-compatible API |
|

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:06 PM EST.*
