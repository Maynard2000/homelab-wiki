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

| Service | Port | Description |
|---|---|---|
| NFS Server | 2049 | Network File System server for shared storage. |
| Qdrant | 6333 | Vector database for storing and querying embeddings. |
| Raphael STT | 8001 | Speech-to-Text service for voice input. |
| Raphael RAG | 8002 | Retrieval-Augmented Generation service for context-aware responses. |
| Raphael Mapper | 8003 | Service for mapping and routing requests. |
| Raphael Router | 8085 | Fast-triage router for handling incoming requests. |
| Raphael TTS | 8880 | Text-to-Speech service for generating audio output. |
| OtterWiki | 8080 | Wiki service for documentation and knowledge management. |

### systemd

All services are managed by systemd units. Here are some key units:

- `nfs-kernel-server.service`: Manages the NFS server.
- `qdrant.service`: Manages the Qdrant vector database.
- `raphael-stt.service`: Manages the Raphael STT service.
- `raphael-rag.service`: Manages the Raphael RAG service.
- `raphael-mapper.service`: Manages the Raphael Mapper service.
- `raphael-router.service`: Manages the Raphael Router service.
- `raphael-tts.service`: Manages the Raphael TTS service.
- `otterwiki.service`: Manages the OtterWiki service.

### Playbooks

The deployment and configuration of orin-nano are automated using Ansible playbooks. Here are some key playbooks:

- `migrate-tier0-to-orin-nano.yml`: Deploys Tier-0 sensory, voice, and RAG sidecars on orin-nano.
- `profile_infra.yaml`: Manages the inventory and configuration of the homelab infrastructure.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NFS**: Network File System — A distributed file system protocol that allows users to access files over a network.
- **Qdrant**: A vector database designed for efficient similarity search and clustering of dense vectors.
- **STT**: Speech-to-Text — The process of converting spoken language into text.
- **RAG**: Retrieval-Augmented Generation — A technique that combines the strengths of retrieval-based and generative models to produce more accurate and contextually relevant responses.
- **TTS**: Text-to-Speech — The process of converting text into spoken language.
- **Docker**: A platform that uses OS-level virtualization to package and run applications in software containers.
- **systemd**: A system and service manager for Linux operating systems.
- **Ansible**: An open-source automation tool that automates configuration management, application deployment, and task automation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:04 PM EST.*
