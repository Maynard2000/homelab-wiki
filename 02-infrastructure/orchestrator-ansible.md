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

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and evaluates each host's role state programmatically. For every node, the system compares:

- **`roles.defined`** — what the profile says the node *should* be running.
- **`roles.detected`** — what the node is *actually* running.
- **`roles.future`** — planned or upcoming role assignments.

If `roles.defined` does not match `roles.detected`, or if `services.defined` diverges from `services.detected`, the node is flagged as **`DRIFT`**. When all defined and detected states align, the node is marked **`SYNCED`**. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status report per host:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This mechanism gives the Raphael control plane real-time awareness of infrastructure health without requiring manual audits.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing infra profiles |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) both run `llama-server` but at different tiers — `maynard` handles fast code and ops tasks, while `agx-orin` focuses on high-context deep reasoning and serves as a Qdrant/RAG mirror with vision/ML offload capability.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Commit** changes to the `homelab-iac` repository.
3. **Execute** the relevant playbook — changes apply only after explicit playbook approval.
4. **Verify** drift status via the 3-state check in `lab-runner`.

No automatic halt mechanism exists. The system is designed for **explicit operator control** — Ansible playbooks must be manually invoked or approved before any state change propagates to cluster nodes.

### Address Resolution

All playbooks reference nodes by hostname variable rather than hardcoded IPs. The pattern is:

```yaml
${INVENTORY.<hostname>.ip}
```

This means if a node's IP changes (e.g., DHCP renewal), updating `inventory.json` is sufficient — no playbook edits required. The `profile_infra.yaml` file references role slots by name, and the `lab-runner` tooling resolves these at runtime.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — role-specific Ansible playbooks for each node type.
- **Inventory** — `inventory.json` for host resolution.
- **Profiles** — `profile_infra.yaml` for role and service definitions.
- **Documentation** — `ARCHITECTURE.md` as the canonical reference.

### Integration with Raphael Control Plane

The `lab-runner` Python tooling integrates directly with the Ansible-defined state. The `build_system_prompt()` function in `lab-runner/tools/__init__.py` reads the node registry, evaluates drift, and constructs a structured context string that the Raphael AI can reference during conversations. This creates a feedback loop: Ansible defines state → nodes converge → `lab-runner` detects drift → Raphael reports status.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **DRIFT** | Status flag indicating a node's defined role/service state does not match its detected (actual) state. |
| **SYNCED** | Status flag indicating a node's defined and detected states are in agreement. |
| **NFS** | Network File System — a protocol for sharing files over a network between machines. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **3-State Model** | The architecture pattern of tracking each node's `defined` roles, `detected` roles, and `future` roles to identify drift. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in the RAG pipeline. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Inventory** | The Ansible concept of a file or list defining which hosts to manage and how to connect to them. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:59 PM EST.*
