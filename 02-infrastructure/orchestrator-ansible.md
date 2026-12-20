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

The provisioning system evaluates each node against three role dimensions:

1. **Defined Roles** — what the node *should* be running according to `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running, discovered at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed programmatically. The `lab-runner` tooling compares `cfg["roles"]["defined"]` against `cfg["roles"]["detected"]` (and likewise for `services`). If either pair diverges, the node is flagged `DRIFT`; otherwise it reports `SYNCED`. This produces a structured status line per host:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of infrastructure state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing infra profiles |

### Service Assignments by Node

- **`ai-master`**: `raphael-web` (Raphael control plane), Ansible controller role.
- **`orin-nano`**: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, NFS exports.
- **`maynard-Z170N-Gaming-5`**: `llama-server` for fast code and ops tasks (Tier-1 GPU inference).
- **`agx-orin`**: `llama-server` for high-context deep reasoning, Qdrant/RAG mirror, vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no automatic halt** policy — meaning the provisioning pipeline never stops itself on error or ambiguity. Instead, changes require manual playbook approval before execution, preventing unintended cluster-wide disruptions.

### Dynamic Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

These resolve at runtime from `inventory.json`, making the system resilient to DHCP changes or hardware swaps.

### Drift Reporting Integration

The drift detection logic lives in `lab-runner/tools/__init__.py`. On each invocation, `reload_registry()` refreshes the tool registry, and `build_system_prompt()` assembles the current cluster state into the Raphael system prompt. This ensures the AI assistant always operates with up-to-date infrastructure awareness — knowing which nodes are `SYNCED` and which have drifted from their defined state.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for provisioning and configuring each node.
- Role definitions that map to the Cluster 3-State model.
- Integration with `profile_infra.yaml` for declarative role assignment.

Changes to infrastructure state are made by editing the declarative files (`inventory.json`, `profile_infra.yaml`) and then running the appropriate playbook. This GitOps-adjacent approach keeps all infrastructure state version-controlled and auditable.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **DRIFT** | Status flag indicating a node's actual state diverges from its defined/intended state. |
| **SYNCED** | Status flag indicating a node's actual state matches its defined/intended state. |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference. |
| **IP** | Internet Protocol — the addressing system (e.g., `192.168.x.x`) used to identify devices on a network. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that retrieves relevant documents before generating responses. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using exactly three letters. |
| **YAML** | "YAML Ain't Markup Language" — a human-readable data format used for configuration files. |
| **Cluster 3-State Model** | The provisioning pattern where each node tracks defined roles, detected roles, and future roles to detect and manage drift. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:25 PM EST.*
