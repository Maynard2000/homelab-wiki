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
- Writes a systemd unit (`/etc/systemd/system/raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
- Enables and starts the service immediately.

**Data flow:** HTTP requests hit port `8003` → Uvicorn → FastAPI app (`main:app`) → AST parsing via tree-sitter / web scraping via BeautifulSoup.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Service path** | `/opt/piper/server.py` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech synthesis server on `worker-01`. The playbook:

- Sets the system clock to a fixed timestamp (`2026-12-03 01:57:24 UTC`) for reproducibility.
- Writes a self-contained Python server (`/opt/piper/server.py`) that:
  - Loads the `en_US-amy-medium` ONNX model via `onnxruntime` (CPU provider).
  - Converts input text to phoneme IDs using `espeak-ng` IPA output.
  - Applies custom DSP: +4% pitch lift, 11 ms harmonic shimmer (18% wet mix).
  - Uses tuned synthesis scales: `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30` for a crisp, deadpan cadence.
  - Outputs raw PCM WAV data over HTTP with a `/health` endpoint.

**Data flow:** HTTP GET/POST → `ThreadingHTTPServer` → `espeak-ng` phonemization → ONNX inference → DSP post-processing → WAV bytes returned to client.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Script Fetcher

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` (control node) |
| **Files fetched** | `curate_refs.py`, `filter_pure_sage.py` |

**What it does:** A lightweight inspection playbook that pulls dataset curation scripts from `orin-nano` back to the control node for review. Uses `ansible.builtin.fetch` with `flat: true` to copy files without preserving directory structure. This is a read-only diagnostic tool — no changes are made on the target.

---

## Recent Changes & Tooling

Recent commits have focused on hardening the mutating toolset:

- **`reset_sandbox`** — A verified tool for immutable overlayroot resets, now gated behind a confirmation check and wired to pass `homelab-iac/inventory.ini` explicitly. It verifies boot timestamp changes post-reset.
- **`create_tool`** — Hardened fence/think stripping and syntax retry logic for safer tool generation.
- **Worker rename** — `pi4-worker-01` renamed to `worker-01` across telemetry metadata, triage, and inventory.
- **Hang watchdog** — A 180-second background watchdog is now wired into task heartbeats and the ticket engine to catch stuck playbooks.

---

## Deployment SOP (Summary)

Per `service-bringup-sop.md`, new services follow a standard pattern:

1. Identify the target node group (`orin`, `appliance`, `worker-01`).
2. Prepare the service directory on the target.
3. Write the playbook with explicit `hosts:` targeting.
4. Validate with `--check --diff` before any apply.
5. All addressing resolves through inventory variables — no hardcoded IPs or port literals in playbooks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:40 AM EST.*
