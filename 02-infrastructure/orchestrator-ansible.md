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

| Component | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| Playbooks | Role-specific Ansible playbooks for provisioning |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** — what the profile says the node *should* run.
- **`roles.detected`** — what the node is *actually* running.
- **`roles.future`** — planned or upcoming role changes.

If `defined` does not match `detected` (for either roles or services), the node is flagged `DRIFT`. If they match, it is `SYNCED`. This produces a structured status report like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This drift detection feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI awareness of current infrastructure state before executing any actions.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML |

### Stateless Controller Principle

The `ai-master` node is deliberately kept free of heavy workloads. It runs only the Raphael control plane and the Ansible tooling. This ensures the controller remains responsive and that provisioning operations never compete with inference or storage workloads for resources.

---

## Deployment & Wiring

### Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** — Update `profile_infra.yaml` with desired role/service state.
2. **Inventory** — `inventory.json` resolves hostnames to live IPs.
3. **Execute** — Run the relevant Ansible playbook targeting specific nodes.
4. **Verify** — Drift detection confirms `SYNCED` state post-deployment.

### No Automatic Halt Policy

A critical design decision: the system **never halts automatically**. If a configuration mismatch is detected, the system flags it but does not stop services or block operations. All corrective actions require explicit playbook approval. This prevents cascading failures from automated remediation logic.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than hardcoded IPs:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
```

This means IP changes (e.g., from DHCP renewals) only require updating `inventory.json` — no playbook edits needed.

### Integration with Lab Runner

The `lab-runner/tools/__init__.py` module loads the node registry at startup via `reload_registry()`. It iterates over all configured nodes, evaluates drift status, and builds structured status sections that are injected into the Raphael system prompt. This creates a feedback loop: Ansible provisions the infrastructure, the lab runner reads the state, and Raphael uses that state to inform its responses and actions.

### Playbook Approval Flow

Since no automatic halt exists, the deployment pipeline is:

1. Detect drift via 3-state comparison.
2. Surface drift status to the operator (or Raphael).
3. Operator explicitly approves and runs the corrective playbook.
4. Post-run verification confirms sync.

This human-in-the-loop model ensures that infrastructure changes are always intentional and reviewed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for provisioning and managing infrastructure using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A state flag indicating that a node's defined configuration does not match its detected (actual) configuration. |
| **SYNCED** | A state flag indicating that a node's defined and detected configurations match. |
| **NFS** | Network File System — a protocol allowing nodes to share storage over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel computation, especially ML inference. |
| **ML** | Machine Learning — systems that learn patterns from data to make predictions or decisions. |
| **3-State Model** | The architecture pattern evaluating each node across three dimensions: defined roles, detected roles, and future roles. |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration on target hosts. |
| **Registry** | The in-memory dictionary of available tools and node states loaded by `lab-runner` at startup. |
| **Stateless Controller** | A design principle where the control node holds no persistent workload state, ensuring reliability and separation of concerns. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:15 AM EST.*
