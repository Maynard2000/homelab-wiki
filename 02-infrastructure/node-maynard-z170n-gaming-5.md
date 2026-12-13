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

### Software Stack

The `maynard-Z170N-Gaming-5` runs a minimal Linux distribution tailored for inference tasks. The primary components include:

- **Operating System**: Ubuntu Server 22.04 LTS
- **Docker**: Containerization platform for running inference services
- **LLaMA Server**: The inference server hosting the `qwen2.5-coder-7b` model

### Services

The following services are configured on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| LLaMA Server | 8080 | llama-server.service | enabled |

### Environment Variables

The following environment variables are set to configure the LLaMA Server:

```bash
export MODEL_PATH=/models/qwen2.5-coder-7b
export PORT=8080
```

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **8080**: LLaMA Server for hosting the `qwen2.5-coder-7b` model

### systemd Services

The LLaMA Server is managed by a systemd service:

```ini
[Unit]
Description=LLaMA Server
After=network.target

[Service]
User=llama
Group=llama
ExecStart=/usr/local/bin/llama-server --model-path /models/qwen2.5-coder-7b --port 8080
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### Playbooks

The deployment of the `maynard-Z170N-Gaming-5` is automated using Ansible playbooks. The main playbook is located at `~/homelab-iac/playbooks/maynard-Z170N-Gaming-5.yml`:

```yaml
---
- name: Deploy maynard-Z170N-Gaming-5
  hosts: maynard-Z170N-Gaming-5
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - docker.io
          - python3-pip
        state: present

    - name: Pull LLaMA Server image
      docker_image:
        name: llama-server
        state: present

    - name: Start LLaMA Server container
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
  - **Qwen2.5-coder-7b**: A 7B-parameter language model optimized for code generation and completion.
  - **LLaMA Server**: A server application for hosting and serving language models.
  - **Docker**: A platform for containerizing applications.
  - **systemd**: A system and service manager for Linux operating systems.
  - **Ansible**: An automation tool for configuration management, application deployment, and task automation.

- **Key Concepts**
  - **Bare-metal inference**: Running inference tasks directly on hardware without a virtual machine layer.
  - **Low-latency**: The ability to respond quickly to requests, crucial for real-time applications.
  - **Code-focused**: Designed to handle tasks related to coding, such as code generation and completion.
  - **Mini-ITX**: A form factor for small, space-efficient computers.
  - **Skylake-era**: Refers to processors based on the Skylake architecture, released in 2015.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:13 PM EST.*
