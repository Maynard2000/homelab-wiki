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

The provisioning system evaluates every node against three role dimensions:

| State | Meaning |
|:---|:---|
| **Defined** | Roles declared in `profile_infra.yaml` |
| **Detected** | Roles actually running on the node |
| **Future** | Planned roles not yet deployed |

When `defined` roles diverge from `detected` roles — or when `defined` services don't match `detected` services — the node is flagged `DRIFT`. If everything matches, the node is `SYNCED`. This logic is implemented in the `lab-runner` tooling, which iterates over the node registry and produces a status line per host:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This gives the operator an immediate, at-a-glance view of infrastructure health without manual inspection.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

The `profile_infra.yaml` file is the authoritative definition of what each node *should* be doing. It assigns services like `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, and `llama-server` to specific role slots. The `inventory.json` file handles the network layer — resolving hostnames to IPs so that playbooks never hardcode addresses.

### Raphael Service Assignments by Node

| Hostname | Services Deployed |
|:---|:---|
| `ai-master` | `raphael-web` |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Review** drift status via the Cluster 3-State check.
3. **Execute** the relevant playbook — changes are never applied automatically.

The system enforces a **no-automatic-halt** policy: if a playbook encounters an issue, it does not silently stop. Instead, it requires explicit operator approval to proceed or roll back. This prevents partial deployments from leaving nodes in an inconsistent state.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — orchestration scripts for deploying and configuring services across nodes.
- **Inventory** — dynamic host resolution via `inventory.json`.
- **Profiles** — role and service definitions via `profile_infra.yaml`.
- **Architecture docs** — `ARCHITECTURE.md` as the canonical reference.

### Drift Detection in Practice

The `lab-runner` tooling reads the node registry and compares defined vs. detected state programmatically. For each node, it checks:

- `roles.defined` vs. `roles.detected`
- `services.defined` vs. `services.detected`

Any mismatch produces a `DRIFT` flag. This feeds into the Raphael system prompt builder, which constructs context about cluster health for the AI control plane. The result is that Raphael always knows which nodes are in sync and which need attention.

### Wiring Summary

| Component | Location | Function |
|:---|:---|:---|
| Ansible controller | `ai-master` | Executes all playbooks |
| IaC repo | `~/homelab-iac` | Source of truth for infra |
| Inventory | `inventory.json` | Hostname → IP resolution |
| Profiles | `profile_infra.yaml` | Role/service definitions |
| Drift checker | `lab-runner` | 3-State comparison |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple servers using declarative playbooks written in YAML. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where the model retrieves relevant documents from a knowledge base before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol that allows a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit instructions. |
| **DRIFT** | A status flag indicating that a node's configured (defined) state does not match its actual (detected) running state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement — no action needed. |
| **3-State Model** | The Cluster architecture pattern where each node is tracked across three dimensions: what it's *defined* to do, what it's *detected* doing, and what it's *planned* to do in the future. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Control Plane** | The node responsible for orchestration,

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:29 PM EST.*
