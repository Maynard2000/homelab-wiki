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

The `lab-runner` tooling reads node configuration from the inventory and evaluates each host's role state programmatically. For every node, the system compares:

- **`roles.defined`** — what the profile says the node *should* be running.
- **`roles.detected`** — what the node is *actually* running.
- **`roles.future`** — planned or upcoming role assignments.

If `roles.defined` does not match `roles.detected`, or if `services.defined` diverges from `services.detected`, the node is flagged as **`DRIFT`**. When all states align, it is marked **`SYNCED`**. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status report per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This mechanism ensures the Raphael control plane always has an accurate, real-time picture of cluster alignment without manual auditing.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection logic, system prompt builder |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech services), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) both run `llama-server` but at different tiers — Tier-1 for fast code/ops tasks, Tier-2 for high-context deep reasoning with vision/ML offload capabilities.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook execution from `ai-master`. The design philosophy is **no automatic halt** — the system never self-terminates or blocks on errors without human intervention. Every state change requires deliberate playbook approval, making the provisioning process auditable and reversible.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — role-specific Ansible playbooks for each node type.
- **Inventory** — `inventory.json` providing the dynamic host map.
- **Profiles** — `profile_infra.yaml` defining what each role slot should contain.
- **Architecture docs** — `ARCHITECTURE.md` as the canonical reference.

### Drift Detection Integration

The drift detection system in `lab-runner` iterates over all nodes in the inventory, checks role and service alignment, and outputs a structured status section titled "Cluster 3-State Architecture." This output feeds into the Raphael system prompt, giving the AI assistant real-time awareness of infrastructure health.

### Variable Resolution Pattern

All host references in playbooks use the pattern `${INVENTORY.<hostname>.ip}` rather than hardcoded addresses. This means:

1. IP changes are made in `inventory.json` only.
2. All playbooks automatically resolve the new address.
3. No stale references accumulate across the repository.

### Deployment Flow

1. Update `profile_infra.yaml` to reflect desired role changes.
2. Update `inventory.json` if addresses have changed.
3. Execute the relevant Ansible playbook from `ai-master`.
4. Verify drift status resolves to `SYNCED` across all nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative playbooks written in YAML. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) state — something has changed outside the provisioning system. |
| **SYNCED** | A status flag confirming that a node's defined and detected states are in agreement — no unauthorized changes have occurred. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to share directories over the network so other nodes can mount and access them remotely. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector store before generating a response, improving accuracy. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to written text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI model inference. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **Cluster 3-State Model** | The architectural pattern of tracking each node across three dimensions: what it's defined to be, what it's detected as, and what it's planned to become (future). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Inventory** | The Ansible configuration file (`inventory.json`) that maps hostnames to connection details and IP addresses. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:45 AM EST.*
