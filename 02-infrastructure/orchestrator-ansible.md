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

### Drift Detection Logic

The `lab-runner` tooling reads the cluster node registry and compares each node's **defined** roles/services against **detected** roles/services. The comparison is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state before any provisioning action is proposed.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

Address variables use the pattern `${INVENTORY.<hostname>.ip}` — for example, `${INVENTORY.orin-nano.ip}` — ensuring all references resolve at runtime from the inventory rather than being hardcoded.

### Tool Registry

The `lab-runner/tools/__init__.py` module maintains a **tool registry** (`REGISTRY`) that maps tool names to metadata and descriptions. The `build_system_prompt()` function assembles available tools into a structured prompt, optionally filtered by an `only_tools` list. This registry is reloaded via `reload_registry()` to pick up changes without restarting the control plane.

## Deployment & Wiring

### Execution Model

All provisioning changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The deployment model enforces a **human-in-the-loop** gate:

1. **State evaluation** — `lab-runner` reads `inventory.json` and `profile_infra.yaml`, computes drift status for every node.
2. **Proposal generation** — Raphael synthesizes a provisioning plan based on current cluster state and the user's intent.
3. **Explicit approval** — No playbook executes without explicit Ansible playbook approval. The system **never** triggers an automatic halt or auto-remediation.
4. **Playbook execution** — Approved playbooks run from `ai-master` against target nodes using SSH connections defined in the inventory.

### Network & Connectivity

All nodes are reachable via SSH from `ai-master`. The inventory file provides the connection details (IP, user, key path) for each target. The `orin-nano` node additionally serves as an **NFS** provider, meaning other nodes mount storage from it during and after provisioning.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

### Adding a New Node

To onboard a new node:

1. Add its hostname, IP, and SSH details to `inventory.json`.
2. Define its role slot and service assignments in `profile_infra.yaml`.
3. Run the drift detection to confirm the node appears as `DRIFT` (defined ≠ detected).
4. Write or select an Ansible playbook that installs and configures the assigned services.
5. Execute the playbook with explicit approval.

The node then transitions to `SYNCED` on the next drift evaluation cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across servers using declarative YAML playbooks over SSH. |
| **NFS** | *Network File System* — a protocol that lets one machine share folders over the network so other machines can mount and read/write them as if local. |
| **RAG** | *Retrieval-Augmented Generation* — a technique where an AI model looks up relevant documents from a database before answering, improving accuracy and grounding. |
| **Qdrant** | An open-source vector database optimized for storing and searching embeddings (numerical representations of text/images used in RAG). |
| **STT / TTS** | *Speech-to-Text* / *Text-to-Speech* — converting spoken audio into written text, and vice versa. |
| **GPU** | *Graphics Processing Unit* — a specialized processor excelling at parallel math, widely used for AI inference and training. |
| **SSH** | *Secure Shell* — an encrypted protocol for remotely logging into and controlling another computer. |
| **Drift** | A state mismatch between what a node *should* be configured as (defined) and what it *actually* is (detected). |
| **SYNCED** | The opposite of drift — defined and detected states match, meaning the node is configured as intended. |
| **Cluster 3-State Model** | The homelab's pattern of tracking each node across three dimensions: defined roles, detected roles, and future (planned) roles. |
| **Playbook** | An Ansible YAML file containing a sequence of tasks to automate configuration or deployment on target nodes. |
| **IaC** | *Infrastructure as Code* — managing and provisioning IT infrastructure through machine-readable definition files rather than manual processes. |
| **NLP** | *Natural Language Processing* — the field of AI focused on understanding and generating human language. |
| **ML** | *Machine Learning* — a subset of AI where systems learn patterns from data rather than following explicit rules. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:07 AM EST.*
