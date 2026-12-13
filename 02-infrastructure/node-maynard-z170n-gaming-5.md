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

The node runs a minimal Linux distribution tailored for inference tasks. The primary components include:

- **Operating System**: Ubuntu Server 22.04 LTS
- **Docker**: Containerization platform for running inference services
- **NVIDIA Drivers**: For GPU acceleration
- **Inference Services**: `llama-server` for hosting the `qwen2.5-coder-7b` model

### Docker Containers

The `llama-server` is a Docker container that serves the language model. It is configured to run on port 8080 and uses the `qwen2.5-coder-7b` model.

### Systemd Services

To manage the `llama-server` container, a systemd service is defined:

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

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **8080**: Used by the `llama-server` container for serving the `qwen2.5-coder-7b` model.

### Systemd

The systemd service for `llama-server` is defined in `/etc/systemd/system/llama-server.service`. This service ensures that the container starts automatically on boot and restarts if it stops.

### Playbooks

Ansible playbooks are used to automate the deployment and configuration of the node. The main playbook is located at `~/homelab-iac/playbooks/maynard-Z170N-Gaming-5.yml`.

```yaml
---
- name: Deploy and configure maynard-Z170N-Gaming-5
  hosts: maynard-Z170N-Gaming-5
  become: yes
  tasks:
    - name: Install Docker
      apt:
        name: docker.io
        state: present

    - name: Start and enable Docker service
      service:
        name: docker
        state: started
        enabled: yes

    - name: Pull LLaMA Server Docker image
      docker_image:
        name: llama-server
        source: pull

    - name: Run LLaMA Server container
      docker_container:
        name: llama-server
        image: llama-server
        ports:
          - "8080:8080"
        state: started
        restart_policy: always
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **TLAs**: Terms to Acronyms
  - **Z170N-Gaming 5**: Gigabyte Z170N-Gaming 5 Mini-ITX motherboard.
  - **i7-6700K**: Intel Core i7-6700K CPU.
  - **GTX 1080 Ti**: NVIDIA GeForce GTX 1080 Ti GPU.
  - **DDR4**: Double Data Rate Synchronous Dynamic Random Access Memory.
  - **x86_64**: 64-bit x86 architecture.
  - **BIOS**: Basic Input/Output System.
  - **Ubuntu Server**: A Linux distribution for servers.
  - **Docker**: A platform for containerizing applications.
  - **NVIDIA Drivers**: Software that enables the GPU to work with the operating system.
  - **LLaMA Server**: A Docker container for hosting language models.
  - **systemd**: A system and service manager for Linux operating systems.
  - **Ansible**: A configuration management and automation tool.

- **Key Concepts**
  - **Bare-metal inference**: Running inference tasks directly on hardware without a virtual machine layer.
  - **Low-latency**: A system that responds quickly to inputs or requests.
  - **Code-focused**: Designed to handle tasks related to coding and software development.
  - **Mini-ITX**: A form factor for small computers, suitable for desktops and servers.
  - **Skylake**: A microarchitecture developed by Intel for its x86-64 processor line.
  - **GDDR5X**: A type of graphics double data rate memory used in GPUs.
  - **Docker container**: A lightweight, standalone, executable package of software that includes everything needed to run a piece of software, including the code, a runtime, system tools, system libraries, and settings.
  - **systemd service**: A unit file in systemd that defines how a service should be managed.
  - **Ansible playbook**: A set of instructions that Ansible uses to automate tasks on one or more machines.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:30 AM EST.*
