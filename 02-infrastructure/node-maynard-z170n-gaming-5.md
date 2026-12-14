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
- **GPU**: Graphics Processing Unit - A specialized processor for rendering graphics and performing complex calculations.
- **Docker**: A platform that uses OS-level virtualization to package and run applications inside software containers.
- **SSH**: Secure Shell - A network protocol that provides secure encrypted communication between two networked computers.
- **HTTP/HTTPS**: Hypertext Transfer Protocol/Secure - Protocols used for transmitting data over the internet.
- **systemd**: A system and service manager for Linux operating systems.
- **YAML**: YAML Ain't Markup Language - A human-readable data serialization standard for all programming languages.

## RAG Knowledge Hits

- **profile_infra.yaml**: This file defines the infrastructure and services for the homelab, including the compute nodes, storage, and network settings.
- **maynard-Z170N-Gaming-5.yaml**: This file contains specific configuration details for the `maynard-Z170N-Gaming-5` compute node, such as its hardware specifications, roles, and services.
- **llama-server.service**: This systemd service manages the `llama-server`, which is the custom inference server used for code generation and completion tasks.
- **deploy.yml**: This Ansible playbook automates the deployment and configuration of the compute node, including installing software, setting up services, and configuring network settings.
- **update_model.yml**: This Ansible playbook updates the inference model used by the `llama-server` to ensure it is running the latest version.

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
      os: Ubuntu 22.04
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
    os: Ubuntu 22.04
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
ExecStart=/usr/bin/docker run -d --name llama-server -p 8080:8080 -v /home/ubuntu/models:/models llama-server:latest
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
    - name: Update package list
      apt:
        update_cache: yes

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
        name

---
*Curated by Raphael from Git + RAG on 2026-12-13 09:35 PM EST.*
