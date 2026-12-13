# Orchestrator Ansible & Provisioning Roles

## Purpose & Architecture

The homelab's provisioning layer is driven by **Ansible**, orchestrated from the control plane node `ai-master` (`~/homelab-iac`). This repository serves as the single source of truth for infrastructure state across all cluster nodes. The architecture follows a **Cluster 3-State model**: every node is evaluated for **defined roles**, **detected roles**, and **future roles**, with drift flagged as `DRIFT` when defined and detected states diverge, or `SYNCED` when they match.

The Ansible controller on `ai-master` is intentionally **stateless** — it hosts the Raphael control plane (`raphael-web`) and the `homelab-iac` playbook repository, but does not itself serve as a target for heavy workloads. All live addresses and hardware specs resolve dynamically from two key files:

- **`inventory.json`** — maps hostnames to IP addresses and connection details.
- **`profile_infra.yaml`** — defines role slots, service assignments, and infrastructure profiles.

This dynamic resolution means no hardcoded IPs or stale references exist in playbooks. The system is designed so that **no automatic halt** ever occurs — changes require explicit Ansible playbook approval before execution.

### Node Role Slots

| Node / Role Slot | Active Hostname | Primary Responsibilities |
|:---|:---|:---|
| Control Plane | `ai-master` | Raphael control plane (`raphael-web`), Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Router (`raphael-router`), STT/TTS, Qdrant, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| Tier-2 Deep Strategist | `agx-orin` | Deep reasoning, RAG mirror, vision/ML offload |

## Configuration & Components

### Inventory & Profile Files

Provisioning state is split across two authoritative files that Ansible reads at playbook execution time:

- **`inventory.json`** — the canonical host registry. Each entry maps a hostname to its IP address, SSH connection details, and any node-specific variables. Playbooks reference hosts by variable (e.g., `${INVENTORY.ai-master.ip}`) rather than literal addresses, so a single IP change propagates everywhere.
- **`profile_infra.yaml`** — the role and service definition file. It declares which roles are **defined** (intended), which are **detected** (currently running), and which are **future** (planned). Services like `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, and `llama-server` are assigned to specific role slots here.

### Drift Detection

The `lab-runner` tooling reads both files and compares defined vs. detected roles and services for each node. The logic is straightforward:

```
drift = "DRIFT" if (defined_roles != detected_roles
                     or defined_services != detected_services)
          else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This feeds directly into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state.

### Key Services by Node

| Service | Hosted On | Function |
|:---|:---|:---|
| `raphael-web` | `ai-master` | Control plane UI/API |
| `raphael-router` | `orin-nano` | Fast triage routing |
| `raphael-stt` / `tts` | `orin-nano` | Speech-to-text / TTS |
| `raphael-rag` + Qdrant | `orin-nano` | Vector DB & RAG pipeline |
| `llama-server` | `maynard-Z170N-Gaming-5` | Fast GPU inference |
| `llama-server` | `agx-orin` | Deep reasoning inference |

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. If a configuration change is needed, it requires explicit playbook approval and run — there are no cron-triggered auto-remediations or self-modifying scripts.

### Wiring Summary

1. **Author or update** role definitions in `profile_infra.yaml`.
2. **Update host entries** in `inventory.json` if IPs or connection details change.
3. **Run the playbook** from `ai-master` — Ansible reads both files, resolves all variables, and applies changes to target nodes.
4. **Verify drift status** — the `lab-runner` tools re-evaluate defined vs. detected state and report `SYNCED` or `DRIFT` per node.

### Systemd & Service Management

Services are managed per-node according to their role slot assignments in `profile_infra.yaml`. The Ansible playbooks handle systemd unit deployment and enablement as part of role provisioning. Each node runs only the services assigned to its role — `ai-master` runs `raphael-web`, `orin-nano` runs the sensory stack, and the GPU nodes run `llama-server` instances tuned for their respective tiers.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents from a database before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, widely used for AI inference. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Drift** | A mismatch between what infrastructure *should* look like (defined state) and what it *actually* looks like (detected state). |
| **SYNCED** | Status indicating defined and detected states match — no drift present. |
| **Systemd** | The init system and service manager on most modern Linux distributions; it starts, stops, and monitors services. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **llama-server** | A lightweight server that hosts and serves LLM (Large Language Model) inference via API. |
| **Control Plane** | The node responsible for orchestration, configuration, and management — as opposed to running heavy workloads. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:40 AM EST.*
