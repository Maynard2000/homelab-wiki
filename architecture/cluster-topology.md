# Homelab Architecture

## Control Plane UI
- **Raphael Great Sage HUD** on ai-master (127.0.0.1:8090 / http://raphael.home, repo Maynard2000/lab-runner) split into web.py, topology.py, and static/ (3-state animated core, Web Audio chimes, and Power/Toughness t/s + 24.6k context HUD).

## Voice Synthesis Worker
- **Voice Synthesis Worker** on pi4-worker-01 (192.168.1.196, Raspberry Pi 4B, Alpine Linux v3.24, OpenRC service raphael-tts on port 8880) deployed via Maynard2000/homelab-iac/deploy_tts.yml using native py3-onnxruntime + espeak-ng with en_US-amy-medium.onnx.

## Cluster Inventory (Updated 2026-12-03T13:50:21Z)

| Hostname | IP | OS | Init | Hardware | RAM (GB) | GPU | Docker |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| pihole | 192.168.1.2 | Debian GNU/Linux 13 (trixie) | systemd | Raspberry Pi 4 Model B Rev 1.1 (aarch64) | 3.7 | none | yes |
| maynard-ThinkPad-P53 | 192.168.1.98 | Ubuntu 26.04.1 LTS | systemd | Intel(R) Core(TM) i7-9750H CPU @ 2.60GHz (x86_64) | 30.5 | Quadro T1000 | no |
| sandbox | 192.168.1.99 | Debian GNU/Linux 13 (trixie) | systemd | Raspberry Pi 4 Model B Rev 1.5 (aarch64) | 3.7 | none | yes |
| ai-master | 192.168.1.102 | Ubuntu 26.04.1 LTS | systemd | Intel(R) Core(TM) i5-8500T CPU @ 2.10GHz (x86_64) | 15.0 | none | yes |
| maynard-Z170N-Gaming-5 | 192.168.1.103 | Ubuntu 26.04.1 LTS | systemd | Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz (x86_64) | 15.1 | NVIDIA GeForce GTX 1080 Ti | no |
| agx-orin | 192.168.1.128 | Ubuntu 22.04.5 LTS | systemd | NVIDIA Jetson AGX Orin Developer Kit (aarch64) | 30.0 | Orin (nvgpu) | yes |
| appliance | 192.168.1.167 | Alpine Linux v3.24 | openrc | Raspberry Pi 4 Model B Rev 1.5 (aarch64) | 7.6 | none | no |
| pi4-worker-01 | 192.168.1.196 | Alpine Linux v3.24 | openrc | Raspberry Pi 4 Model B Rev 1.1 (aarch64) | 3.7 | none | no |
