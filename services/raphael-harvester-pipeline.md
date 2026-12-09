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

- **Download** source audio from YouTube using base64-encoded URLs stored in playbook variables (decoded at runtime to avoid plaintext exposure).
- **Slice** the downloaded audio into silence-delimited clips using ffmpeg, targeting specific timestamp ranges defined in a `sources.txt` manifest.
- **Stage** the resulting clips into the dataset directory for downstream curation.

The `sources.txt` manifest maps each source variable to one or more `HH:MM:SS` timestamp ranges. For example, `EP1_URL` has multiple non-contiguous ranges (e.g., `00:03:25-00:04:45`, `00:05:24-00:05:50`) so only Great Sage dialogue segments are extracted rather than entire episodes.

### Curation Layer (`orin-nano`)

Once raw clips land on the worker, the curation scripts on `orin-nano` handle:

- **Voice isolation** — separating the target voice from background music/noise.
- **Denoising & normalization** — bringing levels to a consistent target for TTS training.
- **Speech-to-text** — generating transcripts for alignment and quality checks.
- **Regex filtering** (`filter_pure_sage.py`) — discarding clips where the Great Sage character does not speak, ensuring dataset purity.

### Inspection Playbook (Control Node)

The `inspect-tts-env.yml` playbook pulls the current state of curation scripts from `orin-nano` back to the control node for human review, ensuring changes are auditable before they feed into model training.

---

## 3. How It Is Deployed and Wired Together

### Deployment Mechanism

Everything is driven by a single Ansible playbook: **`deploy_raphael_harvester.yml`**.

| Aspect | Detail |
|--------|--------|
| Target host | `pi4-worker-01` (default, overridable via `target_worker` var) |
| Privilege escalation | `become: true` (runs as root) |
| Runtime user | `maynard` (via `raphael_user` var) |
| File mode | `0755` on all deployed scripts and directories |

### Source URL Handling

YouTube URLs are stored as base64-encoded strings in playbook variables to avoid plaintext exposure in version control:

- `ep1_url_b64` — Episode 1 source
- `raphael_s2_clip_b64` — Season 2 clip source
- `ep2_url_b64` — Episode 2 source
- `s1_full_url_b64` — Season 1 full episode source

These are decoded at runtime inside the playbook tasks before being passed to the harvester script.

### Data Flow

1. **Playbook execution** → creates directory structure on `pi4-worker-01`.
2. **`sources.txt` generation** → written with decoded URLs and timestamp ranges, owned by `maynard`.
3. **`harvest_dataset.py` deployment** → copied to `/opt/raphael-tts/scripts/`, executable.
4. **Harvester run** → downloads audio, slices by silence detection via ffmpeg, outputs clips to `/opt/raphael-tts/dataset/`.
5. **Curation** → clips processed on `orin-nano` through isolation, denoising, STT, and filtering.
6. **Inspection** → control node pulls curation scripts for review via `inspect-tts-env.yml`.

### Recent Changes

Recent commits have focused on orchestrator improvements (4-zone KV cache architecture, thread lifecycle, context-aware tool gating) and wiki guard enhancements (mobile table linter, centralized path/markdown linting, defensive JSON/Markdown parsing). The harvester pipeline itself remains stable with no structural changes in the latest commit cycle.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:09 PM EST.*
