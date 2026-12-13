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
| OtterWiki | 8080 | `otterwiki.service` |
| Raphael TTS | 8880 | `raphael-tts.service` |

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

| Service | Port | Description |
|---|---|---|
| NFS Server | 2049 | File sharing for configuration and data storage. |
| Qdrant | 6333 | Vector database for efficient similarity search. |
| Raphael STT | 8001 | Speech-to-text conversion. |
| Raphael RAG | 8002 | Retrieval-augmented generation for context-aware responses. |
| Raphael Mapper | 8003 | Data mapping and transformation. |
| Raphael Router | 8085 | Fast routing and triage of incoming requests. |
| OtterWiki | 8080 | Web-based knowledge management system. |
| Raphael TTS | 8880 | Text-to-speech conversion. |

### systemd

All services are managed via systemd units:

- `nfs-kernel-server.service`
- `qdrant.service`
- `raphael-stt.service`
- `raphael-rag.service`
- `raphael-mapper.service`
- `raphael-router.service`
- `otterwiki.service`
- `raphael-tts.service`

### Playbooks

The deployment and configuration of orin-nano are automated using Ansible playbooks:

- `migrate-tier0-to-orin-nano.yml`: Deploys Tier-0 services (STT, TTS, RAG) on orin-nano.
- `profile_infra.yaml`: Defines the inventory and configuration of all nodes in the homelab.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NFS (Network File System)**: A distributed file system protocol that allows a user on a client computer to access files over a network as if they were on the local file system.
- **Qdrant**: An open-source vector database designed for efficient similarity search and retrieval.
- **STT (Speech-to-Text)**: The process of converting spoken language into text.
- **RAG (Retrieval-Augmented Generation)**: A technique that combines the strengths of retrieval-based and generative models to produce more contextually relevant responses.
- **TTS (Text-to-Speech)**: The process of converting text into spoken language.
- **NVIDIA Jetson Orin Nano**: A small, powerful edge computing platform designed for AI and machine learning applications.
- **Docker**: A containerization platform that allows developers to package and run applications in lightweight, portable containers.
- **systemd**: A system and service manager for Linux operating systems, providing a system and service manager for starting, stopping, and managing system services.
- **Ansible**: An automation tool that simplifies IT infrastructure management by automating repetitive tasks and managing configurations across multiple systems.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:17 AM EST.*
