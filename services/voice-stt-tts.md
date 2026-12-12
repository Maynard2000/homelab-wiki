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
  - Three-tap comb filter at 8.0 / 15.5 / 24.0 ms with gains 0.315 / 0.2163 / 0.1275
  - Stereo widening: 6.8 ms
  - Fitted MSE loss: 0.20101

### Neural Voice Conversion — `raphael-rvc` on `z170n:8890`

- **Model:** Custom RVC v2 (`great_sage_en.pth` + `great_sage_en.index`).
- **Training data:** 68 verified Mallorie Rodak English dub clips, 400 epochs, IVF298 index at 40 kHz.
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`), co-resident with `llama-server` at ~10,485 / 11,264 MiB VRAM.

### Nightly Voice Training — `raphael-tts-nightly-train` on `orin-nano`

- **Systemd unit:** `raphael-tts-nightly-train.service` (Type=oneshot), triggered daily at 03:00 via `raphael-tts-nightly-train.timer`.
- **Script:** `autonomous_voice_optimizer.py` at `/opt/raphael-tts-dataset/train_sage/`.
- **GPT-SoVITS backend:** Managed via `gpt-sovits-backend.service` with passwordless sudo scoped to TTS services only (`/etc/sudoers.d/raphael-tts-train`).

---

## 3. How It Is Deployed & Wired Together

### Multi-Hop Audio Flow

1. **Hop 0 — Opener playback:** Pre-recorded openers served from `/static/openers/` at 0 ms latency, followed by a 380 ms cadence pause. The spoken body is capped to the first 2 declarative sentences (≤ 260 characters) and fetched in parallel while the opener plays.
2. **Hop 1 — Base prosody synthesis** (`orin-nano:8880`): Kokoro-82M generates the initial WAV.
3. **Hop 2 — Neural voice conversion** (`z170n:8890`): RVC v2 transforms the Kokoro output into the Great Sage persona voice.

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | STT + TTS + on-demand vision sidecars |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M ONNX TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full Tier-0 stack (STT, TTS, RAG) |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export fine-tuned ONNX, retire legacy |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training loop |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS (retired) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Alpine TTS (retired) |

### Key Ports & Endpoints

- **STT:** `orin-nano:8001` → `POST /v1/audio/transcriptions`
- **TTS:** `orin-nano:8880` → `POST /v1/audio/speech`
- **RVC:** `z170n:8890` → voice conversion endpoint
- **Config wiring:** `config.py` resolves `STT_URL` and `TTS_URL` from `ORIN_NANO_HOST` (`192.168.1.116`) environment variable.

### Directory Layout on `orin-nano`

- `/opt/raphael-multimodal/venv` — shared Python venv (faster-whisper, kokoro-onnx, FastAPI, Uvicorn, soundfile, numpy)
- `/opt/raphael-multimodal/stt/server.py` — STT FastAPI app
- `/opt/raphael-multimodal/tts/server.py` — TTS FastAPI app
- `/opt/raphael-multimodal/tts/kokoro/` — model files + `raphael_dsp.json`
- `/opt/raphael-multimodal/tts/voices/` — fine-tuned ONNX voice exports

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| STT | Speech-to-Text | Converts voice input to text for the LLM pipeline |
| TTS | Text-to-Speech | Synthesises spoken responses from LLM output |
| RVC | Retrieval-based Voice Conversion | Transforms base TTS voice into the Great Sage persona |
| DSP | Digital Signal Processing | Post-processing (pitch, reverb, stereo) applied to TTS output |
| ONNX | Open Neural

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:08 AM EST.*
