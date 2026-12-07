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

**Source variables defined in the playbook:**

| Variable | Purpose |
|----------|---------|
| `ep1_url_b64` | Episode 1 source video |
| `ep2_url_b64` | Episode 2 source video |
| `raphael_s2_clip_b64` | Season 2 clip source |
| `s1_full_url_b64` | Full Season 1 source |

### Curation Pipeline (`curate-raphael-refs.yml`)

This playbook runs on `orin-nano` and performs the quality-control stage:

1. **Deploys** `curate_refs.py` to `{{ dataset_root }}` with executable permissions (`0755`, owned by `maynard`)
2. **Executes** the curation script using the curator virtual environment (`{{ curator_venv }}/bin/python3`)
3. **Displays** the top 5 curated Great Sage reference clips from stdout

The curation script performs vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription in a single pass.

### Content Filter (`filter_pure_sage.py`)

This script isolates clips where the speaker is the Great Sage character (not Rimuru or other characters). It uses two regex patterns:

- **`SAGE_START_RE`** – Matches Great Sage dialogue openers: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `request confirmed`, `acquisition`, `analysis`, `announcement`, `unique skill`, `extra skill`, `skills`, `attained`, `creating`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`
- **`RIMURU_NOISE_RE`** – Rejects clips containing casual/human speech markers: `i'm`, `i've`, `i'll`, `gonna`, `wanna`, `heck`, `crap`, `dude`, `yeah`, `hey`, `whoa`, `slime`, `baldi`, `p-ha`, `shabam`, etc.

The script operates across three directories on `orin-nano`:

| Directory | Path | Role |
|-----------|------|------|
| Raw | `/opt/raphael-tts-dataset/raw` | Input clips from harvester |
| Isolated | `/opt/raphael-tts-dataset/isolated` | Post vocal-isolation clips |
| Pure Sage | `/opt/raphael-tts-dataset/pure_sage` | Final filtered output |

It uses `numpy` for audio analysis, `wave` for WAV file handling, and `subprocess` for transcription calls.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` to `/tmp/orin-tts-inspect/` on the control node for manual review. It uses `ansible.builtin.fetch` with `flat: true` and disables fact gathering for speed.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Control Node (homelab-iac repo)                                │
│                                                                 │
│  deploy_raphael_harvester.yml ──► pi4-worker-01                │
│  curate-raphael-refs.yml ──────► orin-nano                     │
│  inspect-tts-env.yml ──────────► orin-nano (fetch only)        │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow (End-to-End)

1. **Harvest** – `deploy_raphael_harvester.yml` runs on `pi4-worker-01`, downloads YouTube sources (base64-decoded URLs), and silence-slices them into clips stored in `/opt/raphael-tts/dataset/`.
2. **Transfer** – Raw clips are made available to `orin-nano` at `/opt/raphael-tts-dataset/raw/` (manual or scripted copy).
3. **Curate** – `curate-raphael-refs.yml` deploys and executes `curate_refs.py` on `orin-nano`, which performs vocal isolation → denoising → 32 kHz normalization → STT transcription.
4. **Filter** – `filter_pure_sage.py` applies regex rules to keep only Great Sage dialogue, writing final clips to `/opt/raphael-tts-dataset/pure_sage/`.
5. **Inspect** – `inspect-tts-env.yml` pulls scripts back to the control node for debugging or version review.

### Key Configuration Details

| Setting | Value | Notes |
|---------|-------|-------|
| Harvester target host | `pi4-worker-01` | Overridable via `target_worker` var |
| Privilege escalation | `become: true` (harvester), `become: false` (curation) | Curation runs as `maynard` without root |
| Audio normalization target | 32 kHz | Applied during curation |
| Silence threshold | −26.0 dB | Harvester slicing parameter |
| Min clip length | 1.8 s | Discards fragments shorter than this |
| Max clip length | 11.0 s | Splits segments longer than this |
| File ownership | `maynard:maynard` | Both harvester and curation outputs |
| Script permissions | `0755` | Executable by all, writable by owner |

### Orchestration Notes

- All playbooks are idempotent Ansible playbooks in `homelab-iac/playbooks/`.
- The harvester embeds source URLs as base64 strings directly in playbook vars, avoiding plaintext URL exposure in logs.
- The curation playbook registers output (`curate_out`) and displays the top 5 results via `ansible.builtin.debug`, giving immediate feedback after each run.
- The inspection playbook is read-only (fetch only) and safe to run at any time without side effects on `orin-nano`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:24 AM EST.*
