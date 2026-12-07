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

### Curation Pipeline (`curate-raphael-refs.yml`)

This playbook runs on `orin-nano` and performs the heavy-lift audio processing:

1. **Deploys** `curate_refs.py` to the dataset root with executable permissions (`0755`, owned by `maynard`)
2. **Executes** the curation script using the curator virtual environment's Python interpreter
3. **Displays** the top 5 curated Great Sage reference clips from stdout for immediate review

The curation script performs vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription in a single pass.

### Content Filter (`filter_pure_sage.py`)

This script applies a two-regex strategy to separate Great Sage dialogue from other character speech:

- **`SAGE_START_RE`** — Matches lines beginning with Great Sage's characteristic vocabulary: *notice, answer, confirmed, understood, report, warning, affirmative, negative, request confirmed, acquisition, analysis, announcement, unique skill, extra skill, skills, attained, creating, deletion of data, receiving thought, judging from, signs of life, the magic of, the energy has, it appears*
- **`RIMURU_NOISE_RE`** — Rejects clips containing Rimuru's casual speech patterns: *i'm, i've, i'll, i'd, gonna, wanna, heck, crap, dude, yeah, hey, whoa, oh no, can't, don't, what'll, what's, awesome, freaking, slime, baldi, p-ha, shabam, uh-huh, huh*

The script operates across three directories:

| Directory | Path | Role |
|-----------|------|------|
| Raw | `/opt/raphael-tts-dataset/raw` | Input clips from harvester |
| Isolated | `/opt/raphael-tts-dataset/isolated` | Post vocal-isolation clips |
| Pure Sage | `/opt/raphael-tts-dataset/pure_sage` | Final filtered output |

It uses `numpy` for audio analysis, `wave` for reading WAV headers, and `subprocess` for transcription calls.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that targets `orin-nano`, fetches `curate_refs.py` and `filter_pure_sage.py` to `/tmp/orin-tts-inspect/` on the control node, and makes them available for code review without SSH-ing into the worker.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Control Node (homelab-iac repo)                                │
│                                                                 │
│  deploy_raphael_harvester.yml ──► pi4-worker-01                │
│  curate-raphael-refs.yml      ──► orin-nano                   │
│  inspect-tts-env.yml          ◄── orin-nano (fetch)           │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow (End-to-End)

1. **Harvest** — `deploy_raphael_harvester.yml` pushes the harvester script to `pi4-worker-01:/opt/raphael-tts/`. The script decodes base64 YouTube URLs, downloads audio, and silence-slices it into clips stored in `/opt/raphael-tts/dataset/`.

2. **Transfer** — Raw clips are moved to `orin-nano:/opt/raphael-tts-dataset/raw/` for processing (the exact transfer mechanism is not specified in the available playbooks but is implied by the directory structure).

3. **Curation** — `curate-raphael-refs.yml` deploys and executes `curate_refs.py` on `orin-nano`, which isolates vocal stems, denoises, normalizes to 32 kHz, and transcribes each clip via STT.

4. **Filtering** — `filter_pure_sage.py` reads transcriptions, applies the two-regex gate (Sage vocabulary match + Rimuru noise rejection), and copies qualifying clips to `/opt/raphael-tts-dataset/pure_sage/`.

5. **Review** — The curation playbook prints the top 5 reference clips. The inspection playbook can pull scripts to the control node for further audit.

### Key Configuration Details

| Setting | Value | Context |
|---------|-------|---------|
| Target hosts | `pi4-worker-01`, `orin-nano` | Harvester vs. curation |
| Privilege escalation | `become: true` (harvester), `become: false` (curation run) | Harvester needs root for `/opt`; curation runs as `maynard` |
| Audio format | 32 kHz WAV | Normalization target for Piper compatibility |
| Silence threshold | −26.0 dB | Harvester slicing parameter |
| Clip length bounds | 1.8 s – 11.0 s | Minimum viable and maximum segment length |
| File ownership | `maynard:maynard` | Both harvester and curation scripts |
| Script permissions | `0755` | Executable by owner and group |

### Ansible Playbook Inventory

| Playbook | Target Host | Key Tasks |
|----------|-------------|-----------|
| `deploy_raphael_harvester.yml` | `pi4-worker-01` | Deploy harvester script, configure sources |
| `curate-raphael-refs.yml` | `orin-nano` | Deploy `curate_refs.py`, run curation, display results |
| `inspect-tts-env.yml` | `orin-nano` | Fetch scripts to control node for review |

The pipeline is fully declarative — re-running the playbooks is idempotent for deployment steps, while the curation execution step (`ansible.builtin.command`) will re-process all clips on each invocation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:01 PM EST.*
