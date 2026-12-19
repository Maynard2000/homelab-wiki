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

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and evaluates each node's role state programmatically. For every host, the system compares:

- **`roles.defined`** — what the profile declares the node *should* be running.
- **`roles.detected`** — what the node is *actually* running.
- **`roles.future`** — planned or upcoming role assignments.

If `roles.defined ≠ roles.detected` or `services.defined ≠ services.detected`, the node is flagged **`DRIFT`**. Otherwise it is **`SYNCED`**. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This means drift detection is not a separate CI job — it is baked into the Raphael agent's context window, so the AI assistant always knows the current infrastructure state when responding to queries.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Raphael skill definitions and tool bindings |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (voice), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) each run `llama-server` but at different tiers — Tier-1 for fast code/ops tasks, Tier-2 for high-context deep reasoning. The `agx-orin` additionally mirrors Qdrant/RAG and handles vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning runs from `ai-master` via `~/homelab-iac`. The workflow is:

1. **Inventory resolution** — `inventory.json` is loaded; host variables (IPs, SSH ports, connection params) are injected into all plays.
2. **Profile application** — `profile_infra.yaml` defines which roles and services each node should have.
3. **Playbook execution** — Ansible playbooks target nodes by hostname, applying role-specific tasks. No playbooks contain hardcoded IPs; all references use `${INVENTORY.<hostname>.ip}` variable syntax.
4. **Drift check** — After execution (or on demand), the 3-state comparison runs and reports `SYNCED` or `DRIFT` per node.

### Approval Gate

A critical design principle: **no automatic halt**. If a playbook detects a problem mid-run, it does not freeze the pipeline. Instead, changes require explicit Ansible playbook approval before execution proceeds. This prevents partial-state lockouts in a homelab where unattended recovery is not guaranteed.

### Port & Service Topology

Service discovery is handled through the inventory and profile files rather than static port mappings. The Raphael router on `orin-nano` acts as the fast-triage entry point, dispatching inference requests to the appropriate GPU tier. Qdrant instances on both `orin-nano` (primary) and `agx-orin` (mirror) provide vector search for RAG pipelines.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for each role slot (control plane, sensory hub, GPU tiers).
- Role-specific task files that install and configure services.
- Variable files that reference `inventory.json` for all connection details.

This structure ensures that adding a new node requires only an entry in `inventory.json` and a role assignment in `profile_infra.yaml` — no playbook rewrites.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages servers using declarative YAML playbooks. No agent software needed on target nodes — it uses SSH. |
| **RAG** | Retrieval-Augmented Generation. A technique where an AI model retrieves relevant documents from a vector database before generating a response, improving accuracy. |
| **NFS** | Network File System. A protocol allowing a machine to share folders over the network so other machines can read/write them as if local. |
| **STT / TTS** | Speech-to-Text (converting voice to written words) and Text-to-Speech (converting written words to audio). |
| **GPU** | Graphics Processing Unit. A specialized processor optimized for parallel math, used here for running AI inference models. |
| **Qdrant** | An open-source vector database used to store and search embeddings (numerical representations of text/images) for RAG retrieval. |
| **Drift** | A state mismatch between what infrastructure *should* be configured as (defined) and what it *actually* is (detected). Indicates unmanaged changes. |
| **SYNCED** | The opposite of drift — defined state matches detected state, meaning the node is configured as intended. |
| **IaC** | Infrastructure as Code. The practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Control Plane** | The node responsible for orchestration, decision-making, and coordination — not heavy computation itself. |
| **Playbook** | An Ansible file (YAML) that defines a set of tasks to run on target hosts, such as installing software or configuring services. |
| **Inventory** | An Ansible concept: a list of target hosts and their connection details (IP, SSH user, port). |
| **Systemd** | The init system and service manager on Linux. Used to define how services start, stop, and restart

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:56 PM EST.*
