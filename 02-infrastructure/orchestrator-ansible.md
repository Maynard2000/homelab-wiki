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

The provisioning system evaluates every node against three state dimensions:

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running (gathered via Ansible facts).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. The logic lives in the `lab-runner` tooling (`tools/__init__.py`), which iterates over all nodes and emits a status line per host:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

A node is marked `SYNCED` only when both `defined_roles == detected_roles` and `defined_services == detected_services`. Any mismatch triggers a `DRIFT` flag, signaling that the Ansible playbook should be re-run to reconcile state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection vars |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Raphael skill/tool definitions |

### Raphael Control Plane Integration

The `lab-runner` builds a system prompt by loading the tool registry (`REGISTRY`) and composing context from architecture docs and infrastructure profiles. This means the Ansible-managed infrastructure state feeds directly into Raphael's operational awareness — the AI assistant knows what roles each node is supposed to hold and can reason about drift.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The workflow is:

1. **Edit** `profile_infra.yaml` or `inventory.json` to reflect desired state.
2. **Run** the relevant Ansible playbook from `~/homelab-iac` on `ai-master`.
3. **Verify** drift status — nodes should report `SYNCED` after successful runs.

There is no automatic halt or auto-remediation. The system requires human-in-the-loop approval for every infrastructure change, preventing runaway automation from destabilizing the cluster.

### Address Resolution

All node addresses use inventory variable syntax rather than hardcoded IPs:

| Node | Address Variable |
|:---|:---|
| `ai-master` | `${INVENTORY.ai-master.ip}` |
| `orin-nano` | `${INVENTORY.orin-nano.ip}` |
| `maynard-Z170N-Gaming-5` | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| `agx-orin` | `${INVENTORY.agx-orin.ip}` |

This pattern ensures that if a node's IP changes (e.g., DHCP lease renewal), only `inventory.json` needs updating — all playbooks and role references remain valid.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **DRIFT** | A status flag indicating a node's actual state diverges from its defined/desired state. |
| **SYNCED** | A status flag confirming a node's detected state matches its defined state. |
| **NFS** | Network File System — a protocol for sharing files over a network between machines. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel compute tasks like AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target hosts. |
| **Inventory** | The Ansible configuration file listing target hosts and their connection parameters. |
| **3-State Model** | The architecture pattern tracking defined, detected, and future roles per node to detect drift. |
| **Control Plane** | The node responsible for orchestration and management rather than heavy workload execution. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:22 PM EST.*
