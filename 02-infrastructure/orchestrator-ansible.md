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

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running (gathered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. The logic lives in the `lab-runner` tooling (`tools/__init__.py`), which iterates over all nodes and emits a status line per host:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

A node is marked `SYNCED` only when both `defined_roles == detected_roles` **and** `defined_services == detected_services`. Any mismatch triggers a `DRIFT` flag, signaling that an Ansible run is needed to reconcile state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection vars |
| `profile_infra.yaml` | Role slots, service assignments |
| `ARCHITECTURE.md` | Canonical architecture reference |
| `SKILLS.md` | Skill/tool definitions for Raphael |

### Raphael Control Plane Integration

The `raphael-web` service runs on `ai-master` and consumes the Ansible inventory and infrastructure profiles to build its system prompt dynamically. The `build_system_prompt()` function in `lab-runner` assembles context from the tool registry and cluster state, ensuring the AI assistant always has an accurate, up-to-date view of the infrastructure.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The workflow is:

1. **Edit** `profile_infra.yaml` or `inventory.json` to reflect desired state.
2. **Run** the relevant Ansible playbook targeting affected nodes.
3. **Verify** drift status — nodes should report `SYNCED` post-run.

No automatic halt or rollback mechanism exists by design. The system trusts the operator to review and approve playbook changes before execution.

### Playbook Targets

| Target Node | Role | Key Services Deployed |
|:---|:---|:---|
| `ai-master` | Control Plane | `raphael-web`, Ansible |
| `orin-nano` | Sensory & RAG Hub | `raphael-router`, STT/TTS, Qdrant |
| `maynard-Z170N-Gaming-5` | Tier-1 Tactician | `llama-server` (fast inference) |
| `agx-orin` | Tier-2 Strategist | `llama-server` (deep reasoning) |

### Address Resolution

All playbooks reference nodes via inventory variables rather than hardcoded IPs. For example, `${INVENTORY.orin-nano.ip}` resolves at runtime from `inventory.json`. This eliminates stale-reference bugs when hardware is swapped or IPs change via DHCP reservation updates.

### Statelessness Principle

The `ai-master` control plane is deliberately kept lightweight. It does not run GPU workloads, inference servers, or heavy storage services. Its only responsibilities are:

- Hosting `raphael-web` (the AI control interface).
- Serving as the Ansible controller for all provisioning.
- Maintaining the `homelab-iac` repository as the source of truth.

This separation ensures that infrastructure management never competes with production workloads for resources.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **DRIFT** | A status flag indicating that a node's actual state (detected roles/services) does not match its intended state (defined roles/services). |
| **SYNCED** | A status flag confirming that a node's detected state matches its defined state — no action needed. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing remote systems to access shared file storage over a network. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents from a vector database. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **Cluster 3-State Model** | The provisioning pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing a list of tasks to execute on target hosts, written in YAML. |
| **Inventory** | The Ansible configuration that maps hostnames to connection details (IPs, ports, credentials). |
| **Stateless** | A design principle where a system does not retain session or workload state, making it easy to restart or replace without data loss. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:52 PM EST.*
