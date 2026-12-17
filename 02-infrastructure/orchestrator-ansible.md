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

### Core Repository Structure

The `homelab-iac` repository contains the Ansible playbooks, inventory definitions, and infrastructure profiles that govern the entire cluster. Key components include:

- **`inventory.json`** — The authoritative hostname-to-IP mapping. Every node in the cluster is listed here with its connection details. This file is the single point of truth for addressing; no playbook should ever contain a hardcoded IP.
- **`profile_infra.yaml`** — Defines the role slot assignments, service mappings, and infrastructure profiles for each node. This is where you declare what a node *should* be running.
- **`ARCHITECTURE.md`** — Documents the cluster topology, role slot definitions, and the 3-state model used for drift detection.

### The Cluster 3-State Model

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — What the node is declared to do, as specified in `profile_infra.yaml`.
2. **Detected Roles** — What the node is actually running, discovered at runtime.
3. **Future Roles** — Planned or upcoming role assignments not yet active.

When defined and detected roles or services diverge, the node is flagged as `DRIFT`. When they match, the node is `SYNCED`. This model is implemented in the `lab-runner` tooling, which iterates over all nodes and compares their `roles.defined` vs. `roles.detected` and `services.defined` vs. `services.detected` fields to produce a status report.

### Drift Detection Logic

The drift detection code walks each node's configuration dictionary, extracts the `roles` and `services` sub-dictionaries, and performs a direct comparison:

- If `roles.defined ≠ roles.detected` **or** `services.defined ≠ services.detected` → **`DRIFT`**
- Otherwise → **`SYNCED`**

This produces a per-node status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This output feeds into the Raphael system prompt builder, giving the AI assistant real-time awareness of cluster state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Declare intent** — Update `profile_infra.yaml` with desired role/service assignments.
2. **Update inventory** — Ensure `inventory.json` reflects current hostnames and IPs.
3. **Run playbook** — Execute the relevant Ansible playbook from the `~/homelab-iac` directory on `ai-master`.
4. **Verify state** — The 3-state model detects whether the run achieved `SYNCED` or left `DRIFT`.

### No Automatic Halt Policy

A critical design principle: the system **never automatically halts**. If a playbook detects a problem or drift, it does not stop the cluster or refuse to proceed. Instead, changes require **explicit Ansible playbook approval** — a human must review and approve before any destructive or state-changing action is applied. This prevents cascading failures from automated remediation gone wrong.

### Dynamic Address Resolution

All playbooks reference node addresses through inventory variables rather than literals. For example:

- `${INVENTORY.ai-master.ip}` resolves to `ai-master`'s current IP.
- `${INVENTORY.orin-nano.ip}` resolves to `orin-nano`'s current IP.

This means if a node's IP changes (e.g., DHCP renewal), you only update `inventory.json` — every playbook and reference automatically picks up the new address. No grep-and-replace across playbooks is needed.

### Integration with Raphael Control Plane

The `lab-runner` tooling integrates with the Ansible state by reading node configurations and building a system prompt that includes the Cluster 3-State Architecture summary. This prompt is injected into Raphael's context, allowing the AI assistant to reason about cluster health, identify drifted nodes, and suggest corrective playbooks — all grounded in the actual infrastructure state rather than assumptions.

### Repository as Single Source of Truth

The `~/homelab-iac` repository on `ai-master` is the canonical source for all infrastructure definitions. Any change to the cluster — adding a node, reassigning a role, updating a service — must be committed here first. This ensures version history, auditability, and the ability to roll back to any previous infrastructure state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring, provisioning, and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) does not match its *detected* configuration (what it actually is). Signals that a playbook run is needed. |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match — the node is in its desired state. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a knowledge base before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a node to mount and access files stored on a remote server over the network. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:07 AM EST.*
