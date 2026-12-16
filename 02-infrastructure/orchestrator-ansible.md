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

### Core Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference document |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the infrastructure profile declares a node *should* be running.
2. **Detected Roles** — what is *actually* running on the node at evaluation time.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. When they match, it's `SYNCED`. This evaluation is performed programmatically — the `lab-runner` tooling iterates over all nodes in the inventory, reads their role and service dictionaries, and emits a status line per host:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This output feeds into the Raphael control plane's system prompt builder, giving the AI assistant real-time awareness of cluster state.

### Stateless Controller Design

The `ai-master` node is deliberately kept lightweight. It runs:

- **`raphael-web`** — the Raphael control plane web interface
- **`homelab-iac`** — the Ansible playbook repository

No GPU workloads, no inference servers, no heavy storage services run on the controller. This separation ensures the Ansible orchestration layer remains responsive and isolated from workload failures on compute nodes.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **no-automatic-halt** policy: the system never stops or pauses on its own. Any change to cluster state — adding a service, reassigning a role, updating an IP — requires an explicit playbook run. This prevents unintended cascading failures and ensures every change is intentional and reviewable.

### Dynamic Address Resolution

Playbooks never hardcode IP addresses. Instead, they reference inventory variables:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

These variables resolve at playbook runtime from `inventory.json`, meaning a node's IP can change (DHCP renewal, network reconfiguration) without touching any playbook. The `profile_infra.yaml` file similarly uses dynamic references for role and service definitions.

### Drift Detection Workflow

1. **Inventory scan** — `lab-runner` reads `inventory.json` to enumerate all managed nodes.
2. **Role comparison** — for each node, defined roles/services from `profile_infra.yaml` are compared against detected roles/services from the live system.
3. **Status emission** — each node is tagged `SYNCED` or `DRIFT` and the results are compiled into a structured report.
4. **Control plane ingestion** — the report feeds into `build_system_prompt()`, giving Raphael awareness of current cluster health.

### Approval Gate

There is no automatic remediation. When drift is detected, the system flags it but does not auto-correct. The operator must review the drift status and explicitly trigger the appropriate Ansible playbook to reconcile. This design choice prioritizes safety and auditability over convenience.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing a node to mount remote directories as local storage. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — the field of training models to recognize patterns and make predictions from data. |
| **SSH** | Secure Shell — the protocol used for encrypted remote access to nodes, required by Ansible for execution. |
| **DHCP** | Dynamic Host Configuration Protocol — the network service that automatically assigns IP addresses to devices. |
| **YAML** | Yet Another Markup Language — a human-readable data format used for Ansible playbooks and configuration files. |
| **Drift** | A state mismatch between what infrastructure *should* look like (defined) and what it *actually* looks like (detected). |
| **SYNCED** | Status indicating defined and detected states match — no action needed. |
| **Control Plane** | The management layer of the cluster — responsible for orchestration, not heavy workloads. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The mapping of hostnames to connection details (IPs, SSH keys) that Ansible uses to target nodes. |
| **Stateless Controller** | A design principle where the

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:16 AM EST.*
