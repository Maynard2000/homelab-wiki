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

### Drift Detection

The `lab-runner` tooling reads node configuration and compares `roles.defined` against `roles.detected` (and likewise for services). When either pair diverges, the node is flagged `DRIFT`; otherwise it is `SYNCED`. This produces a per-node status line like:

```
- ai-master [SYNCED]: defined_roles=control-plane, detected_roles=control-plane, future_roles=
```

This mechanism feeds directly into the Raphael system prompt, giving the AI awareness of current infrastructure state without manual intervention.

---

## Configuration & Components

### Core Repository: `homelab-iac`

The `~/homelab-iac` directory on `ai-master` contains the full Ansible project. Its key structural elements:

| Component | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| Playbooks & Roles | Task definitions for provisioning each node |

### `profile_infra.yaml`

This file is the authoritative definition of what each node *should* be running. It declares:

- **Role slots** — which functional role a node occupies (Control Plane, Sensory & RAG Hub, Tier-1 Fast Tactician, Tier-2 Deep Strategist).
- **Service assignments** — which services (`raphael-web`, `raphael-router`, `llama-server`, `raphael-rag`, etc.) are bound to each node.
- **Infrastructure profiles** — hardware-aware configuration that adapts playbooks to specific node capabilities.

### `inventory.json`

Maps each hostname to its current IP address and SSH connection parameters. Because all playbooks reference inventory variables rather than literal IPs, a node receiving a new DHCP lease or static IP change requires only an `inventory.json` update — no playbook surgery.

### Raphael Integration

The `lab-runner` Python tooling (`lab-runner/tools/__init__.py`) reads the node registry and builds a structured system prompt for Raphael. It iterates over all nodes, evaluates drift state, and injects the Cluster 3-State summary into the AI's context. This means Raphael always knows whether the infrastructure matches its intended configuration.

---

## Deployment & Wiring

### Execution Model

All provisioning runs **manually** from `ai-master`. There is no automatic halt or auto-remediation — the operator reviews drift reports and explicitly triggers Ansible playbooks to reconcile differences.

**Typical workflow:**

1. Raphael (or the operator) detects `DRIFT` on a node via the 3-State check.
2. Operator reviews the divergence (defined vs. detected roles/services).
3. Operator runs the relevant Ansible playbook from `~/homelab-iac` on `ai-master`.
4. Playbook targets the affected node(s) using inventory variables.
5. Post-run, drift check re-evaluates and should report `SYNCED`.

### Network & Connectivity

All nodes are reachable via SSH from `ai-master`. Connection details (port, user, key) are stored in `inventory.json`. No hardcoded IPs appear in playbooks — all references use `${INVENTORY.<hostname>.ip}` variable syntax.

### Key Services Deployed via Ansible

| Service | Target Node | Function |
|:---|:---|:---|
| `raphael-web` | `ai-master` | Control plane UI/API |
| `raphael-router` | `orin-nano` | Fast triage routing |
| `raphael-stt` / `tts` | `orin-nano` | Speech-to-text / TTS |
| `raphael-rag` | `orin-nano` | RAG pipeline + Qdrant |
| `llama-server` | `maynard-Z170N-Gaming-5` | GPU inference (fast) |
| `llama-server` | `agx-orin` | Deep reasoning inference |

### Design Principles

- **Stateless controller** — `ai-master` orchestrates but does not run heavy workloads.
- **No automatic halt** — drift is reported, not auto-corrected.
- **Dynamic resolution** — all addresses and specs come from `inventory.json` and `profile_infra.yaml`.
- **Single source of truth** — `homelab-iac` is the canonical definition of desired infrastructure state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages servers using declarative YAML playbooks. No agent required on target nodes — it uses SSH. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) differs from its *detected* configuration (what it actually is). Signals that remediation is needed. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — no action required. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a vector database before generating a response, improving accuracy. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to written text, or written text to spoken audio, respectively. |
| **NFS** | Network File System — a protocol allowing a node to mount remote directories as if they were local storage. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI model inference. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access to servers. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG retrieval. |
| **3-State Model** | The architecture pattern where each node is tracked across three dimensions: *defined roles* (intended), *detected roles* (actual), and *future roles* (planned). |
| **Inventory Variables** | Dynamic placeholders (e.g., `${INVENTORY.hostname.ip}`) that resolve at runtime from `inventory

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:57 AM EST.*
