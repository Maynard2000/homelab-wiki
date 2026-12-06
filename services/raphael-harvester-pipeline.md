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

**Source URLs configured (decoded from base64):**

| Variable | YouTube Video ID |
|----------|-----------------|
| `ep1_url_b64` | `aNJeqk_J6xY` |
| `raphael_s2_clip_b64` | `UQCQR5IYYqs=` |
| `ep2_url_b64` | `kjgpvdc20Ow=` |
| `s1_full_url_b64` | `O5PERIDGduY=` |

The harvester script reads from a sources file (`SOURCES_FILE`), parses URLs, and processes each one through the download-and-slice workflow.

### Curation Pipeline (`curate-raphael-refs.yml`)

This playbook runs on `orin-nano` and performs the quality-control stage:

1. **Deploys** `curate_refs.py` to `{{ dataset_root }}/curate_refs.py` (owned by `maynard`, mode `0755`)
2. **Executes** the curation script using the curator virtual environment (`{{ curator_venv }}/bin/python3`)
3. **Displays** the top 5 curated Great Sage reference clips from stdout

The curation script performs vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription in sequence. It runs with `become: false` (no root privileges needed).

### Content Filter (`filter_pure_sage.py`)

This script isolates clips where the speaker is the Great Sage character (not Rimuru or other characters). It uses two regex patterns:

- **`SAGE_START_RE`** — Matches lines beginning with Great Sage signature phrases: *"notice"*, *"answer"*, *"confirmed"*, *"understood"*, *"report"*, *"warning"*, *"affirmative"*, *"negative"*, *"request confirmed"*, *"acquisition"*, *"analysis"*, *"announcement"*, *"unique skill"*, *"extra skill"*, *"attained"*, *"creating"*, *"deletion of data"*, *"receiving thought"*, *"judging from"*, *"signs of life"*, *"the magic of"*, *"the energy has"*, *"it appears"*.

- **`RIMURU_NOISE_RE`** — Rejects clips containing casual/human speech markers: *"i'm"*, *"i've"*, *"gonna"*, *"wanna"*, *"dude"*, *"yeah"*, *"hey"*, *"slime"*, *"awesome"*, *"freaking"*, and similar colloquialisms.

The script operates across three directories:

| Directory | Path | Role |
|-----------|------|------|
| Raw | `/opt/raphael-tts-dataset/raw` | Input clips from harvester |
| Isolated | `/opt/raphael-tts-dataset/isolated` | Post vocal-isolation clips |
| Pure Sage | `/opt/raphael-tts-dataset/pure_sage` | Final filtered output |

It uses `numpy`, `wave`, and `subprocess` for audio analysis and transcription.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` to the control node at `/tmp/orin-tts-inspect/` for offline review. It uses `ansible.builtin.fetch` with `flat: true` and does not gather facts.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│  Control Node (homelab-iac repo)                                    │
│                                                                     │
│  deploy_raphael_harvester.yml ──► pi4-worker-01                    │
│  curate-raphael-refs.yml ──────► orin-nano                         │
│  inspect-tts-env.yml ──────────► orin-nano (fetch only)            │
└─────────────────────────────────────────────────────────────────────┘
```

### Data Flow (End-to-End)

1. **Harvest** — `deploy_raphael_harvester.yml` pushes the harvester script to `pi4-worker-01:/opt/raphael-tts/`. The script downloads YouTube sources, decodes base64 URLs, and silence-slices audio into clips stored in `/opt/raphael-tts/dataset/`.

2. **Transfer** — Raw clips are moved to `orin-nano:/opt/raphael-tts-dataset/raw/` for processing (the GPU-accelerated node).

3. **Curation** — `curate-raphael-refs.yml` deploys and executes `curate_refs.py` on `orin-nano`. This performs vocal stem isolation, denoising, normalization to 32 kHz, and STT transcription. Output lands in `/opt/raphael-tts-dataset/isolated/`.

4. **Filtering** — `filter_pure_sage.py` applies regex-based dialogue classification to separate Great Sage lines from other character speech. Final clean clips are written to `/opt/raphael-tts-dataset/pure_sage/`.

5. **Inspection** — When needed, `inspect-tts-env.yml` pulls the current scripts from `orin-nano` back to the control node for review without modifying the remote state.

### Key Configuration Details

| Setting | Value | Context |
|---------|-------|---------|
| Harvester target host | `pi4-worker-01` (default) | Overridable via `target_worker` var |
| Harvester privilege | `become: true` | Requires root for `/opt/` writes |
| Curation privilege | `become: false` | Runs as `maynard` user |
| Audio normalization target | 32 kHz | Piper TTS input requirement |
| Silence threshold | −26.0 dB | Harvester slicing parameter |
| Min clip length | 1.8 s | Discards fragments too short for training |
| Max clip length | 11.0 s | Upper bound for single training samples |
| Owner (all files) | `maynard:maynard` | Consistent user across hosts |

### Orchestration Summary

All deployment is declarative through Ansible. No systemd units or persistent daemons are involved — the pipeline runs as one-shot batch jobs triggered manually or via scheduled playbooks. The separation of concerns (Pi 4 for raw harvesting, Orin Nano for GPU-heavy curation) keeps compute where it belongs: lightweight slicing on the Pi, ML-intensive isolation and transcription on the Orin.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:42 UTC.*
