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

## Configuration & Components

### Drift Detection Logic

The `lab-runner` tooling reads the cluster node registry and compares each node's **defined** roles and services against their **detected** counterparts. The logic is straightforward:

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

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state before executing any provisioning action.

### Key Files & Their Roles

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & system prompt builder |
| `lab-runner/SKILLS.md` | Skill definitions referencing `profile_infra.yaml` |

### Dynamic Address Resolution

Addresses are never hardcoded. Playbooks and tools reference variables like `${INVENTORY.ai-master.ip}` which resolve at runtime from `inventory.json`. This means:

- IP changes require only a single update to `inventory.json`.
- No playbook edits are needed when network topology shifts.
- The `profile_infra.yaml` file defines *what* services run where, while `inventory.json` defines *where* they run.

### Raphael Control Plane Integration

The `lab-runner` module maintains a **tool registry** (`REGISTRY`) that maps tool names to metadata and descriptions. The `build_system_prompt()` function assembles context from:

1. Cluster 3-state architecture status (drift/synced per node).
2. Registered tool definitions and their descriptions.
3. Infrastructure profile data from `profile_infra.yaml`.

This gives Raphael full situational awareness of the homelab before any action is taken.

## Deployment & Wiring

### Execution Model

All provisioning changes flow through explicit Ansible playbook execution. The system enforces a **no-automatic-halt** policy — meaning the cluster never enters an undefined or paused state due to a failed or interrupted playbook run. Instead:

- Playbooks require **explicit approval** before execution.
- Failed runs leave nodes in their last-known-good state.
- Drift detection surfaces discrepancies for manual review rather than triggering automatic rollbacks.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — role-specific Ansible playbooks for each node type.
- **Inventory** — `inventory.json` as the dynamic host mapping.
- **Variables** — `profile_infra.yaml` for role and service definitions.
- **Documentation** — `ARCHITECTURE.md` as the canonical reference.

### Wiring Summary

| Component | Host | Function |
|:---|:---|:---|
| Ansible controller | `ai-master` | Executes playbooks against all nodes |
| Raphael control plane | `ai-master` | AI-driven orchestration & drift awareness |
| Drift detection | `ai-master` | Compares defined vs. detected state |
| GPU inference | `maynard-Z170N-Gaming-5` | Fast tactical tasks via `llama-server` |
| Deep reasoning | `agx-orin` | High-context analysis, RAG mirror |
| Sensory hub | `orin-nano` | STT/TTS, routing, vector DB, NFS |

### Operational Notes

- The control plane (`ai-master`) is stateless by design — it orchestrates but does not serve workloads.
- All four nodes are evaluated on every drift check cycle.
- Future roles (planned but not yet active) are tracked in the 3-state model, allowing pre-provisioning without disrupting current services.
- The `SKILLS.md` file in `lab-runner` references `profile_infra.yaml` for skill-to-role mappings, ensuring AI capabilities align with actual infrastructure assignments.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT/TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to text and text to spoken audio, respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Drift** | A state where the *defined* configuration (what should be) differs from the *detected* configuration (what actually is). |
| **SYNCED** | The opposite of drift — defined and detected states match perfectly. |
| **Cluster 3-State Model** | An architecture pattern tracking three states per node: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Control Plane** | The orchestrating node that manages and coordinates other nodes without serving heavy workloads itself. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Registry** | A mapping of available tools and their metadata, used by the system prompt builder to inform AI capabilities. |
| **Stateless** | A design principle where a component holds no persistent state between operations — it can be restarted or replaced without data loss. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:52 AM EST.*
