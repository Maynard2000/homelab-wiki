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

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** versus **detected** state across two dimensions:

- **Roles** — what services a node is *supposed* to run vs. what it *actually* runs.
- **Services** — declared service bindings vs. live service state.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is `SYNCED`. This evaluation produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This output feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster health and role alignment.

### Role Slot Definitions

Role slots are declared in `profile_infra.yaml` and map to specific hostnames. Each slot defines:

- **Defined roles** — the intended service set for that node.
- **Detected roles** — what the node currently reports running.
- **Future roles** — planned additions or migrations not yet applied.

The `orin-nano` node, for example, carries the richest role set: fast triage routing (`raphael-router`), speech-to-text and text-to-speech (`raphael-stt`/`raphael-tts`), vector database and RAG pipeline (`raphael-rag` with Qdrant), OtterWiki, and NFS exports.

### Stateless Controller Principle

`ai-master` runs only the Raphael control plane and the Ansible controller. It does **not** host GPU inference, vector databases, or media processing. This keeps the control plane lightweight and ensures that Ansible runs are never competing for resources with production workloads on the same node.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **manual approval gate**:

1. **Define** — Update `profile_infra.yaml` or `inventory.json` with desired state changes.
2. **Plan** — Run the relevant Ansible playbook in check/dry-run mode.
3. **Approve** — Explicitly trigger the playbook execution. No automatic halt or auto-apply occurs.
4. **Verify** — The 3-state drift detector confirms `SYNCED` status post-deployment.

### Inventory Variable Resolution

Playbooks reference nodes by hostname using variable interpolation:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
${INVENTORY.maynard-Z170N-Gaming-5.ip}
```

This pattern ensures that if a node's IP changes (e.g., DHCP renewal), only `inventory.json` needs updating — playbooks remain untouched.

### Drift Detection Integration

The drift detection logic lives in `lab-runner/tools/__init__.py`. On each evaluation cycle, it:

1. Loads the node registry from `profile_infra.yaml`.
2. Iterates all nodes, comparing `roles.defined` vs `roles.detected` and `services.defined` vs `services.detected`.
3. Outputs per-node status lines with `DRIFT` or `SYNCED` flags.
4. Feeds results into the Raphael system prompt for AI-aware infrastructure monitoring.

### Key Design Constraints

- **No hardcoded IPs** — all addresses resolve from `inventory.json`.
- **No automatic halt** — changes require explicit playbook approval.
- **Single source of truth** — `homelab-iac` is the canonical repo; no ad-hoc manual changes to node configs outside of Ansible.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that manages and provisions servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing server configs through version-controlled code rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where the model fetches relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing one machine to share files/directories with others over the network. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **Drift** | A state mismatch where a node's actual configuration differs from its declared/intended configuration. |
| **SYNCED** | Status indicating a node's defined and detected states match — no drift present. |
| **3-State Model** | The pattern of tracking each node's *defined* roles, *detected* roles, and *future* roles to catch drift early. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target nodes. |
| **Control Plane** | The lightweight node responsible for orchestration and management, not heavy workloads. |
| **LLM** | Large Language Model — the AI model class powering inference tasks like code generation and reasoning. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:35 PM EST.*
