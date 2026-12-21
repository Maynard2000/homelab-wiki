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

The provisioning system evaluates each node against a three-state model:

| State | Meaning |
|:---|:---|
| **Defined** | Roles and services declared in `profile_infra.yaml` |
| **Detected** | Roles and services actually running on the node |
| **Future** | Planned roles not yet assigned |

When `defined` roles or services diverge from `detected` ones, the node is flagged `DRIFT`. When they match, the node is `SYNCED`. This logic is implemented in the `lab-runner` tooling:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This gives the Raphael control plane real-time visibility into infrastructure health without manual auditing.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

The `profile_infra.yaml` file is the authoritative declaration of what each node *should* be doing. It defines role slots (e.g., "Sensory & RAG Hub") and maps them to hostnames. Services like `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, and `llama-server` are assigned per-node through this profile.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac` on `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. Instead, any change — whether adding a service, reassigning a role, or updating an IP — requires explicit playbook approval before execution. This prevents runaway automation from destabilizing the cluster.

### Dynamic Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

These variables resolve at runtime from `inventory.json`, meaning a node's IP can change (DHCP renewal, hardware swap) without touching a single playbook. The `profile_infra.yaml` file references these same variables for role-to-host mapping.

### Drift Detection Workflow

1. **Declare** desired state in `profile_infra.yaml` (defined roles/services).
2. **Detect** actual state on each node via Ansible facts gathering.
3. **Compare** defined vs. detected — flag `DRIFT` or `SYNCED`.
4. **Report** status to Raphael control plane for operator review.
5. **Remediate** only with explicit playbook approval.

### Integration with Raphael Control Plane

The drift detection output feeds directly into the Raphael system prompt builder (`lab-runner/tools/__init__.py`). The `build_system_prompt()` function assembles tool descriptions and cluster state into a structured context that Raphael uses for operational awareness. This means the AI assistant always knows the current infrastructure state — which nodes are drifted, which services are assigned, and what's planned for the future.

### Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for provisioning and configuration management
- `inventory.json` for host resolution
- `profile_infra.yaml` for role/service declarations
- `ARCHITECTURE.md` for canonical documentation

This is the single source of truth. Any infrastructure change begins here, flows through Ansible, and is validated against the 3-state model before and after execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol for sharing files over a network between machines. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions. |
| **IP** | Internet Protocol address — a unique numerical label assigned to each device on a network. |
| **SSH** | Secure Shell — a protocol for securely accessing and controlling remote machines. |
| **YAML** | Yet Another Markup Language — a human-readable data format used for configuration files. |
| **DRIFT** | A status flag indicating that a node's declared configuration differs from its actual running state. |
| **SYNCED** | A status flag indicating that a node's declared configuration matches its actual running state. |
| **Cluster 3-State Model** | The architecture pattern of tracking each

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:37 PM EST.*
