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
| Otterwiki | 8080 | `otterwiki.service` |
| Raphael Router | 8085 | `raphael-router.service` |
| Raphael TTS | 8880 | `raphael-tts.service` |

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

| Service | Port | Description |
|---|---|---|
| NFS Server | 2049 | Network File System Server |
| Qdrant | 6333 | Vector Database |
| Raphael STT | 8001 | Speech-to-Text Service |
| Raphael RAG | 8002 | Retrieval-Augmented Generation Service |
| Raphael Mapper | 8003 | Data Mapping Service |
| Otterwiki | 8080 | Wiki Service |
| Raphael Router | 8085 | Request Router Service |
| Raphael TTS | 8880 | Text-to-Speech Service |

### Systemd

All services are managed via systemd units. Here are some key units:

- `nfs-kernel-server.service`: Manages the NFS server.
- `qdrant.service`: Manages the Qdrant vector database.
- `raphael-stt.service`: Manages the Raphael STT service.
- `raphael-rag.service`: Manages the Raphael RAG service.
- `raphael-mapper.service`: Manages the Raphael Mapper service.
- `otterwiki.service`: Manages the Otterwiki service.
- `raphael-router.service`: Manages the Raphael Router service.
- `raphael-tts.service`: Manages the Raphael TTS service.

### Playbooks

Playbooks are used to automate the deployment and configuration of services on the orin-nano. Here are some key playbooks:

- `migrate-tier0-to-orin-nano.yml`: Deploys Tier-0 sensory, voice, and RAG sidecars on the orin-nano.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NFS (Network File System)**: A distributed file system protocol that allows users to access files over a network.
- **Qdrant**: An open-source vector database that allows efficient storage and retrieval of high-dimensional data.
- **STT (Speech-to-Text)**: The process of converting spoken language into text.
- **RAG (Retrieval-Augmented Generation)**: A technique that combines the strengths of retrieval-based and generative models to improve the quality of generated text.
- **TTS (Text-to-Speech)**: The process of converting text into spoken language.
- **Systemd**: A system and service manager for Linux operating systems.
- **Docker**: A platform for developing, shipping, and running applications in containers.

These components and concepts are essential for understanding the architecture and operation of the orin-nano compute node in the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:11 AM EST.*
