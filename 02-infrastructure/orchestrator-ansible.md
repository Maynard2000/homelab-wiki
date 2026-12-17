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

Each node's address is resolved via inventory variables (e.g., `${INVENTORY.ai-master.ip}`) rather than static IPs, ensuring portability and eliminating stale references.

---

## Configuration & Components

### Core Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running (probed at runtime).
3. **Future Roles** — planned or upcoming role assignments.

Drift status is computed programmatically: if `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. Otherwise it is `SYNCED`. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This means drift detection is **read-only and non-destructive** — it informs the Raphael control plane but never triggers automatic remediation. All corrective actions require explicit playbook execution.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

The `profile_infra.yaml` file is the authoritative source for these assignments. Role slots are defined declaratively, and the Ansible playbooks consume them to configure each node's systemd units, firewall rules, and service dependencies.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model is **pull-to-verify, push-to-change**:

- **Verification** (drift detection) runs automatically via the `lab-runner` tooling and reports status to the Raphael control plane.
- **Changes** (role reassignment, service deployment, config updates) require explicit playbook invocation — never automatic.

### Variable Resolution

Playbooks reference node addresses exclusively through inventory variables:

```yaml
host: "{{ INVENTORY.orin-nano.ip }}"
```

This pattern ensures that if a node's IP changes (e.g., DHCP renewal), only `inventory.json` needs updating — no playbook edits required.

### Deployment Flow

1. **Update `profile_infra.yaml`** with desired role/service changes.
2. **Update `inventory.json`** if addresses have changed.
3. **Run the relevant Ansible playbook** from `ai-master` targeting the affected nodes.
4. **Verify** — the 3-state drift check confirms nodes reach `SYNCED` status.

### No Automatic Halt

A critical design principle: the provisioning system **never halts automatically**. If a playbook fails mid-execution, it does not cascade failures or freeze the cluster. Each node's state is independently managed, and the drift detection system will surface any inconsistency on the next evaluation cycle without blocking other operations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **DRIFT** | Status flag indicating a node's defined configuration diverges from its detected (actual) state. |
| **SYNCED** | Status flag indicating a node's defined and detected states match — no action needed. |
| **NFS** | Network File System — a protocol for shared file access across networked machines. |
| **RAG** | Retrieval-Augmented Generation — a technique combining document retrieval with LLM generation for grounded responses. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — audio transcription and synthesis services. |
| **GPU** | Graphics Processing Unit — hardware accelerator used for inference workloads. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Systemd** | The init system and service manager on Linux; manages unit files for services. |
| **3-State Model** | The Cluster architecture pattern evaluating each node across defined, detected, and future role dimensions. |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration on target hosts. |
| **Inventory** | The Ansible mapping of hostnames to connection details (IPs, ports, credentials). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:18 PM EST.*
