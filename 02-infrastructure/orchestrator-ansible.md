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

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running (discovered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift logic is implemented in the `lab-runner` tooling. For each host, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either pair diverges, the node is flagged `DRIFT`; otherwise it is marked `SYNCED`. This produces a structured status line per node:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state without manual intervention.

### Raphael Control Plane Integration

The `raphael-web` service runs on `ai-master` and consumes the cluster state data. The `lab-runner/tools/__init__.py` module loads the node registry, builds architecture context sections, and assembles them into the system prompt. This means Ansible-managed infrastructure state is not just a deployment concern — it's a **live input to the AI's situational awareness**.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy: if a playbook encounters an unexpected state, it does not freeze or block — it requires human approval to proceed with corrective actions. This prevents cascading failures in a homelab environment where unattended recovery could cause more harm than a controlled pause.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than IP. For example:

- `${INVENTORY.ai-master.ip}` resolves to the current IP of `ai-master`.
- `${INVENTORY.orin-nano.ip}` resolves to the current IP of `orin-nano`.

This means DHCP changes or hardware swaps require only an update to `inventory.json` — no playbook edits needed.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — role-specific task definitions for each node.
- **Inventory** — `inventory.json` for host resolution.
- **Profiles** — `profile_infra.yaml` for role and service definitions.
- **Documentation** — `ARCHITECTURE.md` as the canonical reference.

### Drift Monitoring Workflow

1. Ansible runs detect current node state.
2. `lab-runner` compares detected vs. defined roles/services.
3. Nodes are tagged `SYNCED` or `DRIFT`.
4. Status is injected into Raphael's system prompt.
5. Operator reviews drift and approves corrective playbooks if needed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A state flag indicating that a node's actual configuration differs from its defined/intended configuration. |
| **SYNCED** | A state flag indicating that a node's actual configuration matches its defined/intended configuration. |
| **NFS** | Network File System — a protocol allowing remote systems to access files over a network as if locally attached. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents from a knowledge base. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **DHCP** | Dynamic Host Configuration Protocol — the network protocol that automatically assigns IP addresses to devices. |
| **YAML** | Yet Another Markup Language — a human-readable data serialization format commonly used in configuration files. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute against target hosts. |
| **Control Plane** | The node responsible for orchestration, decision-making, and management of other cluster nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:04 AM EST.*
