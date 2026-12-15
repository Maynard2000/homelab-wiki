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

This feeds directly into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state. The tool registry (`REGISTRY`) is reloaded on every invocation via `reload_registry()`, ensuring the prompt always reflects current infrastructure.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `homelab-iac/inventory.json` | Hostname → IP mapping, connection details |
| `homelab-iac/profile_infra.yaml` | Role slots, service assignments, profiles |
| `homelab-iac/ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection, system prompt builder |
| `lab-runner/SKILLS.md` | Skill definitions referencing infra profiles |

### Dynamic Address Resolution

Addresses are never hardcoded. Playbooks and tools reference variables like `${INVENTORY.ai-master.ip}` which resolve at runtime from `inventory.json`. This means IP changes (DHCP renewals, re-addressing) require updating only the inventory file — no playbook edits needed.

### Stateless Controller Design

The `ai-master` node runs `raphael-web` (the Raphael control plane) and hosts the `homelab-iac` repository, but is not a workload target. This separation ensures that Ansible runs are never competing with production services for resources, and that the controller can be rebuilt or replaced without affecting cluster workloads.

## Deployment & Wiring

### Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **human-in-the-loop** gate:

1. **Detect** — `lab-runner` reads `profile_infra.yaml` and `inventory.json`, computes drift status per node.
2. **Report** — Drift status is injected into the Raphael system prompt so the AI is aware of discrepancies.
3. **Approve** — The operator reviews drift and explicitly triggers the relevant Ansible playbook. No automatic halt or automatic remediation occurs.
4. **Execute** — Ansible applies changes to target nodes via SSH using connection details from `inventory.json`.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — Role-specific Ansible playbooks for each node type.
- **`inventory.json`** — The dynamic host/address registry.
- **`profile_infra.yaml`** — Role slot definitions and service mappings.
- **`ARCHITECTURE.md`** — Living documentation of the cluster design.

### Integration with Lab Runner

The `lab-runner` Python package integrates with the provisioning layer by:

- Reading node configs from `profile_infra.yaml` at startup.
- Computing per-node drift status (`SYNCED` / `DRIFT`).
- Building the Raphael system prompt with current cluster state via `build_system_prompt()`.
- Supporting filtered tool loading via the `only_tools` parameter.

This means Raphael always knows the current state of the cluster and can reason about drift when advising on infrastructure changes.

### No Automatic Halt Policy

A critical design decision: the system **never automatically halts** infrastructure. If drift is detected, it is reported — but remediation requires explicit playbook execution by the operator. This prevents runaway automation from taking down services during unexpected state changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks over SSH. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) differs from its *detected* configuration (what it actually is). |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match — no action needed. |
| **Cluster 3-State Model** | The pattern of tracking each node's *defined roles* (intended), *detected roles* (actual), and *future roles* (planned) to manage infrastructure evolution. |
| **Raphael** | The AI control plane system running on `ai-master`, providing reasoning, routing, and infrastructure awareness. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT / TTS** | Speech-to-Text (converting audio to words) and Text-to-Speech (converting words to audio), respectively. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings — the backbone of RAG retrieval. |
| **GPU Inference** | Running a machine learning model (like an LLM) on a GPU to generate outputs, as opposed to training. |
| **System Prompt** | The initial instruction set given to an AI model at the start of a conversation, defining its behavior and context. |
| **Playbook** | An Ansible file containing a list of tasks to execute on target hosts, written in YAML. |
| **Stateless Controller** | A design where the Ansible control node holds no persistent workload state — it can be rebuilt without data loss. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:33 PM EST.*
