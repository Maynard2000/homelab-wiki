# Compute Node: orin-nano

## Purpose & Architecture

The **orin-nano** is an NVIDIA Jetson Orin Nano edge device serving as the homelab's **sensory hub** and **memory-RAG host**. It sits at the front of the Raphael pipeline — the first node to receive voice input, the first to triage incoming requests, and the local vector-database anchor for retrieval-augmented generation (RAG).

Architecturally, orin-nano fulfills three defined roles:

| Role | Status |
|---|---|
| `sensory-hub` | Active (defined & detected) |
| `memory-rag-host` | Active (defined & detected) |
| `tier-0-fast-triage-router` | Future (planned) |

The node runs on an ARM aarch64 architecture with an onboard NVIDIA GPU accelerator, managed via systemd init with Docker available. It is registered in the homelab inventory and reachable over SSH at its configured IP and FQDN.

The design philosophy is **low-latency edge inference**: orin-nano handles small, fast models (Qwen2.5-3B for routing, Whisper-small for STT, Kokoro-82M for TTS) so that heavier tier-1 and tier-2 nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) are reserved for deep strategic reasoning and large-model workloads.

## Configuration & Components

### Hardware Profile

| Spec | Value |
|---|---|
| Model | NVIDIA Jetson Orin Nano |
| Architecture | aarch64 |
| Accelerator | NVIDIA GPU (onboard) |
| OS / Init | Linux / systemd |
| Docker | Available |

### Service Inventory

All services are defined, enabled, and confirmed running with **zero drift**:

| Service | Port | Unit |
|---|---|---|
| NFS Server | 2049 | `nfs-kernel-server.service` |
| Qdrant (vector DB) | 6333 | `qdrant.service` |
| Raphael STT | 8001 | `raphael-stt.service` |
| Raphael RAG | 8002 | `raphael-rag.service` |
| Raphael Mapper | 8003 | `raphael-mapper.service` |
| Raphael Router | 8085 | `raphael-router.service` |
| Raphael TTS | 8880 | `raphael-tts.service` |
| OtterWiki | 8080 | `otterwiki.service` |

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

| Service | Port |
|---|---|
| NFS Server | 2049 |
| Qdrant (vector DB) | 6333 |
| Raphael STT | 8001 |
| Raphael RAG | 8002 |
| Raphael Mapper | 8003 |
| Raphael Router | 8085 |
| Raphael TTS | 8880 |
| OtterWiki | 8080 |

### systemd

All services are managed via systemd units. For example, the `raphael-stt.service` might look like this:

```ini
[Unit]
Description=Raphael Speech-to-Text Service
After=network.target

[Service]
User=maynard
Group=maynard
ExecStart=/opt/raphael-stt/venv/bin/python3 /opt/raphael-stt/main.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

Ansible playbooks are used for deployment and configuration. For example, `migrate-tier0-to-orin-nano.yml` sets up the necessary environment and services on the orin-nano:

```yaml
---
- name: Deploy Tier-0 Sensory, Voice, and RAG Sidecars on Orin Nano
  hosts: orin-nano
  become: true
  vars:
    multimodal_root: /opt/raphael-multimodal
    kokoro_dir: /opt/raphael-multimodal/tts/kokoro
    rag_root: /opt/raphael-rag
    stt_port: 8001
    tts_port: 8880
    qdrant_port: 6333
    rag_api_port: 8002

  tasks:
    - name: Install system audio and Python dependencies
      ansible.builtin.apt:
        name:
          - python3-venv
          - python3-pip
          - ffmpeg
          - libsndfile1
          - curl
        state: present
        update_cache: true

    - name: Create Tier-0 directory structure on Orin Nano NVMe
      ansible.builtin.file:
        path: "{{ item }}"
        state: directory
        owner: maynard
        group: maynard
        mode: "0755"
      loop:
        - "{{ multimodal_root }}"
        - "{{ multimodal_root }}/stt"
        - "{{ multimodal_root }}/tts"
        - "{{ kokoro_dir }}"
        - "{{ rag_root }}"
        - "{{ rag_root }}/qdrant_storage"
        - "{{ rag_root }}/cache"

    - name: Create isolated Python venv for STT and TTS sidecars
      ansible.builtin.command:
        cmd: python3 -m venv {{ multimodal_root }}/venv
        creates: "{{ multimodal_root }}/venv/bin/pip"

    - name: Install faster-whisper, kokoro-onnx, and FastAPI server packages
      ansible.builtin.pip:
        name:
          - fastapi
          - uvicorn[standard]
          - python-multipart
          - faster-whisper
          - kokoro-onnx
          - onnxruntime
          - soundfile
          - numpy
        virtualenv: "{{ multimodal_root }}/venv"
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NFS (Network File System)**: A distributed file system protocol that allows users to access files over a network.
- **Qdrant**: An open-source vector database that provides efficient similarity search and clustering capabilities.
- **STT (Speech-to-Text)**: The process of converting spoken language into written text.
- **RAG (Retrieval-Augmented Generation)**: A technique that combines the strengths of retrieval-based and generative models to improve the quality of generated text.
- **TTS (Text-to-Speech)**: The process of converting written text into spoken language.
- **Docker**: A platform that uses OS-level virtualization to package and run applications inside lightweight, portable containers.
- **systemd**: A system and service manager for Linux operating systems.
- **Ansible**: An open-source automation tool that automates application deployment, configuration management, and application orchestration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:42 PM EST.*
