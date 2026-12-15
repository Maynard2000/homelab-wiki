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

The `lab-runner` tooling reads node configuration from the inventory and evaluates each node's role and service state. For every host, it compares:

- **`roles.defined`** vs. **`roles.detected`** — the intended role assignment against what is actually running.
- **`services.defined`** vs. **`services.detected`** — the expected service set against what is currently active.

If either comparison diverges, the node is flagged `DRIFT`. If both match, it is flagged `SYNCED`. This logic is implemented in `lab-runner/tools/__init__.py` and feeds into the Raphael system prompt as a **Cluster 3-State Architecture** summary, giving the AI real-time awareness of infrastructure state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection, registry, system prompt builder |

### Dynamic Address Resolution

Addresses are never hardcoded. Instead, playbooks reference variables like `${INVENTORY.ai-master.ip}` or `${INVENTORY.orin-nano.ip}`, which resolve at runtime from `inventory.json`. This ensures that IP changes (e.g., DHCP renewals) propagate automatically without playbook edits.

### Raphael Control Plane Integration

The `lab-runner` module maintains a **tool registry** (`REGISTRY`) that maps tool names to metadata and descriptions. The `build_system_prompt()` function assembles context from this registry and the cluster state summary, feeding it into Raphael's system prompt. This closes the loop: Ansible provisions infrastructure → drift detection reads state → Raphael reasons about it → new playbooks are proposed.

## Deployment & Wiring

### Execution Model

All provisioning changes flow through explicit Ansible playbook runs. The design enforces a **no automatic halt** policy — the system will never stop or pause execution without human approval. This means:

1. **Manual trigger**: The operator runs the relevant playbook from `ai-master`.
2. **Approval gate**: Changes are reviewed before execution; no unattended mutations.
3. **State reconciliation**: After execution, drift detection re-evaluates all nodes and updates the `SYNCED`/`DRIFT` status.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** for each node role (control plane, sensory hub, inference tiers).
- **`inventory.json`** as the canonical host list.
- **`profile_infra.yaml`** for role and service definitions.
- **`ARCHITECTURE.md`** documenting the canonical design.

### Wiring Summary

| Component | Host | Role |
|:---|:---|:---|
| Ansible controller | `ai-master` | Runs playbooks, hosts `homelab-iac` |
| Raphael web UI | `ai-master` | Control plane interface |
| Drift detection | `ai-master` | `lab-runner` reads inventory, reports state |
| Inference targets | `maynard-Z170N-Gaming-5`, `agx-orin` | Receive `llama-server` deployments |
| RAG/NFS services | `orin-nano` | Qdrant, STT/TTS, router, NFS exports |

### Operational Notes

- The `lab-runner` registry reloads on import (`reload_registry()`), ensuring tool metadata stays current.
- Node configuration is parsed defensively — entries that aren't dictionaries are skipped, preventing malformed inventory entries from breaking drift detection.
- The Cluster 3-State summary is appended to the Raphael system prompt as a structured text block, giving the AI direct visibility into which nodes are in sync and which have drifted.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to text and text to spoken audio, respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Drift** | A state where the actual configuration of a system diverges from its intended/defined configuration. |
| **SYNCED** | A state where defined roles/services match detected roles/services — no divergence. |
| **Cluster 3-State Model** | The architecture pattern of tracking each node's *defined* roles, *detected* roles, and *future* roles to identify drift. |
| **Registry** | In `lab-runner`, a dictionary mapping tool names to their metadata and descriptions, used to build the AI system prompt. |
| **Playbook** | An Ansible file containing a list of tasks to execute on target hosts, written in YAML. |
| **Inventory** | The Ansible concept of a list of managed hosts and their connection variables, here stored in `inventory.json`. |
| **Control Plane** | The node responsible for orchestration and management (here, `ai-master`), as opposed to workload execution. |
| **Stateless** | A design where a node does not retain persistent workload state; it can be rebuilt or replaced without data loss. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:34 AM EST.*
