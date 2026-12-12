# Raphael Harvester Pipeline – Data Collection and Curation Flow

## Overview

The Raphael Harvester Pipeline is an automated, multi-stage system for collecting, slicing, curating, and preparing audio samples of the "Great Sage" character voice for use as training data in a Piper TTS model. The pipeline spans two primary hosts in the homelab and is orchestrated entirely through Ansible playbooks stored in the `homelab-iac` repository.

---

## 1. What Is Installed and Configured

| Component | Host | Purpose |
|---------|------|---------|
| Harvester & Slicer | `worker-01` | Downloads source audio, slices into clips |
| Dataset directory | `worker-01` | Stores harvested raw audio clips |
| Curation scripts | `orin-nano` | Isolation, denoising, normalization, STT |
| Inspection playbook | Control node | Fetches scripts from orin-nano for review |

**Key paths on `worker-01`:**

- `/opt/raphael-tts/` — root working directory (`raphael_dir`)
- `/opt/raphael-tts/dataset/` — staging area for raw audio clips (`dataset_dir`)
- `/opt/raphael-tts/dataset/sources.txt` — manifest of source URLs and MM:SS time ranges
- `/opt/raphael-tts/scripts/harvest_dataset.py` — incremental batch harvester and ffmpeg silence-slicer script

**Key paths on `orin-nano`:**

- `/opt/raphael-tts-dataset/` — curation workspace (`dataset_root`)
- `/opt/raphael-tts-dataset/curate_refs.py` — full curation pipeline (deployed from `files/curate_refs.py`)
- `/opt/raphael-tts-dataset/filter_pure_sage.py` — regex filter for Great Sage dialogue

---

## 2. What Each Service Does (Plain English)

### Harvester & Slicer (`worker-01`)

The harvester reads `sources.txt`, which maps each source video URL to one or more `MM:SS-MM:SS` time ranges. It downloads only the specified segments (not full videos), then runs ffmpeg's silence detection to slice each segment into individual utterance-length clips. The result is a flat directory of short audio files ready for curation.

The `sources.txt` manifest is generated inline by the deploy playbook using base64-encoded URLs (decoded at deploy time) paired with hand-curated time ranges. Example entries from the playbook:

- **EP1** — multiple short ranges (e.g., `00:03:25-00:04:45`)
- **S2 Clip** — single range `00:00:00-00:02:15`
- **EP2** — one long range `00:01:30-00:08:30`
- **S1 Full** — five ranges spanning the full episode

### Curation Scripts (`orin-nano`)

Once raw clips exist, the curation pipeline on `orin-nano` processes them through several stages:

- **`curate_refs.py`** — the main curation script that handles audio isolation, denoising, loudness normalization, and speech-to-text transcription to produce labeled training pairs.
- **`filter_pure_sage.py`** — a regex-based filter that scans transcriptions and keeps only lines where the Great Sage is speaking (removing narrator, other characters, or off-screen voices).

### Inspection Playbook (Control Node)

The `inspect-tts-env.yml` playbook runs from the control node and uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` into `/tmp/orin-tts-inspect/` locally. This allows review of the curation logic without SSH-ing into the node.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

The entire pipeline is deployed through a single playbook:

**`playbooks/deploy_raphael_harvester.yml`**

- **Target:** `worker-01` (configurable via `target_worker` variable)
- **Privilege escalation:** `become: true`
- **User context:** runs as `maynard` (or `ansible_user`)
- **Steps:**
  1. Creates `/opt/raphael-tts/` and `/opt/raphael-tts/dataset/` with `0755` permissions owned by the harvester user.
  2. Writes `sources.txt` inline using a heredoc (`INNER_EOF`), decoding base64 URLs into plain YouTube links paired with time ranges.
  3. Deploys `harvest_dataset.py` (the incremental batch harvester + ffmpeg silence-slicer) to `/opt/raphael-tts/scripts/`.

### Inspection Playbook

**`inspect-tts-env.yml`**

- **Target:** `orin-nano`
- **Gather facts:** disabled (lightweight)
- **Action:** fetches two Python scripts to `/tmp/orin-tts-inspect/` on the control node for local review.

### Data Flow Summary

1. **Deploy** → Ansible creates directories and writes `sources.txt` + harvester script on `worker-01`.
2. **Harvest** → `harvest_dataset.py` reads `sources.txt`, downloads targeted segments, silence-slices into clips in `dataset_dir`.
3. **Curate** → On `orin-nano`, `curate_refs.py` processes clips (isolate, denoise, normalize, transcribe); `filter_pure_sage.py` filters to Great Sage lines only.
4. **Inspect** → Control node fetches curation scripts for review via `inspect-tts-env.yml`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| TTS | Text-to-Speech | The end goal — training a Piper TTS voice model for the Great Sage character |
| STT | Speech-to-Text | Used in curation to transcribe clips so dialogue can be filtered and labeled |
| IaC | Infrastructure as Code | The entire pipeline is declaratively managed via Ansible playbooks in `homelab-iac` |
| ffmpeg | (project name) | The audio tool used for silence detection and clip slicing |
| MM:SS | Minutes:Seconds | Timestamp format used in `sources.txt` to define which segments to harvest |
| regex | Regular Expression | Pattern-matching syntax used by `filter_pure_sage.py` to identify Great Sage dialogue |
| base64 | Base-64 Encoding | URLs are stored base64-encoded in the playbook and decoded at deploy time |
| heredoc | Here-Document | Bash syntax used in the playbook to write multi-line content (sources.txt) inline |
| `become` | Ansible Privilege Escalation | Allows the playbook to write to `/opt/` paths requiring root access |
| `gather_facts` | Ansible Fact Collection | Disabled in the inspection playbook to keep it lightweight and fast |
| `ansible.builtin.fetch` | Ansible Fetch Module | Copies files from a remote node to the control node for inspection |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:42 PM EST.*
