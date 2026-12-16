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

Each node's address is resolved via inventory variables (e.g., `${INVENTORY.orin-nano.ip}`), ensuring that IP changes propagate automatically without playbook edits.

---

## Configuration & Components

### Cluster 3-State Drift Detection

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and compares **defined** vs. **detected** roles and services for each host. The logic is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- orin-nano [SYNCED]: defined_roles=[sensory, rag-hub], detected_roles=[sensory, rag-hub], future_roles=[]
```

This feeds directly into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Raphael Control Plane Integration

The `lab-runner` package maintains a **tool registry** (`REGISTRY`) that maps tool names to metadata. The `build_system_prompt()` function assembles context from this registry and the cluster state, producing the system prompt that powers Raphael's decision-making. The registry is reloaded via `reload_registry()` to pick up configuration changes without restarts.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **human-in-the-loop** gate:

1. **State evaluation** — `profile_infra.yaml` and `inventory.json` are read; drift is computed.
2. **Playbook authoring** — changes are written as Ansible playbooks targeting specific role slots.
3. **Explicit approval** — playbooks are executed only after manual review. No automatic halt or auto-remediation occurs.

### Address Resolution

Addresses are never hardcoded. Playbooks reference inventory variables:

| Node | Address Variable |
|:---|:---|
| `ai-master` | `${INVENTORY.ai-master.ip}` |
| `orin-nano` | `${INVENTORY.orin-nano.ip}` |
| `maynard-Z170N-Gaming-5` | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| `agx-orin` | `${INVENTORY.agx-orin.ip}` |

This means a node's IP can change (DHCP renewal, hardware swap) and the only update needed is in `inventory.json` — all playbooks pick up the new address automatically.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context reasoning), Qdrant/RAG mirror, vision/ML |

### Drift Monitoring in Practice

The drift detection runs as part of the `lab-runner` tooling. When Raphael needs cluster awareness, it calls the node-state builder which iterates all hosts in `profile_infra.yaml`, compares defined vs. detected state, and appends the result to the system prompt. This gives Raphael the ability to reason about infrastructure health conversationally — e.g., *"orin-nano is showing DRIFT on its NFS role; want me to draft a remediation playbook?"*

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that manages and provisions servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing one machine to share files/directories over the network to other machines. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **ML** | Machine Learning — the field of training models to recognize patterns and make predictions from data. |
| **SSH** | Secure Shell — a protocol for securely accessing and controlling remote machines over a network. |
| **DHCP** | Dynamic Host Configuration Protocol — the system that automatically assigns IP addresses to devices on a network. |
| **DRIFT** | A status flag meaning a node's *defined* configuration (what it should be) doesn't match its *detected* configuration (what it actually is). |
| **SYNCED** | A status flag meaning a node's defined and detected configurations match — everything is as expected. |
| **Cluster 3-State Model** | The architecture pattern where each node tracks three states: *defined roles* (intended), *detected roles* (actual), and *future roles* (planned). |
| **Playbook** | An Ansible file containing a list of tasks to execute on target hosts — the unit of infrastructure change. |
| **Inventory** | The Ansible concept of a list of managed hosts and their connection details, stored here in `inventory.json`. |
| **Control Plane** | The node responsible for orchestration and management — here, `ai-master` running Raphael and Ansible. |
| **Registry** | A Python dictionary mapping tool names to metadata, used by `lab-runner` to build Raphael's system prompt. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:30 AM EST.*
