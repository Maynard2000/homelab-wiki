# Raphael Harvester Pipeline – Data Collection and Curation Flow

## Overview

The Raphael Harvester Pipeline is an automated, multi-stage system for collecting, slicing, curating, and preparing audio samples of the "Great Sage" character voice for use as training data in a Piper TTS model. The pipeline spans two primary hosts in the homelab and is orchestrated entirely through Ansible playbooks stored in the `homelab-iac` repository.

---

## 1. What Is Installed and Configured

| Component | Host | Purpose |
|---------|------|---------|
| Harvester & Slicer | `pi4-worker-01` | Downloads source audio, slices into clips |
| Dataset directory | `pi4-worker-01` | Stores harvested raw audio clips |
| Curation scripts | `orin-nano` | Isolation, denoising, normalization, STT |
| Inspection playbook | Control node | Fetches scripts from orin-nano for review |

**Key paths on `pi4-worker-01`:**

- `/opt/raphael-tts/` — root working directory (`raphael_dir`)
- `/opt/raphael-tts/dataset/` — staging area for raw audio clips (`dataset_dir`)
- `/opt/raphael-tts/scripts/harvest_dataset.py` — incremental batch harvester and ffmpeg silence-slicer script

**Key paths on `orin-nano`:**

- `/opt/raphael-tts-dataset/` — curation workspace
- `/opt/raphael-tts-dataset/curate_refs.py` — full curation pipeline
- `/opt/raphael-tts-dataset/filter_pure_sage.py` — regex filter for Great Sage dialogue

---

## 2. What Each Service Does (Plain English)

### Harvester & Slicer (`pi4-worker-01`)

The `deploy_raphael_harvester.yml` playbook deploys a Python script (`harvest_dataset.py`) and supporting infrastructure to the Alpine-based Raspberry Pi worker. Its job:

- **Download** source audio from YouTube using base64-encoded URLs stored in playbook variables (decoded at runtime to avoid plaintext exposure in the repo).
- **Slice** long-form audio into short clips using ffmpeg silence detection, guided by a `sources.txt` manifest that maps each source to specific timestamp ranges.
- **Stage** all resulting clips into the dataset directory for downstream curation.

The script runs as user `maynard` (the default `ansible_user`), with all files owned by that account at mode `0755`.

### Curation Scripts (`orin-nano`)

Once raw clips land on the worker, the curation layer on `orin-nano` takes over:

- **`curate_refs.py`** — runs the full curation pipeline: voice isolation, denoising, loudness normalization, and speech-to-text transcription to validate clip content.
- **`filter_pure_sage.py`** — applies regex-based filtering to isolate dialogue lines spoken exclusively by the Great Sage character, discarding narrator or other-character segments.

### Inspection Playbook (Control Node)

A lightweight Ansible playbook on the control node fetches the curation scripts from `orin-nano` for manual review, ensuring the pipeline logic stays auditable without logging into the worker directly.

---

## 3. How It Is Deployed and Wired Together

### Deployment Mechanism

Everything is driven by a single Ansible playbook: **`deploy_raphael_harvester.yml`**.

| Playbook Variable | Value | Role |
|-------------------|-------|------|
| `target_worker` | `pi4-worker-01` (default) | Target host for deployment |
| `raphael_user` | `maynard` (default) | File ownership account |
| `raphael_dir` | `/opt/raphael-tts` | Root working directory |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Clip staging area |

### Source Audio Configuration

Source URLs are stored as base64-encoded variables in the playbook to keep them out of plaintext:

- `ep1_url_b64` — Episode 1 source
- `raphael_s2_clip_b64` — Season 2 clip source
- `ep2_url_b64` — Episode 2 source
- `s1_full_url_b64` — Season 1 full source

At deploy time, these are decoded and written into a `sources.txt` manifest inside `dataset_dir`. Each line pairs a source variable with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45,00:05:24-00:05:50`) that tell the slicer exactly which segments to extract.

### Data Flow

1. **Playbook run** → Ansible SSHes into `pi4-worker-01`, creates `/opt/raphael-tts/` and `/opt/raphael-tts/dataset/` directories, and copies `harvest_dataset.py` into `/opt/raphael-tts/scripts/`.
2. **Manifest generation** → The playbook writes `sources.txt` with decoded URLs and timestamp ranges, owned by `maynard`.
3. **Harvest & slice** → `harvest_dataset.py` reads `sources.txt`, downloads each source, and uses ffmpeg silence detection to cut clips at the specified ranges. Output clips land in `dataset_dir`.
4. **Curation** → Clips are processed on `orin-nano` via `curate_refs.py` (isolation → denoise → normalize → STT) and `filter_pure_sage.py` (regex character filtering).
5. **Review** → The inspection playbook pulls curation scripts to the control node for audit.

### Recent Changes

Recent commits have focused on orchestrator improvements (4-zone KV cache architecture, thread lifecycle, context-aware tool gating) and harness reliability (capping consecutive tool parse/lint errors at 2 retries). The wiki guard has been hardened with centralized path/markdown linting, defensive JSON/Markdown parsing, and a max 4-column mobile table linter. The discovered node inventory state was also updated to reflect current infrastructure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:15 PM EST.*
