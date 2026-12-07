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

**Handlers:** `Reload systemd` and `Restart raphael-mapper` fire on file changes, ensuring zero-downtime config propagation.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server on the Raspberry Pi 4 worker. It uses the Piper ONNX model (`en_US-amy-medium`) with `espeak-ng` for phonemization, then applies a custom DSP chain: a +4% pitch lift for a youthful/crystalline tone, plus an 11 ms harmonic shimmer (18% wet mix) for a distinctive "Voice of the World" character. Synthesis parameters are tuned for a deadpan, crisp delivery (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`).

**Deployment flow:**

1. Uses `raw` module (no Python dependency on target) to escalate privileges.
2. Sets the system clock to a fixed date for reproducibility.
3. Writes a self-contained `server.py` to `/opt/piper/` that:
   - Loads the ONNX model via `onnxruntime` with `CPUExecutionProvider`.
   - Converts input text to phoneme IDs via `espeak-ng --ipa=3`.
   - Runs inference and applies the custom DSP post-processing.
   - Serves WAV audio over HTTP with a `/health` endpoint.
4. The server is a single-file Python HTTP server — no systemd unit is written in this playbook (the service is managed externally or restarted manually).

---

### 3. `deploy-orin-llm.yml` — LLM Inference Server (AGX Orin)

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Runtime** | `llama-server` (llama.cpp CUDA) |
| **Models directory** | `{{ models_dir }}` (owned by `maynard`) |

**What it does:** Downloads a large quantized GGUF model to the AGX Orin and sets up a `llama-server` systemd service for CUDA-accelerated inference. The service is ordered after `network-online.target` and `jetson-clocks.service` (ensuring GPU clocks are configured before inference starts).

**Deployment flow:**

1. Ensures the models directory exists with `0755` permissions.
2. Downloads the ~19.8 GB GGUF file via `ansible.builtin.get_url` with a 3600-second timeout.
3. Writes `/etc/systemd/system/llama-server.service` with CUDA inference configuration.

---

### 4. `z170n.yml` — Workstation LLM & Chat Template

| Property | Detail |
|---|---|
| **Target host** | `z170n` (GTX 1080 Ti) |
| **Runtime** | `llama-server` (llama.cpp, OpenAI-compatible) |

**What it does:** Deploys a `llama-server` systemd unit on the GTX 1080 Ti workstation for OpenAI-compatible inference, and pushes a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that enables tool-calling for Qwen2.5-Coder. The template handles system prompts, tool definitions (serialized as JSON within XML tags), and multi-turn conversation formatting.

**Deployment flow:**

1. Writes the Jinja template to `{{ models_dir }}/qwen2.5-coder-tools.jinja` owned by `{{ ai_user }}`.
2. Writes `/etc/systemd/system/llama-server.service` ordered after `network-online.target`.

---

### 5. `inspect-tts-env.yml` — Dataset Curation Script Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` (control node) |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `orin-nano` back to the control node for review. This is a read-only diagnostic playbook — no changes are made on the target.

---

## Design Principles

Per `lab-runner/SKILLS.md`, all playbooks follow hardware-agnostic conventions:

- **Use `ansible_facts`** (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) rather than hardcoded paths or device names.
- **Use filesystem UUIDs/labels** (`UUID=...`) for mount references.
- **Use capability checks** (`command -v nvidia-smi`) to detect GPU availability at runtime.
- **Search before reading:** Use `grep_repo` for cross-playbook audits rather than sequential file reads, respecting context budget telemetry.

---

## Port & Service Summary

| Service | Host | Port | Systemd Unit |
|---|---|---|---|
| `raphael-mapper` | `orin-nano` | `8003` | `/etc/systemd/system/raphael-mapper.service` |
| `llama-server` (Orin) | `orin-nano` | — | `/etc/systemd/system/llama-server.service` |
| `llama-server` (z170n) | `z170n` | — | `/etc/systemd/system/llama-server.service` |
| Raphael TTS | `pi4-worker-01` | — | Managed externally |

> **Note:** Port `8080` on `sandbox-pi` is already occupied by an existing `python3` service. Container port bindings to `8080` will fail with `address already in use`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:28 AM EST.*
