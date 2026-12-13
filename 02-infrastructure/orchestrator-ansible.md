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

### Inventory & Profile Files

Provisioning state is split across two authoritative files that work in tandem:

- **`inventory.json`** — the live address book. Each node entry maps a hostname to its IP, SSH connection details, and any host-level variables. Playbooks reference addresses via `${INVENTORY.<hostname>.ip}` rather than literals, so a single IP change propagates everywhere.
- **`profile_infra.yaml`** — the role definition file. Each node carries a `roles` block (with `defined`, `detected`, and `future` sub-keys) and a `services` block listing which Raphael components run on that node. This is the file that the 3-state drift check reads to determine `SYNCED` vs. `DRIFT`.

### Drift Detection Logic

The `lab-runner` tooling reads both files at runtime. For each node, it compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either pair diverges, the node is flagged `DRIFT`; otherwise `SYNCED`. The output is a structured status line per node:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This feeds directly into the Raphael system prompt so the AI assistant always has current cluster awareness.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`/`tts`, Qdrant, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **human-in-the-loop gate**:

1. **Define** — Update `profile_infra.yaml` with the desired role/service state.
2. **Plan** — Run the relevant playbook in check/dry-run mode to preview changes.
3. **Approve** — Explicitly approve the playbook execution. No automatic halt or auto-remediation occurs.
4. **Apply** — Ansible connects to target nodes via SSH (details from `inventory.json`) and enforces the defined state.
5. **Verify** — The 3-state drift check re-runs, comparing newly detected state against defined state.

### Address Resolution

Playbooks never hardcode IPs. Every connection uses variable references like `${INVENTORY.orin-nano.ip}`. This means:

- Adding a new node requires only an entry in `inventory.json` and a role block in `profile_infra.yaml`.
- Changing a node's IP requires updating only `inventory.json` — all playbooks pick up the change automatically.
- Role reassignment (e.g., moving a service between nodes) requires only editing `profile_infra.yaml`.

### Control Plane Constraints

`ai-master` is the sole Ansible controller. It is deliberately kept lightweight — running only `raphael-web` and the IAC repository. Heavy workloads (GPU inference, RAG indexing, STT/TTS) are pushed to the other three nodes. This separation ensures the control plane remains responsive even during large-scale provisioning operations.

### Integration with Raphael

The `lab-runner` tools package (`lab-runner/tools/__init__.py`) loads the registry and builds system prompts that include live cluster state. When Raphael needs to reason about infrastructure, it reads the current `SYNCED`/`DRIFT` status from the same files Ansible uses, creating a closed feedback loop between provisioning state and AI awareness.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **IAC** | Infrastructure as Code — managing infrastructure through machine-readable config files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to mount and access files over the network as if they were local. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in the RAG pipeline. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **SSH** | Secure Shell — the encrypted protocol Ansible uses to connect to and execute commands on remote nodes. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to text and text to spoken audio, respectively. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using exactly three letters (e.g., NFS, RAG, SSH). |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) does not match its *detected* configuration (what it actually is). |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — no action needed. |
| **3-State Model** | The architecture pattern where each node tracks three role states: *defined* (desired), *detected* (actual), and *future* (planned). |
| **Playbook** | An Ansible YAML file containing a list of tasks to automate on target nodes. |
| **Dry-run** | Running a playbook in preview mode to see what changes would be made without actually applying them. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:58 AM EST.*
