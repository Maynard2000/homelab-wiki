# Ansible Playbook Catalog

## Overview

The homelab-iac repository is an Ansible-driven infrastructure-as-code collection that provisions, deploys, and maintains services across a heterogeneous fleet of nodes — from a GTX 1080 Ti workstation (`z170n`) to an NVIDIA AGX Orin (`orin-nano`, `sandbox-pi`) and Raspberry Pi workers. All playbooks are orchestrated from a single control node under the user `maynard`, using a shared inventory and SSH key (`/home/maynard/.ssh/id_ed25519_homelab`).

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

1. Creates a dedicated system user `raphael`.
2. Creates `/opt/raphael-mapper` and a Python virtual environment inside it.
3. Installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, `tinycss2`.
4. Copies application source from `files/raphael-mapper/` into the install directory.
5. Writes a systemd unit (`/etc/systemd/system/raphael-mapper.service`) that runs `uvicorn main:app --host 0.0.0.0 --port 8003` with `Restart=always` and a 3-second restart delay.
6. Enables and starts the service via `daemon_reload`.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` fire on file changes to the app source or the unit file.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server on a Raspberry Pi 4 worker. It uses the Piper ONNX model (`en_US-amy-medium`) with `espeak-ng` for phonemization, then applies a custom DSP pipeline:

- **+4% pitch lift** for a youthful, crystalline tone.
- **11 ms harmonic shimmer** (18% wet delay mix) for a subtle "Voice of the World" character.
- **Tuned inference scales:** `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp delivery), `noise_w=0.30` (even cadence).

The server exposes a `/health` endpoint and synthesizes WAV audio on request. The playbook writes the entire `server.py` inline, sets the system clock, and restarts the service — all via a single `raw` task with a heredoc piped through privilege escalation.

---

### 3. `deploy-orin-llm.yml` — LLM Inference on AGX Orin

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Service** | `llama-server.service` |
| **Dependencies** | `network-online.target`, `jetson-clocks.service` |

**What it does:** Downloads a large GGUF model file to a shared models directory, then creates a systemd unit for `llama-server` — the llama.cpp CUDA inference server. The unit is ordered after `network-online.target` and `jetson-clocks.service` (which pins GPU/CPU clocks for consistent inference performance on the AGX Orin).

---

### 4. `z170n.yml` — Workstation LLM & Tool-Calling Template

| Property | Detail |
|---|---|
| **Target host** | `z170n` (GTX 1080 Ti) |
| **Services** | `llama-server.service`, Qwen2.5-Coder chat template |

**What it does:** Deploys a second `llama-server` systemd unit tuned for the GTX 1080 Ti, plus a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that enables tool-calling for Qwen2.5-Coder. The template injects function signatures into the system prompt so the model can emit structured tool calls.

---

### 5. `inspect-tts-env.yml` — Dataset Curation Script Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source** | `/opt/raphael-tts-dataset/` |
| **Destination** | `/tmp/orin-tts-inspect/` (control node) |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from the Orin's TTS dataset directory back to the control node for review. No changes are made on the target.

---

## Design Principles

| Principle | Implementation |
|---|---|
| **Hardware-agnostic playbooks** | Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades without edits. |
| **Dedicated service users** | Each service gets its own system user with `/usr/sbin/nologin` and no home directory. |
| **Systemd for lifecycle** | Every long-running service is managed as a systemd unit with `Restart=always` and `WantedBy=multi-user.target`. |
| **Idempotent venv creation** | `python3 -m venv` uses the `creates` guard to skip if the venv already exists. |
| **Handler-driven restarts** | File copies notify handlers rather than restarting inline, batching changes into a single restart at playbook end. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:01 UTC.*
