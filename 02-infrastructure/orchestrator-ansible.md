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
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** — what the profile says the node *should* be running.
- **`roles.detected`** — what the node is *actually* running.
- **`roles.future`** — planned or upcoming role changes.

If `roles.defined` does not match `roles.detected`, or if `services.defined` diverges from `services.detected`, the node is flagged as **`DRIFT`**. When all defined states match detected states, the node is **`SYNCED`**. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status report:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This means drift detection is not a separate CI/CD gate — it is baked into the Raphael agent's situational awareness. The agent always knows the current cluster state when responding to queries or executing tasks.

### Service Assignments by Node

The `profile_infra.yaml` file assigns specific services to each role slot:

- **`ai-master`**: `raphael-web` (control plane UI and API).
- **`orin-nano`**: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports.
- **`maynard-Z170N-Gaming-5`**: `llama-server` for fast code and ops inference tasks.
- **`agx-orin`**: `llama-server` for high-context deep reasoning, Qdrant/RAG mirror, and vision/ML offload.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in the `~/homelab-iac` repository on `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never stops or pauses on its own. Any change to cluster state — adding a service, reassigning a role, updating an IP — requires explicit playbook approval and execution.

### Address Resolution

Addresses are never hardcoded. Playbooks reference inventory variables like `${INVENTORY.orin-nano.ip}` which resolve at runtime from `inventory.json`. This means:

1. Update `inventory.json` with the new IP.
2. Run the relevant playbook.
3. All downstream references update automatically.

### Drift Remediation Workflow

When drift is detected (via the 3-State check), remediation follows the same path:

1. Review the drift report showing defined vs. detected roles/services.
2. Update `profile_infra.yaml` if the desired state has changed.
3. Run the appropriate Ansible playbook to reconcile.
4. Re-run the drift check to confirm `SYNCED` status.

### Integration with Raphael Agent

The drift detection output feeds directly into the Raphael agent's system prompt via `build_system_prompt()` in `lab-runner/tools/__init__.py`. This ensures the AI assistant has real-time awareness of cluster health and can surface drift issues proactively during conversations or automated task execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **DRIFT** | A status flag indicating that a node's defined (desired) configuration does not match its detected (actual) configuration. |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match — no action needed. |
| **NFS** | Network File System — a protocol for sharing files across networked machines. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for testing and deploying code changes. |
| **YAML** | Yet Another Markup Language — a human-readable data format commonly used for configuration files. |
| **Cluster 3-State Model** | The homelab's architecture pattern where each node tracks three states: defined (desired), detected (actual), and future (planned). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Inventory** | The Ansible mapping of hostnames to connection details (IPs, credentials), stored here as `inventory.json`. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:44 AM EST.*
