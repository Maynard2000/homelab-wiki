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
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running according to `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running (discovered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. When they match, it's `SYNCED`. This logic is implemented in the `lab-runner` tooling:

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

This gives Raphael and the operator a real-time view of cluster health without manual inspection.

### Service Assignments

Services are bound to role slots in `profile_infra.yaml`. Key service mappings include:

- **`raphael-web`** → Control Plane (`ai-master`)
- **`raphael-router`**, **`raphael-stt`**, **`raphael-tts`**, **`raphael-rag`** → Sensory & RAG Hub (`orin-nano`)
- **`llama-server`** → Tier-1 (`maynard-Z170N-Gaming-5`) and Tier-2 (`agx-orin`)

The `lab-runner` tool registry (`lab-runner/tools/__init__.py`) loads these configurations at startup via `reload_registry()`, building a system prompt that includes the current cluster state. This means the AI control plane always has an accurate, up-to-date view of which services are live and where.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac` on `ai-master`. The execution model is **explicit-approval only**:

- No playbook runs automatically.
- No automatic halt mechanism exists — the system is designed to fail forward, not block.
- The operator (or Raphael via tool invocation) triggers playbooks manually.

### Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables:

| Variable Pattern | Resolves To |
|:---|:---|
| `${INVENTORY.ai-master.ip}` | Control plane IP |
| `${INVENTORY.orin-nano.ip}` | Sensory hub IP |
| `${INVENTORY.maynard-Z170N-Gaming-5.ip}` | Tier-1 GPU node IP |
| `${INVENTORY.agx-orin.ip}` | Tier-2 deep reasoning IP |

This pattern ensures that if a node's IP changes (DHCP renewal, network reconfiguration), only `inventory.json` needs updating — all playbooks and role definitions inherit the change automatically.

### Drift Detection Workflow

1. `profile_infra.yaml` declares desired state (defined roles/services).
2. Runtime discovery detects actual state on each node.
3. `lab-runner` compares defined vs. detected and outputs `SYNCED` or `DRIFT`.
4. Operator reviews drift and triggers corrective playbooks if needed.

### Integration with Raphael Control Plane

The `lab-runner` system prompt builder (`build_system_prompt()`) incorporates cluster state directly into Raphael's context. This means when you ask Raphael about infrastructure status, it can report live drift states without querying nodes independently — the information is baked into the prompt from the registry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A state flag indicating that a node's actual configuration differs from its defined (desired) configuration. |
| **SYNCED** | A state flag indicating that a node's actual configuration matches its defined configuration. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if locally mounted. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services for voice input and voice output respectively. |
| **GPU** | Graphics Processing Unit — specialized hardware used for parallel computation, here for AI inference. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **Cluster 3-State Model** | The architecture pattern tracking each node's defined roles, detected roles, and future roles to detect configuration drift. |
| **Playbook** | An Ansible file containing ordered tasks to execute on target hosts. |
| **Inventory** | The Ansible configuration file (`inventory.json`) listing all managed hosts and their connection details. |
| **Registry** | The `lab-runner` tool registry that loads node/service configurations and builds context for the AI control plane. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:23 PM EST.*
