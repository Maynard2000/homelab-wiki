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
| NFS Server | 2049 | Network File System (NFS) |
| Qdrant | 6333 | Vector Database |
| Raphael STT | 8001 | Speech-to-Text (STT) |
| Raphael RAG | 8002 | Retrieval-Augmented Generation (RAG) |
| Raphael Mapper | 8003 | Data Mapping |
| OtterWiki | 8080 | Knowledge Base |
| Raphael Router | 8085 | Request Routing |
| Raphael TTS | 8880 | Text-to-Speech (TTS) |

### Systemd

orin-nano uses systemd to manage its services. Each service has a corresponding systemd unit file located in `/etc/systemd/system/`. For example, the unit file for the Raphael STT service is `raphael-stt.service`.

### Playbooks

Ansible playbooks are used to automate the deployment and configuration of services on orin-nano. The `migrate-tier0-to-orin-nano.yml` playbook is used to deploy the Tier-0 services (STT, TTS, and RAG) on orin-nano.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NFS**: Network File System, a distributed file system protocol that allows users to access files over a network.
- **Qdrant**: A vector database that stores and retrieves high-dimensional vectors efficiently.
- **STT**: Speech-to-Text, the process of converting spoken language into text.
- **RAG**: Retrieval-Augmented Generation, a technique that combines the strengths of retrieval-based and generative models.
- **TTS**: Text-to-Speech, the process of converting text into spoken language.
- **Docker**: A platform that uses OS-level virtualization to package and run applications in software containers.
- **Ansible**: An automation tool that simplifies the deployment and management of IT infrastructure.
- **systemd**: A system and service manager for Linux operating systems.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:56 PM EST.*
