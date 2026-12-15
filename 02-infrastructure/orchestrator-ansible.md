# Orchestrator Ansible & Provisioning Roles

## Purpose & Architecture

The homelab's provisioning layer is driven by **Ansible**, orchestrated from the control plane node `ai-master` (`~/homelab-iac`). This repository serves as the single source of truth for infrastructure state across all cluster nodes. The architecture follows a **Cluster 3-State model**: every node is evaluated for **defined roles**, **detected roles**, and **future roles**, with drift flagged as `DRIFT` when defined and detected states diverge, or `SYNCED` when they match.

The Ansible controller on `ai-master` is intentionally **stateless** — it hosts the Raphael control plane (`raphael-web`) and the `homelab-iac` playbook repository, but does not itself serve as a target for heavy workloads. All live addresses and hardware specs resolve dynamically from two key files:

- **`inventory.json`** — maps hostnames to IP addresses and connection details.
- **`profile_infra.yaml`** — defines role slots, service assignments, and infrastructure profiles.

This dynamic resolution means no hardcoded IPs or stale references exist in playbooks. The system is designed so that **no automatic halt** ever occurs — changes require explicit [Ansible](/glossary#ansible) playbook approval before execution.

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

The provisioning system evaluates each node across three dimensions:

| State | Meaning |
|:---|:---|
| `defined` | Roles/services declared in `profile_infra.yaml` |
| `detected` | Roles/services actually running on the node |
| `future` | Planned roles not yet deployed |

When `defined` does not match `detected` for either roles or services, the node is flagged `DRIFT`. When they align, the node is `SYNCED`. This check is implemented in the `lab-runner` tooling (`tools/__init__.py`), which iterates over all nodes and compares their role and service dictionaries:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

This drift detection feeds into the Raphael system prompt builder, giving the AI assistant real-time awareness of infrastructure state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing infra profiles |

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **`raphael-rag`** — retrieval-augmented generation with Qdrant
- **OtterWiki** — wiki service
- **NFS** — network file sharing

Both `maynard-Z170N-Gaming-5` and `agx-orin` run `llama-server` for GPU inference, differentiated by tier: Tier-1 handles fast code and ops tasks, while Tier-2 handles high-context deep reasoning and vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy — meaning the provisioning pipeline will never pause or stop itself. Any change to node state requires a deliberate playbook invocation.

### Playbook Repository

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains all playbooks and roles. This is the single source of truth — no ad-hoc configuration changes should be made directly on target nodes.

### Dynamic Address Resolution

Rather than hardcoding IPs in playbooks, all references use inventory variables:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

These resolve at runtime from `inventory.json`, making the playbooks portable across network changes.

### Drift Reporting Integration

The `lab-runner` tooling reads node state and generates structured drift reports. These reports are injected into the Raphael system prompt via `build_system_prompt()`, ensuring the AI assistant always has current infrastructure awareness when responding to operational queries.

### Deployment Flow

1. **Define** desired state in `profile_infra.yaml`
2. **Commit** changes to `homelab-iac` repository
3. **Run** Ansible playbook from `ai-master`
4. **Verify** drift detection reports `SYNCED` across all nodes
5. **Confirm** via Raphael's infrastructure awareness

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes |
| **RAG** | Retrieval-Augmented Generation — an AI technique that retrieves relevant documents before generating responses |
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **NFS** | Network File System — a protocol allowing remote systems to access shared files over a network |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel computation, especially ML inference |
| **ML** | Machine Learning — a subset of AI focused on training models that learn patterns from data |
| **DRIFT** | A status flag indicating that a node's declared configuration does not match its actual running state |
| **SYNCED** | A status flag indicating that a node's declared configuration matches its actual running state |
| **3-State Model** | The architecture pattern tracking `defined`, `detected`, and `future` roles per node |
| **Playbook** | An Ansible file containing ordered tasks and configurations to apply to target systems |
| **Inventory** | The Ansible configuration listing all managed hosts and their connection parameters |
| **LLM** | Large Language Model — the AI models (like those served by `llama-server`) that power reasoning and generation |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:07 AM EST.*
