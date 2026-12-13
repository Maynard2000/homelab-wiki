# Compute Node: appliance

## Purpose & Architecture

The `appliance` node is a lightweight, diskless Alpine Linux machine designed for minimal utility tasks in the homelab cluster. Its primary role is to serve as a utility box, capable of running essential services such as DNS/DHCP (via `dnsmasq`) and firewall rules (via `iptables`). The node is configured to be always available and ready for future roles, such as distributed storage using SeaweedFS.

### Architecture Highlights

- **Diskless**: The node runs a minimal operating system, relying on network access and remote management.
- **Alpine Linux**: Utilizes the lightweight Alpine Linux distribution.
- **OpenRC**: Uses OpenRC as its init system, differentiating it from other nodes that use systemd.
- **Future Role**: Planned to host SeaweedFS for distributed storage.

## Configuration & Components

### Node Profile

| Property | Value |
|---|---|
| Hostname | `appliance` |
| Role (defined) | diskless-alpine-node |
| Role (future) | seaweedfs-volume |
| OS | Alpine Linux |
| Init system | OpenRC |
| Status | active, no drift |
| Registered services | none |

### Installed Packages

The `appliance.yml` Ansible playbook installs the following baseline packages via `apk`:

| Category | Packages |
|---|---|
| Shell & tools | `bash`, `curl`, `git`, `sudo` |
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Disk & FS | `dosfstools`, `e2fsprogs` |

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **SSH**: 22 (for remote management)
- **dnsmasq**: 53 (for DNS services)
- **iptables**: 22 (for firewall rules)

### systemd

The `appliance` node does not use systemd. Instead, it uses OpenRC for service management. The essential services are managed using the following OpenRC services:

- `sshd`
- `acpid`
- `syslog`

### Playbooks

The `appliance.yml` playbook is responsible for configuring the `appliance` node. It ensures that the necessary packages are installed and that essential services are enabled and started.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Alpine Linux**: A lightweight Linux distribution designed for embedded systems and containers.
- **OpenRC**: An init system for Unix-like operating systems, similar to systemd but with a simpler configuration.
- **SSH**: A network protocol for secure remote login and command-line access to computer systems.
- **dnsmasq**: A lightweight, easy-to-configure DNS forwarder and DHCP server.
- **iptables**: A packet filtering system for Linux, used to configure network traffic rules.
- **Ansible**: An automation tool for configuration management, application deployment, and task automation.

This setup ensures that the `appliance` node is ready for various utility roles and can be easily adapted for future needs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:02 PM EST.*
