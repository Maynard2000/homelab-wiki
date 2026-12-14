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

The two-file configuration model is the backbone of the provisioning system:

**`inventory.json`** provides the network identity layer. Each host entry maps a hostname to its IP address and SSH connection parameters. Playbooks reference hosts by variable (e.g., `${INVENTORY.ai-master.ip}`) rather than literal addresses, ensuring that a single IP change propagates everywhere without manual edits.

**`profile_infra.yaml`** provides the role and service layer. It defines which services run on which nodes, what role slots are assigned, and what the expected future state looks like. This file is the authoritative source for the "defined" side of the 3-state drift check.

### Drift Detection

The `lab-runner` tooling reads both files and compares each node's **defined roles/services** against **detected roles/services** at runtime. The comparison logic is straightforward:

- If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services` → flag as **`DRIFT`**
- If both match → flag as **`SYNCED`**

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=control-plane, detected_roles=control-plane, future_roles=
```

This gives the operator an instant visual of cluster health without SSHing into every box.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through the `homelab-iac` repository on `ai-master`. The workflow is:

1. **Edit** `profile_infra.yaml` or `inventory.json` to reflect the desired state.
2. **Run** the relevant Ansible playbook from `~/homelab-iac`.
3. **Verify** drift status via the `lab-runner` tooling — all nodes should report `SYNCED`.

No playbook execution is automatic. The system enforces **explicit approval** — there is no cron-triggered or event-triggered auto-halt or auto-apply. This is a deliberate safety design: the orchestrator will never silently reconfigure a node.

### Playbook Repository Structure

The `homelab-iac` repo at `~/homelab-iac` on `ai-master` contains:

- **`ARCHITECTURE.md`** — documents the cluster topology, role slots, and address variable conventions.
- **`inventory.json`** — the live host/IP mapping.
- **`profile_infra.yaml`** — role and service definitions per node.

### Integration with Raphael Control Plane

The `lab-runner` Python tooling (`lab-runner/tools/__init__.py`) loads the inventory and profile data at startup via `reload_registry()`. It builds system prompts that include the Cluster 3-State architecture summary, giving the Raphael AI assistant real-time awareness of which nodes are drifted and what their current role assignments are. This closes the loop: Ansible defines state, drift detection reports it, and Raphael can reason about it.

### Key Design Principles

- **Stateless controller**: `ai-master` runs orchestration, not workloads.
- **Dynamic resolution**: No hardcoded IPs — everything resolves from `inventory.json`.
- **Explicit approval**: No automatic halts or silent reconfigurations.
- **Single source of truth**: `homelab-iac` is the canonical definition of cluster intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. No agent software needed on target machines — it uses SSH. |
| **IaC** | *Infrastructure as Code* — the practice of defining and managing infrastructure (servers, networks, services) through machine-readable config files rather than manual processes. |
| **DRIFT** | A status flag meaning a node's *actual* running state does not match its *defined* (intended) state. Signals that something has changed outside the provisioning system. |
| **SYNCED** | A status flag meaning a node's actual state matches its defined state. The node is healthy and aligned with the source of truth. |
| **Cluster 3-State Model** | The architecture pattern where each node is tracked across three dimensions: *defined roles* (what it should be), *detected roles* (what it actually is), and *future roles* (planned changes). |
| **NFS** | *Network File System* — a protocol allowing a machine to share folders over the network so other machines can read/write them as if local. |
| **RAG** | *Retrieval-Augmented Generation* — an AI technique where the model retrieves relevant documents from a database before generating a response, improving accuracy. |
| **STT / TTS** | *Speech-to-Text* (converting voice to written words) and *Text-to-Speech* (converting written words to audio). |
| **GPU** | *Graphics Processing Unit* — a specialized processor optimized for parallel math, widely used for AI inference and training workloads. |
| **SSH** | *Secure Shell* — a network protocol for securely accessing and controlling remote machines over an encrypted connection. |
| **YAML** | *YAML Ain't Markup Language* — a human-readable data format commonly used for configuration files. |
| **Playbook** | An Ansible file (written in YAML) that describes a set of tasks to run on target machines — the unit of automation. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:21 AM EST.*
