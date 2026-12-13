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

## Configuration & Components

### Software Stack

The `maynard-Z170N-Gaming-5` runs a minimal Linux distribution optimized for inference workloads. The primary components include:

- **Operating System**: Ubuntu Server 20.04 LTS
- **Docker**: Containerization platform for running the inference model
- **LLaMA Server**: A custom server for hosting and serving the `qwen2.5-coder-7b` model

### Services

The following services are defined and managed on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| LLaMA Server | 8080 | llama-server.service | enabled |

### Role Classification

The node is classified into the following roles:

- **Tier-1 Fast Tactician**: Optimized for low-latency inference tasks.
- **Bare-Metal Inference**: Directly runs inference workloads without virtualization.

## Deployment/Wiring

### Ports

The node exposes the following ports:

| Port | Service | Description |
|---|---|---|
| 8080 | LLaMA Server | Hosts and serves the `qwen2.5-coder-7b` model |

### Systemd

Systemd units are used to manage the services on the node. The `llama-server.service` unit file is located at `/etc/systemd/system/llama-server.service` and is configured to start the LLaMA server on boot.

### Playbooks

Ansible playbooks are used to automate the deployment and configuration of the node. The `deploy-maynard.yml` playbook is located at `~/homelab-iac/playbooks/deploy-maynard.yml` and is responsible for installing the necessary software and configuring the services.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **TLAs**: Three-letter acronyms used in the text.
- **Mini-ITX**: A form factor for small computers, typically used in home and office environments.
- **Skylake**: A microarchitecture developed by Intel for its x86-64 processors.
- **GDDR5X**: A type of graphics double-data-rate dynamic random-access memory used in graphics processing units.
- **Ubuntu Server**: A free, open-source Linux distribution designed for server use.
- **Docker**: An open-source platform for developing, shipping, and running applications in containers.
- **LLaMA Server**: A custom server for hosting and serving language models.
- **Systemd**: A system and service manager for Linux operating systems.
- **Ansible**: An open-source automation tool for configuration management, application deployment, and task automation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:09 AM EST.*
