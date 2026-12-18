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

Each node's address is resolved via inventory variables (e.g., `${INVENTORY.ai-master.ip}`), ensuring portability across network changes without playbook edits.

---

## Configuration & Components

### Core Repository Structure

The `homelab-iac` repository is the authoritative IaC (Infrastructure as Code) source. Its key components include:

| Component | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection variables |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| Playbooks | Targeted Ansible runs per role or service |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's state programmatically. For every host in the inventory, the system compares:

- **Defined roles** — what the configuration declares the node should be running.
- **Detected roles** — what is actually observed on the node at runtime.
- **Future roles** — planned or upcoming role assignments.

When `defined` and `detected` diverge (either in roles or services), the node is flagged `DRIFT`. When they match, the node is `SYNCED`. This status is surfaced in the system prompt via `build_system_prompt()`, giving Raphael real-time awareness of cluster health.

The drift logic iterates over all nodes in the inventory, extracts `roles` and `services` dictionaries, and performs a direct comparison:

```
drift = "DRIFT" if (defined_roles != detected_roles
                    or defined_services != detected_services)
         else "SYNCED"
```

This feeds directly into Raphael's situational awareness — if a node shows `DRIFT`, the control plane can flag it for manual review or trigger a corrective playbook.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `profile_infra.yaml` file is the single point of truth for which services belong to which role slot. Changes to service assignments are made here first, then propagated via Ansible.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning follows a **manual-approval gate**: no playbook executes automatically. The operator reviews changes to `inventory.json` or `profile_infra.yaml`, then explicitly runs the relevant Ansible playbook from `ai-master`. This design prevents unintended configuration cascades across the cluster.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than hardcoded IP. For example:

- `${INVENTORY.ai-master.ip}` resolves to the current IP of `ai-master`.
- `${INVENTORY.orin-nano.ip}` resolves to the current IP of `orin-nano`.

This means IP changes (e.g., after DHCP renewal or network reconfiguration) only require an update to `inventory.json` — no playbook edits needed.

### Drift Remediation Workflow

1. **Detect** — `lab-runner` evaluates all nodes and reports `DRIFT` or `SYNCED` status.
2. **Review** — Operator inspects the drift report to understand which roles or services diverged.
3. **Correct** — Operator updates `profile_infra.yaml` or runs a targeted Ansible playbook to reconcile the node's actual state with the defined state.
4. **Verify** — Re-run drift detection to confirm the node returns to `SYNCED`.

### Integration with Raphael Control Plane

The drift status and cluster state are injected into Raphael's system prompt via `build_system_prompt()` in `lab-runner/tools/__init__.py`. This gives the AI assistant real-time visibility into infrastructure health, enabling it to:

- Alert on `DRIFT` conditions.
- Reference accurate node roles when answering operational questions.
- Avoid referencing stale or decommissioned services.

The registry reload (`reload_registry()`) ensures that tool definitions and node states are refreshed on each invocation, keeping the control plane's awareness current without manual cache invalidation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected runtime state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **OtterWiki** | A wiki/knowledge-base service running on the sensory hub node. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible configuration file (`inventory.json`) that maps hostnames to connection details. |
| **Profile** | A YAML-defined role slot or service assignment (`profile_infra.yaml`) used to declare what each node should run. |
| **3-State Model** | The architecture pattern where each node tracks defined roles, detected roles, and future roles for drift awareness. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:51 PM EST.*
