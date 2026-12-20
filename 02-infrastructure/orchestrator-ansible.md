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

When `defined` roles diverge from `detected` roles — or when defined services don't match detected services — the node is flagged **`DRIFT`**. When they align, the node is **`SYNCED`**. This check is performed programmatically in the lab-runner tooling, which iterates over all nodes and compares their role and service dictionaries:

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

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **`raphael-rag`** — RAG pipeline with Qdrant vector store
- **OtterWiki** — wiki service
- **NFS** — network file sharing

Both `maynard-Z170N-Gaming-5` and `agx-orin` run **`llama-server`** for GPU inference, but at different tiers: maynard handles fast code and ops tasks, while agx-orin handles high-context deep reasoning and serves as a Qdrant/RAG mirror.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac` on `ai-master`. The execution model enforces a strict **approval gate**:

1. **No automatic halt** — the system never stops itself. Changes are never applied without explicit playbook invocation.
2. **Explicit approval required** — operators must run the relevant playbook to apply state changes.
3. **Dynamic resolution** — playbooks reference `${INVENTORY.<hostname>.ip}` variables rather than hardcoded addresses, so inventory updates propagate everywhere.

### Wiring the Control Plane

The control plane wiring is straightforward:

- `ai-master` runs the Ansible controller and `raphael-web` (the Raphael control plane interface).
- It connects to all target nodes via SSH using credentials and addresses from `inventory.json`.
- Role and service definitions are pulled from `profile_infra.yaml` at playbook runtime.

### Drift Remediation Workflow

When drift is detected:

1. The lab-runner tooling reports `DRIFT` status with the mismatched defined vs. detected roles/services.
2. The operator reviews the discrepancy.
3. A targeted Ansible playbook is written or updated in `homelab-iac` to reconcile the state.
4. The playbook is executed explicitly — no auto-remediation.

This design ensures the homelab owner always retains manual control over infrastructure changes while having full visibility into what's drifted.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents from a knowledge base before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol that lets one machine share files over the network so other machines can read/write them as if local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference workloads. |
| **ML** | Machine Learning — the field of training models to recognize patterns and make predictions from data. |
| **DRIFT** | A status flag meaning a node's *declared* configuration doesn't match what's *actually running* — indicating a configuration mismatch that needs attention. |
| **SYNCED** | A status flag meaning a node's declared configuration matches its actual running state — everything is aligned. |
| **Cluster 3-State Model** | The architecture pattern of tracking each node across three dimensions: what roles are *defined* (intended), *detected* (actual), and *future* (planned). |
| **IaC** | Infrastructure as Code — managing server configurations through code and version control rather than manual setup. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **Playbook** | An Ansible file (written in YAML) that describes a set of tasks to automate on target machines. |
| **Inventory** | The Ansible configuration file (`inventory.json`) that lists all managed hosts, their addresses, and connection parameters. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:56 PM EST.*
