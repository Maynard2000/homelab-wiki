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
- **GPU**: Graphics Processing Unit - A specialized processor that can perform many calculations in parallel.
- **RAM**: Random Access Memory - Temporary storage for data that the CPU can quickly access.
- **SSD**: Solid State Drive - A type of non-volatile storage that uses solid-state memory to store data.
- **Ethernet**: A network technology that uses cables to connect devices.
- **Docker**: A platform that uses OS-level virtualization to package and run applications.
- **systemd**: A system and service manager for Linux operating systems.
- **SSH**: Secure Shell - A network protocol that provides secure encrypted communication between two computers.
- **HTTP/HTTPS**: Hypertext Transfer Protocol/Secure - A protocol used for transmitting data over the internet.
- **YAML**: YAML Ain't Markup Language - A human-readable data serialization standard for all programming languages.
- **TLA**: Three-Letter Acronym - A shortened form of a longer term or phrase.

## RAG Knowledge Hits

- **CPU**: Central Processing Unit - The brain of the computer.
- **GPU**: Graphics Processing Unit - A specialized processor that can perform many calculations in parallel.
- **RAM**: Random Access Memory - Temporary storage for data that the CPU can quickly access.
- **SSD**: Solid State Drive - A type of non-volatile storage that uses solid-state memory to store data.
- **Ethernet**: A network technology that uses cables to connect devices.
- **Docker**: A platform that uses OS-level virtualization to package and run applications.
- **systemd**: A system and service manager for Linux operating systems.
- **SSH**: Secure Shell - A network protocol that provides secure encrypted communication between two computers.
- **HTTP/HTTPS**: Hypertext Transfer Protocol/Secure - A protocol used for transmitting data over the internet.
- **YAML**: YAML Ain't Markup Language - A human-readable data serialization standard for all programming languages.
- **TLA**: Three-Letter Acronym - A shortened form of a longer term or phrase.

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
      address: ${INVENTORY.maynard-Z170N-Gaming-5.ip}
      ssh_port: ${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}
      fqdn: ${INVENTORY.maynard-Z170N-Gaming-5.fqdn}
    hardware_specs:
      model: maynard-Z170N-Gaming-5
      arch: x86_64
      cpu: Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz
      memory_gb: ${INVENTORY.maynard-Z170N-Gaming-5.ram_gb}
      accelerator: NVIDIA GeForce GTX 1080 Ti
      os: ${INVENTORY.maynard-Z170N-Gaming-5.os}
      init: ${INVENTORY.maynard-Z170N-Gaming-5.init}
      docker: ${INVENTORY.maynard-Z170N-Gaming-5.docker}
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
        port: ${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}
        unit: ${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}
        state: enabled
      detected:
      - name: llama-server
        port: '8080'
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

## Node YAML (maynard-Z170N-Gaming-5)
```yaml
maynard-Z170N-Gaming-5:
  registered: true
  endpoint:
    address: ${INVENTORY.maynard-Z170N-Gaming-5.ip}
    ssh_port: ${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}
    fqdn: ${INVENTORY.maynard-Z170N-Gaming-5.fqdn}
  hardware_specs:
    model: maynard-Z170N-Gaming-5
    arch: x86_64
    cpu: Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz
    memory_gb: ${INVENTORY.maynard-Z170N-Gaming-5.ram_gb}
    accelerator: NVIDIA GeForce GTX 1080 Ti
    os: ${INVENTORY.maynard-Z170N-Gaming-5.os}
    init: ${INVENTORY.maynard-Z170N-Gaming-5.init}
    docker: ${INVENTORY.maynard-Z170N-Gaming-5.docker}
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
      port: ${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}
      unit

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:55 PM EST.*
