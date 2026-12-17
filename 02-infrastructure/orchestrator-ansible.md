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

### Core Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains the full Ansible project. Key configuration surfaces include:

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection variables |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the infrastructure profile declares a node *should* be running.
2. **Detected Roles** — what is *actually* detected on the node at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift logic is implemented in the `lab-runner` tooling. For each host, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either pair diverges, the node is flagged `DRIFT`; otherwise it is `SYNCED`. This produces a status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster state before executing any provisioning action.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context reasoning), Qdrant/RAG mirror, vision/ML |

Role slot definitions and service mappings live in `profile_infra.yaml`, which acts as the declarative contract between desired state and Ansible execution.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy — meaning the pipeline never silently stops or rolls back on its own. If a playbook encounters an error or a state mismatch, it surfaces the issue for manual review rather than halting infrastructure.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than IP. For example:

- `${INVENTORY.ai-master.ip}` resolves to the current IP of `ai-master`
- `${INVENTORY.orin-nano.ip}` resolves to the current IP of `orin-nano`

This means IP changes only require an update to `inventory.json` — no playbook edits are needed. The `profile_infra.yaml` file ties these resolved addresses to role and service definitions.

### Drift Detection Workflow

1. **Profile declaration** — `profile_infra.yaml` defines what each node should run.
2. **Runtime detection** — the system inspects each node's actual running services and roles.
3. **Comparison** — defined vs. detected states are compared per node.
4. **Status output** — each node is tagged `SYNCED` or `DRIFT`.
5. **Remediation** — if `DRIFT` is detected, an Ansible playbook run is required to reconcile.

### Integration with Raphael Control Plane

The drift detection output feeds directly into the Raphael AI assistant's system prompt via `build_system_prompt()` in `lab-runner/tools/__init__.py`. This gives Raphael contextual awareness of cluster state, enabling it to:

- Identify which nodes need attention
- Understand role assignments before suggesting changes
- Avoid acting on stale or incorrect infrastructure assumptions

The registry reload (`reload_registry()`) ensures that tool definitions and node state are current when a prompt is built.

### Operational Notes

- **Single control point**: All Ansible runs originate from `ai-master`. No other node acts as a controller.
- **Stateless controller**: `ai-master` does not run heavy workloads — it only hosts the control plane and IAC repository.
- **Explicit approval required**: No provisioning change executes without an explicit playbook invocation. This is a deliberate safety design.
- **No hardcoded references**: All addresses and specs are resolved dynamically, preventing stale configuration from creeping into playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that manages and provisions servers using declarative YAML playbooks. It pushes configuration to remote nodes over SSH. |
| **IAC** | Infrastructure as Code — the practice of managing and provisioning infrastructure (servers, networks, services) through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where a language model retrieves relevant documents from a knowledge base before generating a response, improving accuracy and grounding. |
| **NFS** | Network File System — a protocol that allows a machine to access files over a network as if they were on its local disk. Used here for shared storage across nodes. |
| **STT** | Speech-to-Text — the process of converting spoken audio into written text. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference and machine learning workloads. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicitly programmed rules. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) does not match its *detected* state (what it actually is). Signals that remediation is needed. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — no action required. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:33 PM EST.*
