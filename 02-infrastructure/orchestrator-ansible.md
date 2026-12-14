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

## Configuration & Components

### Inventory & Profile Files

The two-file pattern is the backbone of dynamic configuration:

**`inventory.json`** provides the Ansible inventory — a JSON structure mapping each hostname to its IP address, SSH connection details, and group membership. Playbooks reference hosts by variable (e.g., `${INVENTORY.ai-master.ip}`) rather than literal addresses, so a node swap or IP change requires only a single-file edit.

**`profile_infra.yaml`** declares each node's **role slots** and **service assignments**. Each node entry carries a `roles` block (with `defined`, `detected`, and `future` sub-keys) and a `services` block listing which Raphael components run on that node. The drift-detection logic in `lab-runner/tools/__init__.py` compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`; any mismatch produces a `DRIFT` flag in the system prompt context.

### Drift Detection

The `lab-runner` tooling reads `profile_infra.yaml` at runtime and builds a **Cluster 3-State Architecture** summary injected into the Raphael system prompt. Each node is rendered as:

```
- hostname [SYNCED|DRIFT]: defined_roles=…, detected_roles=…, future_roles=…
```

This gives Raphael real-time awareness of infrastructure state without requiring a separate monitoring stack.

### Raphael Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

## Deployment & Wiring

### Ansible Execution Model

All provisioning runs from `ai-master` via the `~/homelab-iac` repository. The workflow is:

1. **Edit** `inventory.json` or `profile_infra.yaml` to reflect desired state.
2. **Run** the relevant Ansible playbook targeting affected nodes.
3. **Verify** drift status — the next `lab-runner` context build will show `SYNCED` or `DRIFT`.

No playbook execution is automatic. Changes are gated behind explicit operator approval, preventing unintended configuration cascades.

### Playbook Repository Structure

The `homelab-iac` repo contains:

- **Playbooks** — role-specific Ansible playbooks for each node type (control plane, inference nodes, sensory hub).
- **Roles** — reusable Ansible roles encapsulating service installation, systemd unit management, and configuration templating.
- **Inventory & profiles** — the two dynamic-resolution files described above.

### Key Design Constraints

- **Stateless controller**: `ai-master` runs only `raphael-web` and the IaC repo; it is not a workload target.
- **No hardcoded addresses**: all IPs resolve through `inventory.json` variables.
- **Explicit approval gate**: no automatic halt or auto-remediation — drift is surfaced but never auto-corrected without operator action.
- **Dynamic prompt injection**: drift state flows into Raphael's system prompt via `lab-runner/tools/__init__.py`, closing the loop between infrastructure state and AI awareness.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and provisions servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing server configs through version-controlled files rather than manual setup. |
| **DRIFT** | A flag indicating that a node's *defined* configuration (what it should be) differs from its *detected* configuration (what it actually is). |
| **SYNCED** | The opposite of DRIFT — defined and detected states match. |
| **Cluster 3-State Model** | A pattern where each node tracks three role states: *defined* (desired), *detected* (actual), and *future* (planned). |
| **Raphael** | The AI assistant system running across the homelab, composed of multiple services (`raphael-web`, `raphael-router`, etc.). |
| **Qdrant** | A vector database used for RAG (Retrieval-Augmented Generation) similarity search. |
| **NFS** | Network File System — a protocol for sharing files across networked machines. |
| **STT / TTS** | Speech-to-Text and Text-to-Speech — voice input and output capabilities. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **GPU inference** | Running AI model computations on a graphics processing unit for speed. |
| **Systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **Playbook** | An Ansible YAML file defining a set of tasks to execute on target hosts. |
| **Role** | In Ansible, a reusable package of tasks, templates, and variables for a specific configuration purpose. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:05 AM EST.*
