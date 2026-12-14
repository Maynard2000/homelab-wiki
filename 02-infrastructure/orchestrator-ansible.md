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

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and compares each node's **defined** roles and services against its **detected** roles and services. The comparison is straightforward:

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

This feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state. The tool registry (`REGISTRY`) is reloaded on every invocation via `reload_registry()`, ensuring the prompt always reflects current infrastructure.

### Key Files

| File | Location | Purpose |
|:---|:---|:---|
| `inventory.json` | `~/homelab-iac` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | `~/homelab-iac` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | `~/homelab-iac` | Canonical architecture documentation |
| `__init__.py` | `lab-runner/tools/` | Drift detection, system prompt builder |
| `SKILLS.md` | `lab-runner/` | Skill definitions referencing infra profiles |

### Dynamic Address Resolution

Addresses are never hardcoded. Playbooks and tools reference variables like `${INVENTORY.ai-master.ip}`, which resolve at runtime from `inventory.json`. This means:

- IP changes require only a single update to `inventory.json`.
- No playbook edits are needed when network topology shifts.
- The `profile_infra.yaml` file defines *what* a node does; `inventory.json` defines *where* it is.

### Raphael Integration

The `lab-runner` package builds a system prompt that includes the full Cluster 3-State architecture summary. This prompt is assembled by `build_system_prompt()`, which iterates the tool registry and formats each tool's name and description. The drift detection output is embedded directly into the prompt context, allowing Raphael to reason about infrastructure state conversationally.

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs on `ai-master`. The design enforces a **no-automatic-halt** policy — the system never stops itself. If a node drifts from its defined state, the system flags it but does not auto-remediate. An operator must review the drift and explicitly run the appropriate playbook.

### Workflow

1. **Define** desired state in `profile_infra.yaml` (roles, services, future slots).
2. **Map** physical addresses in `inventory.json`.
3. **Run** Ansible playbooks from `~/homelab-iac` on `ai-master` to push configuration to targets.
4. **Verify** drift status via `lab-runner` tooling — check for `SYNCED` vs `DRIFT` per node.
5. **Iterate** — update YAML/JSON as infrastructure evolves, re-run playbooks.

### Safety Constraints

- No automatic halt or auto-remediation — all changes are operator-initiated.
- The control plane (`ai-master`) remains stateless; it orchestrates but does not run heavy workloads.
- All address references use variable interpolation, eliminating stale-IP bugs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag meaning a node's *defined* configuration doesn't match what's actually *detected* running on it. |
| **SYNCED** | A status flag meaning a node's defined and detected configurations match — everything is as expected. |
| **Cluster 3-State Model** | A pattern where each node tracks three states: *defined* (what it should be), *detected* (what it is), and *future* (planned changes). |
| **Raphael** | The AI control plane running on `ai-master`, providing conversational infrastructure awareness and reasoning. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT / TTS** | Speech-to-Text (converting voice to text) and Text-to-Speech (converting text to voice). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **Playbook** | An Ansible file (YAML) that describes a set of tasks to automate on target machines. |
| **System Prompt** | The initial instruction set given to an AI model that defines its behavior, context, and available tools. |
| **No-Automatic-Halt** | A design principle ensuring the system never self-terminates or blocks — all interventions are explicit and operator-driven. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:44 PM EST.*
