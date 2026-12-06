# Raphael Harvester Pipeline – Data Collection and Curation Flow

## Overview

The Raphael Harvester Pipeline is an automated, multi-stage system for collecting, isolating, curating, and preparing audio samples of the "Great Sage" character voice for use as training data in a Piper TTS (text-to-speech) model. The pipeline spans multiple hosts in the homelab and is orchestrated entirely through Ansible playbooks stored in the `homelab-iac` repository.

---

## 1. What Is Installed and Configured

| Component | Host | Path | Purpose |
|-----------|------|------|---------|
| Harvester & Slicer | `pi4-worker-01` (Alpine) | `/opt/raphael-tts/` | Downloads source audio and slices it into silence-delimited clips |
| Dataset directory | `pi4-worker-01` | `/opt/raphael-tts/dataset/` | Stores harvested raw audio clips |
| Curation scripts | `orin-nano` | `/opt/raphael-tts-dataset/` | Vocal isolation, denoising, normalization, transcription |
| `curate_refs.py` | `orin-nano` | `/opt/raphael-tts-dataset/curate_refs.py` | Full curation pipeline (isolation → denoise → normalize → STT) |
| `filter_pure_sage.py` | `orin-nano` | `/opt/raphael-tts-dataset/filter_pure_sage.py` | Regex-based content filter to isolate Great Sage dialogue |
| Curator venv | `orin-nano` | `{{ curator_venv }}` | Python virtual environment with audio/ML dependencies |
| Inspection playbook | Control node | `homelab-iac/inspect-tts-env.yml` | Fetches scripts from orin-nano for review |

---

## 2. What Each Service/Component Does

### Harvester & Slicer (`deploy_raphael_harvester.yml`)

This playbook deploys a batch audio harvester to the Alpine-based Raspberry Pi 4 worker. It:

- **Downloads** source audio from YouTube URLs (stored as base64-encoded strings in playbook variables)
- **Silence-slices** the downloaded audio into individual clips suitable for TTS training
- Configures slicing parameters via CLI arguments:
  - `--noise-db` (default `-26.0`): Threshold in dB for detecting silence vs. speech
  - `--min-silence` (default `0.30`): Minimum silence duration in seconds to trigger a cut
  - `--min-len` (default `1.8`): Minimum clip length in seconds (discards shorter fragments)
  - `--max-len` (default `11.0`): Maximum clip length in seconds (splits longer segments)

The source URLs are decoded from base64 at runtime and point to specific YouTube videos containing Great Sage dialogue episodes. The playbook targets `pi4-worker-01` by default (overridable via `target_worker`), runs with `become: true`, and uses the `maynard` user by default.

**Source URLs configured (base64-decoded):**

| Variable | YouTube Video ID |
|----------|-----------------|
| `ep1_url_b64` | `aNJeqk_J6xY` |
| `raphael_s2_clip_b64` | `UQCAR5IYYqs=` |
| `ep2_url_b64` | `kjgpvdc20Ow=` |
| `s1_full_url_b64` | `O5PERIDGduY=` |

The harvester script reads from a sources file (`SOURCES_FILE`), parses URLs, and processes each one through the download-and-slice workflow.

### Curation Pipeline (`curate-raphael-refs.yml`)

This playbook runs on `orin-nano` and performs the quality-control stage. It:

1. **Deploys** `curate_refs.py` to `{{ dataset_root }}/curate_refs.py` with owner `maynard`, mode `0755`
2. **Executes** the curation script using the curator virtual environment (`{{ curator_venv }}/bin/python3`)
3. **Runs** vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription
4. **Displays** the top 5 curated Great Sage reference clips from stdout for operator review

The playbook runs with `become: false`, meaning it operates under the unprivileged user context—appropriate since all work happens in user-space directories.

### Content Filter (`filter_pure_sage.py`)

This script performs regex-based dialogue classification to separate Great Sage lines from other character speech (primarily Rimuru). It uses two opposing regex patterns:

**Great Sage inclusion pattern (`SAGE_START_RE`):** Matches lines beginning with characteristic Great Sage phrases such as `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `unique skill`, `extra skill`, `attained`, `creating`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`, and others.

**Rimuru exclusion pattern (`RIMURU_NOISE_RE`):** Rejects clips containing casual/modern speech markers like `i'm`, `gonna`, `wanna`, `dude`, `yeah`, `awesome`, `slime`, `baldi`, `p-ha`, `shabam`, and similar colloquialisms.

The script operates across three directories:

| Directory | Path | Role |
|-----------|------|------|
| Raw | `/opt/raphael-tts-dataset/raw` | Input clips from harvester |
| Isolated | `/opt/raphael-tts-dataset/isolated` | Post vocal-isolation clips |
| Pure Sage | `/opt/raphael-tts-dataset/pure_sage` | Final filtered output |

It uses `numpy`, `wave`, and `subprocess` for audio analysis and transcription, importing `json` for metadata handling.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that targets `orin-nano` with `gather_facts: false`. It fetches `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` to `/tmp/orin-tts-inspect/` on the control node using `ansible.builtin.fetch` with `flat: true`. This allows the operator to review script contents without SSH-ing into the worker.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Control Node (homelab-iac repo)                                │
│                                                                 │
│  deploy_raphael_harvester.yml ──► pi4-worker-01 (Alpine)       │
│  curate-raphael-refs.yml ──────► orin-nano                     │
│  inspect-tts-env.yml ──────────► orin-nano (fetch only)        │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow (End-to-End)

1. **Harvest** – `deploy_raphael_harvester.yml` pushes the harvester script to `pi4-worker-01` at `/opt/raphael-tts/`. The script downloads YouTube audio (URLs decoded from base64 vars), then silence-slices it into clips using configurable thresholds. Output lands in `/opt/raphael-tts/dataset/`.

2. **Transfer** – Raw clips are moved to `orin-nano` at `/opt/raphael-tts-dataset/raw/` (implied by the directory structure in `filter_pure_sage.py`).

3. **Curation** – `curate-raphael-refs.yml` deploys and executes `curate_refs.py` on `orin-nano`. This performs vocal stem isolation, denoising, normalization to 32 kHz, and STT transcription. Output goes to `/opt/raphael-tts-dataset/isolated/`.

4. **Filtering** – `filter_pure_sage.py` applies regex classification to isolated clips, keeping only Great Sage dialogue and discarding Rimuru or narrator speech. Final output lands in `/opt/raphael-tts-dataset/pure_sage/`.

5. **Review** – The curation playbook prints the top 5 reference clips. The inspection playbook allows remote script review from the control node.

### Key Configuration Details

| Setting | Value | Context |
|---------|-------|---------|
| Target worker | `pi4-worker-01` (default) | Harvester deployment |
| Curation host | `orin-nano` | All curation/filtering |
| Privilege escalation | `become: true` (harvester), `become: false` (curation) | Per-playbook |
| User/owner | `maynard` | Both hosts |
| Audio normalization target | 32 kHz | Piper TTS requirement |
| Silence threshold | −26.0 dB | Harvester slicing |
| Min clip length | 1.8 s | Harvester slicing |
| Max clip length | 11.0 s | Harvester slicing |

The pipeline is entirely playbook-driven—no systemd services or persistent daemons are involved. Each stage runs as a one-shot batch process invoked by Ansible, making it idempotent and re-runnable as new source material is added.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:39 UTC.*
