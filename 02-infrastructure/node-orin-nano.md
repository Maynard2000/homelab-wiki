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
| NFS Server | 2049 | Network File System (NFS) service for file sharing. |
| Qdrant (vector DB) | 6333 | Vector database for efficient similarity search. |
| Raphael STT | 8001 | Speech-to-Text (STT) service for voice input. |
| Raphael RAG | 8002 | Retrieval-Augmented Generation (RAG) service for context-aware responses. |
| Raphael Mapper | 8003 | Mapper service for data mapping and transformation. |
| OtterWiki | 8080 | Wiki service for documentation and knowledge management. |
| Raphael Router | 8085 | Router service for request triage and routing. |
| Raphael TTS | 8880 | Text-to-Speech (TTS) service for voice output. |

### Systemd

orin-nano uses systemd to manage services. Each service is defined in a separate unit file located in `/etc/systemd/system/`. For example, the `raphael-stt.service` unit file might look like this:

```ini
[Unit]
Description=Raphael STT Service
After=network.target

[Service]
User=maynard
Group=maynard
ExecStart=/usr/bin/python3 /opt/raphael-stt/app.py
Restart=always

[Install]
WantedBy=multi-user.target
```

To start, stop, or enable a service, use the following commands:

```sh
sudo systemctl start raphael-stt.service
sudo systemctl stop raphael-stt.service
sudo systemctl enable raphael-stt.service
```

### Playbooks

Ansible playbooks are used to automate the deployment and configuration of services on orin-nano. The `migrate-tier0-to-orin-nano.yml` playbook is an example of a playbook that deploys Tier-0 services (STT, TTS, and RAG) on orin-nano. Here is a snippet of the playbook:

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

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NFS (Network File System)**: A protocol for sharing files between computers on a network.
- **Qdrant**: An open-source vector database designed for efficient similarity search.
- **STT (Speech-to-Text)**: The process of converting spoken language into text.
- **RAG (Retrieval-Augmented Generation)**: A technique that combines retrieval-based and generation-based models to produce more accurate and context-aware responses.
- **TTS (Text-to-Speech)**: The process of converting text into spoken language.
- **Systemd**: A system and service manager for Linux operating systems.
- **Ansible**: An automation tool for configuration management, application deployment, and task automation.

These components and concepts are essential for understanding the architecture and operation of the orin-nano compute node in the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:33 AM EST.*
