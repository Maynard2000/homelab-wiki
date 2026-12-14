# Speech-to-Text (STT) & Text-to-Speech (TTS)

## Purpose & Architecture

The homelab's voice pipeline enables Raphael to **listen** (STT) and **speak** (TTS). Both capabilities are hosted on the Orin Nano (`orin-nano` / `192.168.1.116`), leveraging its CUDA-accelerated ARM GPU for real-time inference. The architecture includes three TTS engines and a single STT service:

| Service | Engine | Port | Host |
|---|---|---|---|
| STT | Faster-Whisper | `8001` | `orin-nano` (`192.168.1.116`) |
| TTS (primary) | Kokoro-82M ONNX | `8880` | `orin-nano` (`192.168.1.116`) |
| TTS (legacy) | Piper ONNX | `8880` | `agx-orin` |
| TTS (training) | GPT-SoVITS | — | `orin-nano` (`192.168.1.116`) |

The **Kokoro-82M** sidecar is the current production TTS engine. It's a FastAPI app that loads a quantized ONNX model (`kokoro-v1.0.onnx`) with a voices binary (`voices-v1.0.bin`) and applies custom DSP post-processing via `raphael_dsp.json` before returning audio bytes. The engine and DSP config are lazily loaded on first request to minimize startup time.

**Faster-Whisper** handles STT at `STT_URL` (`http://orin-nano:8001/v1/audio/transcriptions`), exposing an OpenAI-compatible transcription endpoint.

The **voice evolution** tells the story: the lab started with **Piper** (a lightweight ONNX TTS using `en_US-amy-medium`), fine-tuned a custom "Raphael" voice via PyTorch Lightning on the ThinkPad P53, exported it to ONNX, and deployed it to the AGX Orin. That legacy service has since been superseded by Kokoro-82M on the Orin Nano, with **GPT-SoVITS** running nightly autonomous training to further refine voice quality.

## Configuration & Components

### Kokoro TTS Sidecar (Primary)

The Kokoro server lives at `/opt/raphael-multimodal/tts`.

### Configuration Files

- **config.py**: Contains configuration settings for the TTS and STT services, including model paths, URLs, and environment variables.

### Deployment & Wiring

#### Ports

- **STT**: `8001` (Faster-Whisper)
- **TTS (primary)**: `8880` (Kokoro-82M ONNX)
- **TTS (legacy)**: `8880` (Piper ONNX)

#### Systemd Services

- **Kokoro-82M TTS**: Managed by `raphael-tts.service`
- **Faster-Whisper STT**: Managed by `faster-whisper-stt.service`
- **GPT-SoVITS Training**: Managed by `gpt-sovits-backend.service`

#### Playbooks

- **Deploy TTS on Orin Nano**: `deploy_raphael_tts_alpine.yml`
- **Deploy TTS on Ubuntu Node**: `deploy_raphael_tts_ubuntu.yml`
- **Migrate Fine-Tuned Voice Model**: `migrate-raphael-voice.yml`
- **Nightly TTS Training**: `nightly-tts-train.yml`

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **STT**: Speech-to-Text
- **TTS**: Text-to-Speech
- **ONNX**: Open Neural Network Exchange
- **CUDA**: Compute Unified Device Architecture
- **FastAPI**: A modern, fast (high-performance) web framework for building APIs with Python 3.7+ based on standard Python type hints.
- **FastAPI App**: A web application built using the FastAPI framework.
- **Quantized Model**: A machine learning model that has been reduced in size by quantizing the weights and activations to lower precision, typically using integer arithmetic instead of floating-point arithmetic.
- **DSP**: Digital Signal Processing
- **FastAPI Endpoint**: A specific URL path that can be accessed to perform a specific action, such as transcribing audio or generating speech.
- **Systemd Service**: A unit file that defines a service to be managed by the systemd system and service manager.
- **Ansible Playbook**: A YAML file that defines a set of tasks to be executed on one or more hosts.
- **PyTorch Lightning**: A lightweight wrapper around PyTorch that simplifies the process of building and training neural networks.
- **Lightning Checkpoint**: A saved state of a PyTorch Lightning model, including the model's parameters, optimizer state, and training state.
- **GPT-SoVITS**: A neural network architecture for text-to-speech synthesis that uses a combination of GPT and SoVITS models.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:10 PM EST.*
