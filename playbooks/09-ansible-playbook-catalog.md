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
- Sets up a Python virtual environment at `/opt/raphael-mapper/venv`.
- Installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, `tinycss2`.
- Copies application files from `files/raphael-mapper/` into the install directory.
- Installs a systemd unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
- Enables and starts the service immediately.

**Data flow:** HTTP requests hit port `8003` → Uvicorn → FastAPI app (`main:app`) → AST parsing via tree-sitter and web contract extraction via BeautifulSoup.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Service path** | `/opt/piper/server.py` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python HTTP server (ThreadingHTTPServer) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech synthesis server on `worker-01`. The playbook:

- Sets the system clock to a fixed timestamp (`2026-12-03 01:57:24 UTC`) for reproducibility.
- Writes a self-contained Python server (`/opt/piper/server.py`) that:
  - Loads the `en_US-amy-medium` ONNX model via `onnxruntime` (CPU provider).
  - Converts text → IPA phonemes using `espeak-ng`, then maps to model IDs.
  - Applies custom DSP: +4% pitch lift and an 11ms harmonic shimmer (18% wet mix) for a "crystalline" voice character.
  - Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
  - Outputs raw PCM WAV bytes via a `/health` endpoint and synthesis route.
- Exposes a `/health` endpoint for liveness checks.

**Data flow:** HTTP request → `ThreadingHTTPServer` → `espeak-ng` phonemization → ONNX inference → DSP post-processing → WAV response.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` (control node) |

**What it does:** A lightweight inspection playbook that pulls dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `orin-nano` back to the control node using `ansible.builtin.fetch`. Used for auditing and iterating on TTS training data pipelines without SSH-ing into the target.

---

## Recent Changes & Tooling

Recent commits have focused on **sandbox tooling hardening** and **operational safety**:

- **`reset_sandbox` tool** — A verified tool for immutable overlayroot resets, now gated behind a mutating-tools confirmation check. It passes `homelab-iac/inventory.ini` and verifies boot timestamp changes post-reset.
- **`create_tool` hardening** — Fence/think stripping and syntax retry logic added for robustness.
- **Node rename** — `pi4-worker-01` renamed to `worker-01` across telemetry metadata, triage, and inventory.
- **Hang-watchdog** — A 180-second background watchdog wired into task heartbeats and the ticket engine for automated stall detection.

---

## Deployment SOP (from `service-bringup-sop.md`)

Worker node deployments happen exclusively through Ansible playbooks in `homelab-iac`, verified with `--check --diff` before any apply. The standard bring-up sequence targets groups including `orin`, `appliance`, and `worker-01`, with directory preparation as the first step.

**Key rule:** Where `ARCHITECTURE.md` and `inventory.json` conflict, `inventory.json` wins (INF-001). Also note: `jetson-orin` and `agx-orin` refer to the same hardware (INF-002).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:52 PM EST.*
