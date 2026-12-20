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

When `defined` roles diverge from `detected` roles — or when defined services don't match detected services — the node is flagged `DRIFT`. When they align, the node is `SYNCED`. This logic is implemented in the `lab-runner` tooling, which iterates over all nodes in the inventory and compares role/service dictionaries:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

This produces a per-node status line like:

```
- orin-nano [SYNCED]: defined_roles=sensory-rag-hub, detected_roles=sensory-rag-hub, future_roles=
```

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing infra profiles |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) both run `llama-server` but at different tiers — fast tactical inference versus high-context deep reasoning.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy: if a playbook detects drift or a failure condition, it does not silently stop — it requires human approval to proceed or roll back. This prevents orphaned states where a partial deployment leaves nodes in inconsistent configurations.

### Workflow

1. **Define** desired state in `profile_infra.yaml` (role slots, services).
2. **Resolve** addresses dynamically via `inventory.json` variables.
3. **Execute** Ansible playbooks from `~/homelab-iac` on `ai-master`.
4. **Verify** drift status — nodes report `SYNCED` or `DRIFT`.
5. **Approve** any corrective actions explicitly.

### Address Resolution

No playbook contains hardcoded IPs. All references use inventory variable syntax:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

This means if a node's IP changes (DHCP renewal, network reconfiguration), only `inventory.json` needs updating — all playbooks and role assignments resolve correctly on the next run.

### Integration with Raphael Control Plane

The `lab-runner` tooling on `ai-master` builds system prompts that include the Cluster 3-State architecture summary. This means Raphael's AI assistant is aware of current infrastructure state and can reason about drift, role assignments, and deployment status as part of its operational context.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuration management, application deployment, and orchestration. Uses YAML-based playbooks. |
| **NFS** | Network File System — a protocol allowing a node to mount remote directories as local filesystems. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector store before generating a response. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert audio to text and text to audio, respectively. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **Drift** | A state where what's *defined* (intended configuration) differs from what's *detected* (actual running state). |
| **SYNCED** | The opposite of drift — defined and detected states match perfectly. |
| **Cluster 3-State Model** | The architecture pattern evaluating each node across three dimensions: defined roles, detected roles, and future (planned) roles. |
| **Inventory Variables** | Dynamic references in Ansible (e.g., `${INVENTORY.hostname.ip}`) that resolve at runtime from `inventory.json`, avoiding hardcoded values. |
| **Playbook** | An Ansible file containing ordered tasks to execute on target nodes. |
| **No-Automatic-Halt Policy** | A design principle ensuring the system never silently stops — all interventions require explicit human approval. |
| **GPU Inference** | Running machine learning model predictions on a Graphics Processing Unit for accelerated computation. |
| **Tactical vs. Strategic Tier** | The homelab's two-tier GPU model: Tier-1 (fast, lightweight tasks) vs. Tier-2 (deep, high-context reasoning). |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:34 AM EST.*
