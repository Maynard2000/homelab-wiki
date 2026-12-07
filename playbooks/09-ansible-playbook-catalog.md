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

**Handlers:** `Reload systemd` (daemon-reload) and `Restart raphael-mapper` (service restart) are triggered by file changes or unit updates.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server on the Raspberry Pi 4 worker. It uses the Piper ONNX model (`en_US-amy-medium`) with `espeak-ng` for phonemization, then applies a custom DSP pipeline called "Raphael DSP":

- **+4% pitch lift** for a youthful/crystalline tone.
- **11 ms harmonic shimmer** at 18% wet mix (a subtle echo/delay effect).
- **Deadpan synthesis scales:** `noise_scale=0.25`, `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).

The server exposes a `/health` endpoint and synthesizes WAV audio on request. The playbook writes the entire `server.py` inline via a heredoc, sets the system clock, and restarts the service — all in a single `raw` task using privilege escalation.

---

### 3. `deploy-orin-llm.yml` — LLM Inference on AGX Orin

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Runtime** | `llama-server` (llama.cpp CUDA) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |
| **Dependencies** | `network-online.target`, `jetson-clocks.service` |

**What it does:** Downloads a large quantized GGUF model to a models directory owned by `maynard`, then writes and enables a systemd service for `llama-server` — the llama.cpp CUDA inference server. The unit is ordered after `network-online.target` and `jetson-clocks.service` (which ensures the Orin's GPU clocks are properly configured for inference).

---

### 4. `z170n.yml` — GTX 1080 Ti Workstation

| Property | Detail |
|---|---|
| **Target host** | `z170n` |
| **Services** | `llama-server`, Qwen2.5-Coder chat template |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |

**What it does:** Deploys an OpenAI-compatible `llama-server` inference service on the GTX 1080 Ti workstation. Also deploys a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that enables tool-calling for Qwen2.5-Coder — the template injects system prompts, tool definitions in XML format, and handles multi-turn conversation structure. The template is written to the models directory owned by the `ai_user`.

---

### 5. `inspect-tts-env.yml` — TTS Dataset Inspection

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight diagnostic playbook that fetches two dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from the Orin's TTS dataset directory back to the control node for inspection. Uses `ansible.builtin.fetch` with `flat: true` to pull files without preserving directory structure.

---

## Design Principles

Per `lab-runner/SKILLS.md`, all playbooks follow hardware-agnostic conventions:

- **Use `ansible_facts`** (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) rather than hardcoded values.
- **Use filesystem UUIDs/labels** (`UUID=...`) for mount references.
- **Use capability checks** (`command -v nvidia-smi`) so playbooks survive hardware upgrades, drive swaps, and node migrations without edits.
- **Search before reading:** Use `grep_repo` for auditing across playbooks rather than sequential file reads.

---

## Service & Port Summary

| Service | Host | Port | Systemd Unit |
|---|---|---|---|
| `raphael-mapper` | `orin-nano` | `8003` | `raphael-mapper.service` |
| `llama-server` (Orin) | `orin-nano` | — | `llama-server.service` |
| `llama-server` (z170n) | `z170n` | — | `llama-server.service` |
| Raphael TTS | `pi4-worker-01` | — | Managed via raw task |

> **Note on port `8080`:** Per `LESSONS.md`, port `8080` on `sandbox-pi` is already occupied by an existing `python3` service. Avoid binding containers or new services to this port on that node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:43 PM EST.*
