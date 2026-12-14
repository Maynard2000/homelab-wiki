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
- **GPU**: Graphics Processing Unit - A specialized processor for graphics and heavy computations.
- **Docker**: A platform that uses OS-level virtualization to package and run applications in software containers.
- **SSH**: Secure Shell - A network protocol for secure remote login and command-line access to computer systems.
- **HTTP/HTTPS**: Hypertext Transfer Protocol/Secure - Protocols for transferring data over the internet.
- **systemd**: A system and service manager for Linux operating systems.
- **YAML**: YAML Ain't Markup Language - A human-readable data serialization standard for all programming languages.
- **TLA**: Three-Letter Acronym - A common abbreviation for a term or concept.
- **LLM**: Large Language Model - A type of deep learning model that has been trained on a large corpus of text to understand and generate human-like text.
- **Qwen2.5-Coder-7B**: A specific version of a language model designed for code generation and completion tasks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:02 PM EST.*
