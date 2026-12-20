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

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running at inspection time.
3. **Future Roles** — planned or staged role assignments not yet active.

When `defined` and `detected` diverge for either roles or services, the node is flagged `DRIFT`. When they match, the node is `SYNCED`. This logic is implemented in the `lab-runner` tooling (`tools/__init__.py`), which iterates over all nodes in the inventory, compares their role and service dictionaries, and emits a status line per host:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This drift report feeds into the Raphael control plane's system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of infrastructure state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing infra profiles |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) both run `llama-server` but at different tiers — Tier-1 for fast code/ops tasks, Tier-2 for high-context deep reasoning with vision/ML offload capabilities.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no automatic halt** policy — meaning the infrastructure never self-freezes or enters a locked state due to failed checks. Instead, drift is reported and human intervention is required to reconcile.

### Playbook Workflow

1. **Inventory Resolution** — Ansible reads `inventory.json` to resolve all target hosts and their connection parameters.
2. **Profile Loading** — `profile_infra.yaml` is parsed to determine each node's expected role and service configuration.
3. **State Comparison** — The 3-State model evaluates defined vs. detected roles, flagging drift.
4. **Explicit Approval** — Changes are never auto-applied; the operator must approve playbook execution.

### Port & Service Wiring

Service addresses are never hardcoded. All inter-node communication references inventory variables:

- `${INVENTORY.ai-master.ip}` — Control plane endpoint
- `${INVENTORY.orin-nano.ip}` — Router, RAG, NFS endpoint
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` — Tier-1 inference endpoint
- `${INVENTORY.agx-orin.ip}` — Tier-2 inference endpoint

This variable-based wiring means physical network changes (new IPs, VLAN moves) only require an `inventory.json` update — no playbook rewrites needed.

### Integration with Raphael Control Plane

The `lab-runner` tooling loads the node registry via `reload_registry()` and builds system prompts that include live cluster state. This closes the loop: Ansible provisions the infrastructure, the 3-State model monitors it, and Raphael's AI assistant consumes the status for intelligent decision-making.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for provisioning and managing infrastructure using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents from a vector store. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **STT/TTS** | Speech-to-Text / Text-to-Speech — audio transcription and synthesis services. |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference. |
| **Drift** | A state where a node's actual configuration diverges from its defined/intended configuration. |
| **SYNCED** | A state where a node's detected configuration matches its defined configuration. |
| **3-State Model** | The architecture pattern tracking defined roles, detected roles, and future roles per node. |
| **Control Plane** | The node responsible for orchestration, decision-making, and management (here: `ai-master`). |
| **Inventory** | The mapping of hostnames to IP addresses and connection details used by Ansible. |
| **Playbook** | An Ansible file containing ordered tasks to automate infrastructure changes. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in the RAG pipeline. |
| **llama-server** | The inference server process running LLM models on GPU nodes. |
| **System Prompt** | The initial instruction set given to an AI model defining its behavior and context. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:54 AM EST.*
