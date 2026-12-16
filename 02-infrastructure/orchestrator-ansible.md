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

The `lab-runner` tooling reads the node registry and compares each node's **defined** vs. **detected** roles and services. The logic is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=control-plane, detected_roles=control-plane, future_roles=
```

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state. If a node's detected roles diverge from what's defined in `profile_infra.yaml`, the system flags `DRIFT` — prompting manual review rather than automatic remediation.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Raphael skill definitions and tool registry |

### Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

The `orin-nano` node carries the heaviest service load, acting as the sensory hub for voice (STT/TTS), retrieval-augmented generation (Qdrant + `raphael-rag`), wiki serving (OtterWiki), and network-attached storage (NFS).

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The design philosophy is **approval-gated**: no playbook executes automatically, and no node is ever halted without human intervention. This prevents runaway automation from destabilizing the cluster.

**Workflow:**

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Commit** changes to the `homelab-iac` repository.
3. **Run** the relevant Ansible playbook manually from `ai-master`.
4. **Verify** drift status — the 3-state model reports `SYNCED` or `DRIFT` per node.
5. **Remediate** manually if `DRIFT` is detected.

### Address Resolution

All playbooks reference nodes by hostname variable rather than hardcoded IP. For example:

- `${INVENTORY.ai-master.ip}` resolves to the current IP of `ai-master`.
- `${INVENTORY.orin-nano.ip}` resolves dynamically for the sensory hub.

This means IP changes (e.g., DHCP renewals, network reconfiguration) only require an update to `inventory.json` — no playbook edits needed.

### Port & Service Topology

While specific port numbers are managed within individual service configurations, the architectural wiring follows this pattern:

- **`ai-master`** exposes `raphael-web` as the primary user-facing control plane endpoint.
- **`orin-nano`** serves as the internal hub — routing requests (`raphael-router`), handling voice I/O, and providing vector search (Qdrant) and file storage (NFS) to other nodes.
- **`maynard-Z170N-Gaming-5`** and **`agx-orin`** expose `llama-server` endpoints for inference, differentiated by context window size and task type (fast tactical vs. deep strategic).

### Systemd & Playbook Integration

Services on each node are managed via systemd units deployed through Ansible roles. The `homelab-iac` repository contains role definitions that install, configure, and enable these units. Each role corresponds to a node's assigned responsibilities in `profile_infra.yaml`, ensuring that the detected state on each host matches the defined intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's *detected* configuration no longer matches its *defined* configuration — something has changed unexpectedly. |
| **SYNCED** | A status flag confirming that a node's detected state matches its defined state — everything is as expected. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: what roles are *defined* (intended), what roles are *detected* (actual), and what roles are *future* (planned). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Systemd** | The init system and service manager on modern Linux distributions — responsible for starting, stopping, and monitoring services. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:00 AM EST.*
