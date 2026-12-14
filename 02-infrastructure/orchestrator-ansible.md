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

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and compares each node's **defined roles** against its **detected roles**. The comparison logic is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line in the format:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state. The `lab-runner` registry (`REGISTRY`) is reloaded on demand via `reload_registry()`, ensuring the control plane always reflects current infrastructure topology.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & prompt builder |
| `lab-runner/SKILLS.md` | Skill definitions referencing infra profiles |

### Dynamic Address Resolution

Addresses are never hardcoded. Playbooks and tools reference variables like `${INVENTORY.ai-master.ip}` which resolve at runtime from `inventory.json`. This means IP changes (DHCP renewals, network reconfigurations) only require a single update to the inventory file — all playbooks, prompts, and tooling pick up the change automatically.

### Stateless Control Plane Design

The `ai-master` node runs only:

- **`raphael-web`** — the Raphael control plane interface
- **`homelab-iac`** — the Ansible playbook repository

No heavy inference, no storage services, no media processing. This keeps the control plane responsive and minimizes the blast radius of any provisioning error.

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook execution. The system enforces a **no-automatic-halt** policy: the control plane will never autonomously stop or restart services. Every change requires a human to invoke the relevant playbook.

### Playbook Flow

1. **Inventory resolution** — Ansible reads `inventory.json` to build the host list and connection parameters.
2. **Profile loading** — `profile_infra.yaml` is parsed to determine which roles and services each node should carry.
3. **Role application** — Playbooks apply configuration to bring detected state in line with defined state.
4. **Drift verification** — Post-run, the `lab-runner` tooling re-evaluates all nodes and reports `SYNCED` or `DRIFT` status.

### Service Assignments by Node

| Hostname | Services Deployed |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

### Integration with Raphael Control Plane

The `lab-runner` tools integrate directly with the Raphael system prompt pipeline. When `build_system_prompt()` is called, it incorporates the current cluster state — including drift status — so the AI assistant always has accurate infrastructure context. The `SKILLS.md` file references infrastructure profiles (e.g., `profile_infra.yaml`) to ensure skill execution aligns with actual node capabilities.

### Operational Safety

- **No auto-halt**: Services are never stopped without explicit playbook invocation.
- **Single source of truth**: `inventory.json` + `profile_infra.yaml` eliminate config sprawl.
- **Drift visibility**: Every control plane interaction surfaces current `SYNCED`/`DRIFT` status, making configuration drift immediately visible.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **YAML** | Yet Another Markup Language — a human-readable data serialization format commonly used in configuration files. |
| **Drift** | A state where a node's actual configuration (detected) differs from its intended configuration (defined). |
| **SYNCED** | Status indicating a node's defined and detected states match — no action needed. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute against target hosts. |
| **Registry** | In `lab-runner`, the collection of all available tools and their metadata, used to build system prompts. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running workloads. |
| **Cluster 3-State Model** | The pattern of tracking each node's defined roles, detected roles, and future roles to manage infrastructure evolution. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:46 PM EST.*
