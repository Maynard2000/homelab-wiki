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
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** vs. **`roles.detected`** — what the node *should* be running versus what it *is* running.
- **`services.defined`** vs. **`services.detected`** — expected services versus active services.

If either comparison diverges, the node is flagged `DRIFT`. If both match, it is marked `SYNCED`. This check runs as part of the system prompt builder (`build_system_prompt`), meaning drift status is surfaced contextually whenever Raphael reasons about infrastructure state.

The drift detection logic iterates over all nodes in the inventory, extracts their `roles` and `services` dictionaries, and produces a structured status line per host:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds directly into Raphael's context window, enabling the AI to reason about cluster health without manual inspection.

### Role Slot Definitions

Role slots are declared in `profile_infra.yaml`. Each slot maps to exactly one active hostname and carries a set of responsibilities. The slot system decouples *what a node does* from *which hardware it runs on* — if `orin-nano` is replaced, you update the slot mapping in `profile_infra.yaml` and `inventory.json`, and all downstream references resolve correctly.

### Raphael Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. If a playbook detects an issue, it surfaces the problem but requires explicit human approval before any corrective action is taken. This prevents runaway automation from destabilizing the cluster.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than IP. For example:

- `${INVENTORY.ai-master.ip}` resolves to `ai-master`'s current address.
- `${INVENTORY.orin-nano.ip}` resolves to `orin-nano`'s current address.

This means IP reassignments (e.g., after DHCP lease changes or hardware swaps) require updating only `inventory.json` — no playbook edits needed.

### Drift Detection Integration

The drift detection tooling in `lab-runner/tools/__init__.py` runs as part of Raphael's context assembly. It reads the node inventory, evaluates 3-state alignment, and injects cluster status into the system prompt. This means:

1. **No separate monitoring daemon** is required for drift detection.
2. **Raphael is drift-aware** by default — it can reason about and report on cluster state divergence.
3. **Remediation is manual** — Raphael can identify drift but cannot auto-fix it; an Ansible playbook run is always required.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — Ansible YAML files defining provisioning tasks per node or role.
- **`inventory.json`** — the canonical host registry.
- **`profile_infra.yaml`** — role slot and service mapping definitions.
- **`ARCHITECTURE.md`** — living documentation of the infrastructure design.

All provisioning is idempotent by Ansible convention — re-running a playbook on an already-configured node produces no changes unless the desired state has drifted.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages systems using declarative YAML playbooks. Runs over SSH; no agent required on target nodes. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a vector store before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text (e.g., Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a node to mount and access files over the network as if they were local. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference workloads. |
| **ML** | Machine Learning — the field of AI focused on training models that learn patterns from data. |
| **Drift** | A state where a node's actual configuration diverges from its defined/intended configuration. Detected by comparing `defined` vs. `detected` roles and services. |
| **SYNCED** | A node whose defined and detected states match — no drift present. |
| **Idempotent** | An operation that produces the same result whether run once or multiple times. Ansible playbooks are designed to be idempotent. |
| **3-State Model** | The Cluster architecture pattern where each node tracks three role states: *defined* (intended), *detected* (actual), and *future

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:28 AM EST.*
