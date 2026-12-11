# Node Deep-Dive: ai-master

## Overview

`ai-master` is the homelab's **control plane and Ansible orchestrator**. It is a compact Lenovo ThinkCentre that runs no GPU workloads and hosts no inference models. Instead, it coordinates configuration management across every other node and serves the Raphael web interface—the lab's operational dashboard.

---

## Hardware Profile

| Component | Detail |
|-----------|--------|
| Node | `ai-master` (`192.168.1.102`) |
| Model | Lenovo ThinkCentre 10T8S2BC00, x86_64 |
| CPU | Intel Core i5-8500T @ 2.10 GHz (6 cores, 6 threads) |
| RAM | 16 GB DDR4-2666 (1 of 2 slots populated; 32 GB max) |
| Storage | 238.5 GB Lenovo NVMe SSD (`nvme0n1`) |
| GPU | Intel UHD Graphics 630 (integrated, no discrete GPU) |
| Network | Intel I219-V Gigabit Ethernet (`eno1`, 1000 Mb/s) |
| BIOS | LENOVO M1UKT28A (2019-02-18) |

**Key takeaway:** This is a low-power, fanless-class box with no CUDA capability. It is deliberately kept off the inference path and used exclusively for orchestration and control tasks.

---

## Roles

| Role | Status |
|------|--------|
| `control-plane` | Defined & Detected |
| `ansible-orchestrator` | Defined & Detected |

No future roles are planned. The node's job is singular: manage the rest of the lab.

---

## Services

### raphael-web

| Property | Value |
|----------|-------|
| Port | `8090` |
| Systemd Unit | `raphael-web.service` |
| State | Enabled & Running |

This is the **Raphael web interface**—the primary UI for interacting with the homelab. It is a user-space service running under the `maynard` account.

---

## Deployment: What Gets Installed

The Ansible playbook `playbooks/ai-master.yml` provisions the node in two phases:

### Phase 1 — Control-Plane Packages

Installed via `apt`:

- **ansible** — the orchestration engine itself, used to push configuration to all other nodes
- **git** — version-control client for pulling/pushing the `homelab-iac` repository
- **python3** and supporting libraries — runtime dependencies for Ansible modules and Raphael tooling

### Phase 2 — Raphael Web Service

The `raphael-web.service` systemd unit is installed and enabled. It binds to port **8090** and serves the Raphael dashboard, which provides:

- A chat interface for interacting with the AI assistant
- Node status visibility (drift detection, loaded models, service health)
- Tool invocation routing to downstream inference nodes

---

## How It Is Wired Together

### Data Flow

```
User Browser
    │
    ▼
raphael-web (:8090)  ← ai-master
    │
    ├──► raphael-router (:8090)  ← orin-nano (fast triage)
    │         │
    │         ├──► llama-server (:8080)  ← maynard-Z170N-Gaming-5 (Tier-1)
    │         └──► llama-server (:8080)  ← agx-orin (Tier-2)
    │
    └──► raphael-rag (:8002)  ← orin-nano / agx-orin (RAG retrieval)
```

`ai-master` does **not** run inference or vector databases. It routes requests outward:

- **Raphael router** on `orin-nano` handles fast triage and decides which inference tier handles a request.
- **Qdrant** vector stores live on `orin-nano` and `agx-orin` (port `6333`), not here.
- **STT/TTS** (speech-to-text / text-to-speech) services run on `orin-nano`.

### Configuration Management

The `homelab-iac` repository (checked out at `~/homelab-iac`) is the single source of truth. Key files:

| File | Purpose |
|------|---------|
| `inventory.json` | Live node addresses, SSH ports, hardware specs |
| `profile_infra.yaml` | Declarative intent: roles, services, drift state |
| `playbooks/ai-master.yml` | Provisioning playbook for this node |

Recent commits show active development on the **harness state machine** (a 4-phase pipeline: PLAN → VALIDATE → EXECUTE → UPDATE_STATE), **RAG sync** (incremental document sync to Qdrant, including OtterWiki), and **watchdog hardening** (2-stage stall abort, ticket deduplication, secret redaction).

### Drift Detection

The `profile_infra.yaml` file tracks three states per node:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

For `ai-master`, all three states are **active** with **zero drift**—the node matches its declared intent exactly.

---

## Recent Activity (from Git)

| Commit | Summary |
|--------|---------|
| `f29edaa` | Synced TOOL SAFETY INVARIANT with harness policy |
| `dac8ccd` | 2-stage stall abort, ticket dedup, secret redaction |
| `3b90bcc` | Refactored harness into 4-phase state machine |
| `dfe0085` | Send deleted document paths during incremental RAG sync |
| `aafa184` | Include OtterWiki in RAG sync and Qdrant updates |
| `c3af6f0` | Keep `rag_search` inline when verified lessons match |

These commits reflect ongoing hardening of the control plane's tool-safety policies and RAG pipeline reliability.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire homelab is managed declaratively via Ansible playbooks and YAML profiles in `homelab-iac`. `ai-master` is the IaC execution point. |
| **RAG** | Retrieval-Augmented Generation | The lab's knowledge pipeline. `ai-master` triggers RAG syncs but does not host the vector DB or retrieval service itself. |
| **STT** | Speech-to-Text | Runs on `orin-nano`, not here. Part of the voice interaction pipeline. |
| **TTS** | Text-to-Speech | Runs on `orin-nano`. Converts Raphael's responses to audio. |
| **NVMe** | Non-Volatile Memory Express | The fast SSD interface on `ai-master`'s storage—enables quick Ansible runs and git operations. |
| **Drift** | Configuration Drift | The delta between declared intent (`defined`) and observed reality (`detected`). Zero drift on `ai-master` means the node is in its desired state. |
| **Systemd Unit** | — | Linux service manager abstraction. `raphael-web.service` is the unit file that keeps the web UI running and auto-starts on boot. |
| **MoE** | Mixture of Experts | The model architecture loaded on `agx-orin` (Qwen4-35B-A3B). Not loaded on `ai-master`, but relevant to understanding why this node has no GPU. |
| **KV-cache** | Key-Value Cache | GPU memory used to store attention keys/values during inference. Another reason `ai-master` stays off the inference path—no GPU memory to spare. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:40 AM EST.*
