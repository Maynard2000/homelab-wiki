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

The `lab-runner` tooling reads the cluster state and compares each node's **defined** roles and services against **detected** roles and services. The comparison is straightforward:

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

This feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state. The `lab-runner` registry (`REGISTRY`) is reloaded on demand via `reload_registry()`, and individual tools can be filtered through the `only_tools` parameter.

### Key Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |
| `lab-runner/tools/__init__.py` | Drift detection, system prompt builder |
| `lab-runner/SKILLS.md` | Skill definitions referencing `profile_infra.yaml` |

### Dynamic Address Resolution

Addresses are never hardcoded. Playbooks reference variables like `${INVENTORY.ai-master.ip}`, which resolve at runtime from `inventory.json`. This means IP changes (DHCP renewals, re-addressing) require updating only the inventory file — no playbook edits needed.

### Stateless Controller Principle

The `ai-master` node runs `raphael-web` and the Ansible controller but is deliberately kept free of heavy workloads. This separation ensures that provisioning operations are never competing for resources with inference or storage tasks, and that the control plane remains responsive even during large-scale reconfiguration.

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs. The system enforces a **no automatic halt** policy — meaning if a playbook detects an issue mid-run, it does not silently stop. Instead, it surfaces the problem and requires operator intervention or explicit approval to proceed. This prevents partial-state corruption where some nodes are updated and others are left behind.

### Playbook Flow

1. **Inventory load** — Ansible reads `inventory.json` to discover all target hosts and their connection parameters.
2. **Profile resolution** — `profile_infra.yaml` is parsed to determine which roles and services each node should carry.
3. **Drift check** — The `lab-runner` comparison logic evaluates defined vs. detected state across all nodes.
4. **Role application** — Playbooks apply only the deltas needed to move from detected state to defined state.
5. **Verification** — Post-run, detected state is re-evaluated to confirm `SYNCED` status.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

### Integration with Raphael

The `lab-runner` tools are registered in a central `REGISTRY` and exposed to the Raphael AI through `build_system_prompt()`. This allows the AI to query cluster state, understand drift conditions, and reason about infrastructure changes — all grounded in the same `inventory.json` and `profile_infra.yaml` that Ansible uses. The `SKILLS.md` file references `profile_infra.yaml` directly, ensuring skill definitions stay in sync with infrastructure profiles.

### Operational Notes

- **No hardcoded IPs anywhere.** All references use `${INVENTORY.<hostname>.ip}` variable syntax.
- **Drift is informational, not blocking.** A `DRIFT` status triggers awareness but does not halt operations.
- **The `lab-runner` registry reloads on demand**, so tool additions or changes take effect without restarting the control plane.
- **Future roles** are tracked per node, allowing planned migrations to be encoded before actual service deployment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where the model fetches relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, widely used for AI inference. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its actually detected configuration. |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match. |
| **Cluster 3-State Model** | An architecture pattern where each node tracks three states: what roles are *defined* (intended), what roles are *detected* (actual), and what roles are *future* (planned). |
| **REGISTRY** | A central dictionary in `lab-runner` that maps tool names to their metadata and descriptions, used to build the AI's system prompt. |
| **Playbook** | An Ansible file (YAML) that defines a set of tasks to execute on target hosts. |
| **Stateless Controller

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:21 AM EST.*
