# Ansible Playbook Catalog

## Overview

The `homelab-iac` repository is an Ansible-driven **IaC** (Infrastructure as Code) collection that provisions, deploys, and maintains services across a heterogeneous fleet of nodes. All playbooks are orchestrated from a single control node under the user `maynard`, using a shared inventory and SSH key (`/home/maynard/.ssh/id_ed25519_homelab`).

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

**What it does:** Deploys a FastAPI web application that performs **AST** (Abstract Syntax Tree) analysis and web contract mapping. The playbook:

- Creates a dedicated system user `raphael` with `/usr/sbin/nologin` shell.
- Creates the install directory at `/opt/raphael-mapper`.
- Builds a Python virtual environment and installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, and `tinycss2`.
- Copies application files from `files/raphael-mapper/` into the install directory.
- Writes a systemd unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always` and a 3-second restart delay.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` are triggered by file changes or unit updates.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom **TTS** (Text-to-Speech) synthesis server on `worker-01`. The playbook:

- Sets the system clock to a fixed date (`2026-12-03 01:57:24 UTC`) for reproducibility.
- Writes a self-contained Python server (`/opt/piper/server.py`) that:
  - Converts text to phoneme IDs via `espeak-ng` IPA output.
  - Runs inference through an ONNX model (`ort.InferenceSession`) with tuned scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
  - Applies custom DSP: +4% pitch lift for a crystalline tone, plus an 11 ms harmonic shimmer at 18% wet mix.
  - Outputs raw PCM wrapped in a WAV header.
- Exposes a `/health` endpoint for liveness checks.

**Data flow:** Text input → `espeak-ng` IPA phonemes → ONNX model inference → NumPy DSP post-processing → WAV bytes over HTTP.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetcher

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts (`curate_refs.py` and `filter_pure_sage.py`) from `orin-nano` back to the control node. This is used to review and iterate on TTS training data quality without logging into the remote host.

---

## Node & Role Summary

| Node (`IP`) | Role |
|---|---|
| `ai-master` | Control plane — Ansible controller, Raphael web |
| `orin-nano` | AST mapper, TTS dataset curation |
| `worker-01` | TTS synthesis server |
| `sandbox-pi` (`192.168.1.99`) | Staging / container testing |

---

## Known Pitfalls & Lessons

- **Sandbox SSH execution:** Play-level list syntax with `ansible_connection: local` causes local execution on `ai-master` instead of SSH-ing to `sandbox-pi`. Always use the standard YAML inventory structure and verify with a ping test.
- **Reserved port `8080` on `sandbox-pi`:** An existing `python3` service binds `0.0.0.0:8080`, so container port mappings to host `8080` fail with `address already in use`.
- **Hardware-agnostic playbooks:** Use `ansible_facts`, filesystem `UUID=` labels, and capability checks (`command -v nvidia-smi`) rather than hardcoding hardware paths.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire `homelab-iac` repo treats server configs as version-controlled code, enabling repeatable, auditable deployments. |
| **AST** | Abstract Syntax Tree | A tree representation of source code structure. The `raphael-mapper` service parses code into ASTs using `tree-sitter` to analyze and map web contracts. |
| **TTS** | Text-to-Speech | Converts written text into spoken audio. The `deploy_tts.yml` playbook sets up a custom TTS engine with tuned voice characteristics for Raphael's voice output. |
| **DSP** | Digital Signal Processing | Post-processing applied to raw TTS audio (pitch shifting, harmonic shimmer) to shape the final voice character. |
| **ONNX** | Open Neural Network Exchange | An open format for machine learning models. The TTS server uses ONNX Runtime to run the Piper voice model efficiently on CPU. |
| **SSH** | Secure Shell | The encrypted protocol Ansible uses to connect to and execute commands on remote nodes. |
| **YAML** | YAML Ain't Markup Language | The human-readable format used for Ansible inventories, playbooks, and configuration files. |
| **PCM** | Pulse Code Modulation | The raw digital audio format (uncompressed samples) that the TTS server produces before wrapping in a WAV

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:35 AM EST.*
