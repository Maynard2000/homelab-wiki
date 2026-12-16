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

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the `profile_infra.yaml` declares a node *should* be running.
2. **Detected Roles** — what the node is *actually* running (gathered via Ansible fact collection).
3. **Future Roles** — planned or staged role assignments not yet active.

Drift logic is implemented in the `lab-runner` tooling. For each host, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either comparison fails, the node is flagged `DRIFT`; otherwise it's `SYNCED`. This produces a status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This output feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI awareness of current cluster health.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection vars |
| `profile_infra.yaml` | Role slots, service assignments |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Raphael skill/tool definitions |

### Role Assignments by Node

- **`ai-master`** — Stateless control plane. Runs `raphael-web` and serves as the Ansible controller. No heavy workloads.
- **`orin-nano`** — Sensory hub. Hosts `raphael-router` (fast triage), STT/TTS services (`raphael-stt`, `raphael-tts`), Qdrant vector store with `raphael-rag`, OtterWiki, and NFS shares.
- **`maynard-Z170N-Gaming-5`** — Tier-1 fast inference. Runs `llama-server` for low-latency code and ops tasks.
- **`agx-orin`** — Tier-2 deep strategist. Runs `llama-server` for high-context reasoning, mirrors Qdrant/RAG, and handles vision/ML offload.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. Instead, any change to cluster state requires explicit playbook approval before execution. This prevents runaway automation from disrupting services.

### Variable Resolution

Playbooks reference nodes by hostname and resolve addresses dynamically:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
${INVENTORY.maynard-Z170N-Gaming-5.ip}
```

This eliminates hardcoded IPs. When a node's address changes, only `inventory.json` needs updating — all playbooks pick up the new value automatically.

### Drift Reporting Integration

The `lab-runner/tools/__init__.py` module loads the node registry via `reload_registry()` and generates cluster status sections. These sections are injected into Raphael's system prompt through `build_system_prompt()`, ensuring the AI always has current visibility into which nodes are `SYNCED` or `DRIFT`.

### Deployment Flow

1. **Define** desired state in `profile_infra.yaml`.
2. **Inventory** maps hostnames to IPs in `inventory.json`.
3. **Execute** Ansible playbooks from `ai-master` against target nodes.
4. **Verify** drift status — nodes report `SYNCED` or `DRIFT`.
5. **Remediate** — if `DRIFT`, re-run relevant playbooks with explicit approval.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — systems that learn patterns from data to make predictions. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating a node's actual state differs from its defined/desired state. |
| **SYNCED** | A status flag indicating a node's actual state matches its defined/desired state. |
| **Cluster 3-State Model** | An architecture pattern evaluating each node across defined roles, detected roles, and future roles to track infrastructure health. |
| **Stateless** | A design principle where a system doesn't retain session data between operations, making it easier to replicate or replace. |
| **`llama-server`** | A service running large language model inference, used on Tier-1 and Tier-2 nodes. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target systems. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:47 PM EST.*
