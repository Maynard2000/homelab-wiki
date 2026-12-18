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

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running, discovered at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift detection is implemented in the `lab-runner` tooling. The logic compares defined vs. detected roles and services for each host:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

When drift is detected, the system reports it but **never halts automatically**. All corrective actions require explicit playbook approval, preventing unintended service disruptions.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Raphael skill/tool definitions |

### Raphael Control Plane Integration

The `lab-runner` tool registry (`lab-runner/tools/__init__.py`) builds system prompts by iterating over registered tools and their metadata. It also generates the Cluster 3-State architecture summary by reading node configurations and producing drift status lines for each host. This means the Raphael AI assistant is aware of the current infrastructure state and can reason about provisioning decisions.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning runs from `ai-master` as the Ansible control node. The workflow follows this pattern:

1. **Inventory Resolution** — `inventory.json` provides the target host list and connection parameters.
2. **Profile Loading** — `profile_infra.yaml` defines which roles and services each node should carry.
3. **Playbook Execution** — Ansible playbooks apply configuration changes to target nodes.
4. **Drift Check** — Post-execution, the 3-state model compares defined vs. detected state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

### Safety Guarantees

- **No automatic halt**: The system never stops execution on drift. All changes require explicit Ansible playbook approval.
- **Dynamic addressing**: No hardcoded IPs in playbooks. All references use `${INVENTORY.<hostname>.ip}` variables.
- **Stateless controller**: `ai-master` runs Raphael and Ansible but is not a workload target, reducing blast radius during provisioning.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model fetches relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to learn patterns from data. |
| **DRIFT** | A status flag indicating that a node's actual running state differs from its defined/intended state. |
| **SYNCED** | A status flag indicating that a node's detected state matches its defined state — no action needed. |
| **Cluster 3-State Model** | A provisioning pattern that tracks each node's *defined* roles, *detected* roles, and *future* roles to identify configuration drift. |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration on target hosts. |
| **Inventory** | The Ansible concept of a list of managed hosts and their connection variables. |
| **Control Node** | The machine from which Ansible commands are issued to manage other (target) nodes. |
| **Stateless** | A design principle where a system does not persist session or workload data, making it easier to replace or restart. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:39 AM EST.*
