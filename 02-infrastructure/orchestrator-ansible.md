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

When `defined` roles diverge from `detected` roles — or when defined services don't match detected services — the node is flagged **`DRIFT`**. If everything matches, the node is **`SYNCED`**. This check is implemented in the `lab-runner` tooling, which iterates over all nodes and compares their `roles` and `services` dictionaries:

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

The `profile_infra.yaml` file is the authoritative source for what each node *should* be doing. It defines role slots (e.g., `control-plane`, `sensory-rag-hub`) and maps them to specific services like `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, and `llama-server`.

### Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac` on `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. Instead, any change to infrastructure state requires explicit playbook approval before execution. This means:

1. **Edit** the desired state in `profile_infra.yaml` or `inventory.json`.
2. **Run** the relevant Ansible playbook manually from `ai-master`.
3. **Verify** drift status — nodes should report `SYNCED` after successful runs.

### Dynamic Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables using the pattern `${INVENTORY.<hostname>.ip}`. This means:

- If a node's IP changes, update `inventory.json` once.
- All playbooks automatically pick up the new address.
- No playbook edits are needed for network changes.

### Drift Monitoring Integration

The `lab-runner` tooling integrates with the Ansible state to produce cluster-wide status reports. It calls `reload_registry()` to load current tool and service definitions, then builds system prompts that include the Cluster 3-State architecture summary. This allows the Raphael control plane to be aware of infrastructure drift in real time.

### Deployment Checklist

| Step | Action | Location |
|:---|:---|:---|
| 1 | Define desired roles/services | `profile_infra.yaml` |
| 2 | Update host addresses | `inventory.json` |
| 3 | Run Ansible playbook | `ai-master` (`~/homelab-iac`) |
| 4 | Confirm `SYNCED` status | Drift detection output |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative playbooks written in YAML. |
| **NFS** | Network File System — a protocol allowing a node to mount remote directories as local storage. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text (e.g., for voice commands). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's *defined* roles/services don't match what's *detected* running on it. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | The architecture pattern where each node is evaluated across three dimensions: defined roles, detected roles, and future (planned) roles. |
| **`inventory.json`** | The file mapping hostnames to IP addresses and SSH connection details for Ansible. |
| **`profile_infra.yaml`** | The authoritative file defining role slots, service assignments, and infrastructure profiles for each node. |
| **`llama-server`** | The inference server process running LLM models on GPU-equipped nodes. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **`raphael-router`** | The fast triage routing

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:23 PM EST.*
