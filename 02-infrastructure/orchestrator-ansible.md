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

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** state (what Ansible declares) against **detected** state (what is actually running). The logic is straightforward:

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

This gives the Raphael control plane real-time visibility into whether the cluster matches its declared intent. Any `DRIFT` flag signals that manual intervention or a playbook re-run is needed.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Raphael skill definitions and tool registry |

### Raphael Control Plane Integration

The `lab-runner` tools module (`lab-runner/tools/__init__.py`) loads a **registry** of available skills and tools at startup via `reload_registry()`. The `build_system_prompt()` function assembles a structured prompt from the registry, which Raphael uses to understand available capabilities. The Cluster 3-State data is injected into this prompt, giving Raphael awareness of the live infrastructure state during conversations.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from the `~/homelab-iac` directory. All playbooks reference nodes by hostname and resolve addresses through inventory variables — never by hardcoded IP. This means:

1. **Inventory updates** in `inventory.json` are the only place IPs change.
2. **Role assignments** in `profile_infra.yaml` define what services each node should run.
3. **Playbook execution** is always manual — there is no automatic halt or auto-remediation. Changes require explicit approval.

### Service Assignments by Node

| Hostname | Services Deployed |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML offload |

### Drift Monitoring Workflow

1. Ansible playbooks define desired state in `profile_infra.yaml`.
2. The `lab-runner` tooling compares defined vs. detected roles/services.
3. Nodes are tagged `SYNCED` or `DRIFT` in the status report.
4. Raphael ingests this report via `build_system_prompt()` and can surface drift during conversations.
5. Remediation is always a manual playbook run — never automatic.

### Design Principles

- **Stateless controller**: `ai-master` orchestrates but doesn't run heavy workloads.
- **Dynamic resolution**: All addresses come from `inventory.json` variables.
- **Explicit approval**: No automatic halts; all changes require playbook execution.
- **Single source of truth**: `homelab-iac` repo defines the entire infrastructure intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing server configs through version-controlled code rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **NFS** | Network File System — a protocol allowing one machine to share files/directories with other machines over the network. |
| **STT** | Speech-to-Text — converting spoken audio into written text (used for voice input to Raphael). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for accelerating AI inference and ML workloads. |
| **ML** | Machine Learning — a branch of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's actual running configuration differs from what Ansible declares it should be. |
| **SYNCED** | A status flag confirming that a node's detected state matches its defined (declared) state. |
| **Cluster 3-State Model** | The architecture pattern of tracking each node's *defined* roles (intent), *detected* roles (reality), and *future* roles (planned). |
| **Registry** | A Python dictionary of available tools/skills that Raphael can invoke, loaded at startup. |
| **Playbook** | An Ansible YAML file containing a list of tasks/roles to execute on target nodes. |
| **Inventory** | The Ansible configuration file (`inventory.json`) listing all managed hosts and their connection parameters. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running user-facing workloads. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:03 AM EST.*
