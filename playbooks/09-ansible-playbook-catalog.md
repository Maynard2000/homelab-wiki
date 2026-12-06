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

**Handlers:** `Reload systemd` and `Restart raphael-mapper` fire on file changes, ensuring zero-downtime redeploys when source files are updated.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server that synthesizes speech using the Piper ONNX model with a tuned "Raphael voice" DSP pipeline. The server exposes a `/health` endpoint and a synthesis endpoint.

**Deployment flow:**

1. Uses `raw` module (no Python dependency on target) to set the system clock and write `server.py` via a heredoc.
2. The server loads the ONNX model at startup via `onnxruntime` with `CPUExecutionProvider`.
3. Text is phonemized using `espeak-ng --ipa=3`, mapped to phoneme IDs via the model's config, then fed to the ONNX session.
4. A custom DSP post-processing step (`apply_raphael_dsp`) applies a +4% pitch lift and an 11ms harmonic shimmer (18% wet delay mix) to produce the characteristic "crystalline" voice tone.
5. Inference scales are tuned: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
6. Output is raw PCM wrapped in a WAV header and served over HTTP.

---

### 3. `deploy-orin-llm.yml` — LLM Inference Server (AGX Orin)

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Runtime** | `llama-server` (llama.cpp CUDA backend) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |

**What it does:** Downloads a large quantized LLM and deploys it as a CUDA-accelerated inference server on the AGX Orin.

**Deployment flow:**

1. Ensures the models directory exists (owned by `maynard`, mode `0755`).
2. Downloads the GGUF model file with a 3600-second timeout.
3. Writes a systemd unit ordered `After=network-online.target jetson-clocks.service` to ensure GPU clocks are pinned before inference starts.

---

### 4. `z170n.yml` — Workstation LLM & Chat Template

| Property | Detail |
|---|---|
| **Target host** | `z170n` (GTX 1080 Ti) |
| **Runtime** | `llama-server` (llama.cpp, OpenAI-compatible API) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |

**What it does:** Deploys an OpenAI-compatible inference server on the GTX 1080 Ti workstation and pushes a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that enables tool-calling for Qwen2.5-Coder. The template is written to the models directory owned by the `ai_user`.

---

### 5. `inspect-tts-env.yml` — Dataset Curation Script Fetcher

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from the Orin's TTS dataset directory back to the control node for review. No changes are made on the target.

---

## Design Principles

Per `lab-runner/SKILLS.md`, all playbooks follow hardware-agnostic conventions:

- **Facts over hardcoding:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades and node migrations.
- **Filesystem UUIDs/labels:** Mount references use `UUID=...` rather than device paths.
- **Search before reading:** When auditing across playbooks, use `grep_repo` first to extract matching lines rather than reading every file sequentially.

---

## Port & Service Summary

| Service | Host | Port | Systemd Unit |
|---|---|---|---|
| `raphael-mapper` | `orin-nano` | `8003` | `raphael-mapper.service` |
| TTS Server | `pi4-worker-01` | *(HTTP, port not specified in playbook)* | *(managed via raw/doas)* |
| `llama-server` (32B) | `orin-nano` | *(llama.cpp default)* | `llama-server.service` |
| `llama-server` (1080 Ti) | `z170n` | *(llama.cpp default)* | `llama-server.service` |

> **Note:** Port `8080` on `sandbox-pi` is already occupied by an existing `python3` service — avoid binding containers to it (documented in `LESSONS.md`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:57 UTC.*
