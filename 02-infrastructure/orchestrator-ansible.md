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
| Control Plane | `ai-master` | Raphael control plane, Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Router, STT/TTS, Qdrant, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference |
| Tier-2 Deep Strategist | `agx-orin` | Deep reasoning, RAG mirror, vision |

## Configuration & Components

### Inventory & Profile Files

The provisioning system relies on a clean separation between **what exists** (inventory) and **what should exist** (profile). This two-file pattern eliminates ambiguity:

- **`inventory.json`** is the ground truth for connectivity. Each node entry maps a hostname to its IP address, SSH credentials, and connection variables. Playbooks reference addresses via variable interpolation (e.g., `${INVENTORY.ai-master.ip}`) rather than literal values, so a single IP change propagates everywhere.
- **`profile_infra.yaml`** declares the desired state — which roles are assigned to each node, which services run where, and what infrastructure profiles apply. This is the "defined" side of the 3-state model.

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node by comparing its **defined** roles and services against its **detected** roles and services. The logic is straightforward:

- If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged **`DRIFT`**.
- If both match, the node is **`SYNCED`**.

Each node also carries a **`future_roles`** field, allowing planned role assignments to be tracked before they are actively deployed. This gives the homelab owner forward visibility into upcoming infrastructure changes without polluting the current state.

The drift report is generated programmatically and feeds into the Raphael system prompt, giving the AI assistant real-time awareness of cluster health.

### Role Assignments in Detail

Each node's role slot determines which Raphael services and workloads it hosts:

| Hostname | Services & Workloads |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The Tier-1 node (`maynard`) handles latency-sensitive, fast-turnaround tasks. The Tier-2 node (`agx-orin`) handles high-context, deep-reasoning workloads and serves as a RAG mirror for redundancy.

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through the `homelab-iac` repository on `ai-master`. The execution model enforces a **human-in-the-loop** gate:

1. **Edit** — Modify `inventory.json`, `profile_infra.yaml`, or role-specific playbooks.
2. **Review** — Inspect the diff; the 3-state model will show expected drift before execution.
3. **Execute** — Run the relevant Ansible playbook explicitly. No playbook runs automatically.

This design ensures that no node configuration changes without deliberate approval, preventing accidental outages or misconfigurations across the cluster.

### Playbook Structure

Playbooks reference nodes by hostname and resolve all connection details from `inventory.json`. Service assignments and role bindings come from `profile_infra.yaml`. This means:

- **Adding a new node** requires entries in both files — no playbook edits needed.
- **Changing a role** requires only a `profile_infra.yaml` update, followed by playbook execution.
- **Changing an IP** requires only an `inventory.json` update.

### Integration with Raphael

The drift detection output from `lab-runner` is injected into the Raphael system prompt via `build_system_prompt()`. This gives the AI assistant live context about which nodes are `SYNCED` and which are `DRIFT`, enabling it to reason about infrastructure state during conversations and troubleshooting sessions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **NFS** | Network File System — a protocol allowing one machine to share files/directories with other machines over the network. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **ML** | Machine Learning — the field of training models to recognize patterns and make predictions from data. |
| **SSH** | Secure Shell — a protocol for securely accessing and controlling a remote computer over a network. |
| **YAML** | Yet Another Markup Language — a human-readable data format used for configuration files. |
| **JSON** | JavaScript Object Notation — a lightweight data-interchange format used for structured configuration. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration does not match its *detected* (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match — no action needed. |
| **3-State Model** | The architecture pattern of tracking each node's *defined* roles, *detected* roles, and *future* (planned) roles. |
| **Control Plane** | The node responsible for orchestration, management, and coordination — not heavy workloads. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target nodes. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:06 PM EST.*
