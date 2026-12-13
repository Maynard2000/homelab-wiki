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

Provisioning state is split across two authoritative files that Ansible reads at playbook execution time:

- **`inventory.json`** — the canonical host map. Each entry pairs a hostname with its IP address and SSH connection parameters. Playbooks reference hosts by variable (e.g., `${INVENTORY.ai-master.ip}`) rather than literal addresses, so a node re-addressing requires only a single-file update.
- **`profile_infra.yaml`** — the role and service definition file. It declares which roles are **defined** for each node, which services should be running, and what **future roles** are planned. This file is the "desired state" input for the 3-State drift evaluation.

### Drift Detection Logic

The `lab-runner` tooling reads `profile_infra.yaml` and compares each node's **defined** roles/services against **detected** roles/services on the live host. The comparison is straightforward:

```
drift = "DRIFT" if (defined_roles != detected_roles
                     or defined_services != detected_services)
          else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This output feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster state without manual intervention.

### Key Services by Node

| Service | Host | Function |
|:---|:---|:---|
| `raphael-web` | `ai-master` | Control plane UI & API |
| `raphael-router` | `orin-nano` | Fast triage routing |
| `raphael-stt` / `tts` | `orin-nano` | Speech-to-text / TTS |
| `raphael-rag` | `orin-nano` | RAG pipeline + Qdrant |
| `llama-server` | `maynard-Z170N-Gaming-5` | Fast GPU inference |
| `llama-server` | `agx-orin` | Deep reasoning inference |

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. If a playbook detects a problem, it logs the issue and continues — a human must explicitly review and approve corrective actions.

### Wiring the Control Plane

1. **Clone `homelab-iac`** to `ai-master` at `~/homelab-iac`.
2. **Configure `inventory.json`** with all four nodes' hostnames, IPs, and SSH keys.
3. **Define roles** in `profile_infra.yaml` — assign each node its role slot (Control Plane, Sensory & RAG Hub, Tier-1, Tier-2) and list expected services.
4. **Run the playbook** against the target inventory to converge state.

### SSH & Connectivity

Ansible connects to each node via SSH using credentials defined in `inventory.json`. The control plane (`ai-master`) acts as the jump host — all other nodes are reachable from it. No external orchestration service is required; the Ansible controller is self-contained on `ai-master`.

### Drift Monitoring Integration

The `lab-runner` tools package (`tools/__init__.py`) loads the profile registry at import time via `reload_registry()`. It iterates all nodes, evaluates drift, and appends the 3-State architecture summary to the system prompt. This means every AI interaction carries current cluster state context — no separate monitoring daemon is needed.

### Adding a New Node

To provision a new node:

1. Add its hostname and IP to `inventory.json`.
2. Add a role entry in `profile_infra.yaml` with defined roles and services.
3. Run the Ansible playbook to configure the node.
4. On next `lab-runner` execution, the node appears in the 3-State report as `DRIFT` until detected state matches defined state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can read/write them. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized chip optimized for parallel math, used here for AI model inference. |
| **SSH** | Secure Shell — an encrypted protocol for remotely controlling another computer over a network. |
| **IaC** | Infrastructure as Code — managing servers and networks through code files rather than manual setup. |
| **DRIFT** | A status flag meaning the node's actual configuration differs from what the profile file says it should be. |
| **SYNCED** | A status flag meaning the node's actual configuration matches the desired profile — no action needed. |
| **3-State Model** | The pattern of tracking each node's *defined* roles (desired), *detected* roles (actual), and *future* roles (planned). |
| **Qdrant** | A vector database used to store and search embeddings for the RAG pipeline. |
| **`llama-server`** | The inference server process that runs large language models on a node's GPU for text generation. |
| **Playbook** | An Ansible YAML file containing a list of tasks to execute on target hosts. |
| **Inventory** | The Ansible configuration file listing all managed hosts and their connection details. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:36 AM EST.*
