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
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The `lab-runner` tooling reads node configuration and evaluates drift programmatically. For each host, it compares:

- **`roles.defined`** vs. **`roles.detected`** — what Ansible declares vs. what's actually running.
- **`services.defined`** vs. **`services.detected`** — declared services vs. live services.

If either pair diverges, the node is flagged `DRIFT`. If both match, it's `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism feeds into the Raphael control plane's system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state.

### Role Slot Details

| Role Slot | Hostname | Key Services |
|:---|:---|:---|
| Control Plane | `ai-master` | `raphael-web`, Ansible |
| Sensory & RAG Hub | `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | `llama-server` (fast code/ops) |
| Tier-2 Deep Strategist | `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `profile_infra.yaml` file is the authoritative definition of which services belong to which role slot. Changes to service assignments are made here first, then propagated via Ansible runs.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The design principle is **no automatic halt** — the system never stops itself; instead, it flags drift and requires human-approved playbook execution to reconcile.

**Workflow:**

1. **Define** — Update `profile_infra.yaml` with desired role/service state.
2. **Plan** — Run Ansible playbook to preview changes (dry-run).
3. **Execute** — Approve and run the playbook against target nodes.
4. **Verify** — Drift detection confirms `SYNCED` state post-run.

### Dynamic Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
${INVENTORY.maynard-Z170N-Gaming-5.ip}
```

These resolve at runtime from `inventory.json`, meaning a node's IP can change (DHCP renewal, network reconfiguration) without any playbook modification.

### Integration with Raphael Control Plane

The `lab-runner` Python tooling (`tools/__init__.py`) loads the node registry via `reload_registry()` and builds structured context for the Raphael AI. This includes the Cluster 3-State architecture summary, which is injected into the system prompt so Raphael always knows current cluster health and role assignments.

### Key Design Constraints

- **Stateless controller**: `ai-master` runs orchestration, not workloads.
- **Single source of truth**: `homelab-iac` repo is the only place infrastructure state is defined.
- **Explicit approval**: No playbook runs automatically; all changes are human-gated.
- **Dynamic resolution**: Zero hardcoded IPs — everything flows from `inventory.json`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A state flag indicating that a node's defined configuration (what it *should* be) differs from its detected state (what it *actually* is). |
| **SYNCED** | A state flag indicating a node's defined and detected states match — no action needed. |
| **Cluster 3-State Model** | The architecture pattern where each node tracks three states: defined roles (desired), detected roles (actual), and future roles (planned). |
| **NFS** | Network File System — a protocol for accessing files over a network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where retrieved documents augment the model's context for better answers. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting audio to text and text to audio, respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **Playbook** | An Ansible file (YAML) that defines a set of tasks to execute on target hosts. |
| **Inventory** | Ansible's mapping of hostnames to connection details (IPs, credentials, groups). |
| **Stateless** | A design principle where a component holds no persistent session data between operations — it can be restarted or replaced without losing state. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:32 AM EST.*
