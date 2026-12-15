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

### Cluster 3-State Drift Detection

The provisioning system evaluates each node against three role dimensions:

| State | Meaning |
|:---|:---|
| **Defined** | Roles declared in `profile_infra.yaml` |
| **Detected** | Roles actually running on the node |
| **Future** | Planned roles not yet deployed |

When `defined` roles diverge from `detected` roles — or when defined services don't match detected services — the node is flagged `DRIFT`. If all states align, the node reports `SYNCED`. This logic is implemented in `lab-runner/tools/__init__.py`, which iterates over all nodes, compares role and service dictionaries, and outputs a status line per host:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This drift detection feeds into the Raphael control plane's system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of infrastructure state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & registry loading |
| `lab-runner/SKILLS.md` | Skill definitions referencing infra profiles |

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **`raphael-rag`** — retrieval-augmented generation with Qdrant
- **OtterWiki** — wiki service
- **NFS** — network file sharing

Both `maynard-Z170N-Gaming-5` and `agx-orin` run `llama-server` for GPU inference, but at different tiers: `maynard` handles fast code and ops tasks, while `agx-orin` focuses on high-context deep reasoning and vision/ML offload.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller lives at `~/homelab-iac` on `ai-master`. All playbooks reference nodes by hostname variable rather than IP, making the setup portable across network changes.

### Execution Model

- **No automatic halt** — the system never stops itself. All infrastructure changes require explicit playbook approval before execution.
- **Dynamic resolution** — addresses and specs are pulled at runtime from `inventory.json` and `profile_infra.yaml`, eliminating stale references.
- **Registry-driven prompts** — the `lab-runner` tool registry loads on import (`reload_registry()`), and `build_system_prompt()` assembles context from available tools, including cluster state.

### Playbook Flow

1. **Inventory load** — Ansible reads `inventory.json` to resolve hostnames to IPs.
2. **Profile evaluation** — `profile_infra.yaml` is parsed to determine defined roles and services per node.
3. **Drift check** — Detected state is compared against defined state; `DRIFT` or `SYNCED` status is reported.
4. **Role application** — Playbooks apply only approved changes; no silent modifications occur.

### Integration with Raphael Control Plane

The drift detection output is consumed by `lab-runner/tools/__init__.py`, which builds sections of the system prompt including the "Cluster 3-State Architecture" block. This gives the Raphael AI assistant live infrastructure awareness without requiring direct SSH or polling — the state is computed during prompt assembly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative playbooks written in YAML. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to learn patterns from data. |
| **DRIFT** | A status flag indicating that a node's declared (defined) configuration doesn't match what's actually running (detected). |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Qdrant** | A vector database used for storing and searching embeddings, powering the RAG retrieval layer. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Registry** | In `lab-runner`, a dictionary of available tools with metadata, loaded at runtime to build the AI's system prompt. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:11 PM EST.*
