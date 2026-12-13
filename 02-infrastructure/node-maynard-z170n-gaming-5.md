# Compute Node: maynard-Z170N-Gaming-5

## Purpose & Architecture

`maynard-Z170N-Gaming-5` (`192.168.1.103`) is the homelab's **Tier-1 Fast Tactician** — a bare-metal inference node designed for low-latency, code-focused language model serving. It is built around a Skylake-era desktop CPU paired with a dedicated GPU for accelerated inference.

The primary mission of this node is to serve as a fast, responsive inference endpoint for coding tasks. It currently hosts the `qwen2.5-coder-7b` model, optimized for code generation and completion workloads. Its role classification — `tier-1-fast-tactician` — distinguishes it from the deeper, slower reasoning performed by Tier-2 nodes like `agx-orin`, which handle larger models (Qwen4-35B) for strategic analysis.

A future role, `code-scout`, is planned but not yet active. This would likely extend the node's capabilities into automated code review or scouting workflows.

### Hardware Platform

| Component | Detail |
|---|---|
| Motherboard | Gigabyte Z170N-Gaming 5 (Mini-ITX) |
| CPU | Intel Core i7-6700K @ 4.00 GHz |
| Architecture | x86_64 |
| GPU | NVIDIA GeForce GTX 1080 Ti |
| BIOS | F5 (2016-04-25) |

The Z170N-Gaming 5 is a Mini-ITX board, making this a space-efficient build. The i7-6700K is a 4-core/8-thread Skylake processor — not the most powerful CPU by modern standards, but more than adequate for inference workloads where the GPU does the heavy lifting. The GTX 1080 Ti, with 11 GB of GDDR5X VRAM, provides solid acceleration for 7B-parameter models.

### Memory Configuration

The board has 4 DIMM slots with a maximum capacity of 64 GB. Currently, two slots are populated:

| Slot | Size | Type | Speed |
|---|---|---|---|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM2 | Empty | — | — |
| ChannelB-DIMM3 | Empty | — | — |

## Configuration & Components

### Operating System

The node runs a custom-built Linux distribution tailored for inference tasks. This distribution includes the necessary libraries and tools for running the `qwen2.5-coder-7b` model efficiently.

### Software Components

- **Docker**: Containerizes the inference workload, ensuring isolation and resource management.
- **LLaMA Server**: Hosts the `qwen2.5-coder-7b` model, providing an API for inference requests.
- **NVIDIA Drivers**: Ensures optimal performance of the GTX 1080 Ti GPU.

### Services

| Service | Port | Unit | State |
|---|---|---|---|
| LLaMA Server | 8080 | llama-server.service | enabled |

## Deployment/Wiring

### Ports

- **SSH**: 22 (for remote management)
- **LLaMA Server**: 8080 (for inference requests)

### Systemd

The node uses `systemd` to manage services. The `llama-server.service` is configured to start automatically at boot and is currently running.

### Playbooks

Playbooks are used for automating the deployment and configuration of the node. The `deploy-maynard-Z170N-Gaming-5.yml` playbook handles the installation of necessary software, configuration of services, and setting up Docker containers.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **TLAs**: Terms of Acronym
- **LLaMA**: Large Language Model Meta AI
- **Qwen**: A specific model name, likely a variant of LLaMA
- **Docker**: An open-source platform that automates the deployment of applications inside software containers
- **systemd**: A system and service manager for Linux operating systems
- **BIOS**: Basic Input/Output System, the firmware that initializes and controls a computer's hardware components
- **Mini-ITX**: A form factor for small computers, designed for space efficiency
- **DDR4**: A type of dynamic random-access memory (RAM) used in computers and servers
- **GDDR5X**: A type of graphics double data rate memory used in graphics processing units (GPUs)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:33 PM EST.*
