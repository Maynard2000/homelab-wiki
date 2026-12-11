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
- Installs and enables a systemd unit for the TTS server.

---

### 2. `deploy-orin-multimodal.yml`

**What it does:** Deploys Raphael Multimodal Sidecars (STT, TTS, and on-demand vision) to the AGX Orin node.

**Key actions:**

- Creates a systemd service `raphael-vision.service` at `/etc/systemd/system/raphael-vision.service` (mode `0644`).
- The vision sidecar runs **Qwen2.5-VL-7B** via `llama-server` with the following configuration:
  - **Model:** `qwen2.5-vl-7b/Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf`
  - **Multimodal projection:** `mmproj-F16.gguf`
  - **GPU layers:** `-ngl 99` (full offload)
  - **Context:** 8192 tokens, quantized KV cache (`-ctk q8_0`, `-ctv q8_0`)
  - **Flash attention:** enabled (`-fa on`)
  - **Runtime cap:** `RuntimeMaxSec=3600` (1 hour)
  - **User:** `maynard`
- Service is socket-activated (`Requires=raphael-vision.socket`) and enabled via `multi-user.target`.
- Reloads systemd after unit creation.

---

### 3. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 text-to-speech engine on `orin-nano`.

---

### 4. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes GPT-SoVITS v2 on custom voice clips on `orin-nano`.

---

### 5. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker node(s) for data collection pipelines.

---

### 6. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` running a 32B parameter model on the AGX Orin.

---

## Mutating Tools & Safety Gates

Recent commits have hardened the repository's mutating operations:

- **`reset_sandbox`** — A verified tool for immutable overlayroot resets. It is gated behind a **confirmation mechanism** (commit `e79e263`) and passes the `homelab-iac` `inventory.ini` to verify boot timestamp changes after execution (commit `3aa41d3`).
- **`create_tool`** — Fence/think stripping and syntax retry logic has been hardened (commit `4cea7fc`) to prevent malformed tool invocations.

---

## Resilience: Hang-Watchdog

A **180-second background hang-watchdog** is wired into task heartbeats and the ticket engine (commit `5bd72a6`). If a task exceeds 180 seconds without a heartbeat signal, the watchdog triggers escalation through the ticket system.

---

## Infrastructure Profile (`profile_infra.yaml`)

The `profile_infra.yaml` file defines node roles and service expectations:

- **AI Master node** roles: `control-plane`, `ansible-orchestrator`
- **Services defined:** `raphael-web` on port `8090` via `raphael-web.service` (state: enabled, running)
- **Pi-hole** is registered with its own endpoint configuration (IP, SSH port, FQDN)

---

## Naming Conventions

Per commit `da25942`, the former `pi4-worker-01` has been renamed to **`worker-01`** across telemetry metadata, triage, and inventory files.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:41 PM EST.*
