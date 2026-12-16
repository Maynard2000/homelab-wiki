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
| `inventory.json` | Hostname-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** — what the profile says the node *should* be running.
- **`roles.detected`** — what the node is *actually* running.
- **`roles.future`** — planned or upcoming role changes.

If `defined` does not match `detected` (for either roles or services), the node is flagged as `DRIFT`. Otherwise it is `SYNCED`. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status report:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This means drift detection is **passive and continuous** — it surfaces in Raphael's context without requiring manual audits.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `profile_infra.yaml` file is the authoritative source for these assignments. Any service addition, removal, or migration is expressed as a change to this file, then applied via playbook execution.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a strict rule: **no automatic halt** — the system never stops itself. Instead, changes require explicit playbook approval before they take effect. This prevents runaway automation from destabilizing the cluster.

### Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables:

```yaml
${INVENTORY.<hostname>.ip}
```

This pattern ensures that if a node's IP changes (e.g., DHCP renewal), the playbooks continue to work without modification. The `inventory.json` file is the single point of truth for connectivity.

### Drift Detection Integration

The drift detection logic in `lab-runner/tools/__init__.py` reads from the same `inventory.json` and `profile_infra.yaml` files used by Ansible. This creates a unified view:

1. **Ansible** applies desired state (defined roles/services).
2. **`lab-runner`** reads both defined and detected state.
3. **Raphael** surfaces drift status in its system prompt context.

This three-layer approach means the homelab owner can see at a glance whether any node has drifted from its intended configuration, without running manual checks.

### Deployment Flow

1. Edit `profile_infra.yaml` to reflect desired role/service changes.
2. Update `inventory.json` if node addresses have changed.
3. Run the relevant Ansible playbook from `ai-master`.
4. Verify drift status via `lab-runner` output (nodes should show `SYNCED`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions. |
| **DRIFT** | A status flag indicating a node's actual configuration differs from its intended (defined) configuration. |
| **SYNCED** | A status flag indicating a node's actual configuration matches its intended configuration. |
| **Cluster 3-State Model** | The architecture pattern of tracking each node's *defined* roles, *detected* roles, and *future* roles to manage infrastructure state. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible configuration file (`inventory.json`) that lists all managed hosts and their connection details. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running heavy workloads. |
| **Stateless** | A design principle where a node does not persist workload state locally, making it easy to replace or rebuild. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:31 AM EST.*
