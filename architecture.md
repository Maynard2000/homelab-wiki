# Homelab Architecture

## Control Plane UI
- **Raphael Great Sage HUD** on ai-master (127.0.0.1:8090 / http://raphael.home, repo Maynard2000/lab-runner) split into web.py, topology.py, and static/ (3-state animated core, Web Audio chimes, and Power/Toughness t/s + 24.6k context HUD).

## Voice Synthesis Worker
- **Voice Synthesis Worker** on pi4-worker-01 (192.168.1.196, Raspberry Pi 4B, Alpine Linux v3.24, OpenRC service raphael-tts on port 8880) deployed via Maynard2000/homelab-iac/deploy_tts.yml using native py3-onnxruntime + espeak-ng with en_US-amy-medium.onnx.
