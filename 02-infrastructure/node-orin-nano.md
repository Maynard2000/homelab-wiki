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

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

| Service | Port | Description |
|---|---|---|
| NFS Server | 2049 | Network File System for shared storage |
| Qdrant | 6333 | Vector database for RAG |
| Raphael STT | 8001 | Speech-to-Text service |
| Raphael RAG | 8002 | Retrieval-Augmented Generation service |
| Raphael Mapper | 8003 | Mapping service for data integration |
| Raphael Router | 8085 | Fast triage router for incoming requests |
| Raphael TTS | 8880 | Text-to-Speech service |
| OtterWiki | 8080 | Knowledge management platform |

### Systemd

All services are managed via systemd units:

```bash
systemctl status nfs-kernel-server.service
systemctl status qdrant.service
systemctl status raphael-stt.service
systemctl status raphael-rag.service
systemctl status raphael-mapper.service
systemctl status raphael-router.service
systemctl status raphael-tts.service
systemctl status otterwiki.service
```

### Playbooks

The deployment is automated using Ansible playbooks:

- `migrate-tier0-to-orin-nano.yml`: Deploys Tier-0 services (STT, TTS, RAG) on orin-nano.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NFS**: Network File System, a distributed file system protocol.
- **Qdrant**: A vector database used for efficient similarity search and clustering of dense vectors.
- **STT**: Speech-to-Text, the process of converting spoken language into text.
- **RAG**: Retrieval-Augmented Generation, a technique that combines retrieval and generation to improve the quality of generated text.
- **TTS**: Text-to-Speech, the process of converting text into spoken language.
- **OTTERWIKI**: A knowledge management platform that allows users to create, organize, and share information.
- **Qwen2.5-3B**: A large language model used for various natural language processing tasks.
- **Whisper-small**: A smaller version of the Whisper model used for speech recognition.
- **Kokoro-82M**: A text-to-speech model used for generating spoken language from text.
- **NVIDIA Jetson Orin Nano**: A small, powerful edge computing platform based on the NVIDIA Jetson Orin SoC.
- **ARM aarch64**: A 64-bit ARM architecture used in many modern devices.
- **systemd**: A system and service manager for Linux operating systems.
- **Docker**: A platform for developing, shipping, and running applications in containers.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:55 AM EST.*
