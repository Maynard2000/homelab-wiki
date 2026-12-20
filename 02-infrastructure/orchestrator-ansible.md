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

The `lab-runner` tooling reads node configuration and evaluates drift programmatically. For each host, it compares:

- **`roles.defined`** vs. **`roles.detected`** — what Ansible *thinks* should be installed versus what is actually running.
- **`services.defined`** vs. **`services.detected`** — declared services versus live service state.

If either comparison diverges, the node is flagged `DRIFT`. If both match, it is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism feeds directly into the Raphael control plane's system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster health.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing infra profiles |

### Tool Registry & Prompt Assembly

The `lab-runner/tools/__init__.py` module maintains a **tool registry** (`REGISTRY`) that maps tool names to metadata. The `build_system_prompt()` function assembles context sections including the Cluster 3-State architecture summary, making infrastructure state available to the Raphael AI for informed decision-making. The `reload_registry()` function ensures the registry stays current without requiring a full restart.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The design principle is **no automatic halt** — the system never blocks or pauses autonomously. Instead, any configuration change requires deliberate playbook approval and execution. This prevents unexpected service interruptions while maintaining full auditability.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — orchestration scripts targeting specific role slots or individual hosts.
- **Inventory** — dynamic host resolution via `inventory.json`.
- **Profiles** — infrastructure definitions in `profile_infra.yaml` that map role slots to concrete service configurations.

### Variable Resolution Pattern

All host addresses use the `${INVENTORY.<hostname>.ip}` variable pattern. This means:

1. IP changes are made in `inventory.json` only.
2. All playbooks and role assignments reference variables, never literals.
3. Re-running any playbook after an inventory update automatically targets the correct address.

### Drift Remediation Workflow

When drift is detected:

1. The `lab-runner` tooling identifies the divergent node and reports `DRIFT` status.
2. The Raphael control plane surfaces this in its context.
3. The operator reviews the discrepancy and either updates `profile_infra.yaml` (to match reality) or runs the appropriate Ansible playbook (to enforce desired state).
4. No automatic remediation occurs — human approval is always required.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that fetches relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing one machine to share files/directories with others over the network. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to written text, or written text to spoken audio. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's *declared* configuration differs from its *actual* running state. |
| **SYNCED** | A status flag confirming that a node's declared configuration matches its live state. |
| **3-State Model** | The architecture pattern of tracking each node's *defined* roles, *detected* roles, and *future* roles to manage lifecycle and drift. |
| **Playbook** | An Ansible script (YAML) that defines a sequence of tasks to automate on target hosts. |
| **Registry** | A Python dictionary mapping tool names to metadata, used by the lab-runner to build AI context. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running heavy workloads. |
| **Stateless** | A design principle where a component holds no persistent session data, making it easy to restart or replace. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:22 AM EST.*
