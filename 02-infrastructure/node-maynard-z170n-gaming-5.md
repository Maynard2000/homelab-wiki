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

The node runs a minimal Linux distribution optimized for inference workloads. The primary components include:

- **Operating System**: Ubuntu Server 20.04 LTS
- **Container Runtime**: Docker
- **Inference Engine**: LLaMA Server (for hosting language models)
- **Monitoring & Logging**: Prometheus, Grafana

### Services

The following services are defined and managed on `maynard-Z170N-Gaming-5`:

| Service | Port | Unit | State |
|---|---|---|---|
| LLaMA Server | 8080 | llama-server.service | enabled |

### Role Definitions

The roles defined for this node include:

- `tier-1-fast-tactician`: Optimized for low-latency inference.
- `bare-metal-inference`: Directly runs inference workloads on the hardware.

### Future Roles

- `code-scout`: Extend capabilities for automated code review or scouting.

## Deployment/Wiring

### Ports

| Port | Description |
|---|---|
| 22 | SSH for remote management |
| 8080 | LLaMA Server for model inference |

### Systemd

Systemd services are used to manage the lifecycle of the LLaMA Server:

```ini
[Unit]
Description=LLaMA Server
After=docker.service
Requires=docker.service

[Service]
Restart=always
ExecStart=/usr/bin/docker start -a llama-server
ExecStop=/usr/bin/docker stop -t 2 llama-server

[Install]
WantedBy=default.target
```

### Playbooks

Ansible playbooks are used for automated deployment and configuration:

```yaml
---
- name: Deploy LLaMA Server
  hosts: maynard-Z170N-Gaming-5
  tasks:
    - name: Pull LLaMA Server Docker image
      docker_image:
        name: llama-server
        pull: yes

    - name: Run LLaMA Server container
      docker_container:
        name: llama-server
        image: llama-server
        ports:
          - "8080:8080"
        state: started
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **TLAs**: Three-letter acronyms used throughout the document.
- **Mini-ITX**: A form factor for small computers, suitable for desktops and servers.
- **Skylake**: A microarchitecture developed by Intel for x86-64 microprocessors.
- **GDDR5X**: A type of graphics double data rate memory used in GPUs.
- **Docker**: An open-source platform for developing, shipping, and running applications in containers.
- **LLaMA Server**: A software server for hosting and serving language models.
- **Prometheus**: An open-source monitoring system and time series database.
- **Grafana**: An open-source platform for monitoring and observability.

This document provides a comprehensive overview of the `maynard-Z170N-Gaming-5` compute node, its architecture, configuration, and deployment details.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:53 AM EST.*
