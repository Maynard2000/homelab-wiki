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

## Configuration & Components

### Drift Detection Logic

The `lab-runner` tooling reads the cluster node registry and compares each node's **defined** roles and services against their **detected** counterparts. The logic is straightforward:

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

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state before executing any provisioning action.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

Address variables use the pattern `${INVENTORY.<hostname>.ip}`, ensuring all references resolve at runtime from the inventory rather than being hardcoded.

### Raphael Control Plane Integration

The `lab-runner` tools registry (`tools/__init__.py`) exposes available provisioning and diagnostic tools to the Raphael AI. The `build_system_prompt` function assembles context including the Cluster 3-State architecture summary, so Raphael always knows which nodes are in sync and which have drifted before recommending or executing changes.

## Deployment & Wiring

### Ansible Execution Model

- **Controller node**: `ai-master` — runs all playbooks from `~/homelab-iac`.
- **Target nodes**: `orin-nano`, `maynard-Z170N-Gaming-5`, `agx-orin` — receive configuration via SSH using credentials resolved from `inventory.json`.
- **Approval gate**: No playbook executes automatically. All changes require explicit Ansible playbook approval — never an automatic halt.

### Dynamic Address Resolution

All playbooks reference nodes by hostname. The actual IP is resolved at runtime:

```yaml
# Example variable reference pattern
host: "${INVENTORY.orin-nano.ip}"
```

This means IP changes (DHCP renewals, network reconfiguration) only require updating `inventory.json` — no playbook edits needed.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, Qdrant, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

### Drift Monitoring Workflow

1. `lab-runner` reads node registry from `profile_infra.yaml`.
2. Compares defined vs. detected roles/services per node.
3. Flags `DRIFT` or `SYNCED` status.
4. Injects cluster state into Raphael's system prompt.
5. Raphael can then recommend corrective playbooks — but never auto-executes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote servers using declarative YAML playbooks. No agent needed on target machines — it uses SSH. |
| **IaC** | Infrastructure as Code — managing servers and networks through code files (like YAML/JSON) instead of manual configuration. |
| **DRIFT** | A status flag meaning a node's *actual* configuration doesn't match what's *defined* in the source of truth. Signals that something has changed outside the provisioning system. |
| **SYNCED** | A status flag meaning a node's detected state matches its defined state — everything is as expected. |
| **Cluster 3-State Model** | The pattern of tracking each node's roles in three dimensions: what's *defined* (intended), what's *detected* (actual), and what's *future* (planned). |
| **Raphael** | The AI control plane running on `ai-master` that orchestrates the homelab, aware of cluster state via the drift detection system. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **NFS** | Network File System — a protocol allowing one machine to share folders over the network so others can read/write them as if local. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to written text, and vice versa. |
| **Qdrant** | A vector database optimized for storing and searching embeddings (numerical representations of text/images used in RAG). |
| **SSH** | Secure Shell — the encrypted protocol used to remotely control servers; Ansible uses it to reach target nodes. |
| **Playbook** | An Ansible YAML file describing a set of tasks to execute on target nodes (e.g., install a service, update a config). |
| **Stateless** | A design principle where a system doesn't retain session data between requests — making it easier to restart, replace, or scale. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:30 PM EST.*
