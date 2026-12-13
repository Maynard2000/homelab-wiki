# Compute Node: maynard-Z170N-Gaming-5

## Purpose & Architecture

`maynard-Z170N-Gaming-5` (`192.168.1.103`) is the homelab's **Tier-1 Fast Tactician** — a bare-metal inference node built for low-latency, code-focused LLM serving. It runs a compact Mini-ITX build centered on a Skylake-era desktop CPU paired with a dedicated GPU for accelerated inference.

The node's primary mission is to serve as a fast, responsive inference endpoint for coding tasks. It currently hosts the `qwen2.5-coder-7b` model, optimized for code generation and completion workloads. Its role classification — `tier-1-fast-tactician` — distinguishes it from the deeper, slower reasoning performed by Tier-2 nodes like `agx-orin`, which handles larger models (Qwen4-35B) for strategic analysis.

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
| ChannelB-DIMM2 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM3 | Empty | — | — |

## Configuration & Components

### Operating System

The node runs a minimal Ubuntu Server 22.04 LTS installation, optimized for performance and resource efficiency.

### Software Stack

- **Docker**: Containerized environment for running the inference service.
- **LLaMA Server**: The inference service itself, serving the `qwen2.5-coder-7b` model.
- **Systemd**: Service manager to ensure the inference service runs continuously.

### Services

| Service | Port | Unit | State |
|---|---|---|---|
| LLaMA Server | 8080 | llama-server.service | enabled, running |

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **8080**: LLaMA Server for model inference.

### systemd

The LLaMA Server is managed by a systemd service unit file located at `/etc/systemd/system/llama-server.service`.

```ini
[Unit]
Description=LLaMA Server
After=docker.service
Requires=docker.service

[Service]
Restart=always
ExecStart=/usr/bin/docker run --rm -p 8080:8080 -v /home/ubuntu/models:/models qwen2.5-coder-7b

[Install]
WantedBy=multi-user.target
```

### Playbooks

The deployment and configuration of `maynard-Z170N-Gaming-5` are managed using Ansible playbooks. The main playbook is located at `~/homelab-iac/playbooks/maynard-Z170N-Gaming-5.yml`.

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

    - name: Pull LLaMA Server Docker image
      docker_image:
        name: qwen2.5-coder-7b
        state: present

    - name: Start LLaMA Server
      docker_container:
        name: llama-server
        image: qwen2.5-coder-7b
        ports:
          - "8080:8080"
        volumes:
          - "/home/ubuntu/models:/models"
        state: started
        restart_policy: always
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model
- **Qwen2.5-coder-7b**: A 7-billion-parameter language model optimized for code generation and completion.
- **Docker**: A platform for developing, shipping, and running applications in containers.
- **systemd**: A system and service manager for Linux operating systems.
- **Ansible**: An open-source automation tool for IT infrastructure.

These terms and concepts are essential for understanding the architecture, configuration, and deployment of `maynard-Z170N-Gaming-5`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:36 AM EST.*
