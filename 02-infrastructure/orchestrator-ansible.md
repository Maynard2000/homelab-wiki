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

| State | Meaning |
|:---|:---|
| **Defined** | Roles declared in `profile_infra.yaml` |
| **Detected** | Roles actually running on the node |
| **Future** | Planned roles not yet deployed |

When `defined` roles diverge from `detected` roles — or when defined services don't match detected services — the node is flagged `DRIFT`. When they align, the node is `SYNCED`. This logic is implemented in the `lab-runner` tooling, which iterates over all nodes in the inventory, compares role and service dictionaries, and emits a status line per host.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) each run `llama-server` instances tuned for their tier — fast tactical inference versus high-context deep reasoning. The `agx-orin` additionally mirrors Qdrant/RAG and handles vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy: the controller never pauses or stops services without operator approval. This means:

1. **Manual trigger** — the operator initiates a playbook run targeting specific hosts or the full inventory.
2. **Drift assessment** — the 3-state model compares defined vs. detected roles before applying changes.
3. **Idempotent application** — playbooks converge nodes toward their defined state without destructive side effects.

### Dynamic Address Resolution

No playbook contains hardcoded IPs. Instead, all references use inventory variable syntax:

```
${INVENTORY.<hostname>.ip}
```

This pattern appears throughout `profile_infra.yaml` and ensures that if a node's IP changes (e.g., DHCP renewal), only `inventory.json` needs updating — all downstream playbooks and service configs resolve the new address automatically.

### Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for each role slot (control plane, sensory hub, GPU tiers)
- Role definitions consumed by `profile_infra.yaml`
- Inventory files that feed the drift detection logic

The `lab-runner` Python tooling reads the inventory, evaluates drift, and builds system prompts that include the current cluster state — bridging the provisioning layer with the Raphael AI control plane.

### Operational Notes

- The control plane (`ai-master`) is stateless by design — it orchestrates but doesn't serve workloads.
- GPU inference nodes run `llama-server` directly on bare metal for maximum throughput.
- NFS on `orin-nano` provides shared storage across the cluster.
- All role and service definitions are declarative — the system converges rather than executes imperative commands.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where the model fetches relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing one machine to share files/directories with others over the network. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **ML** | Machine Learning — systems that learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's declared configuration doesn't match what's actually running. |
| **SYNCED** | A status flag indicating that a node's declared configuration matches its actual running state. |
| **Idempotent** | A property where running an operation multiple times produces the same result as running it once — no side effects on repeat. |
| **Bare-metal** | Running software directly on physical hardware without a hypervisor or container abstraction layer. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **3-State Model** | The provisioning pattern evaluating each node's defined roles, detected roles, and future/planned roles. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:06 PM EST.*
