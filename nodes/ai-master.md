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

- **ansible** — the orchestration engine itself, used to push configuration to every other node in the lab.
- **git** — version-control client for pulling and pushing the `homelab-iac` repository.

### Phase 2 — Raphael Web Service

- The `raphael-web.service` systemd unit is installed and enabled, binding to port **8090**.
- The service runs as a user-space process under the `maynard` account.

---

## How It Is Wired Together

### Ansible Orchestration

`ai-master` hosts the `~/homelab-iac` repository, which is the single source of truth for the entire lab's configuration. From here, Ansible playbooks target every registered node:

- **`orin-nano`** — Sensory & RAG Hub (router, STT/TTS, Qdrant, OtterWiki, NFS)
- **`maynard-Z170N-Gaming-5`** — Tier-1 Fast Tactician (bare-metal GPU inference via `llama-server`)
- **`agx-orin`** — Tier-2 Deep Strategist (high-context deep reasoning, Qdrant/RAG mirror)

The `profile_infra.yaml` file defines each node's roles, services, and expected state. Ansible reads this profile and reconciles actual machine state against it—any mismatch is flagged as **drift**.

### Raphael Control Plane

The `raphael-web` service on port 8090 serves as the operational dashboard. It handles:

- **PI routing** — directing incoming requests to the appropriate inference tier.
- **Tool registries** — managing which tools the AI can invoke.
- **State management** — tracking the lab's current configuration and health.

It never handles heavy model weights or vector databases; those live on `orin-nano` and `agx-orin`.

### Data Flow Summary

1. **Configuration changes** flow from `ai-master` → Ansible → all nodes.
2. **User interactions** hit `raphael-web` on `:8090`, which routes inference requests to `maynard-Z170N-Gaming-5` (fast tasks) or `agx-orin` (deep reasoning).
3. **RAG queries** are served by Qdrant instances on `orin-nano` and `agx-orin`; `ai-master` does not store vectors.
4. **Drift detection** compares `profile_infra.yaml` (defined state) against machine-observed reality (detected state) on every node.

### Recent Changes

Recent commits show active hardening of the control plane:

- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS` to prevent unsafe tool execution.
- **Watchdog improvements** — 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction.
- **Harness refactor** — extracted a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`).
- **RAG sync** — incremental `sync_rag` now sends deleted document paths; OtterWiki included in sync; Qdrant synced on every commit.

---

## Drift Status

| Metric | Value |
|--------|-------|
| Defined Status | active |
| Detected Status | active |
| Drift | **none** |
| Loaded Models | none (by design) |

The node is fully reconciled. No configuration drift detected.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **NVMe** | Non-Volatile Memory Express | `ai-master` uses an NVMe SSD for fast local storage of the IaC repo and service logs. |
| **RAG** | Retrieval-Augmented Generation | The lab's knowledge-retrieval pipeline; `ai-master` triggers RAG syncs but does not host vector databases itself. |
| **STT** | Speech-to-Text | Hosted on `orin-nano`; `ai-master` routes voice inputs but does not run STT locally. |
| **TTS** | Text-to-Speech | Same as STT—runs on `orin-nano`, not on the control plane. |
| **PI** | Personal Intelligence | The routing layer managed by `raphael-web` that directs requests to the right inference tier. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repo on `ai-master` is the IaC source of truth—every node's config is version-controlled and reproducible. |
| **Drift** | Configuration Drift | The difference between *defined* state (what `profile_infra.yaml` says) and *detected* state (what the machine actually runs). Zero drift = healthy lab. |
| **Systemd Unit** | — | Linux service manager; `raphael-web.service` ensures the web interface starts on boot and restarts on failure. |
| **NFS** | Network File System | Hosted on `orin-nano`; provides shared filesystem access across nodes. |
| **MoE** | Mixture of Experts | The model architecture loaded on `agx-orin` (Qwen4-35B-A3B); `ai-master` never loads these weights. |
| **OOM** | Out of Memory | A failure mode where a process exceeds available RAM; `ai-master`'s 16 GB is sufficient because it runs no models. |
| **TTL** | Time to Live | Relevant to cache entries and DNS; not a primary concern on this stateless control node. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:26 AM EST.*
