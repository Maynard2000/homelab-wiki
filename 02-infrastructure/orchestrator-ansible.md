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

**`inventory.json`** provides the network identity layer. Each host entry maps a hostname to its IP address, SSH connection parameters, and any group memberships used for targeted playbook runs. Because addresses resolve through `${INVENTORY.<hostname>.ip}` variable references in playbooks, a node's IP can change without touching a single playbook file.

**`profile_infra.yaml`** is the role-assignment layer. It declares which services and roles each node is *defined* to run, what roles are *detected* at runtime, and what *future* roles are planned. This three-state structure feeds directly into the drift-detection logic.

### Drift Detection

The `lab-runner` tooling reads `profile_infra.yaml` and compares defined versus detected roles and services for each node. The comparison logic is straightforward:

- If `roles.defined ≠ roles.detected` **or** `services.defined ≠ services.detected`, the node is flagged **`DRIFT`**.
- If both match, the node is flagged **`SYNCED`**.

Each node's status is reported as a structured line:

```
- <hostname> [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds into the Raphael system prompt builder, giving the AI assistant real-time awareness of cluster state. Drift detection is **read-only** — it never triggers automatic remediation. All corrective actions require explicit playbook approval.

### Raphael Control Plane Integration

The `lab-runner` tools module (`tools/__init__.py`) loads a tool registry at import time via `reload_registry()`. The `build_system_prompt()` function assembles available tools and injects cluster-state context — including the 3-State architecture summary — into the Raphael system prompt. This means the AI assistant always has current visibility into which nodes are drifted and what their role assignments look like.

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **human-in-the-loop** gate:

1. **State evaluation** — `profile_infra.yaml` and `inventory.json` are read; drift is computed.
2. **Manual review** — the operator reviews drift status and decides whether to proceed.
3. **Playbook approval** — the operator explicitly runs the relevant playbook. No automatic halt or automatic remediation occurs.

### Service Deployment by Node

| Hostname | Key Services Deployed |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror |

### Variable Resolution

Playbooks reference node addresses exclusively through inventory variables (e.g., `${INVENTORY.orin-nano.ip}`). This pattern eliminates hardcoded IPs and ensures that re-addressing a node requires only an update to `inventory.json`. The `profile_infra.yaml` file similarly uses role-slot abstractions rather than hostname-bound references, making it possible to swap hardware without rewriting playbooks.

### Stateless Controller Principle

`ai-master` runs the Ansible controller and `raphael-web` but is deliberately kept free of heavy workloads. This means:

- Playbook runs don't compete with inference or RAG workloads for resources.
- If `ai-master` goes down, cluster nodes continue running their assigned services.
- The controller can be rebuilt from the `homelab-iac` repository alone.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple machines using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **NFS** | Network File System — a protocol that lets one machine share files over the network so others can mount and use them. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized chip optimized for parallel math, widely used for AI inference. |
| **ML** | Machine Learning — a branch of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag meaning a node's *defined* configuration doesn't match what's *actually detected* running on it. |
| **SYNCED** | A status flag meaning a node's defined and detected configurations match — no drift. |
| **3-State Model** | The pattern of tracking each node's **defined** roles (what it should run), **detected** roles (what it actually runs), and **future** roles (planned additions). |
| **Playbook** | An Ansible file (YAML) that describes a set of tasks to automate on target machines. |
| **Inventory** | The Ansible file listing all target hosts, their addresses, and connection details. |
| **Systemd** | The init system and service manager on most Linux distributions; manages how services start, stop, and restart. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:59 AM EST.*
