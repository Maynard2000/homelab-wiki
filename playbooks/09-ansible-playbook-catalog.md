# Ansible Playbook Catalog

## Overview

The `homelab-iac` repository is an Ansible-driven infrastructure-as-code collection that provisions, deploys, and maintains services across a heterogeneous fleet of nodes. All playbooks are orchestrated from a single control node under the user `maynard`, using a shared inventory and SSH key (`/home/maynard/.ssh/id_ed25519_homelab`).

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

**What it does:** Deploys a FastAPI web application that performs AST (Abstract Syntax Tree) analysis and web contract mapping. The playbook:

- Creates a dedicated system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up a Python venv at `/opt/raphael-mapper/venv`.
- Installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, `tinycss2`.
- Copies application files from `files/raphael-mapper/` into the install directory.
- Writes a systemd unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
- Enables and starts the service immediately.

**Data flow:** HTTP requests hit port `8003` → Uvicorn → FastAPI app (`main:app`) → tree-sitter parsers produce ASTs → results returned as JSON.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server on `worker-01` using the Piper ONNX voice model. The playbook:

- Syncs the system clock (`date -u -s`) to ensure TLS/token validity.
- Writes a self-contained `server.py` that loads the ONNX model via `onnxruntime` with `CPUExecutionProvider`.
- Implements a custom DSP pipeline: +4% pitch lift, 11 ms harmonic shimmer at 18% wet mix.
- Exposes a `GET /health` endpoint and a synthesis endpoint that converts text → IPA phonemes (via `espeak-ng`) → phoneme IDs → ONNX inference → WAV bytes.
- Synthesis scales are tuned for a deadpan, crisp delivery: `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`.

**Data flow:** HTTP request with text → `espeak-ng` IPA transcription → phoneme ID mapping from model config → ONNX session inference → NumPy DSP post-processing → WAV header + PCM bytes returned.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Inspector

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight read-only inspection playbook that fetches two dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `orin-nano` back to the control node using `ansible.builtin.fetch`. Used to audit and iterate on TTS training data quality without SSH-ing into the node manually.

---

### 4. `rename-pxe-worker.yml` — Node Rename (Pi4 Worker)

**Recent change (commit `da25942`):** Renamed `pi4-worker-01` to `worker-01` across telemetry metadata, triage logic, and inventory files. This playbook (or associated inventory update) ensures all references to the old hostname are purged and replaced with the canonical `worker-01` identifier.

---

### 5. `curate-raphael-refs.yml` — Raphael Reference Curation

Referenced in recent Git changes. Works in tandem with `inspect-tts-env.yml` to curate and filter reference audio datasets used for Raphael's voice synthesis pipeline.

---

### 6. `deploy_raphael_harvester.yml` — Raphael Harvester Deployment

Referenced in recent Git changes. Deploys the Raphael Harvester component (details not yet in canonical playbook source).

---

## Inventory & Node Reference

| Node | Role |
|---|---|
| `orin-nano` | AST mapper, TTS dataset curation |
| `worker-01` | TTS synthesis (formerly `pi4-worker-01`) |
| `sandbox-pi` (`192.168.1.99`) | Staging/appliance testing |
| `ai-master` | Control node / Ansible orchestrator |

> **Note:** Per `INF-002`, `jetson-orin` and `agx-orin` refer to the same node. Per `INF-001`, where `ARCHITECTURE.md` and `inventory.json` conflict, `inventory.json` wins.

---

## Deployment Conventions

- **Privilege escalation:** All playbooks use `become: true` or explicit `doas`/`sudo` detection.
- **Idempotency:** Tasks use `creates:` guards (e.g., venv creation) and `notify`/`handler` patterns for service restarts.
- **Verification:** Always run `--check --diff` before applying changes (per `DIR-007`).
- **No hardcoded IPs:** All addressing resolves through inventory variables (per `DIR-007`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:52 AM EST.*
