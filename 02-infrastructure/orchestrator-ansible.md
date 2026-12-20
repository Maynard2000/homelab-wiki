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

The drift detection logic lives in `lab-runner/tools/__init__.py`. For every node in the inventory, the system compares:

- **`roles.defined`** vs. **`roles.detected`** — what Ansible *thinks* should be installed versus what is actually running.
- **`services.defined`** vs. **`services.detected`** — expected service state versus live service state.

If either comparison diverges, the node is flagged `DRIFT`. If both match, it's `SYNCED`. This produces a structured report per node:

```
- hostname [DRIFT]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This report feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of infrastructure state. The registry is reloaded on demand via `reload_registry()`, and the prompt can be scoped to specific tools via the `only_tools` parameter.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & system prompt builder |
| `lab-runner/SKILLS.md` | Skill definitions referencing infra profiles |

### Stateless Controller Principle

The `ai-master` node runs `raphael-web` (the Raphael control plane) and the `homelab-iac` repository, but is not a workload target. This separation ensures that Ansible runs are never competing for resources with inference or storage workloads on the same node. The controller is purely an orchestration point.

---

## Deployment & Wiring

### Playbook Execution Model

Ansible playbooks in `~/homelab-iac` are executed manually or on-demand from `ai-master`. The design enforces a **no-automatic-halt** policy: infrastructure changes are never triggered by automated monitoring or drift detection alone. Drift is *reported*, but remediation requires explicit playbook approval.

### Address Resolution Flow

1. **`inventory.json`** provides the base hostname → IP mapping.
2. **`profile_infra.yaml`** assigns role slots and service profiles to each host.
3. Playbooks reference variables like `${INVENTORY.orin-nano.ip}` rather than raw IPs.
4. At runtime, Ansible resolves these variables, eliminating stale-reference risk.

### Drift Reporting Integration

The drift detection module (`lab-runner/tools/__init__.py`) iterates over all nodes in the inventory, evaluates their 3-state role/service data, and appends a structured status section to the system prompt. This means every interaction with Raphael includes current infrastructure awareness — the AI knows which nodes are `SYNCED` and which are `DRIFT` without needing to query the cluster live.

### Deployment Checklist

- **Control plane setup**: Ensure `ai-master` has `raphael-web` and `homelab-iac` cloned.
- **Inventory sync**: Verify `inventory.json` reflects current node IPs.
- **Profile validation**: Confirm `profile_infra.yaml` role slots match physical hardware assignments.
- **Drift baseline**: Run initial playbook to establish `SYNCED` state across all nodes.
- **No auto-remediation**: Confirm no cron jobs or hooks auto-trigger playbooks on drift detection.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected/actual state. |
| **SYNCED** | A status flag indicating that a node's defined configuration matches its detected/actual state. |
| **3-State Model** | The architecture pattern tracking each node's *defined* roles, *detected* roles, and *future* roles. |
| **Playbook** | An Ansible file containing ordered tasks and configurations to apply to target hosts. |
| **Registry** | In this context, the internal catalog of available tools and skills that Raphael can invoke. |
| **Control Plane** | The orchestration layer responsible for managing and coordinating other nodes, not running workloads itself. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:20 AM EST.*
