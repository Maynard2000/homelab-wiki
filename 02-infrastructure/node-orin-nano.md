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
| NFS Server | 2049 | File sharing for configuration and data storage. |
| Qdrant | 6333 | Vector database for storing and querying embeddings. |
| Raphael STT | 8001 | Speech-to-text service for voice input. |
| Raphael RAG | 8002 | Retrieval-augmented generation service for context-aware responses. |
| Raphael Mapper | 8003 | Mapping service for integrating various components. |
| Otterwiki | 8080 | Knowledge management platform for documentation and collaboration. |
| Raphael Router | 8085 | Routing service for directing requests to appropriate handlers. |
| Raphael TTS | 8880 | Text-to-speech service for voice output. |

### Systemd

Systemd services are managed for each component:

- `nfs-kernel-server.service`: Manages the NFS server.
- `qdrant.service`: Manages the Qdrant vector database.
- `raphael-stt.service`: Manages the Raphael STT service.
- `raphael-rag.service`: Manages the Raphael RAG service.
- `raphael-mapper.service`: Manages the Raphael Mapper service.
- `otterwiki.service`: Manages the Otterwiki service.
- `raphael-router.service`: Manages the Raphael Router service.
- `raphael-tts.service`: Manages the Raphael TTS service.

### Playbooks

Playbooks are used for deployment and configuration:

- `migrate-tier0-to-orin-nano.yml`: Deploys Tier-0 services (STT, RAG, TTS) on the orin-nano.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NFS (Network File System)**: A distributed file system protocol that allows users to access files over a network.
- **Qdrant**: An open-source vector database designed for efficient similarity search and clustering of dense vectors.
- **STT (Speech-to-Text)**: The process of converting spoken language into text.
- **RAG (Retrieval-Augmented Generation)**: A technique that combines the strengths of retrieval-based and generative models to improve the quality of generated responses.
- **TTS (Text-to-Speech)**: The process of converting text into spoken language.
- **Systemd**: A system and service manager for Linux operating systems.
- **Docker**: An open-source platform for developing, shipping, and running applications in containers.
- **FQDN (Fully Qualified Domain Name)**: A unique name for a device on a network, including the domain name.
- **SSH (Secure Shell)**: A network protocol that provides secure encrypted communication between two computers over an insecure network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:20 PM EST.*
