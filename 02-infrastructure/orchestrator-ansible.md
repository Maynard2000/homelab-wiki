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
| **Future** | Roles planned but not yet assigned |

When `defined` roles diverge from `detected` roles — or when `defined` services don't match `detected` services — the node is flagged `DRIFT`. If everything matches, the node reports `SYNCED`. This logic is implemented in the `lab-runner` tooling, which iterates over all nodes and compares their role and service dictionaries:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

This produces a per-node status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

The `profile_infra.yaml` file is the authoritative definition of what each node *should* be running. It references address variables rather than raw IPs, keeping the configuration portable across network changes.

### Raphael Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Run** the relevant Ansible playbook from `~/homelab-iac`.
3. **Verify** drift status — nodes should report `SYNCED` after successful runs.

There is no automatic halt mechanism. If a playbook fails or a node drifts, the system continues operating — remediation requires an explicit playbook run. This design choice prevents provisioning failures from cascading into service outages.

### Address Resolution

All inter-node communication uses inventory variables rather than hardcoded addresses. For example:

- `${INVENTORY.ai-master.ip}` resolves to `ai-master`'s current IP.
- `${INVENTORY.orin-nano.ip}` resolves to `orin-nano`'s current IP.

This means DHCP changes or network reconfigurations only require updating `inventory.json` — all downstream playbooks and service configs pick up the change automatically.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — role-specific Ansible playbooks for each node type.
- **Inventory** — `inventory.json` for host resolution.
- **Profiles** — `profile_infra.yaml` for role and service definitions.
- **Documentation** — `ARCHITECTURE.md` as the canonical reference.

The `lab-runner` tooling provides programmatic access to cluster state, including drift detection and system prompt construction for Raphael's tool-use capabilities.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to mount and access files over the network as if locally attached. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for LLM inference. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **DRIFT** | Status flag indicating a node's defined roles/services don't match what's actually detected running on it. |
| **SYNCED** | Status flag indicating a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | The architecture pattern evaluating each node across three dimensions: defined roles, detected roles, and future roles. |
| **LLM** | Large Language Model — the AI models (e.g., via `llama-server`) that power Raphael's reasoning capabilities. |
| **ML** | Machine Learning — the broader field encompassing the models and techniques used across the homelab nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:45 PM EST.*
