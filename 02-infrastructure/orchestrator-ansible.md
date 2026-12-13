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

Provisioning state is split across two authoritative files that Ansible reads at playbook execution time:

**`inventory.json`** provides the connection layer. Each node entry maps a hostname to its IP address, SSH credentials, and any group membership needed for targeted playbook runs. Because addresses resolve through `${INVENTORY.<hostname>.ip}` variable references, a node re-addressing event requires only a single edit to `inventory.json` — no playbook changes needed.

**`profile_infra.yaml`** is the role-definition layer. It declares which services and roles each node is *defined* to run. The `lab-runner` tooling reads this file to compute drift: it compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected` for every host. When either comparison fails, the node is flagged `DRIFT`; when both match, it is `SYNCED`. The `future_roles` field allows pre-declaring upcoming role assignments without activating them.

### Drift Detection Logic

The drift detection runs inside the `lab-runner` Python tooling. For each node in the inventory, it:

1. Reads `roles` and `services` dictionaries from the node's configuration.
2. Compares `defined` vs. `detected` values for both dictionaries.
3. Outputs a status line: `hostname [DRIFT|SYNCED]: defined_roles=…, detected_roles=…, future_roles=…`.

This feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of infrastructure state. The registry is reloaded on each invocation via `reload_registry()`, ensuring no stale tool definitions persist.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror |

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **no-automatic-halt** policy: the system never stops or pauses on its own. If a configuration change is needed — a new service assignment, a role migration, or an IP change — it requires explicit playbook approval and execution by the operator.

### Variable Resolution

Playbooks reference node addresses exclusively through inventory variables (e.g., `${INVENTORY.orin-nano.ip}`). This pattern eliminates hardcoded IPs from playbooks entirely. When a node's address changes, only `inventory.json` needs updating; all playbooks automatically pick up the new value on the next run.

### Integration with Raphael Control Plane

The `lab-runner` tooling bridges Ansible state and the Raphael AI assistant. The `build_system_prompt()` function assembles the current cluster state — including drift status for every node — into the system prompt sent to the language model. This means Raphael always has an accurate, real-time picture of which nodes are `SYNCED` and which have drifted, enabling it to reason about infrastructure changes with full context.

### Operational Workflow

1. **Define** desired state in `profile_infra.yaml` (roles, services, future_roles).
2. **Update** connection details in `inventory.json` if addresses change.
3. **Run** the relevant Ansible playbook from `ai-master` to apply changes.
4. **Verify** drift status — the `lab-runner` tooling reports `SYNCED` or `DRIFT` per node.
5. **Resolve** any `DRIFT` nodes by re-running playbooks or correcting profile definitions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) does not match its *detected* configuration (what it actually is). |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match — no action needed. |
| **Cluster 3-State Model** | The architecture pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT / TTS** | Speech-to-Text (converting voice to text) and Text-to-Speech (converting text to voice), respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **`inventory.json`** | The Ansible inventory file mapping hostnames to IP addresses and connection parameters. |
| **`profile_infra.yaml`** | The YAML file defining which roles and services each node is assigned to run. |
| **`lab-runner`** | A Python tooling package that reads infrastructure state, computes drift, and feeds cluster status into the Raphael system prompt. |
| **`llama-server`** | A server process that runs large language models locally on a node's GPU for inference tasks. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **No-Automatic-Halt** | A design principle ensuring the system never stops on its own; all changes require explicit operator approval via playbook execution. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:45 AM EST.*
