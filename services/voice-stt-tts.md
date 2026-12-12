# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## 1. What Is Installed & Configured

The homelab runs a **multi-hop voice pipeline** that converts spoken input to text (STT) and synthesises spoken responses (TTS) across two edge nodes, with a nightly training loop for voice quality.

| Node | Role | Key Services |
|---|---|---|
| `orin-nano` (`192.168.1.116`) | Tier-0 sensory hub | STT (8001), Kokoro TTS (8880), GPT-SoVITS training |
| `z170n` (`192.168.1.103`) | GPU inference node | RVC voice conversion (8890), llama-server (8080) |

**Legacy nodes retired:** `thinkpad-p53` and `worker-01` previously hosted standalone Piper TTS instances (`raphael-tts.service`). Both are now stopped and disabled via `migrate-raphael-voice.yml`.

---

## 2. What Each Component Does

### Speech-to-Text — `raphael-stt` on `orin-nano:8001`

- **Engine:** `faster-whisper` running the `small.en` model at `int8` precision.
- **Endpoint:** `POST /v1/audio/transcriptions` (OpenAI-compatible).
- **Homelab vocabulary prompt:** A hardcoded `HOMELAB_PROMPT` biases Whisper toward correct transcription of terms like *SeaweedFS*, *Qdrant*, *Proxmox*, *Tailscale*, etc.
- **Health check:** `GET /health` returns `{"status": "ok", "node": "orin-nano", "model": "small.en"}`.
- **Runtime:** Python venv at `/opt/raphael-multimodal/venv`, served via FastAPI + Uvicorn.

### Text-to-Speech — `raphael-tts` on `orin-nano:8880`

- **Engine:** Kokoro-82M ONNX (`kokoro-v1.0.onnx` + `voices-v1.0.bin`).
- **Voice:** `af_aoede` at `speed=0.94`.
- **Output:** 24 kHz mono WAV (~1.7 s synthesis latency).
- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible).
- **Custom DSP layer:** A `raphael_dsp.json` applies mathematically fitted post-processing:
  - Pitch lift: 1.08
  - Pre-emphasis: 0.085
  - Three-tap comb filter (8.0 / 15.5 / 24.0 ms) with gains 0.315 / 0.2163 / 0.1275
  - Stereo width: 6.8 ms
  - Fitted MSE loss: 0.20101

### Neural Voice Conversion — `raphael-rvc` on `z170n:8890`

- **Model:** Custom RVC v2 (`great_sage_en.pth` + `great_sage_en.index`, IVF298, 40 kHz, 400 epochs trained on 68 verified Mallorie Rodak English dub clips).
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled), co-resident with `llama-server.service` at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).

### Nightly Voice Training — `raphael-tts-nightly-train` on `orin-nano`

- **Systemd unit:** `raphael-tts-nightly-train.service` (Type=oneshot), triggered daily at **03:00 AM** via `raphael-tts-nightly-train.timer`.
- **Script:** `autonomous_voice_optimizer.py` at `/opt/raphael-tts-dataset/train_sage/`.
- **Sudoers:** Passwordless `systemctl` control scoped to `gpt-sovits-backend` and `raphael-tts` only.
- **Environment:** `LD_LIBRARY_PATH` includes CUDA 12.6, cuDSS, and cuSPARSELT paths for GPT-SoVITS.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | STT + TTS + on-demand vision sidecars |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M ONNX TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full Tier-0 stack (STT, TTS, RAG) |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export fine-tuned ONNX, retire legacy |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training timer |

### Data Flow (Voice Pipeline)

1. **Opener playback** — Pre-recorded WAV files served from `/static/openers/` at 0 ms latency, followed by a 380 ms cadence pause.
2. **Hop 1 — Base prosody** (`orin-nano:8880`) — Kokoro-82M synthesises the spoken body (capped to first 2 declarative sentences, ≤260 chars) in parallel while the opener plays.
3. **Hop 2 — Neural conversion** (`z170n:8890`) — RVC v2 transforms the Kokoro output into the Great Sage persona voice.

### Key Ports & Endpoints

- **STT:** `orin-nano:8001` → `POST /v1/audio/transcriptions`
- **TTS:** `orin-nano:8880` → `POST /v1/audio/speech`
- **RVC:** `z170n:8890` → voice conversion
- **Config wiring:** `config.py` reads `STT_URL` and `TTS_URL` from environment, defaulting to `http://192.168.1.116:8001/v1/audio/transcriptions` and `http://192.168.1.116:8880/v1/audio/speech` respectively.

### Directory Layout on `orin-nano`

- `/opt/raphael-multimodal/venv` — shared Python venv (faster-whisper, kokoro-onnx, FastAPI, Uvicorn, soundfile, numpy)
- `/opt/raphael-multimodal/stt/server.py` — STT FastAPI app
- `/opt/raphael-multimodal/tts/server.py` — TTS FastAPI app
- `/opt/raphael-multimodal/tts/kokoro/` — model files + `raphael_dsp.json`
- `/opt/raphael-tts-dataset/train_sage/` — nightly training scripts

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **STT** | Speech-to-Text | Converts spoken commands into text the LLM can process |
| **TTS** | Text-to-Speech | Synthesises the LLM's text responses into audible speech |
| **RVC** | Retrieval-based Voice Conversion | Transforms base TTS output into the Great Sage persona voice |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing Kokoro/RVC to run on ARM (Orin

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:54 PM EST.*
