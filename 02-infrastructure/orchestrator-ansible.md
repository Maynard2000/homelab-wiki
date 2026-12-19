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

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration at runtime. For every host, it compares:

- **`roles.defined`** vs. **`roles.detected`** — what Ansible *says* should be installed vs. what is actually present.
- **`services.defined`** vs. **`services.detected`** — expected running services vs. observed state.

If either comparison diverges, the node is flagged `DRIFT`. When all match, it reports `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism feeds directly into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster health before executing any tool or playbook.

---

## Configuration & Components

### Core Repository Structure

| Component | Path / File | Purpose |
|:---|:---|:---|
| Playbook repo | `~/homelab-iac` | All Ansible playbooks & roles |
| Inventory | `inventory.json` | Host-to-IP mapping, connection vars |
| Infra profile | `profile_infra.yaml` | Role slots, service assignments |
| Architecture doc | `ARCHITECTURE.md` | Canonical reference for node roles |

### Dynamic Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables using the pattern `${INVENTORY.<hostname>.ip}`. This means:

1. A node's IP changes (DHCP renewal, re-cabling) → update `inventory.json` only.
2. All playbooks, roles, and service configs automatically resolve the new address on next run.
3. No playbook edits required — eliminating an entire class of stale-reference bugs.

### Role Slot Definitions

`profile_infra.yaml` is the authoritative definition of what each node *should* be doing. It declares:

- **Role slots** — the functional identity of each node (Control Plane, Sensory & RAG Hub, etc.).
- **Service assignments** — which systemd units or containers belong to each role.
- **Infrastructure profiles** — hardware-aware constraints (GPU availability, memory class).

The `lab-runner` Python tooling reads this file alongside `inventory.json` to build the 3-state comparison. The `roles` and `services` dictionaries within each node's config contain `defined`, `detected`, and `future` keys, enabling forward-looking planning (e.g., "this node is slated for role X in the next phase").

### Raphael Integration

The drift detection output is consumed by `build_system_prompt()` in `lab-runner/tools/__init__.py`. This function assembles the AI's context window with:

- Current cluster state (SYNCED/DRIFT per node).
- Available tools from the registry.
- Infrastructure topology summary.

This ensures Raphael never operates on stale assumptions about what's running where.

---

## Deployment & Wiring

### Execution Model

Ansible runs exclusively from `ai-master`. The workflow is:

1. **Edit** — Modify `profile_infra.yaml` or playbooks in `~/homelab-iac`.
2. **Validate** — Run `ansible-playbook --check` (dry-run) to preview changes.
3. **Execute** — Explicit playbook approval triggers the run. No automatic halts or unattended execution.

### Drift Check Procedure

To audit cluster state without making changes:

```bash
# From ai-master, within ~/homelab-iac
ansible-playbook audit.yml --check
```

The `lab-runner` tooling independently evaluates state by reading `inventory.json` and `profile_infra.yaml`, producing the 3-state report without requiring a full Ansible run.

### Key Design Constraints

- **No automatic halt** — The system never stops itself. All state changes are gated behind explicit human-approved playbook execution.
- **Stateless controller** — `ai-master` runs Raphael and Ansible but is not a workload target. Heavy inference runs on `maynard-Z170N-Gaming-5` and `agx-orin`.
- **Single source of truth** — `profile_infra.yaml` + `inventory.json` together define the entire desired state. No other file should contain node addresses or role assignments.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple machines using declarative YAML playbooks. |
| **DRIFT** | A status flag indicating that a node's actual configuration differs from what Ansible defines it should be. Signals that manual intervention or a playbook run is needed. |
| **SYNCED** | A status flag confirming that a node's detected state matches its defined state — everything is as expected. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: what roles are *defined* (desired), what roles are *detected* (actual), and what roles are *future* (planned). |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual hardware configuration. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where the model fetches relevant documents from a vector database before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing one machine to share directories over the network so other machines can read/write them as if local. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio into written text and vice versa. |
| **GPU inference** | Running AI model computations on a Graphics Processing Unit rather than a CPU, dramatically speeding up text generation. |
| **Systemd** | The init system and service manager on most Linux distributions; responsible for starting, stopping, and monitoring background services. |
| **Playbook** | An Ansible YAML file that declares a set of tasks to execute on target hosts — the unit of automation. |
| **Inventory** | Ansible's mapping of hostnames to connection details (

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:20 PM EST.*
