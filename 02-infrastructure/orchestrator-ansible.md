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

### Core Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

| Component | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| Playbooks | Role-specific Ansible playbooks for provisioning |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running according to `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running (discovered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. If either diverges, the node is flagged `DRIFT`; if both match, it is `SYNCED`. This logic is implemented in the `lab-runner` tooling:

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

This gives the Raphael control plane real-time visibility into cluster health without manual inspection.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `profile_infra.yaml` file is the authoritative source for these assignments. It uses structured role and service dictionaries that the drift detection engine reads at evaluation time.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no automatic halt** policy — meaning the cluster never enters an undefined or paused state due to a failed or interrupted playbook. Instead, changes queue for explicit approval and execution.

### Dynamic Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

These resolve at runtime from `inventory.json`, making the system resilient to IP changes (e.g., DHCP renewals, network reconfiguration).

### Drift Detection Integration

The `lab-runner` tooling integrates with the Ansible inventory to produce cluster state reports. The `build_system_prompt` function assembles these reports into structured context that the Raphael control plane can consume for decision-making and automated diagnostics.

### Workflow Summary

1. **Define** desired state in `profile_infra.yaml`.
2. **Map** hostnames to IPs in `inventory.json`.
3. **Execute** Ansible playbooks from `ai-master` to converge nodes toward defined state.
4. **Detect** drift by comparing defined vs. detected roles/services.
5. **Report** cluster state via `lab-runner` tooling to the Raphael control plane.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to mount remote directories as local storage. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents before generating a response. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **Drift** | A state where a node's actual configuration diverges from its intended (defined) configuration. |
| **SYNCED** | A state where a node's detected configuration matches its defined configuration exactly. |
| **Cluster 3-State Model** | The framework evaluating each node across defined roles, detected roles, and future roles to assess health and plan changes. |
| **Playbook** | An Ansible file containing ordered tasks to configure or provision one or more hosts. |
| **Inventory** | The Ansible mapping of hostnames to connection details (IPs, ports, credentials). |
| **Control Plane** | The node responsible for orchestration, decision-making, and coordination — not heavy workloads. |
| **`llama-server`** | The inference server process running LLM models on GPU-equipped nodes. |
| **Qdrant** | A vector database used for storing and querying embeddings in the RAG pipeline. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:22 PM EST.*
