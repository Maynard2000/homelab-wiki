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

**Handlers:** `Reload systemd` (daemon reload) and `Restart raphael-mapper` (service restart) — both triggered by file changes or unit updates.

---

### 2. `deploy-orin-llm.yml` — LLM Inference Server on AGX Orin

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Service unit** | `/etc/systemd/system/llama-server.service` |
| **Runtime** | llama.cpp CUDA inference server |

**What it does:** Downloads a large quantized GGUF model file to a shared models directory, then creates a systemd service that runs `llama-server` with CUDA acceleration. The service is ordered after `network-online.target` and `jetson-clocks.service` (ensuring GPU clocks are set before inference begins).

**Deployment flow:**

1. Ensures the models directory exists, owned by `maynard`, mode `0755`.
2. Downloads the model via `ansible.builtin.get_url` with a 3600-second timeout.
3. Writes the systemd unit file (`mode: 0644`) with dependencies on network and Jetson clock services.

---

### 3. `z170n.yml` — LLM Inference + Chat Template on GTX 1080 Ti Workstation

| Property | Detail |
|---|---|
| **Target host** | `z170n` |
| **Service unit** | `/etc/systemd/system/llama-server.service` |
| **Runtime** | llama.cpp OpenAI-compatible inference server |

**What it does:** Deploys a second `llama-server` instance tuned for the GTX 1080 Ti. Also deploys a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that implements tool-calling support — injecting function signatures into the system prompt so the model can emit structured tool calls. The template is written to the models directory owned by the `ai_user`.

**Key detail:** The Jinja template uses `{% raw %}` blocks to prevent Ansible from interpreting Jinja2 syntax meant for the LLM runtime.

---

### 4. `deploy_tts.yml` — Text-to-Speech on Raspberry Pi 4 Worker

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Voice model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime (CPU) |

**What it does:** Deploys a custom TTS server that synthesizes speech using the Piper voice engine with ONNX Runtime on CPU. The server applies a custom DSP chain ("Raphael voice tuning"): a +4% pitch lift for a crystalline tone, an 11 ms harmonic shimmer at 18% wet mix, and tuned synthesis scales (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`). Text is phonemized via `espeak-ng` in IPA mode, mapped through the model's phoneme ID map, then run through the ONNX session. Output is raw PCM wrapped in a WAV header.

**Deployment method:** Uses `raw` module with `doas`/`sudo` privilege escalation — this playbook writes the entire `server.py` inline via a heredoc, sets the system clock, and restarts the service. This is a "tuning push" pattern rather than a full install.

---

### 5. `inspect-tts-env.yml` — Dataset Curation Script Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` (control node) |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two Python scripts (`curate_refs.py`, `filter_pure_sage.py`) from the Orin's TTS dataset directory back to the control node for review. No changes are made on the target — this is a read-only audit operation.

---

## Design Principles

Per `lab-runner/SKILLS.md`, all playbooks follow hardware-agnostic conventions:

- **Use `ansible_facts`** (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) rather than hardcoded values.
- **Reference filesystems by UUID/label** (`UUID=...`) so drive swaps don't break mounts.
- **Capability checks** (e.g., `command -v nvidia-smi`) gate GPU-specific tasks.
- **Search before reading:** Use `grep_repo` to audit across playbooks rather than reading files sequentially.

---

## Port & Service Summary

| Service | Host | Port | Systemd Unit |
|---|---|---|---|
| Raphael AST Mapper | `orin-nano` | `8003` | `raphael-mapper.service` |
| llama-server (32B) | `orin-nano` | — | `llama-server.service` |
| llama-server (1080 Ti) | `z170n` | — | `llama-server.service` |
| Piper TTS | `pi4-worker-01` | — | managed via raw/doas |

> **Note:** Port `8080` on `sandbox-pi` is already occupied by an existing `python3` service — avoid binding containers to it (documented in `LESSONS.md`, 2026-11-30).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:55 UTC.*
