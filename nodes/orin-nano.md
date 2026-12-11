# Node Deep-Dive: orin-nano

## Hardware Profile

The Orin Nano is an NVIDIA Jetson Orin NX Engineering Reference Developer Kit — a compact edge-AI board serving as the homelab's **sensory hub** and **memory/RAG host**.

| Spec | Value |
|------|-------|
| **SoC** | NVIDIA Jetson Orin NX |
| **Architecture** | aarch64 |
| **CPU** | 8× Cortex-A78AE @ 1984 MHz |
| **GPU** | Orin (nvgpu), driver 540.4.0 |
| **Storage** | 465.8 GB FLEXXON PCIe M.2 NVMe |
| **Ethernet** | Realtek RTL8111/8168 @ 1000 Mb/s (`enP8p1s0`) |
| **Wi-Fi** | Realtek RTL8822CE 802.11ac (present, currently down) |
| **IP** | 192.168.1.116 |
| **BIOS** | 36.4.4 (L4T-based, dated 2025-06-16) |

## Roles

| Role | Status | Meaning |
|------|--------|---------|
| **sensory-hub** | defined & detected | Ingests audio; handles STT and TTS for the Raphael voice pipeline |
| **memory-rag-host** | defined & detected | Hosts Qdrant vector DB and RAG API for retrieval-augmented generation |
| **tier-0-fast-triage-router** | future (planned) | Lightweight first-pass LLM router for quick intent classification |

## Installed Services

Eight services are defined, enabled, and confirmed running:

| Service | Port | Systemd Unit |
|---------|------|-------------|
| **nfs-server** | 2049 | `nfs-kernel-server.service` |
| **qdrant** | 6333 | `qdrant.service` |
| **raphael-stt** | 8001 | `raphael-stt.service` |
| **raphael-rag** | 8002 | `raphael-rag.service` |
| **raphael-mapper** | 8003 | `raphael-mapper.service` |
| **otterwiki** | 8080 | `otterwiki.service` |
| **raphael-router** | 8085 | `raphael-router.service` |
| **raphael-tts** | 8880 | `raphael-tts.service` |

### Service Details

- **nfs-server** — Exports NVMe storage over NFS so other nodes can mount Raphael's data directories.
- **qdrant** — Vector similarity database that stores and retrieves high-dimensional data efficiently, used for RAG.
- **raphael-stt** — Speech-to-Text service that converts spoken language into text.
- **raphael-rag** — Retrieval-Augmented Generation service that combines retrieval and generation to provide contextually relevant responses.
- **raphael-mapper** — Maps and organizes data for efficient retrieval and processing.
- **otterwiki** — A collaborative knowledge base that allows users to create, edit, and share documents.
- **raphael-router** — Routes requests to the appropriate service based on the request type.
- **raphael-tts** — Text-to-Speech service that converts text into spoken language.

## Deployment and Wiring

### Ports

- **nfs-server**: Exposes port 2049 for NFS file sharing.
- **qdrant**: Exposes port 6333 for vector similarity database operations.
- **raphael-stt**: Exposes port 8001 for speech-to-text requests.
- **raphael-rag**: Exposes port 8002 for retrieval-augmented generation requests.
- **raphael-mapper**: Exposes port 8003 for data mapping and organization.
- **otterwiki**: Exposes port 8080 for web-based document management.
- **raphael-router**: Exposes port 8085 for routing requests to other services.
- **raphael-tts**: Exposes port 8880 for text-to-speech requests.

### Systemd Units

Each service is managed by a corresponding systemd unit file, which ensures the service starts automatically at boot and restarts if it fails.

### Playbooks

Ansible playbooks are used to automate the deployment and configuration of services. For example, the `migrate-tier0-to-orin-nano.yml` playbook installs necessary dependencies, creates directory structures, and sets up Python virtual environments for the services.

### Data Flows

1. **Audio Input**: Audio data is captured by the Orin Nano's microphone.
2. **STT Conversion**: The audio data is sent to the `raphael-stt` service, which converts it to text.
3. **RAG Processing**: The text is then sent to the `raphael-rag` service, which retrieves relevant information from the Qdrant database and generates a response.
4. **Mapper Integration**: The response is processed by the `raphael-mapper` service to organize and format the data.
5. **Router Handling**: The formatted response is routed to the appropriate service based on the request type.
6. **TTS Conversion**: If needed, the response is sent to the `raphael-tts` service, which converts it back to audio.
7. **Output**: The final audio or text output is provided to the user.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NFS (Network File System)**: A distributed file system protocol that allows users to access files over a network.
- **Qdrant**: A vector similarity database used for efficient data retrieval and storage.
- **STT (Speech-to-Text)**: A technology that converts spoken language into text.
- **RAG (Retrieval-Augmented Generation)**: A technique that combines retrieval and generation to provide contextually relevant responses.
- **TTS (Text-to-Speech)**: A technology that converts text into spoken language.
- **NVIDIA Jetson Orin NX**: A high-performance edge-AI processor designed for AI and machine learning applications.
- **NFS (Network File System)**: A distributed file system protocol that allows users to access files over a network.

These components work together to create a robust homelab environment capable of handling audio input, text processing, and data retrieval, all managed through a centralized system.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:38 AM EST.*
