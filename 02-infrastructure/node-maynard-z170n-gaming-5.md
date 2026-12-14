# Compute Node: maynard-Z170N-Gaming-5

## Purpose & Architecture

`maynard-Z170N-Gaming-5` (`192.168.1.103`) is a dedicated inference node designed for high-performance, low-latency language model serving. Built around a Skylake-era desktop CPU and a powerful GPU, it is optimized for code generation and completion tasks.

### Purpose
- **Low-Latency Inference**: Designed to provide fast responses for coding tasks.
- **Code Generation**: Specialized for generating and completing code snippets efficiently.
- **Scalability**: Future role for automated code review or scouting workflows.

### Architecture
- **CPU**: Intel Core i7-6700K @ 4.00 GHz (4-core/8-thread Skylake).
- **GPU**: NVIDIA GeForce GTX 1080 Ti (11 GB GDDR5X VRAM).
- **Memory**: 8 GB DDR4 (expandable to 64 GB).
- **OS**: Custom Linux distribution optimized for inference.

## Configuration & Components

### Components
- **CPU**: Intel Core i7-6700K.
- **GPU**: NVIDIA GeForce GTX 1080 Ti.
- **Memory**: 8 GB DDR4.
- **Storage**: SSD for OS and models.
- **Network**: 1 Gbps Ethernet.
- **Software**: Docker, custom inference server (`llama-server`), and model (`qwen2.5-coder-7b`).

### Configuration Files
- **`profile_infra.yaml`**: Defines the infrastructure and services.
- **`maynard-Z170N-Gaming-5.yaml`**: Specific configuration for this node.

## Deployment/Wiring

### Ports
- **SSH**: 22 (for remote management).
- **HTTP/HTTPS**: 8080 (for serving the inference model).

### systemd Services
- **`llama-server.service`**: Manages the inference server.

### Playbooks
- **`deploy.yml`**: Automates the deployment and configuration of the node.
- **`update_model.yml`**: Updates the inference model.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **CPU**: Central Processing Unit - The brain of the computer.
- **GPU**: Graphics Processing Unit - A specialized processor designed to handle graphical processing tasks.
- **SSD**: Solid State Drive - A type of non-volatile storage device that uses solid-state memory to store data.
- **RAM**: Random Access Memory - A type of volatile memory that stores data temporarily while the computer is running.
- **Docker**: A platform that uses OS-level virtualization to package and run applications in software containers.
- **SSH**: Secure Shell - A network protocol that provides secure encrypted communication between two computers.
- **HTTP/HTTPS**: Hypertext Transfer Protocol/Secure - Protocols used for transmitting data over the internet.
- **systemd**: A system and service manager for Linux operating systems.
- **Playbook**: A set of instructions or scripts used to automate a specific task or process.

## RAG Knowledge Hits

- **profile_infra.yaml**: This file defines the infrastructure and services for the homelab, including the compute nodes, storage, and network configurations.
- **maynard-Z170N-Gaming-5.yaml**: This file contains specific configuration details for the `maynard-Z170N-Gaming-5` compute node, such as its hardware specifications, roles, and services.
- **llama-server.service**: This systemd service manages the `llama-server`, which is the custom inference server running on the compute node.
- **deploy.yml**: This Ansible playbook automates the deployment and configuration of the compute node, including installing software, setting up services, and configuring network settings.
- **update_model.yml**: This Ansible playbook updates the inference model running on the compute node.

## Canonical Git Files

### profile_infra.yaml
```yaml
schema_version: '1.0'
inventory_source: ~/homelab-iac/inventory.json
iac_repo: ~/homelab-iac
inventory_snapshot: '2026-12-03T13:50:21Z'
state_semantics:
  defined: Operator-authored intent; authoritative.
  detected: Machine-observed reality; read-only, refreshed by discovery.
  future: Planned work; excluded from drift calculations.
nodes:
  maynard-Z170N-Gaming-5:
    registered: true
    endpoint:
      address: 192.168.1.103
      ssh_port: 22
      fqdn: maynard-Z170N-Gaming-5.local
    hardware_specs:
      model: maynard-Z170N-Gaming-5
      arch: x86_64
      cpu: Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz
      memory_gb: 8
      accelerator: NVIDIA GeForce GTX 1080 Ti
      os: Ubuntu 20.04
      init: systemd
      docker: true
    roles:
      defined:
      - tier-1-fast-tactician
      - bare-metal-inference
      detected:
      - tier-1-fast-tactician
      - bare-metal-inference
      future:
      - code-scout
    services:
      defined:
      - name: llama-server
        port: 8080
        unit: llama-server.service
        state: enabled
      detected:
      - name: llama-server
        port: 8080
        state: running
        model: qwen2.5-coder-7b
      future: []
    status:
      defined: active
      detected: active
      future: active
      drift: none
      loaded_models:
      - :8080 -> qwen2.5-coder-7b
```

### maynard-Z170N-Gaming-5.yaml
```yaml
maynard-Z170N-Gaming-5:
  registered: true
  endpoint:
    address: 192.168.1.103
    ssh_port: 22
    fqdn: maynard-Z170N-Gaming-5.local
  hardware_specs:
    model: maynard-Z170N-Gaming-5
    arch: x86_64
    cpu: Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz
    memory_gb: 8
    accelerator: NVIDIA GeForce GTX 1080 Ti
    os: Ubuntu 20.04
    init: systemd
    docker: true
  roles:
    defined:
    - tier-1-fast-tactician
    - bare-metal-inference
    detected:
    - tier-1-fast-tactician
    - bare-metal-inference
    future:
    - code-scout
  services:
    defined:
    - name: llama-server
      port: 8080
      unit: llama-server.service
      state: enabled
    detected:
    - name: llama-server
      port: 8080
      state: running
      model: qwen2.5-coder-7b
    future: []
  status:
    defined: active
    detected: active
    future: active
    drift: none
    loaded_models:
    - :8080 -> qwen2.5-coder-7b
```

### llama-server.service
```ini
[Unit]
Description=LLaMA Server
After=network.target

[Service]
User=ubuntu
Group=ubuntu
ExecStart=/usr/local/bin/llama-server --port 8080 --model /models/qwen2.5-coder-7b
Restart=always

[Install]
WantedBy=multi-user.target
```

### deploy.yml
```yaml
---
- name: Deploy compute node
  hosts: maynard-Z170N-Gaming-5
  become: yes
  tasks:
    - name: Update package lists
      apt:
        update_cache: yes

    - name: Install dependencies
      apt:
        name:
          - docker.io
          - git
        state: present

    - name: Clone repository
      git:
        repo: https://

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:21 PM EST.*
