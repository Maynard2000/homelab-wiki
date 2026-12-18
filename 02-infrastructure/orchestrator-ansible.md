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
| `inventory.json` | Host-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** — what the profile says the node *should* run.
- **`roles.detected`** — what the node *actually* runs.
- **`roles.future`** — planned or upcoming role assignments.

If `roles.defined` diverges from `roles.detected`, or if `services.defined` diverges from `services.detected`, the node is flagged as **`DRIFT`**. When all defined and detected states match, the node is **`SYNCED`**. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status report:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This mechanism ensures the Raphael control plane always has an accurate, real-time view of cluster topology without manual auditing.

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **`raphael-rag`** — retrieval-augmented generation pipeline
- **Qdrant** — vector database
- **OtterWiki** — wiki service
- **NFS** — network file sharing

The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) both run `llama-server` but at different tiers: Tier-1 handles fast code and ops tasks, while Tier-2 handles high-context deep reasoning and vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The design enforces a **no-automatic-halt** policy — the system never stops itself; it only flags drift and waits for operator approval before reconciling.

### Playbook Workflow

1. **Inventory resolution** — `inventory.json` is loaded; all host variables (`${INVENTORY.<hostname>.ip}`) are resolved.
2. **Profile evaluation** — `profile_infra.yaml` is parsed to determine defined roles and services per node.
3. **Drift check** — The 3-state comparison runs; `DRIFT` nodes are reported.
4. **Playbook execution** — Operator-approved playbooks apply changes to bring drifted nodes back to `SYNCED` state.

### Key Design Constraints

- **No hardcoded IPs** — all addressing is variable-driven through inventory.
- **Stateless controller** — `ai-master` runs control plane services but is not a workload target.
- **Explicit approval** — no playbook executes without operator intent; the system flags but never auto-remediates.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative playbooks written in YAML. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a model retrieves relevant documents from a knowledge base before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference workloads. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) differs from its *detected* configuration (what it actually is). Signals that reconciliation is needed. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — no action required. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: *defined* (desired), *detected* (actual), and *future* (planned) roles, enabling precise drift detection. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Inventory** | The Ansible concept (here `inventory.json`) that maps hostnames to connection details like IP addresses and SSH credentials. |
| **Control Plane** | The management layer of a cluster — responsible for orchestration, configuration, and monitoring rather than running primary workloads. |
| **Stateless** | A design principle where a component does not persist session data or heavy workloads locally, making it easy to replace or restart without data loss. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:38 AM EST.*
