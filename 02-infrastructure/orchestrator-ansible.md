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

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running (discovered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift logic is implemented in the `lab-runner` tooling. For each host, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either pair diverges, the node is flagged `DRIFT`; otherwise it is marked `SYNCED`. This produces a status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism ensures the homelab owner always has an at-a-glance view of infrastructure health without manual auditing.

### Raphael Control Plane Integration

The `raphael-web` service runs on `ai-master` and acts as the Raphael brain. The `lab-runner` tooling builds system prompts by pulling from a tool registry (`REGISTRY`) and injecting live cluster state — including the 3-State architecture summary — so Raphael always reasons against current infrastructure reality, not stale documentation.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **no-automatic-halt** policy: the system never stops or rolls back on its own. Instead, any change — whether a new service deployment, role reassignment, or IP update — requires explicit playbook approval before execution. This prevents accidental outages while still allowing rapid iteration.

### Dynamic Address Resolution

Playbooks reference nodes by hostname and resolve addresses at runtime:

```yaml
# Example variable reference pattern
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
```

This means `inventory.json` is the only file that needs updating when a node's IP changes. All playbooks, role assignments, and service configurations pick up the new address automatically.

### Drift Check Workflow

1. `lab-runner` reads node configuration from the registry.
2. For each host, it compares defined vs. detected roles and services.
3. It generates a status report with `DRIFT` or `SYNCED` flags.
4. This report is injected into Raphael's system prompt via `build_system_prompt()`, giving the AI real-time infrastructure awareness.

### Repository Structure

The `homelab-iac` repository lives at `~/homelab-iac` on `ai-master`. It contains:

- Ansible playbooks for provisioning and configuration management.
- `inventory.json` for host-to-address mapping.
- `profile_infra.yaml` for role and service definitions.
- `ARCHITECTURE.md` as the canonical architecture document.

The `lab-runner` tooling (separate from `homelab-iac`) provides the drift detection and Raphael integration layer, reading from the same infrastructure definitions to maintain consistency between provisioning state and AI awareness.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring, provisioning, and managing infrastructure using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to learn patterns from data. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible concept of a file or list defining which hosts exist and how to connect to them. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings, commonly paired with RAG systems. |
| **`llama-server`** | A server application that runs large language models locally for inference, used on GPU-equipped nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:22 PM EST.*
