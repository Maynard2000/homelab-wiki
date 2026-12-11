# OtterWiki Home

Welcome to the OtterWiki home page. This page serves as an overview of the wiki's contents and provides a starting point for exploration.

## Table of Contents

- [Introduction](introduction.md)
- [Architecture](architecture/)
- [Nodes](nodes/)
- [Services](services/)
- [Networking](networking/)
- [Runbooks](runbooks/)

## Introduction

OtterWiki is a collaborative platform for documenting and managing the infrastructure and operations of the homelab AI Cluster. It includes detailed pages on architecture, node roles, services, networking, and runbooks.

## Architecture

The homelab AI Cluster is designed with a tiered architecture, consisting of:

- **Control Plane**: Manages the orchestration and automation of the cluster.
- **Fast-Tactician**: Handles real-time inference and processing.
- **Deep-Strategist**: Performs complex analysis and decision-making.

## Nodes

The cluster consists of the following nodes:

- **agx-orin**: A powerful edge AI worker.
- **maynard-Z170N-Gaming-5**: A fast-tactician node.
- **orin-nano**: A sensory hub and memory-RAG host.
- **ai-master**: The control plane and Ansible orchestrator.
- **pihole**: A DNS sinkhole, reverse proxy, and PXE boot server.
- **sandbox**: A staging worker and CI sandbox.
- **appliance**: A diskless Alpine node.
- **worker-01**: A diskless Alpine worker.

## Services

The cluster runs the following services:

- **DNS Sinkhole**: Provides DNS resolution for the homelab.
- **Reverse Proxy**: Balances traffic and forwards requests to the appropriate services.
- **PXE Boot Server**: Enables network booting of devices.

## Networking

The cluster is connected via a Layer 2 network, with all nodes communicating freely.

## Runbooks

Runbooks provide detailed step-by-step procedures for various tasks, including:

- [Provisioning Raspberry Pi 4 or 5 via Diskless Alpine Netboot](runbooks/provision-rpi.md)
- [Scout & Surgeon AST Code Editing](runbooks/scout-and-surgery.md)

Feel free to explore the wiki and contribute to its growth!
