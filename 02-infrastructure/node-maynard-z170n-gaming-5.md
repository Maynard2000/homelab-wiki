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

The node runs a minimal Ubuntu Server 22.04 LTS installation, optimized for performance and resource efficiency.

### Software Stack

- **Docker**: Used to containerize and manage the inference services.
- **LLaMA-Server**: The primary inference service, serving the `qwen2.5-coder-7b` model.
- **Systemd**: Manages the services and ensures they start automatically on boot.

### Services

| Service | Port | Unit | State |
|---|---|---|---|
| LLaMA-Server | 8080 | llama-server.service | enabled, running |

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8080**: LLaMA-Server, serving the `qwen2.5-coder-7b` model.

### Systemd

The `llama-server.service` is configured to start automatically on boot and is currently running.

### Playbooks

The deployment and configuration of `maynard-Z170N-Gaming-5` are managed using Ansible playbooks. The primary playbook is located at `~/homelab-iac/playbooks/maynard-Z170N-Gaming-5.yml`.

```yaml
---
- name: Deploy and configure maynard-Z170N-Gaming-5
  hosts: maynard-Z170N-Gaming-5
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - docker.io
          - python3-pip
        state: present

    - name: Pull LLaMA-Server Docker image
      docker_image:
        name: qwen2.5-coder-7b
        pull: yes

    - name: Start LLaMA-Server Docker container
      docker_container:
        name: llama-server
        image: qwen2.5-coder-7b
        ports:
          - "8080:8080"
        state: started
        restart_policy: always
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model
- **Qwen**: A family of language models developed by Alibaba Cloud
- **Docker**: An open-source platform for developing, shipping, and running applications
- **Systemd**: A system and service manager for Linux operating systems
- **Ansible**: An open-source automation tool for configuration management, application deployment, and task automation

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:15 AM EST.*
