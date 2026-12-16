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
| `inventory.json` | Hostname-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's current state against its declared configuration. For every host, the system compares:

- **`roles.defined`** vs. **`roles.detected`** — what roles *should* be running vs. what *is* running.
- **`services.defined`** vs. **`services.detected`** — declared services vs. observed services.

If either comparison diverges, the node is flagged `DRIFT`. When all defined and detected states match, the node is `SYNCED`. This produces a per-node status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This drift detection feeds directly into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of cluster health.

### Role Slot Details

Each role slot in `profile_infra.yaml` maps to a specific hostname and a set of services:

| Role Slot | Hostname | Key Services |
|:---|:---|:---|
| Control Plane | `ai-master` | `raphael-web`, Ansible |
| Sensory & RAG Hub | `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| Tier-2 Deep Strategist | `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `orin-nano` node carries the densest service load, acting as the sensory gateway for voice (STT/TTS), retrieval-augmented generation (Qdrant + `raphael-rag`), wiki serving (OtterWiki), and network-attached storage (NFS).

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy — meaning the cluster never enters an unrecoverable state due to a failed provisioning step. Instead, drift is detected and reported, and remediation requires a deliberate playbook invocation.

### Dynamic Address Resolution

Rather than hardcoding IPs in playbooks, all host references use inventory variable syntax:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
```

This means `inventory.json` is the single place to update when a node's IP changes. Playbooks and role definitions remain stable across network reconfigurations.

### Drift Detection Integration

The drift detection logic lives in `lab-runner/tools/__init__.py`. On each invocation of `reload_registry()`, the system:

1. Reads the current node configuration from the registry.
2. Compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`.
3. Generates a status line per node with `DRIFT` or `SYNCED` flag.
4. Injects the result into the Raphael system prompt via `build_system_prompt()`.

This creates a feedback loop: Ansible provisions → state is detected → drift is reported → Raphael surfaces it → operator triggers corrective playbook.

### Playbook Workflow

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Run** the relevant Ansible playbook from `ai-master`.
3. **Detect** actual state on each node post-run.
4. **Compare** defined vs. detected — flag `DRIFT` or confirm `SYNCED`.
5. **Remediate** manually if drift is detected (no auto-halt).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing a node to mount remote directories as local storage. |
| **Qdrant** | A vector database used for storing and searching embeddings in RAG pipelines. |
| **RAG** | Retrieval-Augmented Generation — a pattern where an LLM retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for fast ML inference. |
| **ML** | Machine Learning — the field of training models to make predictions or decisions from data. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected running state. |
| **SYNCED** | A status flag confirming that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | The architecture pattern of tracking each node across three dimensions: defined roles, detected roles, and future roles. |
| **No-Automatic-Halt** | A design principle ensuring the cluster never enters an unrecoverable state; all changes require explicit approval. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible configuration (`inventory.json`) that maps hostnames to connection details and IP addresses. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:49 PM EST.*
