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

Each node's address is resolved via inventory variables (e.g., `${INVENTORY.ai-master.ip}`), ensuring that IP changes propagate automatically without playbook edits.

---

## Configuration & Components

### Core Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** versus **detected** state across two dimensions:

- **Roles** — what role a node is *supposed* to hold vs. what it is *actually* running.
- **Services** — what services are *declared* vs. what is *detected* at runtime.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is flagged `SYNCED`. This logic is implemented in `lab-runner/tools/__init__.py`, which iterates over all nodes and produces a status line per host:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This drift report feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of cluster health.

### Role Slot Definitions

Role slots are declared in `profile_infra.yaml`. Each slot maps to a hostname and carries associated services. The `orin-nano` node, for example, carries the densest service load:

- `raphael-router` — fast triage routing
- `raphael-stt` / `raphael-tts` — speech-to-text and text-to-speech
- `raphael-rag` — retrieval-augmented generation with Qdrant
- OtterWiki — wiki content serving
- NFS — network file sharing

The `maynard-Z170N-Gaming-5` and `agx-orin` nodes both run `llama-server` but serve different tiers: Maynard handles fast code and ops tasks, while the AGX Orin handles high-context deep reasoning and vision/ML offload.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller lives at `~/homelab-iac` on `ai-master`. All playbooks reference inventory variables rather than hardcoded addresses, making the setup portable across network changes.

### Drift Detection Pipeline

1. **`lab-runner/tools/__init__.py`** loads the node registry via `reload_registry()`.
2. For each node, it compares `roles.defined` vs. `roles.detected` and `services.defined` vs. `services.detected`.
3. Output is a structured status block appended to the system prompt.
4. Raphael uses this to inform decisions — but **never triggers automatic halts**. All corrective actions require explicit playbook approval.

### Key Design Principles

- **Stateless controller**: `ai-master` runs no heavy workloads; it orchestrates only.
- **Dynamic resolution**: All IPs and specs come from `inventory.json` and `profile_infra.yaml` — no stale references.
- **Explicit approval**: No automatic halt or remediation. Changes require human-in-the-loop Ansible playbook execution.
- **Drift visibility**: The 3-state model (defined / detected / future) gives continuous awareness of cluster divergence without requiring manual audits.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **NFS** | Network File System — a protocol allowing machines to share files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's *declared* configuration does not match its *actual* running state. |
| **SYNCED** | A status flag indicating that a node's declared and detected configurations are in agreement. |
| **Cluster 3-State Model** | An architecture pattern where each node tracks three states: what roles are *defined* (intended), *detected* (actual), and *future* (planned). |
| **Playbook** | An Ansible file containing a list of tasks to automate on target machines. |
| **Inventory** | An Ansible concept — a file or list defining which hosts to manage and how to connect to them. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running production workloads. |
| **`llama-server`** | A lightweight server that runs large language models locally for inference (text generation). |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:29 AM EST.*
