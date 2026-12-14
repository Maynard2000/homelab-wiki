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

### Drift Detection Logic

The `lab-runner` tooling evaluates every node by comparing its **defined** configuration (what the IaC declares) against its **detected** configuration (what is actually running). The logic is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This feeds into the Raphael system prompt builder, which assembles a **Cluster 3-State Architecture** section so the AI always has an accurate, real-time picture of infrastructure state.

### Key Files & Their Roles

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Documents node slots and address variables |
| `lab-runner/tools/__init__.py` | Drift detection and system prompt builder |

Address variables in `ARCHITECTURE.md` use the pattern `${INVENTORY.<hostname>.ip}`, ensuring all references resolve at runtime from `inventory.json` rather than being hardcoded.

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **`raphael-rag`** — RAG pipeline with Qdrant vector store
- **OtterWiki** — wiki service
- **NFS** — network file sharing

Both `maynard-Z170N-Gaming-5` and `agx-orin` run `llama-server` but at different tiers: the former handles fast code and ops tasks, while the latter handles high-context deep reasoning and serves as a Qdrant/RAG mirror.

## Deployment & Wiring

### Ansible Execution Model

All provisioning runs from `ai-master` as the Ansible control node. The workflow is:

1. **Inventory resolution** — `inventory.json` is parsed to resolve hostnames to IPs and connection parameters.
2. **Profile loading** — `profile_infra.yaml` is loaded to determine which roles and services each node should have.
3. **Playbook execution** — Ansible playbooks apply configuration to target nodes. Changes are never applied automatically; they require explicit playbook approval.
4. **Drift verification** — After execution, `lab-runner` re-evaluates defined vs. detected state and reports `SYNCED` or `DRIFT` per node.

### No Automatic Halt

A critical design principle: the system **never** automatically halts or rolls back. If a playbook introduces a misconfiguration, the drift detector will flag it as `DRIFT`, but remediation requires a deliberate follow-up playbook run. This prevents cascading failures from automated rollback logic.

### Integration with Raphael

The `lab-runner` tools module exposes a `build_system_prompt()` function that assembles context for the Raphael AI. This includes the Cluster 3-State Architecture section, ensuring the AI's responses are grounded in the actual infrastructure state. The function accepts an optional `only_tools` parameter to filter which tool descriptions are included.

### Operational Notes

- The `reload_registry()` function is called at module import time, ensuring the tool registry is always current.
- Role and service comparisons are done at the dictionary level — any mismatch between defined and detected values triggers `DRIFT`.
- The `future_roles` field allows pre-declaring roles that haven't been deployed yet, supporting planned expansions without triggering false drift alerts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. No agent software needed on target machines. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where the model retrieves relevant documents from a knowledge base before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol that allows a machine to access files over a network as if they were local. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio into written text, and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference workloads. |
| **ML** | Machine Learning — a subset of AI focused on training models that learn patterns from data. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **Drift** | A state mismatch between what infrastructure *should* be (defined) and what it *actually* is (detected). |
| **SYNCED** | The status indicating defined and detected states match — no drift present. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running heavy workloads. |
| **Playbook** | An Ansible file (YAML) that defines a set of tasks to automate on target nodes. |
| **System Prompt** | The initial instruction set given to an AI model that shapes its behavior and context for a conversation. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:08 AM EST.*
