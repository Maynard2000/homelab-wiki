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
6. Writes a systemd unit (`/etc/systemd/system/raphael-mapper.service`) that runs Uvicorn as user `raphael` with `Restart=always` and `RestartSec=3`.
7. Enables and starts the service with `daemon_reload: true`.

Handlers manage systemd reload and service restart on file changes.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS voice) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech HTTP server on the Raspberry Pi 4 worker. It uses the Piper ONNX model (`en_US-amy-medium`) with `espeak-ng` for phonemization and `onnxruntime` for inference. The server applies custom DSP tuning — a +4% pitch lift for a youthful/crystalline tone and an 11ms harmonic shimmer at 18% wet mix — to produce the "Raphael voice." Synthesis parameters are tuned for a deadpan, crisp delivery (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`).

**Deployment flow:**

1. Uses `raw` module (no Python dependency on target) to set the system clock and write the server script.
2. Writes `/opt/piper/server.py` containing the full TTS pipeline: phoneme mapping → ONNX inference → DSP post-processing → WAV encoding.
3. Exposes a `/health` endpoint for liveness checks.
4. Outputs raw PCM16 WAV data at the model's native sample rate.

---

### 3. `deploy-orin-llm.yml` — LLM Inference Server (AGX Orin)

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Service name** | `llama-server` |
| **Runtime** | llama.cpp with CUDA acceleration |
| **Models directory** | Configured via `models_dir` variable |

**What it does:** Downloads a large language model and deploys it as a CUDA-accelerated inference server on the AGX Orin. The systemd unit is ordered after `network-online.target` and `jetson-clocks.service` (ensuring GPU clocks are set before inference begins).

**Deployment flow:**

1. Ensures the models directory exists with `0755` permissions owned by `maynard`.
2. Downloads the ~19.8 GB GGUF model file via `ansible.builtin.get_url` with a 3600-second timeout.
3. Writes `/etc/systemd/system/llama-server.service` with CUDA inference configuration.

---

### 4. `z170n.yml` — Workstation LLM & Chat Template

| Property | Detail |
|---|---|
| **Target host** | `z170n` (GTX 1080 Ti workstation) |
| **Service name** | `llama-server` |
| **Runtime** | llama.cpp OpenAI-compatible inference server |

**What it does:** Deploys a llama.cpp inference server on the GTX 1080 Ti workstation and configures a tool-calling Jinja chat template for Qwen2.5-Coder. The template enables structured function/tool invocation by injecting tool definitions into the system prompt using Jinja2 conditionals.

**Deployment flow:**

1. Writes the Qwen2.5-Coder tool-calling Jinja template (`qwen2.5-coder-tools.jinja`) to the models directory, owned by the AI user with `0664` permissions.
2. Writes `/etc/systemd/system/llama-server.service` (root-owned, `0644`) ordered after `network-online.target`.

---

### 5. `inspect-tts-env.yml` — TTS Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that fetches two dataset curation scripts (`curate_refs.py` and `filter_pure_sage.py`) from the Orin's TTS dataset directory back to the control node for review. Uses `ansible.builtin.fetch` with `flat: true` to pull files without preserving directory structure.

---

## Design Principles

Per `lab-runner/SKILLS.md`, all playbooks follow hardware-agnostic conventions:

- **Facts over hardcoding:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades and node migrations.
- **Filesystem UUIDs/labels:** Mount points reference `UUID=...` rather than device paths.
- **Search before reading:** Use `grep_repo` for auditing across playbooks rather than sequential file reads, respecting context budget telemetry.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:18 PM EST.*
