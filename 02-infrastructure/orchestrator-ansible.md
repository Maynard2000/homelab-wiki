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

### Core Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

| Component | Path / File | Purpose |
|:---|:---|:---|
| Inventory | `inventory.json` | Host-to-IP mapping, connection vars |
| Infra Profile | `profile_infra.yaml` | Role slots, service assignments |
| Playbooks | `~/homelab-iac` (root) | Ansible playbooks for all nodes |
| Architecture Doc | `ARCHITECTURE.md` | Canonical reference for node roles |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** vs. **`roles.detected`** — what Ansible declares vs. what is actually running.
- **`services.defined`** vs. **`services.detected`** — expected services vs. active services.

If either comparison diverges, the node is flagged `DRIFT`. If both match, it is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism feeds into the Raphael control plane's system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster health and role alignment.

### Role Slot Definitions

Role slots are declared in `profile_infra.yaml`. Each slot maps to a hostname and carries associated services. The `orin-nano` node, for example, carries the densest service load: `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant vector store, OtterWiki, and NFS exports. The `maynard-Z170N-Gaming-5` node focuses on bare-metal GPU inference via `llama-server` for fast code and ops tasks, while `agx-orin` handles high-context deep reasoning with a Qdrant/RAG mirror and vision/ML offload capabilities.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning runs from `ai-master` as the Ansible controller. The workflow follows a strict approval gate:

1. **Define** — Update `profile_infra.yaml` or `inventory.json` to reflect desired state.
2. **Plan** — Run the relevant Ansible playbook in check/dry-run mode.
3. **Approve** — Explicitly approve the playbook execution. No automatic halt or auto-apply occurs.
4. **Execute** — Run the playbook against target nodes using inventory-resolved addresses.
5. **Verify** — Drift detection re-evaluates all nodes; `SYNCED` status confirms alignment.

### Port & Service Wiring

Service addresses are never hardcoded. Playbooks reference inventory variables like `${INVENTORY.<hostname>.ip}` to resolve targets at runtime. This means:

- **No stale IPs** in playbooks or configuration files.
- **IP changes** only require an update to `inventory.json` — all downstream references resolve automatically.
- **Node replacement** is handled by updating the role slot mapping in `profile_infra.yaml` and pointing the inventory variable to the new host.

### Integration with Raphael Control Plane

The `lab-runner` Python tooling (`tools/__init__.py`) loads the node registry via `reload_registry()`, parses each node's role and service state, and generates the Cluster 3-State Architecture section that feeds into Raphael's system prompt. This creates a closed loop: Ansible provisions infrastructure → drift detection evaluates state → Raphael's context reflects live cluster topology.

### Playbook Repository as Single Source of Truth

The `~/homelab-iac` directory on `ai-master` is the canonical location for all Ansible content. There is no distributed playbook storage — every provisioning action originates from this single repository, ensuring consistency and auditability across the entire homelab.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's defined (expected) state does not match its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **NFS** | Network File System — a protocol allowing a node to share directories over the network for remote access. |
| **STT** | Speech-to-Text — converting spoken audio into written text (used by `raphael-stt`). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (used by `raphael-tts`). |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like ML inference. |
| **ML** | Machine Learning — a branch of AI focused on training models to recognize patterns and make predictions. |
| **Cluster 3-State Model** | The architecture pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Inventory Variables** | Dynamic references (e.g., `${INVENTORY.hostname.ip}`) that resolve at runtime, eliminating hardcoded addresses. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Control Plane** | The node responsible for orchestration and management rather than heavy workload execution. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:54 AM EST.*
