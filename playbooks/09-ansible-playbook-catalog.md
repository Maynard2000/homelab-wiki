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

**Handlers:** `Reload systemd` and `Restart raphael-mapper` fire on file changes, ensuring zero-downtime redeploys.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server on the Raspberry Pi 4 worker. It uses the Piper ONNX model with `espeak-ng` for phonemization, then applies a custom DSP pipeline ("Raphael voice"): a +4% pitch lift for a crystalline tone, an 11 ms harmonic shimmer at 18% wet mix, and tuned inference scales (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`) for a deadpan, crisp delivery. The server exposes a `/health` endpoint and synthesizes WAV audio on demand.

**Deployment flow:**

1. Uses `raw` module (no Python dependency on target) to escalate privileges via `doas`/`sudo`.
2. Sets system clock to a fixed timestamp.
3. Writes the full `server.py` to `/opt/piper/server.py` via heredoc.
4. The server loads the ONNX model at startup, creates an `InferenceSession` with `CPUExecutionProvider`, and serves HTTP requests.

**Key design note:** The playbook uses `gather_facts: false` and the `raw` module to avoid requiring Python on the target before the venv is bootstrapped — a deliberate bootstrap-safe pattern.

---

### 3. `deploy-orin-llm.yml` — LLM Inference Server (AGX Orin)

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Runtime** | `llama-server` (llama.cpp CUDA) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |

**What it does:** Downloads a large quantized GGUF model to a shared models directory, then deploys a `llama-server` systemd service configured for CUDA inference on the AGX Orin's GPU. The service orders after `network-online.target` and `jetson-clocks.service` to ensure GPU clocks are pinned before inference begins.

**Deployment flow:**

1. Ensures the models directory exists (owned by `maynard`, mode `0755`).
2. Downloads the ~19.8 GB GGUF file with a 3600-second timeout.
3. Writes the systemd unit with `After=network-online.target jetson-clocks.service`.

---

### 4. `z170n.yml` — Workstation LLM & Tool-Calling Template

| Property | Detail |
|---|---|
| **Target host** | `z170n` (GTX 1080 Ti) |
| **Runtime** | `llama-server` (llama.cpp) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |

**What it does:** Deploys a `llama-server` instance on the GTX 1080 Ti workstation and pushes a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that enables tool-calling for Qwen2.5-Coder. The template injects structured `<tools>` XML blocks into the system prompt, allowing the model to emit function calls in a parseable format.

**Deployment flow:**

1. Copies the Jinja template to `{{ models_dir }}/qwen2.5-coder-tools.jinja` (owned by `{{ ai_user }}`, mode `0664`).
2. Writes the `llama-server` systemd unit ordered after `network-online.target`.

---

### 5. `inspect-tts-env.yml` — Dataset Curation Script Fetcher

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from the Orin's TTS dataset directory back to the control node. This is a diagnostic/audit tool — no changes are made on the target.

---

## Service & Port Summary

| Service | Host | Port | Systemd Unit | User |
|---|---|---|---|---|
| `raphael-mapper` | `orin-nano` | `8003` | `raphael-mapper.service` | `raphael` |
| TTS Server | `pi4-worker-01` | *(default HTTP)* | *(managed via raw)* | root |
| `llama-server` (32B) | `orin-nano` | *(llama.cpp default)* | `llama-server.service` | `maynard` |
| `llama-server` (1080 Ti) | `z170n` | *(llama.cpp default)* | `llama-server.service` | `ai_user` |

---

## Design Principles

- **Hardware-agnostic playbooks:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades without edits.
- **Bootstrap-safe deploys:** The TTS playbook uses `raw` + `gather_facts: false` to avoid Python prerequisites on bare targets.
- **Idempotent systemd management:** All service playbooks use `daemon_reload: true` and handler-driven restarts, making re-runs safe.
- **Search before reading:** When auditing across playbooks, use `grep_repo` first to extract matching lines rather than reading every file sequentially.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:39 PM EST.*
