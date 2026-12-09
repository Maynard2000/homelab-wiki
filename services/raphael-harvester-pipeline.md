# Raphael Harvester Pipeline – Data Collection and Curation Flow

## Overview

The Raphael Harvester Pipeline is an automated, multi-stage system for collecting, slicing, curating, and preparing audio samples of the "Great Sage" character voice for use as training data in a Piper TTS model. The pipeline spans two primary hosts in the homelab and is orchestrated entirely through Ansible playbooks stored in the `homelab-iac` repository.

---

## 1. What Is Installed and Configured

| Component | Host | Path | Purpose |
|---------|------|------|---------|
| Harvester & Slicer | `pi4-worker-01` | `/opt/raphael-tts/` | Downloads source audio, slices into clips |
| Dataset directory | `pi4-worker-01` | `/opt/raphael-tts/dataset/` | Stores harvested raw audio clips |
| Curation scripts | `orin-nano` | `/opt/raphael-tts-dataset/` | Isolation, denoising, normalization, STT |
| `curate_refs.py` | `orin-nano` | `/opt/raphael-tts-dataset/curate_refs.py` | Full curation pipeline |
| `filter_pure_sage.py` | `orin-nano` | `/opt/raphael-tts-dataset/filter_pure_sage.py` | Regex filter for Great Sage dialogue |
| Inspection playbook | Control node | `homelab-iac/inspect-tts-env.yml` | Fetches scripts from orin-nano for review |

---

## 2. What Each Service Does (Plain English)

### Harvester & Slicer (`pi4-worker-01`)

The `deploy_raphael_harvester.yml` playbook deploys a Python script (`harvest_dataset.py`) and supporting infrastructure to the Alpine-based Raspberry Pi worker. Its job:

- **Download** source audio from YouTube using base64-encoded URLs stored in playbook variables (decoded at runtime to avoid plaintext exposure).
- **Slice** the downloaded audio into silence-delimited clips using ffmpeg, targeting specific timestamp ranges defined in a `sources.txt` manifest.
- **Stage** the resulting clips into the dataset directory for downstream curation.

The `sources.txt` manifest maps each source variable to one or more timestamp ranges. For example:

- `EP1_URL` → five ranges (e.g., `00:03:25–00:04:45`, `00:09:40–00:11:45`, etc.)
- `S2_CLIP` → one range (`00:00:00–00:02:15`)
- `EP2_URL` → one range (`00:01:30–00:08:30`)
- `S1_FULL` → five ranges spread across a long-form source

The `harvest_dataset.py` script is deployed as an executable (`mode: 0755`) owned by the `raphael_user` account and accepts command-line arguments via `argparse` for incremental batch harvesting.

### Curation Scripts (`orin-nano`)

On the Orin Nano, the curation layer takes the raw clips and applies:

- **Voice isolation** – separating the target voice from background noise/music.
- **Denoising & normalization** – cleaning and level-matching clips for consistent training quality.
- **Speech-to-text transcription** – generating reference transcripts for alignment.
- **Regex filtering** (`filter_pure_sage.py`) – selecting only dialogue lines attributable to the Great Sage character.

### Inspection Playbook (Control Node)

`inspect-tts-env.yml` pulls scripts from `orin-nano` back to the control node for human review, ensuring the curation logic stays auditable.

---

## 3. How It Is Deployed and Wired Together

### Deployment Mechanism

Everything is driven by **Ansible playbooks** in the `homelab-iac` repo. The primary playbook is:

```
homelab-iac/playbooks/deploy_raphael_harvester.yml
```

Key deployment details:

- **Target host** defaults to `pi4-worker-01` (overridable via `target_worker` variable).
- **Privilege escalation** via `become: true`.
- **User context** defaults to `maynard` (via `ansible_user`), stored in `raphael_user`.
- **Directory creation** – the playbook creates staging directories under `/opt/raphael-tts/` and `/opt/raphael-tts/dataset/` with `0755` permissions.
- **Source URLs** are stored as base64-encoded strings in playbook vars (`ep1_url_b64`, `raphael_s2_clip_b64`, `ep2_url_b64`, `s1_full_url_b64`) and decoded at runtime.
- **`sources.txt`** is generated via an `INNER_EOF` heredoc block, written to the dataset directory, and chowned to `raphael_user`.
- **`harvest_dataset.py`** is deployed via `ansible.builtin.copy` with inline content, set executable.

### Data Flow

1. **Ansible** pushes the harvester script and `sources.txt` manifest to `pi4-worker-01`.
2. **`harvest_dataset.py`** downloads YouTube sources, slices them by timestamp using ffmpeg's silence detection, and writes clips to `/opt/raphael-tts/dataset/`.
3. Raw clips are transferred (manually or via sync) to `orin-nano` at `/opt/raphael-tts-dataset/`.
4. **`curate_refs.py`** runs the full curation chain (isolation → denoise → normalize → transcribe).
5. **`filter_pure_sage.py`** applies regex rules to retain only Great Sage dialogue.
6. Final curated clips are ready for Piper TTS training.

### No Persistent Services or Systemd Units

The pipeline is **batch-oriented** — it runs on demand via manual or scheduled Ansible invocations. There are no long-running systemd services, network listeners, or open ports associated with the harvester itself. All interaction is file-based and script-driven.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:56 AM EST.*
