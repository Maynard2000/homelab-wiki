# Compute Node: maynard-Z170N-Gaming-5

## Purpose & Architecture

`maynard-Z170N-Gaming-5` (`192.168.1.103`) is a bare-metal inference node designed for low-latency, code-focused language model serving. It is built around a Skylake-era desktop CPU paired with a dedicated GPU for accelerated inference.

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

### Software Stack

The node runs a minimal Linux distribution optimized for inference workloads. The primary components include:

- **Operating System**: Ubuntu Server 22.04 LTS
- **Container Runtime**: Docker
- **Inference Engine**: LLaMA Server (for hosting language models)
- **Monitoring & Logging**: Prometheus, Grafana

### Services

The following services are defined and managed on `maynard-Z170N-Gaming-5`:

| Service | Port | Unit | State |
|---|---|---|---|
| LLaMA Server | 8080 | llama-server.service | enabled |

### Role Classification

The node is classified as a `tier-1-fast-tactician`, focusing on fast, responsive inference for coding tasks. Future roles, such as `code-scout`, are planned but not yet active.

## Deployment/Wiring

### Ports

- **SSH**: 22 (for remote management)
- **LLaMA Server**: 8080 (for model inference)

### Systemd Services

The following systemd services are configured on the node:

- `llama-server.service`: Manages the LLaMA Server instance.

### Playbooks

Playbooks are used to automate the deployment and configuration of the node. The primary playbook is `deploy_maynard.yml`, which includes tasks for:

- Installing dependencies
- Configuring Docker
- Deploying the LLaMA Server
- Setting up monitoring and logging

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLaMA**: Large Language Model Meta AI, a family of deep learning models designed for natural language understanding and generation.
- **Qwen**: A specific model within the LLaMA family, optimized for coding tasks.
- **TIA**: Total Installed Area, a measure of the total area occupied by a building or structure.
- **TLA**: Three-Letter Acronym, a term used to describe an acronym that is itself an acronym.
- **FQDN**: Fully Qualified Domain Name, a unique name for a computer on the internet.
- **BIOS**: Basic Input/Output System, a firmware that initializes hardware and loads the operating system.
- **DIMM**: Dual In-line Memory Module, a type of memory module used in computers.
- **DDR4**: Double Data Rate Synchronous Dynamic Random Access Memory, a type of RAM used in computers.
- **GDDR5X**: Graphics Double Data Rate fifth generation, a type of memory used in graphics processing units.
- **NVIDIA Jetson AGX Orin**: A series of single-board computers designed for AI and machine learning applications.
- **Docker**: An open-source platform for developing, shipping, and running applications in containers.
- **Prometheus**: An open-source monitoring system and time series database.
- **Grafana**: An open-source platform for monitoring and observability, designed to be easy to use and highly extensible.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:34 PM EST.*
