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

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

| Component | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| Playbooks | Role-specific Ansible playbooks for provisioning |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** — what roles the node *should* have per `profile_infra.yaml`.
- **`roles.detected`** — what roles are *actually* running on the node.
- **`roles.future`** — planned or upcoming role assignments.

If `roles.defined` does not match `roles.detected`, or if `services.defined` diverges from `services.detected`, the node is flagged as **`DRIFT`**. When all defined and detected states match, the node is marked **`SYNCED`**. This drift detection feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI awareness of infrastructure state in real time.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `profile_infra.yaml` file is the authoritative source for these assignments. Any change to a node's role or service list must be made here first, then applied via playbook execution.

---

## Deployment & Wiring

### Execution Model

All infrastructure changes follow a **manual approval gate**:

1. **Edit** `profile_infra.yaml` or `inventory.json` to reflect desired state.
2. **Review** the diff — no automatic execution or halt occurs.
3. **Run** the relevant Ansible playbook from `ai-master` to apply changes to target nodes.

This design prevents accidental cluster-wide disruptions. The Ansible controller never auto-triggers; every provisioning action is an explicit, human-initiated playbook run.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than raw IP. For example:

- `${INVENTORY.ai-master.ip}` resolves to the current IP of `ai-master`.
- `${INVENTORY.orin-nano.ip}` resolves to the current IP of `orin-nano`.

This means IP changes (e.g., from DHCP renewal) only require an update to `inventory.json` — no playbook edits needed.

### Drift Reporting Integration

The `lab-runner/tools/__init__.py` module loads the node registry via `reload_registry()` and generates drift status lines for each host. These lines are embedded into the Raphael system prompt, allowing the AI assistant to report on cluster health and identify misconfigured nodes during conversation.

### Playbook Workflow Summary

| Step | Action | Location |
|:---|:---|:---|
| 1 | Define desired state | `profile_infra.yaml` |
| 2 | Update addresses if needed | `inventory.json` |
| 3 | Execute playbook | `ai-master` (`~/homelab-iac`) |
| 4 | Verify drift status | `lab-runner` registry check |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through code files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing one machine to share files over the network to others. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized chip optimized for parallel computation, used here for AI inference. |
| **DRIFT** | A status flag indicating that a node's actual configuration does not match its defined/intended configuration. |
| **SYNCED** | A status flag indicating that a node's actual configuration matches its defined/intended configuration. |
| **Cluster 3-State Model** | A framework evaluating each node across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing a list of tasks to execute on target hosts, written in YAML. |
| **Inventory** | The Ansible concept of a list of managed hosts and their connection parameters. |
| **Qdrant** | A vector database used for storing and searching embeddings in RAG pipelines. |
| **llama-server** | A lightweight server that runs large language models locally for inference. |
| **DHCP** | Dynamic Host Configuration Protocol — the network service that automatically assigns IP addresses to devices. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:15 AM EST.*
