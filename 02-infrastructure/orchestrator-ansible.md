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

1. **Defined Roles** — what the node *should* be running according to `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running, discovered at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

When defined and detected roles or services diverge, the node is flagged `DRIFT`. When they match, it's `SYNCED`. This logic is implemented in the `lab-runner` tooling, which iterates over all nodes and compares `roles.defined` vs `roles.detected` and `services.defined` vs `services.detected` to produce a status line per host.

This drift detection feeds into the Raphael system prompt builder, ensuring the AI assistant always has an accurate, real-time picture of cluster state before executing any tool or recommendation.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Service Assignments by Node

- **`ai-master`**: `raphael-web` (control plane UI/API), Ansible controller role.
- **`orin-nano`**: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` (retrieval-augmented generation), Qdrant vector store, OtterWiki, NFS exports.
- **`maynard-Z170N-Gaming-5`**: `llama-server` for fast code and ops tasks (Tier-1 inference).
- **`agx-orin`**: `llama-server` for high-context deep reasoning, Qdrant/RAG mirror, vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no automatic halt** policy — meaning if a playbook fails mid-execution, it does not silently stop or freeze the cluster. Instead, failures surface as errors requiring manual review and re-run. This prevents partial-state lockouts.

### Playbook Repository

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for each role slot (control plane, sensory hub, inference tiers).
- Role definitions that map to `profile_infra.yaml` entries.
- Inventory references that resolve dynamically via `inventory.json`.

### Dynamic Address Resolution

No playbook contains hardcoded IPs. Instead, all host references use variable syntax like `${INVENTORY.<hostname>.ip}`. This means:

- IP changes only require updating `inventory.json`.
- Playbooks remain stable across network reconfigurations.
- New nodes can be added to inventory without modifying existing playbooks.

### Drift Detection Integration

The `lab-runner` Python tooling reads node state and produces structured drift reports. These reports are consumed by the Raphael system prompt builder (`build_system_prompt()`), which assembles tool descriptions and cluster state into the context window for AI-driven operations. The registry reloads on each invocation via `reload_registry()`, ensuring fresh state.

### Operational Flow

1. Update `profile_infra.yaml` or `inventory.json` to reflect desired state.
2. Run the relevant Ansible playbook from `ai-master`.
3. Post-run, drift detection compares defined vs detected state.
4. Any `DRIFT` flags indicate manual intervention needed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents from a vector store. |
| **NFS** | Network File System — a protocol allowing remote systems to access shared file storage over a network. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected running state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **NLP** | Natural Language Processing — the field of AI focused on understanding and generating human language. |
| **Playbook** | An Ansible file containing ordered tasks/roles to execute on target hosts. |
| **Inventory** | The Ansible configuration file listing target hosts and their connection parameters. |
| **Control Plane** | The management layer that orchestrates and monitors other nodes without running heavy workloads itself. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:50 AM EST.*
