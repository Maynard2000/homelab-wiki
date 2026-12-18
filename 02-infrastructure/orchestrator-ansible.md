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
2. **Detected Roles** — what the node *is actually* running (discovered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift detection logic (implemented in `lab-runner/tools/__init__.py`) compares defined vs. detected roles and services. If either diverges, the node is flagged `DRIFT`; otherwise it's `SYNCED`. This produces a structured status report per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This report feeds into the Raphael system prompt builder, giving the AI awareness of current cluster health before executing any provisioning action.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & registry reload logic |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) each run `llama-server` but at different tiers — fast/code-oriented vs. high-context deep reasoning.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The workflow:

1. **Edit** `profile_infra.yaml` or `inventory.json` to reflect desired state.
2. **Run** the relevant playbook from `~/homelab-iac` on the control plane.
3. **Verify** drift status — the 3-state model reports `SYNCED` or `DRIFT` per node post-run.

No automatic halts or rollback triggers exist. If a playbook introduces misconfiguration, the drift detector will flag it on the next evaluation cycle, but the system will not self-correct without human intervention.

### Address Resolution

All playbooks reference nodes via inventory variables rather than literal IPs:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
${INVENTORY.maynard-Z170N-Gaming-5.ip}
```

This means IP reassignments (e.g., DHCP lease changes, VLAN moves) only require an `inventory.json` update — no playbook rewrites.

### Registry & System Prompt Integration

The `lab-runner` tool registry reloads on each invocation (`reload_registry()`), pulling current node states and building a system prompt that includes the Cluster 3-State architecture summary. This ensures Raphael always has an accurate, real-time view of cluster topology before proposing or executing provisioning actions.

### Design Principles

- **Stateless controller**: `ai-master` orchestrates but doesn't host workloads.
- **No hardcoded addresses**: Everything resolves from inventory.
- **Explicit approval required**: No automatic halts — changes are deliberate.
- **Drift as signal, not action**: `DRIFT` flags inform decisions but don't trigger automatic remediation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems via declarative playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing remote hosts to access files over a network as if locally attached. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents from a knowledge base. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting audio to text and text to audio, respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **Drift** | A state where a node's actual configuration diverges from its intended/defined configuration. |
| **SYNCED** | Status indicating defined and detected states match — no drift present. |
| **3-State Model** | The architecture pattern evaluating each node across defined, detected, and future role dimensions. |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration on target hosts. |
| **Inventory** | Ansible's mapping of target hosts to connection details (IPs, credentials, groups). |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **llama-server** | A lightweight server for running large language model inference on local hardware. |
| **Registry** | The tool/plugin registration system in `lab-runner` that maps tool names to their metadata and handlers. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:56 PM EST.*
