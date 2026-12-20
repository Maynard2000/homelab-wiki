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

The provisioning system evaluates each node against three state dimensions:

| State Dimension | Description |
|:---|:---|
| **Defined Roles** | Roles declared in `profile_infra.yaml` |
| **Detected Roles** | Roles actually running on the node |
| **Future Roles** | Planned or upcoming role assignments |

When `defined` and `detected` diverge — for either roles or services — the node is flagged `DRIFT`. When they match, the node is `SYNCED`. This check is implemented in the `lab-runner` tooling, which iterates over all nodes in the inventory, compares `cfg["roles"]` and `cfg["services"]` dictionaries, and emits a status line per host:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This drift report feeds into the Raphael control plane's system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of infrastructure state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

The `profile_infra.yaml` file is the authoritative definition of what each node *should* be doing. It defines role slots (e.g., "Control Plane", "Sensory & RAG Hub") and maps them to specific hostnames and service bundles. The `inventory.json` file handles the networking layer — IP addresses, SSH connection parameters, and group membership.

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) run `llama-server` instances tuned for their respective tiers — fast tactical inference versus deep strategic reasoning. The `agx-orin` additionally mirrors Qdrant/RAG and handles vision/ML offload tasks.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy: the controller never pauses or blocks execution waiting for confirmation mid-playbook. Instead, changes are staged in the `homelab-iac` repository and applied via deliberate playbook invocations.

### Variable Resolution

Playbooks reference node addresses exclusively through inventory variables rather than hardcoded values:

- `${INVENTORY.ai-master.ip}` — resolves to `ai-master`'s current IP
- `${INVENTORY.orin-nano.ip}` — resolves to `orin-nano`'s current IP
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` — resolves to the Tier-1 GPU node
- `${INVENTORY.agx-orin.ip}` — resolves to the Tier-2 GPU node

This pattern ensures that if a node's IP changes (DHCP renewal, network reconfiguration), only `inventory.json` needs updating — no playbook edits required.

### Drift Detection Workflow

1. **Define** desired state in `profile_infra.yaml` (roles, services per node).
2. **Detect** actual state on each node via Ansible fact-gathering or the `lab-runner` tooling.
3. **Compare** defined vs. detected — emit `DRIFT` or `SYNCED` status.
4. **Remediate** by running targeted playbooks to reconcile any `DRIFT` nodes.

The `lab-runner` Python tooling (`tools/__init__.py`) automates steps 2–3: it loads the node registry via `reload_registry()`, iterates all hosts, and produces a structured drift report that feeds into the Raphael system prompt for AI-assisted decision-making.

### Integration with Raphael Control Plane

The drift detection output is consumed by `build_system_prompt()` in the `lab-runner` package. This function assembles the AI assistant's context window, including the Cluster 3-State architecture summary. This means Raphael always knows the current infrastructure state and can reason about provisioning decisions with full awareness of what's defined versus what's actually running.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing one machine to share files/directories with other machines over the network. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to written text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG retrieval. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration doesn't match its *detected* (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | The architecture pattern of tracking each node's defined roles, detected roles, and future roles simultaneously. |
| **Playbook** | An Ansible file (YAML) containing a list of tasks/roles to execute on target hosts. |
| **Inventory** | The Ansible configuration file listing all managed hosts, their addresses, and group memberships. |
| **Control Plane** | The node responsible for orchestration and management — here, `ai-master` running the Ansible controller and Raphael web interface. |
| **llama-server** | A lightweight server

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:35 AM EST.*
