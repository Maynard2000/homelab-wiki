# Homelab Goals & 3-Tier Architecture

## What This Homelab Is

This is a **3-tier asymmetric inference architecture** built around a control plane that orchestrates AI workloads across heterogeneous hardware. The core design principle: **separate the brain from the brawn**. The control plane handles routing, tool registries, and state management—never heavy model weights or vector databases. Inference and retrieval are offloaded to dedicated GPU nodes, keeping the orchestrator lightweight and responsive.

The homelab runs **8 nodes** spanning Raspberry Pis, Jetson modules, and x86 desktops, managed via Infrastructure as Code (IaC) with a declarative `profile_infra.yaml` that tracks defined intent vs. detected reality.

---

## Node Inventory

| Node (`IP`) | Hardware | Role |
|---|---|---|
| `pihole` (`192.168.1.2`) | Pi 4B, 3.7 GB RAM | DNS / ad-blocking |
| `sandbox` (`192.168.1.99`) | Pi 4B, 3.7 GB RAM | Testing / experimentation |
| `ai-master` (`192.168.1.102`) | Intel i5-8500T, 15 GB RAM | Control plane / orchestrator |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Intel i7-6700K + GTX 1080 Ti, 15 GB RAM | Tier-1 fast tactician |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX, 15 GB RAM | Tier-0 router / edge services |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, 30 GB RAM | Tier-2 deep strategist |
| `appliance` (`192.168.1.167`) | Pi 4B, 7.6 GB RAM | Utility / infrastructure |
| `worker-01` (`192.168.1.196`) | Pi 4B, 3.7 GB RAM | Worker node |

---

## The 3-Tier Inference Architecture

### Tier-0: Router & Capability Gate (`orin-nano`)

The **router triage** layer runs on the Jetson Orin NX at `192.168.1.116:8085`. It classifies incoming requests and decides which tier should handle them. This node also hosts:

- **STT** (Speech-to-Text) on port `8001`
- **TTS** (Text-to-Speech) on port `8880`
- **Mapper** service on port `8003`
- **Wiki** hosting

The router uses a small model (`Qwen2.5-3B-Instruct-Q4_K_M.gguf`)—fast enough for triage decisions without burning GPU cycles on heavy inference.

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

The **bare-metal inference** node at `192.168.1.103` runs `llama-server` on port `8080` with `qwen2.5-coder-7b`. This tier handles code generation, quick tactical queries, and tasks needing speed over depth. The GTX 1080 Ti provides dedicated VRAM isolation—no shared memory contention with other workloads.

### Tier-2: Deep Strategist (`agx-orin`)

The **edge AI worker** at `192.168.1.128` is the heavyweight. It runs:

- **llama-server** on port `8080` with `Qwen4-35B-A3B-UD-IQ4_XS` (a 35B MoE model)
- **Qdrant** vector database on port `6333`
- **Raphael-RAG** retrieval service on port `8002`
- **Vision model** (planned, on-demand) on port `8082`

The AGX Orin's 30 GB unified memory accommodates the large model plus vector search without swapping.

---

## How It's Wired Together

### Data Flow

1. **Request arrives** at the control plane (`ai-master`)
2. **Router triage** (`orin-nano:8085`) classifies the request
3. **Capability gate** determines which tier has the right model/tools
4. **Request dispatched** to Tier-1 (`maynard:8080`) or Tier-2 (`agx-orin:8080`)
5. **RAG augmentation** pulls context from Qdrant (`agx-orin:6333`) via `raphael-rag` (`agx-orin:8002`)
6. **Response returned** through the control plane

### Key Ports

- `8080` — llama-server (both maynard and agx-orin)
- `8085` — Router triage (orin-nano)
- `6333` — Qdrant vector DB (agx-orin)
- `8002` — RAG service (agx-orin)
- `8001` — STT (orin-nano)
- `8880` — TTS (orin-nano)
- `8003` — Mapper (orin-nano)
- `8081` — PXE HTTP (configurable)

### Deployment & State Management

Services are managed via **systemd** units (e.g., `qdrant.service`, `llama-server.service`, `raphael-rag.service`). The `profile_infra.yaml` uses a three-state semantics model:

- **Defined**: Operator-authored intent (authoritative)
- **Detected**: Machine-observed reality (read-only, refreshed by discovery)
- **Future**: Planned work (excluded from drift calculations)

Drift is calculated by comparing defined vs. detected states. Currently all nodes report **zero drift**—intent matches reality.

### Recent Architecture Changes

- **4-phase state machine** refactored into PLAN → VALIDATE → EXECUTE → UPDATE_STATE
- **2-stage stall abort** with ticket dedup and secret redaction for watchdog hardening
- **Incremental RAG sync** now sends deleted document paths and syncs Qdrant on every commit
- **OtterWiki** included in RAG sync pipeline

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA | Meaning | Why It Matters Here |
|-----|---------|-------------------|
| **IaC** | Infrastructure as Code | `profile_infra.yaml` declares desired state; no manual SSH config |
| **RAG** | Retrieval-Augmented Generation | Qdrant + raphael-rag give models access to private knowledge |
| **STT** | Speech-to-Text | Voice input pipeline on orin-nano:8001 |
| **TTS** | Text-to-Speech | Voice output pipeline on orin-nano:8880 |
| **MoE** | Mixture of Experts | Qwen4-35B-A3B uses MoE—35B total params but only ~3B active per token, fitting in unified memory |
| **PXE** | Preboot Execution Environment | Network boot for provisioning new nodes (port 8081) |
| **DNS** | Domain Name System | Pi-hole provides network-wide DNS filtering |
| **VRAM** | Video RAM | Dedicated GPU memory on maynard's 1080 Ti; isolated from system RAM |
| **KV-cache** | Key-Value Cache | Stores attention keys/values during inference; large models need significant VRAM for this |
| **OOM** | Out of Memory

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:02 PM EST.*
