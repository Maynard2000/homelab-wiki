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
| OtterWiki | 8080 | `otterwiki.service` |
| Raphael Router | 8085 | `raphael-router.service` |
| Raphael TTS | 8880 | `raphael-tts.service` |

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

| Service | Port | Description |
|---|---|---|
| NFS Server | 2049 | Network File System (NFS) server for file sharing. |
| Qdrant | 6333 | Vector database for storing and querying embeddings. |
| Raphael STT | 8001 | Speech-to-Text (STT) service for voice recognition. |
| Raphael RAG | 8002 | Retrieval-Augmented Generation (RAG) service for context-aware text generation. |
| Raphael Mapper | 8003 | Mapper service for managing and routing requests. |
| OtterWiki | 8080 | Wiki service for documentation and knowledge management. |
| Raphael Router | 8085 | Router service for handling incoming requests and routing them to appropriate services. |
| Raphael TTS | 8880 | Text-to-Speech (TTS) service for generating speech from text. |

### Systemd

orin-nano uses systemd to manage its services. Each service is defined in a separate unit file located in `/etc/systemd/system/`. For example, the `raphael-stt.service` unit file might look like this:

```ini
[Unit]
Description=Raphael STT Service
After=network.target

[Service]
User=maynard
Group=maynard
ExecStart=/opt/raphael-stt/venv/bin/python3 /opt/raphael-stt/main.py
Restart=always

[Install]
WantedBy=multi-user.target
```

To start, stop, or enable a service, you can use the following commands:

```sh
sudo systemctl start raphael-stt.service
sudo systemctl stop raphael-stt.service
sudo systemctl enable raphael-stt.service
```

### Playbooks

orin-nano uses Ansible playbooks to automate the deployment and configuration of its services. The `migrate-tier0-to-orin-nano.yml` playbook is used to deploy the Tier-0 Sensory, Voice, and RAG sidecars on orin-nano. Here is a snippet from the playbook:

```yaml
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

To run the playbook, use the following command:

```sh
ansible-playbook migrate-tier0-to-orin-nano.yml
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NFS (Network File System)**: A protocol for sharing files between computers on a network.
- **Qdrant**: An open-source vector database that allows efficient storage and querying of embeddings.
- **STT (Speech-to-Text)**: The process of converting spoken language into text.
- **RAG (Retrieval-Augmented Generation)**: A technique that combines the strengths of retrieval-based and generative models to produce more accurate and contextually relevant text.
- **TTS (Text-to-Speech)**: The process of converting text into spoken language.
- **Ansible**: An automation tool for configuration management, application deployment, and task automation.
- **systemd**: A system and service manager for Linux operating systems.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:01 PM EST.*
