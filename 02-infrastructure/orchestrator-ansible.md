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

### Core Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the configuration declares a node *should* be running.
2. **Detected Roles** — what the node is *actually* running at inspection time.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift logic is implemented in the `lab-runner` tooling. For each host, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either pair diverges, the node is flagged `DRIFT`; otherwise it is marked `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds into the Raphael system prompt builder, giving the AI assistant real-time awareness of cluster state.

### Raphael Control Plane Integration

The `lab-runner` tools module (`tools/__init__.py`) loads a **registry** of available tools and constructs system prompts dynamically. The registry is reloaded on demand via `reload_registry()`, and `build_system_prompt()` assembles a filtered or full tool list for the AI model. The Cluster 3-State architecture summary is injected into the prompt context, ensuring Raphael always knows which nodes are in sync and which have drifted.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, Qdrant, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac` on `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never stops or pauses on its own. Instead, any change to cluster state requires explicit playbook approval and execution by the operator.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than hardcoded IPs. The pattern used throughout:

```yaml
${INVENTORY.<hostname>.ip}
```

This resolves at runtime from `inventory.json`, meaning physical network changes (new DHCP leases, IP migrations) require only an update to the inventory file — no playbook rewrites.

### Role Slot Configuration

Role assignments are declared in `profile_infra.yaml`. Each node entry specifies its role slot, associated services, and infrastructure profile. The `lab-runner` tooling reads this file to build the defined-state baseline against which detected state is compared.

### Deployment Flow

1. **Define** — Update `profile_infra.yaml` with desired role/service assignments.
2. **Inventory** — Ensure `inventory.json` reflects current hostnames and IPs.
3. **Execute** — Run the relevant Ansible playbook from `ai-master`.
4. **Verify** — Drift detection compares defined vs. detected state; `SYNCED` confirms success, `DRIFT` flags divergence for investigation.

### Port & Service Wiring

Service wiring is managed through the role slot definitions. Each node's services (e.g., `raphael-router` on `orin-nano`, `llama-server` on GPU nodes) are bound to their role assignments in `profile_infra.yaml`. The Ansible playbooks configure systemd services and network bindings according to these declarations, ensuring consistent service topology across the cluster.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages systems using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit rules. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration does not match its *detected* (actual) state — something has changed unexpectedly. |
| **SYNCED** | A status flag confirming that a node's defined and detected states match — the node is in its expected configuration. |
| **Cluster 3-State Model** | The provisioning pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Registry** | In the `lab-runner` context, a dictionary of available tools with metadata, loaded dynamically to build AI system prompts. |
| **System Prompt** | The initial instruction set given to an AI model at the start of a conversation, defining its capabilities and context. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target systems. |
| **Inventory** | The Ansible configuration file (`inventory.json`) that lists all managed hosts and their connection details

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:18 PM EST.*
