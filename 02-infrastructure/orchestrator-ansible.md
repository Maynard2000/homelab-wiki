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

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running (discovered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. If either diverges, the node is flagged `DRIFT`; if both match, it's `SYNCED`. This logic is implemented in the `lab-runner` tooling:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node's status line includes its defined roles, detected roles, and future roles, giving a complete picture of infrastructure health at a glance.

### Raphael Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror |

The `orin-nano` node carries the heaviest service load, acting as the sensory hub for voice (STT/TTS), retrieval-augmented generation (RAG), and network-attached storage. The two GPU nodes (`maynard` and `agx-orin`) split inference workloads by speed vs. depth: `maynard` handles fast tactical tasks while `agx-orin` handles deep strategic reasoning and vision/ML offload.

### Stateless Controller Design

The `ai-master` node is deliberately kept lightweight. It runs only the Raphael web interface and the Ansible playbook repository. Heavy workloads — GPU inference, vector databases, voice processing — are pushed to the other three nodes. This separation ensures the control plane remains responsive even under heavy cluster load.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **no automatic halt** policy: the system never stops itself. Instead, any change to infrastructure state requires explicit playbook approval before execution. This prevents runaway automation from destabilizing the cluster.

### Address Resolution

Addresses are never hardcoded. Every playbook references inventory variables:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

These variables resolve from `inventory.json` at playbook runtime. If a node's IP changes (e.g., DHCP renewal), updating `inventory.json` is sufficient — no playbook edits required.

### Drift Reporting Integration

The `lab-runner` tooling reads node configuration from the registry and generates drift status lines for each host. These lines feed into the Raphael control plane's system prompt, giving the AI assistant real-time awareness of cluster state. The registry is reloaded via `reload_registry()` to pick up configuration changes.

### Workflow Summary

1. **Define** desired state in `profile_infra.yaml`.
2. **Map** hostnames to IPs in `inventory.json`.
3. **Execute** Ansible playbooks from `ai-master` with explicit approval.
4. **Detect** actual state on each node at runtime.
5. **Compare** defined vs. detected — flag `DRIFT` or `SYNCED`.
6. **Report** status to Raphael control plane for visibility.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to learn patterns from data. |
| **SSH** | Secure Shell — a protocol for securely accessing and controlling remote machines. |
| **YAML** | Yet Another Markup Language — a human-readable data format used extensively in Ansible configs. |
| **Drift** | A mismatch between the *defined* (desired) state and the *detected* (actual) state of a node. |
| **SYNCED** | Status indicating defined and detected states match — no drift present. |
| **Cluster 3-State Model** | The framework evaluating each node across defined roles, detected roles, and future roles. |
| **Control Plane** | The lightweight orchestration node that manages and coordinates the cluster without running heavy workloads. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The mapping of hostnames to connection details (IPs, ports, credentials) used by Ansible. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:49 PM EST.*
