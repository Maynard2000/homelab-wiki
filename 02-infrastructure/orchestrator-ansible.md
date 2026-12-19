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

| File | Role |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is expected to run vs. what it actually runs.
- **Services** — what services are declared vs. what is active.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is `SYNCED`. This check runs programmatically:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- orin-nano [SYNCED]: defined_roles=[router, stt, tts, qdrant], detected_roles=[router, stt, tts, qdrant], future_roles=[]
```

This gives the Raphael control plane real-time visibility into cluster health without manual inspection.

### Raphael Control Plane Integration

The `lab-runner` module builds a system prompt that includes the Cluster 3-State architecture summary. This means Raphael (the AI assistant) is aware of the current infrastructure state and can reason about drift, missing roles, or planned future assignments — all grounded in live inventory data rather than static documentation.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through the `homelab-iac` repository on `ai-master`. The deployment model enforces a strict approval gate:

1. **Define** — Update `profile_infra.yaml` with desired role/service changes.
2. **Plan** — Run the relevant Ansible playbook to preview changes.
3. **Approve** — Explicitly approve the playbook execution. No automatic halt or rollback occurs without this step.
4. **Execute** — Ansible applies changes to target nodes using `inventory.json` for connection details.

### Inventory Variable Resolution

Playbooks reference nodes by hostname, not IP. The variable pattern `${INVENTORY.<hostname>.ip}` resolves at runtime from `inventory.json`. This means:

- IP changes require only an `inventory.json` update.
- No playbook rewrites are needed when network topology shifts.
- New nodes are added by extending both `inventory.json` and `profile_infra.yaml`.

### Drift Monitoring in Practice

The drift detection system runs as part of the `lab-runner` tooling. It reads node configurations, compares defined vs. detected state, and feeds the results into Raphael's system prompt. This creates a feedback loop:

- **Ansible** defines desired state.
- **Detection** reports actual state.
- **Raphael** reasons about the gap and can suggest remediation.

### No Automatic Halt Policy

A critical design principle: the system never automatically halts or rolls back. If a playbook introduces a misconfiguration, the drift detector will flag it as `DRIFT`, but remediation requires explicit human (or Raphael-assisted) approval. This prevents cascading failures from automated recovery actions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a model retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | An architecture pattern where each node tracks three states: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible configuration file (`inventory.json`) that maps hostnames to connection details like IP addresses. |
| **Control Plane** | The node responsible for orchestration and management rather than heavy workload execution. |
| **Stateless** | A design where a node does not persist workload state locally, making it easy to replace or rebuild. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:49 PM EST.*
