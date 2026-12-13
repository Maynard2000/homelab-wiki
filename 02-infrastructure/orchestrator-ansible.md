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

Provisioning state is split across two authoritative files that Ansible reads at playbook execution time:

- **`inventory.json`** — the canonical host-to-IP mapping. Every node's address is referenced via variable syntax (e.g., `${INVENTORY.ai-master.ip}`), ensuring that a single IP change propagates everywhere without manual edits.
- **`profile_infra.yaml`** — the role-slot definition file. Each node is assigned a role slot (Control Plane, Sensory & RAG Hub, Tier-1 Fast Tactician, Tier-2 Deep Strategist) along with its service bindings. This file also tracks **future roles** — planned assignments not yet active on the node.

### Drift Detection

The `lab-runner` tooling reads both files and compares each node's **defined** roles/services against its **detected** roles/services. The logic is straightforward:

- If `defined_roles ≠ detected_roles` **or** `defined_services ≠ detected_services` → flag as `DRIFT`.
- If all match → flag as `SYNCED`.

Each node's status is emitted as a line in the format:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state before executing any tool or playbook.

### Service Bindings by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never pauses or blocks on its own. Instead, any change — whether a new service deployment, role reassignment, or IP update — requires **explicit Ansible playbook approval** before it runs. This prevents accidental disruption while keeping the homelab responsive.

### Wiring & Connectivity

Nodes connect via addresses resolved from `inventory.json`. The address variable pattern (`${INVENTORY.<hostname>.ip}`) means playbooks never contain raw IPs. When a node's IP changes, updating `inventory.json` alone is sufficient — all downstream playbooks, service configs, and Raphael tool calls pick up the new address automatically.

### Integration with Raphael Tooling

The `lab-runner` Python package (`lab-runner/tools/__init__.py`) loads the registry of available tools at startup via `reload_registry()`. It reads `profile_infra.yaml` to build the Cluster 3-State section of the system prompt, ensuring Raphael always knows which nodes are `SYNCED` or `DRIFT` before deciding on an action. The `build_system_prompt()` function assembles tool descriptions and cluster state into a single prompt string, which is then used for all AI-driven orchestration decisions.

### Key Design Principles

1. **Stateless controller** — `ai-master` runs Raphael and Ansible but is not a workload target.
2. **Dynamic resolution** — no hardcoded IPs; everything flows from `inventory.json` and `profile_infra.yaml`.
3. **Explicit approval** — no automatic halts; all changes require deliberate playbook execution.
4. **Drift visibility** — the 3-state model (defined / detected / future) gives continuous audit of cluster health.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that manages and provisions servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through code files rather than manual setup. |
| **IP** | Internet Protocol address — the unique numerical label assigned to each device on a network. |
| **NFS** | Network File System — a protocol allowing a machine to share files over the network so other machines can access them. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **ML** | Machine Learning — a branch of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag meaning a node's *defined* configuration does not match its *detected* (actual) configuration — something has changed unexpectedly. |
| **SYNCED** | A status flag meaning a node's defined and detected configurations match — the node is in its expected state. |
| **Cluster 3-State Model** | The provisioning pattern where each node tracks three role states: *defined* (what it should be), *detected* (what it actually is), and *future* (what it's planned to become). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target machines. |
| **Registry** | In the `lab-runner` context, the Python dictionary that maps tool names to their metadata and descriptions, loaded at startup. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:25 AM EST.*
