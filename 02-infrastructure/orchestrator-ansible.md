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
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running (discovered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. If either comparison diverges, the node is flagged `DRIFT`; otherwise it is `SYNCED`. This logic is implemented in the `lab-runner` tooling:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

This produces a per-node status line such as:

```
- orin-nano [SYNCED]: defined_roles=[router, stt, tts, qdrant, nfs], detected_roles=[router, stt, tts, qdrant, nfs], future_roles=[]
```

### Raphael Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

### Stateless Controller Principle

The `ai-master` node does not run inference workloads or heavy services. It exists solely to:

- Host the Raphael web control plane.
- Serve as the Ansible orchestration point.
- Maintain the `homelab-iac` repository as the canonical state definition.

This separation ensures that infrastructure changes are always deliberate and auditable through version-controlled playbooks.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no automatic halt** policy — meaning the cluster will never freeze or enter a degraded state waiting for human intervention. Instead, any configuration change requires a deliberate playbook invocation.

### Workflow

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Commit** changes to the `homelab-iac` repository.
3. **Execute** the relevant Ansible playbook from `ai-master`.
4. **Verify** drift status — nodes should report `SYNCED` post-run.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than raw IP:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
${INVENTORY.maynard-Z170N-Gaming-5.ip}
```

This means if a node's IP changes (e.g., DHCP renewal), only `inventory.json` needs updating — all playbooks and role definitions remain untouched.

### Drift Monitoring Integration

The `lab-runner` tooling reads node state and produces drift reports that feed into the Raphael control plane. This allows the AI assistant to be aware of infrastructure state when answering operational questions or planning maintenance tasks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a model retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if locally attached. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **Drift** | A state mismatch between what is defined (desired) and what is detected (actual) on a node. |
| **SYNCED** | Status indicating defined and detected states match — no action needed. |
| **Cluster 3-State Model** | The evaluation framework tracking defined roles, detected roles, and future roles per node. |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration on target hosts. |
| **Control Plane** | The node responsible for orchestration and management, not heavy workloads. |
| **Qdrant** | A vector database used for storing and querying embeddings in RAG pipelines. |
| **Stateless** | A design principle where a node holds no persistent workload state and can be replaced without data loss. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:58 PM EST.*
