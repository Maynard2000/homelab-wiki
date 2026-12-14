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

The `lab-runner` tooling reads the cluster node registry and compares each node's **defined** roles and services against their **detected** counterparts. The logic is straightforward:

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

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state before executing any provisioning action.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & system prompt builder |

### Address Resolution

All node addresses use variable interpolation rather than hardcoded values. For example:

- `${INVENTORY.ai-master.ip}` resolves to the control plane's live IP.
- `${INVENTORY.orin-nano.ip}` resolves to the sensory hub's address.

This pattern ensures that IP changes (DHCP renewals, network reconfiguration) propagate automatically without playbook edits.

### Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

## Deployment & Wiring

### Ansible Execution Model

The Ansible controller runs exclusively on `ai-master`. Playbooks target remote nodes via SSH using credentials and addresses resolved from `inventory.json`. The execution flow follows a strict approval gate:

1. **State evaluation** — `lab-runner` reads the node registry, computes drift status.
2. **Prompt injection** — Drift results are injected into the Raphael system prompt via `build_system_prompt()`.
3. **Explicit approval** — No playbook executes without human confirmation. The system never auto-halts or auto-applies.
4. **Playbook run** — Approved playbooks execute against targeted nodes using the resolved inventory.

### Tool Registry

The `lab-runner` maintains a **tool registry** (`REGISTRY`) that maps tool names to metadata and descriptions. The `build_system_prompt()` function accepts an optional `only_tools` filter to restrict which tools are exposed in a given context:

```python
def build_system_prompt(only_tools: list[str] | None = None) -> str:
    items = sorted((k, v) for k, v in REGISTRY.items() if not only_tools or k in only_tools)
```

This allows selective tool exposure — for example, provisioning tools can be loaded only when infrastructure work is needed, reducing prompt noise during normal operation.

### Registry Reload

The `reload_registry()` function is called at module import time, ensuring the tool registry is always current when the `lab-runner` is invoked. This prevents stale tool definitions from persisting across sessions.

### Profile Infrastructure

The `profile_infra.yaml` file defines the authoritative role-to-node mapping. Each node entry contains:

- **`roles`** — with `defined`, `detected`, and `future` sub-keys.
- **`services`** — with the same three-state structure.

This structure directly feeds the drift detection logic and ensures that role assignments remain auditable and reversible.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote servers using declarative YAML playbooks over SSH. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **NFS** | Network File System — a protocol allowing one machine to share files/directories with other machines over the network. |
| **STT** | Speech-to-Text — converting spoken audio into written text (e.g., Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution between machines. |
| **YAML** | Yet Another Markup Language — a human-readable data format used extensively in Ansible playbooks and configs. |
| **Drift** | A state mismatch where what a node *should* be configured as (defined) differs from what it *actually* is (detected). |
| **SYNCED** | The opposite of drift — defined and detected states match, meaning the node is in its expected configuration. |
| **Cluster 3-State Model** | The pattern of tracking each node's `defined`, `detected`, and `future` roles to enable drift-aware provisioning. |
| **Control Plane** | The node responsible for orchestration and management decisions, as opposed to running user workloads. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target nodes, written in YAML. |
| **Registry** | A dictionary mapping tool names to their metadata, used by `lab-runner` to build context-aware AI prompts. |
| **Variable Interpolation** | Replacing placeholders like `${INVENTORY.host.ip}` with real values at runtime, avoiding hardcoded addresses. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:13 AM EST.*
