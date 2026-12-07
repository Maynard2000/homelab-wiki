# Ansible Playbook Catalog

## Overview

The `homelab-iac` repository is an Ansible-driven infrastructure-as-code collection that provisions, deploys, and maintains services across a heterogeneous fleet of nodes — from a GTX 1080 Ti workstation (`z170n`) to an NVIDIA AGX Orin (`orin-nano`), a Raspberry Pi 4 worker (`pi4-worker-01`), and a sandbox node (`sandbox-pi`). All playbooks are orchestrated from a single control node under the user `maynard`, using a shared inventory and SSH key (`/home/maynard/.ssh/id_ed25519_homelab`).

---

## Global Configuration

| Setting | Value | Source |
|---|---|---|
| Default inventory | `/home/maynard/homelab-iac/inventory.ini` | `ansible.cfg` |
| Remote user | `maynard` | `ansible.cfg` |
| Host key checking | Disabled | `ansible.cfg` |
| SSH key (sandbox) | `/home/maynard/.ssh/id_ed25519_homelab` | `LESSONS.md` |

The sandbox inventory (`/home/maynard/.hermes/inventories/sandbox/hosts.yml`) uses a standard `all → children → sandbox / appliance` YAML structure with SSH connections. A known pitfall: play-level list syntax combined with `ansible_connection: local` can cause playbooks to execute locally on `ai-master` instead of SSH-ing to the target at `.99`. Always verify with:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

---

## Playbook Catalog

### 1. `deploy_mapper.yml` — Raphael AST Repo & Web Contract Mapper

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Service name** | `raphael-mapper` |
| **Port** | `8003` |
| **Install directory** | `/opt/raphael-mapper` |
| **Service user** | `raphael` (system user, no login shell) |
| **Runtime** | Python venv → Uvicorn serving FastAPI |

**What it does:** Deploys a FastAPI web application that performs AST (Abstract Syntax Tree) parsing of repositories and web contracts using `tree-sitter` (with JavaScript grammar), `beautifulsoup4`, and `tinycss2`. The service listens on port `8003` on all interfaces.

**Deployment flow:**

1. Creates a dedicated system user `raphael` (`/usr/sbin/nologin`, no home directory).
2. Creates `/opt/raphael-mapper` owned by `raphael`.
3. Creates a Python virtual environment inside the install directory.
4. Installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, `tinycss2`.
5. Copies application source from `files/raphael-mapper/` into the install directory.
6. Writes a systemd unit (`/etc/systemd/system/raphael-mapper.service`) that runs `uvicorn main:app --host 0.0.0.0 --port 8003` as user `raphael`, with `Restart=always` and `RestartSec=3`.
7. Enables and starts the service with `daemon_reload: true`.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` fire on file changes, ensuring zero-downtime redeployment.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech HTTP server on the Raspberry Pi 4 worker. It uses the Piper neural TTS engine (`onnxruntime` with `CPUExecutionProvider`) and applies a bespoke DSP pipeline called "Raphael voice tuning":

- **+4% pitch lift** via linear interpolation for a youthful, crystalline tone.
- **11 ms harmonic shimmer** (18% wet delay mix) for a subtle "Voice of the World" resonance.
- **Deadpan synthesis scales:** `noise_scale=0.25`, `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).

The server exposes a `/health` endpoint and synthesizes WAV audio from text input. Phoneme conversion is handled by `espeak-ng` in IPA mode, mapped through the model's `phoneme_id_map`.

**Deployment flow:** The playbook uses a `raw` module (no Python dependency on target) to write the entire `server.py` inline, set the system clock, and restart the service — a deliberate choice for minimal bootstrap dependencies on the Pi.

---

### 3. `deploy-orin-llm.yml` — LLM Inference on AGX Orin

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Runtime** | `llama-server` (llama.cpp CUDA) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |
| **Dependencies** | `network-online.target`, `jetson-clocks.service` |

**What it does:** Downloads a large quantized GGUF model to the models directory, then creates and enables a systemd service for `llama-server` — an OpenAI-compatible inference server built on llama.cpp with CUDA acceleration. The service is ordered after `jetson-clocks.service` to ensure the Orin's GPU clocks are properly configured before inference begins.

---

### 4. `z170n.yml` — GTX 1080 Ti Workstation

| Property | Detail |
|---|---|
| **Target host** | `z170n` |
| **Services** | `llama-server`, Qwen2.5-Coder tool-calling template |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |

**What it does:** Deploys a llama.cpp inference server on the GTX 1080 Ti workstation and pushes a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that enables tool-calling/function-calling for the Qwen2.5-Coder model. The template is written to the models directory owned by the `ai_user` with mode `0664`.

---

### 5. `inspect-tts-env.yml` — Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from the Orin's TTS dataset directory back to the control node. Used for auditing dataset curation logic without SSH-ing in manually.

---

## Design Principles

Per `lab-runner/SKILLS.md`, all playbooks follow hardware-agnostic conventions:

- **Use `ansible_facts`** (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) rather than hardcoded paths or device names.
- **Use filesystem UUIDs/labels** (`UUID=...`) for mount references.
- **Use capability checks** (`command -v nvidia-smi`) to detect GPU availability at runtime.
- **`hardware_inventory` and `discover_nodes`** are the sole source of truth for live hardware specs.

This ensures playbooks survive hardware upgrades, drive swaps, and node migrations without edits.

---

## Port & Service Summary

| Service | Host | Port | Systemd Unit |
|---|---|---|---|
| Raphael AST Mapper | `orin-nano` | `8003` | `raphael-mapper.service` |
| Raphael TTS | `pi4-worker-01` | *(HTTP, port TBD)* | *(managed via raw restart)* |
| llama-server (Orin) | `orin-nano` | *(llama.cpp default)* | `llama-server.service` |
| llama-server (z170n) | `z170n` | *(llama.cpp default)* | `llama-server.service` |

> **Note:** Port `8080` on `sandbox-pi` is occupied by an existing `python3` service — avoid binding containers to it (documented in `LESSONS.md`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:55 AM EST.*
