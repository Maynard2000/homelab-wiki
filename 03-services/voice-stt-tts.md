# Page: Speech-to-Text (STT) & Text-to-Speech (TTS)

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

- **config.py**: Contains configuration settings for the Kokoro TTS engine, including model paths, API URLs, and other parameters.

### Deployment

#### Deploying on Orin Nano

1. **Install Dependencies**: Ensure the necessary dependencies are installed on the Orin Nano.
   ```bash
   sudo apt update
   sudo apt install ffmpeg yt-dlp python3 python3-venv python3-pip espeak-ng curl bash
   ```

2. **Create Directory Structure**:
   ```bash
   mkdir -p /opt/raphael-tts/models /opt/raphael-tts/refs /opt/raphael-tts/output /opt/raphael-tts/scripts
   ```

3. **Install Python Dependencies**:
   ```bash
   python3 -m venv /opt/raphael-tts/venv
   source /opt/raphael-tts/venv/bin/activate
   pip install numpy onnxruntime-gpu
   ```

4. **Clone and Configure Kokoro Repository**:
   ```bash
   git clone https://github.com/raphael-multimodal/kokoro.git /opt/raphael-tts/kokoro
   cd /opt/raphael-tts/kokoro
   cp config.py.example config.py
   # Edit config.py to set the correct paths and parameters
   ```

5. **Start the Kokoro Service**:
   ```bash
   python3 kokoro.py
   ```

#### Deploying on AGX Orin

1. **Install Dependencies**: Ensure the necessary dependencies are installed on the AGX Orin.
   ```bash
   sudo apt update
   sudo apt install ffmpeg yt-dlp python3 python3-venv python3-pip espeak-ng curl bash
   ```

2. **Create Directory Structure**:
   ```bash
   mkdir -p /opt/piper/voices /opt/piper/models
   ```

3. **Install Python Dependencies**:
   ```bash
   python3 -m venv /opt/piper/venv
   source /opt/piper/venv/bin/activate
   pip install numpy onnxruntime-gpu
   ```

4. **Clone and Configure Piper Repository**:
   ```bash
   git clone https://github.com/raphael-multimodal/piper.git /opt/piper
   cd /opt/piper
   cp config.py.example config.py
   # Edit config.py to set the correct paths and parameters
   ```

5. **Start the Piper Service**:
   ```bash
   python3 piper.py
   ```

## Deployment/wiring (ports, systemd, playbooks)

### Ports

- **STT**: `8001` (Faster-Whisper)
- **TTS (primary)**: `8880` (Kokoro-82M ONNX)
- **TTS (legacy)**: `8880` (Piper ONNX)

### Systemd Services

#### Kokoro TTS Service

Create a systemd service file `/etc/systemd/system/raphael-tts.service`:
```ini
[Unit]
Description=Raphael TTS Service
After=network.target

[Service]
Type=simple
User=maynard
WorkingDirectory=/opt/raphael-tts/kokoro
ExecStart=/opt/raphael-tts/venv/bin/python3 kokoro.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Enable and start the service:
```bash
sudo systemctl daemon-reload
sudo systemctl enable raphael-tts
sudo systemctl start raphael-tts
```

#### GPT-SoVITS Training Service

Create a systemd service file `/etc/systemd/system/raphael-tts-nightly-train.service`:
```ini
[Unit]
Description=Autonomous Voice & Delivery Optimizer (Orin Nano)
After=network.target

[Service]
Type=oneshot
User=maynard
WorkingDirectory=/opt/raphael-tts-dataset/train_sage
ExecStart=/opt/gpt-sovits/venv/bin/python3 autonomous_voice_optimizer.py
Restart=no

[Install]
WantedBy=multi-user.target
```

Enable and start the service:
```bash
sudo systemctl daemon-reload
sudo systemctl enable raphael-tts-nightly-train
sudo systemctl start raphael-tts-nightly-train
```

### Playbooks

#### Deploying on Orin Nano

```yaml
---
- name: Deploy Native Alpine ONNX Raphael TTS & Audio Extractor on Worker Nodes
  hosts: "{{ target_worker | default('worker-01') }}"
  become: true
  vars:
    raphael_user: "{{ ansible_user | default('maynard') }}"
    raphael_dir: "/opt/raphael-tts"
    voice_model: "en_US-amy-medium"
    onnx_url_b64: "aHR0cHM6Ly9odWdnaW5nZmFjZS5jby9yaGFzc3B5L3BpcGVyLXZvaWNlcy9yZXNvbHZlL3YxLjAuMC9lbi9lbl9VUy9hbXkvbWVkaXVtL2VuX1VTLWFteS1tZWRpdW0ub25ueA=="
    json_url_b64: "aHR0cHM6Ly9odWdnaW5nZmFjZS5jby9yaGFzc3B5L3BpcGVyLXZvaWNlcy9yZXNvbHZlL3YxLjAuMC9lbi9lbl9VUy9hbXkvbWVkaXVtL2VuX1VTLWFteS1tZWRpdW0ub2

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:29 PM EST.*
