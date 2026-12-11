# Node Deep-Dive: maynard-Z170N-Gaming-5

## Overview

**maynard-Z170N-Gaming-5** is a bare-metal x86_64 inference node in the homelab. It serves as a **tier-1-fast-tactician** and **bare-metal-inference** worker, running a single primary service — `llama-server` — hosting the **qwen2.5-coder-7b** model on port **8080**. The node is registered, active, and shows **no drift** between defined intent and detected reality.

---

## Hardware Specifications

| Component | Detail |
|---|---|
| **Board** | Gigabyte Z170N-Gaming 5 (mini-ITX) |
| **BIOS** | F5 (2016-04-25) |
| **CPU** | Intel Core i7-6700K @ 4.00 GHz (4C/8T, max 4.2 GHz) |
| **RAM** | 16 GB DDR4-2133 (2× 8 GB G.Skill F4-3200C16-8GTZ) |
| **GPU** | NVIDIA GeForce GTX 1080 Ti — 11,264 MiB VRAM |
| **NVMe** | Samsung 970 EVO Plus 2 TB |
| **HDDs** | 3× Hitachi HUA723020ALA641 1.8 TB |
| **SSD** | OCZ-Vector 180 112 GB |
| **NIC (wired)** | Qualcomm Atheros Killer E2400 GbE (`enp9s0`, 1000 Mb/s) |
| **NIC (wifi)** | Intel Wireless 8260 (`wlp10s0`, up) |

The GTX 1080 Ti's 11 GB of VRAM is the key constraint and enabler — it's what makes this node a viable inference target for a 7B-parameter model. The i7-6700K provides 4 physical cores with hyperthreading (8 logical CPUs), and the Samsung NVMe drive ensures fast model loading. Two DIMM slots remain free (max 64 GB), offering a straightforward RAM upgrade path.

---

## Roles

| Role | Status | Meaning |
|---|---|---|
| `tier-1-fast-tactician` | Defined & Detected | Fast-response inference for latency-sensitive tasks |
| `bare-metal-inference` | Defined & Detected | Runs inference directly on hardware (no containerization) |
| `code-scout` | Future (planned) | Planned role for code-focused scouting/analysis |

Both defined and detected roles match 

## RAG Knowledge Hits

## Canonical Git Files

### profile_infra.yaml
schema_version: '1.0'
inventory_source: ~/homelab-iac/inventory.json
iac_repo: ~/homelab-iac
inventory_snapshot: '2026-12-03T13:50:21Z'
state_semantics:
  defined: Operator-authored intent; authoritative.
  detected: Machine-observed reality; read-only, refreshed by discovery.
  future: Planned work; excluded from drift calculations.
nodes:
  maynard-Z170N-Gaming-5:
    registered: true
    endpoint:
      address: ${INVENTORY.maynard-Z170N-Gaming-5.ip}
      ssh_port: ${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}
      fqdn: ${INVENTORY.maynard-Z170N-Gaming-5.fqdn}
    hardware_specs:
      model: maynard-Z170N-Gaming-5
      arch: x86_64
      cpu: Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz
      memory_gb: ${INVENTORY.maynard-Z170N-Gaming-5.ram_gb}
      accelerator: NVIDIA GeForce GTX 1080 Ti
      os: ${INVENTORY.maynard-Z170N-Gaming-5.os}
      init: ${INVENTORY.maynard-Z170N-Gaming-5.init}
      docker: ${INVENTORY.maynard-Z170N-Gaming-5.docker}
    roles:
      defined:
      - tier-1-fast-tactician
      - bare-metal-inference
      detected:
      - tier-1-fast-tactician
      - bare-metal-inference
      future:
      - code-scout
    services:
      defined:
      - name: llama-server
        port: ${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}
        unit: ${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}
        state: enabled
      detected:
      - name: llama-server
        port: '8080'
        state: running
        model: qwen2.5-coder-7b
      future: []

### maynard-z170n-gaming-5.yaml
hostname: maynard-Z170N-Gaming-5
ip: 192.168.1.103
system:
  sys_vendor: Gigabyte Technology Co., Ltd.
  product_name: Z170N-Gaming 5
  board_vendor: Gigabyte Technology Co., Ltd.
  board_name: Z170N-Gaming 5
  bios_version: F5
  bios_date: 04/25/2016
memory:
  max_capacity: 64 GB
  total_slots: 4
  slots:
  - locator: ChannelA-DIMM0
    size: 8 GB
    type: DDR4
    speed: 2133 MT/s
    configured_speed: 2133 MT/s
    manufacturer: '0420'
    part_number: F4-3200C16-8GTZ
  - locator: ChannelA-DIMM1
    size: No Module Installed
    type: Unknown
    speed: Unknown
    configured_speed: ''
    manufacturer: Unknown
    part_number: Unknown
  - locator: ChannelB-DIMM0
    size: 8 GB
    type: DDR4
    speed: 2133 MT/s
    configured_speed: 2133 MT/s
    manufacturer: '0420'
    part_number: F4-3200C16-8GTZ
  - locator: ChannelB-DIMM1
    size: No Module Installed
    type: Unknown
    speed: Unknown
    configured_speed: ''
    manufacturer: Unknown
    part_number: Unknown
cpu_lines:
- 'Architecture:                            x86_64'
- 'CPU(s):                                  8'
- 'On-line CPU(s) list:                     0-7'
- 'Model name:                              Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz'
- 'Thread(s) per core:                      2'
- 'Core(s) per socket:                      4'
- 'Socket(s):                               1'
- 'CPU(s) scaling MHz:                      37%'
- 'CPU max MHz:                             4200.0000'
- 'NUMA node0 CPU(s):                       0-7'
- detected_cores=8
- max_khz=4200000
- cur_khz=1999846
gpu_lines:
- NVIDI
... [truncated]

## Node YAML (maynard-Z170N-Gaming-5)
```yaml
maynard-Z170N-Gaming-5:
  registered: true
  endpoint:
    address: ${INVENTORY.maynard-Z170N-Gaming-5.ip}
    ssh_port: ${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}
    fqdn: ${INVENTORY.maynard-Z170N-Gaming-5.fqdn}

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:35 AM EST.*
