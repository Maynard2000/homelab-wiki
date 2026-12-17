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

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and evaluates each node's role state programmatically. For every host, the system compares:

- **`roles.defined`** — what the profile says the node *should* be running.
- **`roles.detected`** — what is *actually* running on the node.
- **`roles.future`** — planned or upcoming role assignments.

If `defined` does not match `detected` (or the same for `services`), the node is flagged `DRIFT`. When they align, it is marked `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state before executing any tool or playbook.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing profile slots |

### Raphael Control Plane Integration

The `lab-runner` package loads a tool registry at import time via `reload_registry()`. Each registered tool exposes a description and metadata. The `build_system_prompt()` function assembles these into a structured prompt that includes the Cluster 3-State architecture summary, ensuring the AI controller always has current node state context before acting.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The workflow is:

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Commit** changes to the `homelab-iac` repository.
3. **Execute** the relevant playbook — no automatic halt or implicit execution.
4. **Verify** drift status post-run via the 3-State comparison.

### Port & Service Wiring

Service assignments are defined per role slot in `profile_infra.yaml`. The `raphael-router` on `orin-nano` acts as the fast triage entry point, dispatching to `llama-server` instances on `maynard-Z170N-Gaming-5` (Tier-1) or `agx-orin` (Tier-2) based on task complexity. Qdrant vector stores run on both `orin-nano` (primary) and `agx-orin` (mirror) for RAG redundancy.

### Playbook Repository Structure

The `~/homelab-iac` repository on `ai-master` contains all playbooks, roles, and inventory files. It is the sole deployment mechanism — there is no secondary orchestration layer. Changes to infrastructure state require a deliberate playbook invocation, maintaining a human-in-the-loop approval gate.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing machines to share files over a network as if locally mounted. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **ML** | Machine Learning — the broad field of training models to make predictions or decisions from data. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration does not match its *detected* (actual) state — meaning something has changed unexpectedly. |
| **SYNCED** | A status flag confirming that defined and detected states match — the node is in its expected configuration. |
| **Cluster 3-State Model** | The architecture pattern of tracking each node across three dimensions: what it *is defined as*, what it *is detected as*, and what it *will become* (future roles). |
| **Control Plane** | The node responsible for orchestration and decision-making rather than heavy data processing — here, `ai-master`. |
| **Playbook** | An Ansible file (YAML) describing a set of tasks to automate on target nodes. |
| **Inventory** | The Ansible configuration mapping hostnames to connection details (IPs, credentials). |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG retrieval. |
| **llama-server** | The inference server binary running LLM models on GPU nodes for text generation. |
| **raphael-router** | The triage service on `orin-nano` that routes incoming requests to the appropriate inference tier. |
| **raphael-web** | The Raphael control plane web interface running on `ai-master`. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:45 AM EST.*
