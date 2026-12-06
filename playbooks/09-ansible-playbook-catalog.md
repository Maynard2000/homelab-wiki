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
| **Model** | `en_US-amy-medium.onnx` (Piper voice model) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server tuned to produce a "youthful/crystalline" voice profile. The server accepts text input and returns WAV audio. It uses `espeak-ng` for IPA phoneme conversion, an ONNX-based Piper model for neural synthesis, and a custom DSP post-processing chain.

**DSP tuning details:**

| Parameter | Value | Effect |
|---|---|---|
| Pitch lift | +4% (resampling) | Youthful tone |
| Harmonic shimmer | 11ms delay, 18% wet mix | "Voice of the World" character |
| Noise scale | 0.25 | Deadpan stability |
| Length scale | 0.88 | Crisp delivery |
| Noise_w | 0.30 | Even cadence |

**Deployment flow:**

1. Uses `raw` module with privilege escalation to write the server script directly to `/opt/piper/server.py`.
2. Sets system clock (`date -u -s`) as part of the deployment sequence.
3. The server exposes a `/health` endpoint and synthesizes speech via a `ThreadingHTTPServer` on the worker node.

**Key dependencies:** `onnxruntime`, `numpy`, `espeak-ng`, Piper ONNX model files.

---

### 3. `deploy-orin-llm.yml` — LLM Inference Server (AGX Orin)

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Service name** | `llama-server` |
| **Runtime** | `llama.cpp` CUDA inference server |
| **Models directory** | Managed via `{{ models_dir }}` variable |

**What it does:** Downloads a large quantized LLM model and deploys it as a systemd-managed CUDA inference server on the AGX Orin. The service depends on `network-online.target` and `jetson-clocks.service` (ensuring GPU clocks are configured before inference starts).

**Deployment flow:**

1. Ensures the models directory exists with `0755` permissions, owned by `maynard`.
2. Downloads the ~19.8 GB GGUF model file via `ansible.builtin.get_url` with a 3600-second timeout.
3. Writes `/etc/systemd/system/llama-server.service` with ordering dependencies on network and Jetson clock configuration.

---

### 4. `z170n.yml` — Workstation LLM & Chat Template Deployment

| Property | Detail |
|---|---|
| **Target host** | `z170n` (GTX 1080 Ti) |
| **Service name** | `llama-server` |
| **Runtime** | `llama.cpp` OpenAI-compatible inference server |

**What it does:** Deploys a second `llama-server` instance on the GTX 1080 Ti workstation, plus a custom Jinja chat template for Qwen2.5-Coder tool-calling. The chat template enables structured function/tool invocation by formatting system prompts, tool definitions, and conversation history into the model's expected input format.

**Chat template highlights:**

- Injects a `# Tools` section with JSON function signatures when tools are provided.
- Falls back to a default "You are Qwen" system prompt if no system message is present.
- Deployed to `{{ models_dir }}/qwen2.5-coder-tools.jinja` with `0664` permissions, owned by `{{ ai_user }}`.

---

### 5. `inspect-tts-env.yml` — Dataset Curation Script Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that fetches two Python scripts (`curate_refs.py` and `filter_pure_sage.py`) from the Orin's TTS dataset directory back to the control node for review. Uses `ansible.builtin.fetch` with `flat: true` to pull files without preserving directory structure.

---

## Design Principles

Per `lab-runner/SKILLS.md`, all playbooks follow hardware-agnostic conventions:

- **Facts over hardcoding:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades and node migrations.
- **Filesystem UUIDs/labels:** Reference mounts by `UUID=...` rather than device paths.
- **Token-efficient investigation:** Search before reading whole files; use `grep_repo` first to extract matching lines rather than sequential `read_file` calls.

---

## Port & Service Summary

| Service | Host | Port | Systemd Unit |
|---|---|---|---|
| Raphael AST Mapper | `orin-nano` | `8003` | `raphael-mapper.service` |
| LLM Inference (Orin) | `orin-nano` | — | `llama-server.service` |
| LLM Inference (Workstation) | `z170n` | — | `llama-server.service` |
| Raphael TTS | `pi4-worker-01` | — | Managed via `doas`/`sudo` |

> **Note:** Port `8080` on `sandbox-pi` is reserved — an existing `python3` service already binds `0.0.0.0:8080`, causing `address already in use` conflicts for new containers.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:58 UTC.*
