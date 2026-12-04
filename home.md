# Homelab Overview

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

## Control Plane
- **ai-master**: Stateless control plane, runs Ubuntu 26.04.1 LTS with systemd, no Docker.

## Compute Node
- **maynard-Z170N-Gaming-5**: Dedicated compute node with NVIDIA GeForce GTX 1080 Ti for GPU inference.

## Infra Node
- **pihole**: Infra node running Pi-hole v6 DNS, Caddy reverse proxy, PXE TFTP/HTTP on :8081, and Tailscale.

## Infrastructure-as-Code
- **Repository**: ~/homelab-iac, Ansible playbooks verified with `--check --diff`.

## Wiki
- **Location**: http://wiki.home (OtterWiki on sandbox 192.168.1.99, Markdown Git repo at /opt/otterwiki/app-data/repository).

## Notes
- Ensure all nodes are regularly updated and monitored for security and performance.
- Use Infrastructure-as-Code for reproducible and idempotent configurations.
- Keep the control plane lightweight and stateless.
