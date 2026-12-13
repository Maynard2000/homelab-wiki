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

The node runs a minimal Linux distribution tailored for inference tasks. The key components include:

- **Operating System**: Ubuntu Server 20.04 LTS
- **Docker**: Containerization platform for running inference services
- **LLaMA Server**: The inference service for the `qwen2.5-coder-7b` model

### Docker Configuration

Docker is configured to run the LLaMA Server container. The Docker Compose file (`docker-compose.yml`) is as follows:

```yaml
version: '3.8'
services:
  llama-server:
    image: raphael/llama-server:qwen2.5-coder-7b
    ports:
      - "8080:8080"
    environment:
      - MODEL_PATH=/models/qwen2.5-coder-7b
    volumes:
      - ./models:/models
```

### LLaMA Server Configuration

The LLaMA Server is configured to serve the `qwen2.5-coder-7b` model. The configuration file (`llama-server-config.yaml`) is as follows:

```yaml
server:
  port: 8080
model:
  path: /models/qwen2.5-coder-7b
```

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8080**: LLaMA Server for the `qwen2.5-coder-7b` model

### Systemd Services

The LLaMA Server is managed by a Systemd service (`llama-server.service`). The service file (`/etc/systemd/system/llama-server.service`) is as follows:

```ini
[Unit]
Description=LLaMA Server
After=docker.service
Requires=docker.service

[Service]
Restart=always
ExecStart=/usr/bin/docker-compose -f /path/to/docker-compose.yml up -d
ExecStop=/usr/bin/docker-compose -f /path/to/docker-compose.yml down

[Install]
WantedBy=multi-user.target
```

### Playbooks

The deployment and configuration of the node are automated using Ansible playbooks. The main playbook (`deploy.yml`) is as follows:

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

    - name: Start and enable Docker
      service:
        name: docker
        state: started
        enabled: yes

    - name: Copy Docker Compose file
      copy:
        src: docker-compose.yml
        dest: /path/to/docker-compose.yml

    - name: Copy LLaMA Server configuration file
      copy:
        src: llama-server-config.yaml
        dest: /path/to/llama-server-config.yaml

    - name: Start and enable LLaMA Server service
      systemd:
        name: llama-server
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **TLAs**: Three-Letter Acronyms
- **Mini-ITX**: Mini-Industrial Technology eXtended — A form factor for small computers
- **Skylake**: A microarchitecture for Intel x86-64 processors
- **GDDR5X**: Graphics Double Data Rate fifth generation, extended — A type of high-speed memory used in graphics processing units
- **Docker**: An open-source platform for developing, shipping, and running applications
- **LLaMA Server**: A server for running large language models
- **Systemd**: A system and service manager for Linux operating systems
- **Ansible**: An open-source automation tool for configuration management, application deployment, and task automation

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:54 PM EST.*
