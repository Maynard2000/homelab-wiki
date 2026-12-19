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

### Core Repository Layout

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **`inventory.json`** — the authoritative host-to-IP mapping and connection metadata for every node.
- **`profile_infra.yaml`** — role slot definitions, service assignments, and infrastructure profiles. This file is the declarative blueprint that Ansible reads to determine what each node *should* be running.
- **Playbooks** — Ansible playbooks that apply configuration changes to target nodes based on the state defined in the two files above.

### Cluster 3-State Drift Detection

The `lab-runner` tooling implements a programmatic drift check. For each node in the inventory, the system compares:

- **`roles.defined`** vs. **`roles.detected`** — what roles are declared versus what is actually running.
- **`services.defined`** vs. **`services.detected`** — what services are declared versus what is actually active.

If either comparison diverges, the node is flagged `DRIFT`. If both match, it is flagged `SYNCED`. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status report:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This means drift visibility is baked into the Raphael control plane's awareness — the AI assistant itself can report on cluster state divergence in real time.

### Stateless Controller Principle

`ai-master` is deliberately kept lightweight. It runs `raphael-web` (the Raphael control plane) and hosts the Ansible playbooks, but does not run inference workloads or heavy services. This separation ensures the control plane remains responsive even under cluster stress.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The workflow is:

1. **Declare intent** — Update `profile_infra.yaml` with desired role/service state.
2. **Resolve addresses** — `inventory.json` provides the hostname-to-IP mapping; no IPs are hardcoded in playbooks.
3. **Execute playbook** — Run the relevant Ansible playbook against target nodes. Changes are never applied automatically; explicit approval is required.
4. **Verify sync** — The 3-State drift check confirms whether nodes have reached `SYNCED` state post-deployment.

### Key Design Constraints

| Constraint | Detail |
|:---|:---|
| No automatic halt | System never auto-stops; changes need playbook approval |
| Dynamic addressing | All IPs via `${INVENTORY.<host>.ip}` variables |
| Single source of truth | `homelab-iac` repo is the canonical state definition |
| Stateless controller | `ai-master` runs no heavy workloads |

### Integration with Raphael Control Plane

The `lab-runner` tool registry (`lab-runner/tools/__init__.py`) loads node configuration at startup via `reload_registry()`. The `build_system_prompt()` function assembles the cluster state report — including drift status — into the system prompt that Raphael uses for situational awareness. This creates a tight feedback loop: Ansible provisions the cluster, the 3-State checker monitors it, and Raphael can reason about infrastructure health conversationally.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative playbooks written in YAML. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a knowledge base before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference workloads. |
| **ML** | Machine Learning — a branch of AI focused on training models that learn patterns from data. |
| **DRIFT** | A status flag indicating that a node's *declared* configuration does not match its *actually detected* running state — something has changed unexpectedly. |
| **SYNCED** | A status flag indicating that a node's declared configuration matches its detected running state — everything is as expected. |
| **Cluster 3-State Model** | A monitoring pattern where each node is tracked across three dimensions: what roles are *defined* (intended), what roles are *detected* (actual), and what roles are *future* (planned). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target machines. |
| **Inventory** | The Ansible concept of a list of managed nodes (servers) with their connection details, typically stored in a JSON or YAML file. |
| **Systemd** | The init system and service manager on most modern Linux distributions; responsible for starting and managing background services. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:18 AM EST.*
