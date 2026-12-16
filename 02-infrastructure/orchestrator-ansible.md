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
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** vs. **`roles.detected`** — what Ansible *thinks* should be running vs. what is actually observed.
- **`services.defined`** vs. **`services.detected`** — expected services vs. live services.

If either comparison diverges, the node is flagged `DRIFT`. If both match, it is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster state before responding to operational queries.

### Role Slot Definitions

Role slots are declared in `profile_infra.yaml` and consumed by both Ansible playbooks and the `lab-runner` registry. Each slot maps a logical function (e.g., "Sensory & RAG Hub") to a physical hostname. The `future_roles` field allows pre-declaring intended roles for nodes that haven't yet been provisioned, enabling forward-looking infrastructure planning without live drift penalties.

### Dynamic Address Resolution

All playbooks reference addresses through inventory variables rather than literals. The pattern `${INVENTORY.<hostname>.ip}` resolves at runtime from `inventory.json`. This eliminates the most common source of provisioning failures — stale IP references after DHCP changes or hardware swaps.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from the path `~/homelab-iac`. This directory contains the full playbook repository and is the only location where infrastructure changes are authored and executed.

### Execution Model

Changes follow a **manual approval gate**:

1. Edit playbooks or role definitions in `~/homelab-iac`.
2. Review the diff and intended state changes.
3. Execute the playbook explicitly — no automatic triggers or CI/CD auto-apply.

This design choice prevents unintended cluster mutations. The system never halts automatically; it simply refuses to apply changes without human invocation.

### Drift Monitoring Integration

The `lab-runner` tools load the node registry via `reload_registry()` at startup, parsing `profile_infra.yaml` and `inventory.json` to build the current state map. The `build_system_prompt()` function assembles this state into structured context that Raphael uses for operational awareness. This means drift visibility is available through the AI interface without requiring separate monitoring dashboards.

### Playbook Repository Structure

The `homelab-iac` repository is self-contained. It does not depend on external configuration management systems. All role definitions, inventory mappings, and architecture documentation live within this single repo, making it the canonical reference for the entire cluster's desired state.

### Key Operational Properties

- **Stateless controller**: `ai-master` runs Raphael services but is not a workload target.
- **No hardcoded IPs**: All addresses resolve from `inventory.json` at runtime.
- **Manual execution only**: No automatic halt or auto-apply — explicit playbook runs required.
- **Drift visibility**: 3-state model surfaces configuration divergence through `lab-runner` tooling.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **DRIFT** | A status flag indicating that a node's *defined* state (what should be) differs from its *detected* state (what is). Signals configuration divergence. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — configuration is consistent. |
| **Cluster 3-State Model** | An architecture pattern where each node tracks three states: *defined roles* (intended), *detected roles* (actual), and *future roles* (planned). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol for accessing files over a network as if they were locally attached. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents from a vector store. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services for converting between audio and written language. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **Raphael** | The homelab's AI control plane — a web service (`raphael-web`) that orchestrates reasoning, tool use, and infrastructure awareness. |
| **`inventory.json`** | The file mapping hostnames to IP addresses and SSH connection details for Ansible targeting. |
| **`profile_infra.yaml`** | The file defining role slots, service assignments, and infrastructure profiles for each node. |
| **`lab-runner`** | A Python tool that loads node state, detects drift, and builds system prompts for Raphael's operational awareness. |
| **Role Slot** | A logical function assignment (e.g., "Tier-1 Fast Tactician") mapped to a physical hostname in the cluster. |
| **`llama-server`** | A bare-metal LLM inference server used for GPU-accelerated model serving on cluster nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:14 AM EST.*
