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

### Core Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is expected to run vs. what it actually runs.
- **Services** — what services are declared vs. what is detected at runtime.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael control plane's system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state before executing any tool or playbook.

### Role Slot Details

| Role Slot | Hostname | Key Services |
|:---|:---|:---|
| Control Plane | `ai-master` | `raphael-web`, Ansible |
| Sensory & RAG Hub | `orin-nano` | `raphael-router`, STT/TTS, Qdrant, `raphael-rag`, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | `llama-server` (fast code/ops) |
| Tier-2 Deep Strategist | `agx-orin` | `llama-server` (deep reasoning), Qdrant mirror, vision/ML |

The `orin-nano` node carries the densest service load — it handles fast triage routing, speech-to-text and text-to-speech pipelines, the primary Qdrant vector database, the OtterWiki knowledge base, and NFS exports for the cluster.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. Instead, any proposed change requires explicit playbook approval before execution. This prevents accidental service disruptions while maintaining full automation capability.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than IP. For example:

```yaml
host: "${INVENTORY.orin-nano.ip}"
```

This means that if a node's IP changes (e.g., DHCP renewal), only `inventory.json` needs updating — no playbook edits required. The `profile_infra.yaml` file complements this by defining which roles and services each hostname should carry, creating a two-layer abstraction: **identity** (inventory) and **intent** (profile).

### Drift Detection in Practice

The drift detection logic iterates over all nodes in the inventory, comparing defined vs. detected roles and services. This runs as part of the `lab-runner` tooling and feeds results into the Raphael system prompt. Operators can review drift status before running any Ansible playbook, ensuring they understand the current state before making changes.

### Playbook Workflow

1. **Review** — Check cluster 3-state status for `DRIFT` flags.
2. **Edit** — Update `profile_infra.yaml` or `inventory.json` as needed.
3. **Approve** — Explicitly approve the Ansible playbook run.
4. **Execute** — Ansible applies changes from `ai-master` to target nodes.
5. **Verify** — Re-run drift detection to confirm `SYNCED` state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting audio to text and text to audio, respectively. |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — the field of training models to make predictions or decisions from data. |
| **IP** | Internet Protocol address — the numerical label assigned to each network-connected device. |
| **DHCP** | Dynamic Host Configuration Protocol — the service that automatically assigns IP addresses to devices on a network. |
| **YAML** | Yet Another Markup Language — a human-readable data format used for Ansible playbooks and config files. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected runtime state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | The architecture pattern of tracking each node's *defined* roles, *detected* roles, and *future* roles to manage infrastructure evolution. |
| **Control Plane** | The node responsible for orchestration and management rather than heavy workload execution. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The mapping of hostnames to connection details (IPs, ports, credentials) used by Ansible to reach target nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:08 PM EST.*
