# Ansible Playbook Catalog Reference

## Overview

This page documents the Ansible playbooks maintained in the `homelab-iac` repository. Each playbook automates the deployment, configuration, and lifecycle management of services across the homelab's nodes. Playbooks are the single source of truth for infrastructure state — running them from scratch should produce a fully operational environment.

The repository also includes **mutating tools** (e.g., `reset_sandbox`) gated behind a confirmation mechanism, and a **180-second background hang-watchdog** wired into task heartbeats and the ticket engine for resilience.

---

## Playbook Inventory

| Playbook File | Target Host(s) | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | Ubuntu nodes | Deploys Piper-based TTS HTTP server |
| `deploy-gpt-sovits.yml` | `orin-nano` | Deploys GPT-SoVITS v2/v3 TTS engine |
| `finetune-gpt-sovits.yml` | `orin-nano` | Fine-tunes GPT-SoVITS v2 on voice clips |
| `deploy_raphael_harvester.yml` | Worker node(s) | Creates dataset staging directories |
| `deploy-orin-multimodal.yml` | `agx-orin` | Deploys STT, TTS, and vision sidecars |
| `deploy-orin-llm.yml` | AGX Orin | Builds and deploys CUDA llama-server (32B) |

---

## Playbook Details

### 1. `deploy_raphael_tts_ubuntu.yml`

**What it does:** Deploys a lightweight text-to-speech HTTP server powered by the Piper ONNX inference engine.

**Key actions:**

- Copies a Python server script (`server.py`) into `/opt/piper/` with executable permissions (`0755`), owned by the configured `raphael_user`.
- The server uses `onnxruntime` and `numpy` to run inference against a pre-trained voice model:
  - **Model:** `/opt/piper/voices/en_US-amy-medium.onnx`
  - **Config:** `/opt/piper/voices/en_US-amy-medium.onnx.json`
- Installs and enables a systemd unit (`raphael-tts`) configured with `WantedBy=multi-user.target`, ensuring it starts on boot.
- Performs a health check by polling `http://localhost:8880/health` (up to 10 retries, 1-second delay) to confirm the service is live.

---

### 2. `deploy-orin-multimodal.yml`

**What it does:** Deploys Raphael Multimodal Sidecars — STT, TTS, and an on-demand vision service — onto the AGX Orin node.

**Key actions (vision sidecar):**

- Creates a systemd socket-activated service (`raphael-vision.service`) that runs **Qwen2.5-VL-7B** via `llama-server`:
  - **Model:** `Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf`
  - **Multimodal projector:** `mmproj-F16.gguf`
  - **Flags:** `-ngl 99` (full GPU offload), `-c 8192` context, `-ctk q8_0`, `-ctv q8_0`, `-fa on` (flash attention)
  - **User:** `maynard`
  - **Runtime cap:** `RuntimeMaxSec=3600` (1 hour max), `TimeoutStopSec=15`
- Socket activation via `raphael-vision.socket` — the service starts on demand when a connection arrives, conserving GPU memory.
- Reloads systemd after unit file creation.

---

### 3. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` running a 32B parameter model on the AGX Orin. This is the primary LLM inference endpoint for the homelab.

---

### 4. `deploy-gpt-sovits.yml` & `finetune-gpt-sovits.yml`

**What they do:**

- **Deploy:** Installs GPT-SoVITS v2/v3 on `orin-nano` for high-quality voice cloning TTS.
- **Fine-tune:** Runs a training pipeline against user-provided voice clips to adapt the model to a specific speaker.

---

### 5. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes for data collection and harvester pipelines.

---

## Infrastructure Profile

The `profile_infra.yaml` file defines node roles and expected service states. For the **ai-master** node:

| Role | Details |
|---|---|
| `control-plane` | Cluster control plane |
| `ansible-orchestrator` | Runs playbooks against fleet |
| Service: `raphael-web` | Port `8090`, unit `raphael-web.service`, state: enabled |
| Drift status | **None** — defined state matches detected state |

---

## Mutating Tools & Safety

Recent commits have hardened the tooling layer:

- **`reset_sandbox`** — A verified tool for immutable overlayroot resets. It passes the `homelab-iac` `inventory.ini` and verifies boot timestamp changes post-reset. Now gated behind the **mutating_tools confirmation gate** to prevent accidental execution.
- **`create_tool` fence/think stripping** — Hardened syntax retry logic to prevent malformed tool creation.
- **Hang-watchdog** — A 180-second background watchdog wired into task heartbeats and the ticket engine, ensuring stalled playbooks or tasks are detected and escalated.

---

## Telemetry & Naming

Per recent changes, `pi4-worker-01` has been renamed to **`worker-01`** across telemetry metadata, triage logic, and inventory files. Ensure any external references are updated accordingly.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:09 AM EST.*
