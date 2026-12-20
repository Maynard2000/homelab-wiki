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

1. **Defined Roles** — what the node *should* be running, as declared in `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running, discovered at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift detection is implemented in the `lab-runner` tooling. For each host, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either comparison fails, the node is flagged `DRIFT`; otherwise it's marked `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds directly into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of infrastructure state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing infra profiles |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) both run `llama-server` but at different tiers — fast tactical inference versus high-context deep reasoning. The `agx-orin` additionally mirrors Qdrant/RAG and handles vision/ML offload.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller lives at `~/homelab-iac` on `ai-master`. All playbooks reference nodes by hostname variable rather than raw IP, pulling from `inventory.json` at runtime. This means:

- **No hardcoded IPs** anywhere in playbooks or role definitions.
- **No automatic halt** — the system never stops itself; all changes require explicit playbook execution approval.
- **Dynamic spec resolution** — hardware details and addresses are looked up, not stored.

### Playbook Execution Flow

1. **Inventory Load** — Ansible reads `inventory.json` to resolve hostnames to connection targets.
2. **Profile Merge** — `profile_infra.yaml` is loaded to determine each node's defined roles and services.
3. **Drift Check** — The 3-state comparison runs, flagging any `DRIFT` nodes.
4. **Role Application** — Ansible applies roles to bring detected state in line with defined state.
5. **Status Report** — Updated state is fed back into the Raphael system prompt for awareness.

### Integration with Raphael Control Plane

The `lab-runner` Python tooling (`tools/__init__.py`) loads the node registry via `reload_registry()`, iterates over all nodes, and generates the Cluster 3-State Architecture section that appears in Raphael's system prompt. This creates a tight feedback loop: Ansible provisions infrastructure → drift detection reports state → Raphael's AI context updates → future provisioning decisions are informed by current reality.

### Wiring Summary

| Component | Location | Function |
|:---|:---|:---|
| Ansible controller | `ai-master` (`~/homelab-iac`) | Orchestrates all provisioning |
| Inventory source | `inventory.json` | Host-to-IP resolution |
| Role definitions | `profile_infra.yaml` | Declares desired state |
| Drift engine | `lab-runner/tools/` | Compares defined vs. detected |
| Raphael prompt | `build_system_prompt()` | Injects infra state into AI |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing one machine to share files/directories with other machines over the network. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit rules. |
| **IaC** | Infrastructure as Code — managing server configurations through code files rather than manual setup. |
| **DRIFT** | A status flag meaning a node's actual running state doesn't match its declared desired state. |
| **SYNCED** | A status flag meaning a node's actual state matches its declared desired state — no drift. |
| **Cluster 3-State Model** | The provisioning pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target hosts. |
| **Role** | In Ansible, a reusable bundle of tasks, variables, and configuration applied to a host. |
| **System Prompt** | The initial instruction set given to an AI model that defines its context, capabilities, and current knowledge. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG retrieval. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:51 AM EST.*
