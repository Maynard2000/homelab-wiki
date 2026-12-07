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

The source URLs are decoded from base64 at runtime and point to specific YouTube videos containing Great Sage dialogue episodes. The playbook targets `pi4-worker-01` by default (overridable via `target_worker`), runs with `become: true` for root-level file operations, and uses the `maynard` user as the default owner.

### Curation Pipeline (`curate-raphael-refs.yml`)

This playbook runs on `orin-nano` and performs the quality-control stage:

1. **Deploys** `curate_refs.py` to the dataset root with executable permissions (`0755`, owned by `maynard`)
2. **Executes** the script via the curator virtual environment (`{{ curator_venv }}/bin/python3`)
3. **Reports** the top 5 curated Great Sage reference clips via `ansible.builtin.debug`

The script performs vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription in a single pass. It runs with `become: false` (no root required).

### Content Filter (`filter_pure_sage.py`)

This Python script operates on three directories under `/opt/raphael-tts-dataset/`:

| Directory | Role |
|-----------|------|
| `raw/` | Input – all harvested clips |
| `isolated/` | Intermediate – vocal-isolated stems |
| `pure_sage/` | Output – clips confirmed as Great Sage dialogue |

It uses two regex patterns to classify transcribed text:

- **`SAGE_START_RE`** – Matches lines beginning with Great Sage's characteristic speech patterns: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `acquisition`, `analysis`, `announcement`, `unique skill`, `attained`, `creating`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`, and similar formal/systematic phrasing.
- **`RIMURU_NOISE_RE`** – Rejects clips containing casual/human speech markers: `i'm`, `gonna`, `wanna`, `dude`, `yeah`, `slime`, `baldi`, `p-ha`, `shabam`, and other colloquialisms that indicate non-Great-Sage dialogue or narration bleed.

The script uses `numpy`, `wave`, and `subprocess` for audio inspection and word-level transcription.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that targets `orin-nano`, fetches `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` to `/tmp/orin-tts-inspect/` on the control node, and flattens the directory structure for easy local review. It does not gather facts (`gather_facts: false`) for speed.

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

1. **Harvest** – `deploy_raphael_harvester.yml` pushes the harvester script to `pi4-worker-01:/opt/raphael-tts/`. The script decodes base64 YouTube URLs, downloads audio, and silence-slices it into clips stored in `/opt/raphael-tts/dataset/`.

2. **Transfer** – Raw clips are moved (manually or via sync) to `orin-nano:/opt/raphael-tts-dataset/raw/`.

3. **Curation** – `curate-raphael-refs.yml` deploys and executes `curate_refs.py`, which isolates vocal stems, denoises, normalizes to 32 kHz, and transcribes each clip. Output lands in `/opt/raphael-tts-dataset/isolated/`.

4. **Filtering** – `filter_pure_sage.py` reads transcriptions, applies the two regex classifiers, and moves qualifying clips to `/opt/raphael-tts-dataset/pure_sage/` — the final training-ready dataset.

5. **Inspection** – `inspect-tts-env.yml` pulls the curation scripts back to the control node for code review without modifying the remote state.

### Key Configuration Details

| Setting | Value | Notes |
|---------|-------|-------|
| Target hosts | `pi4-worker-01`, `orin-nano` | Overridable via `target_worker` var |
| Privilege escalation | `become: true` (harvester), `become: false` (curation) | Harvester needs root for `/opt/` writes; curation runs as `maynard` |
| Audio normalization | 32 kHz | Applied during curation for Piper compatibility |
| Silence threshold | −26.0 dB | Conservative to avoid clipping quiet speech |
| Clip length bounds | 1.8 s – 11.0 s | Matches typical Piper training segment lengths |
| Source encoding | Base64 | Four episode/clip URLs stored as encoded strings in playbook vars |

### Ansible Playbook Relationships

- `deploy_raphael_harvester.yml` is **standalone** — it only touches `pi4-worker-01`.
- `curate-raphael-refs.yml` is **standalone** — it only touches `orin-nano` and depends on the curator venv already existing.
- `inspect-tts-env.yml` is **read-only** — it fetches files for review and has no side effects on the remote host.

All three playbooks live in the `homelab-iac` repository and are executed from the control node. The pipeline is sequential by design: harvest → transfer → curate → filter → inspect.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:30 AM EST.*
