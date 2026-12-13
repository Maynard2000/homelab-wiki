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

- `sshd`: Secure Shell daemon for remote access.
- `acpid`: ACPI daemon for handling power management events.
- `syslog`: System logging service.

### Playbooks

The `appliance.yml` Ansible playbook is responsible for configuring the `appliance` node. It ensures that the necessary packages are installed and that essential OpenRC services are enabled and started.

```yaml
---
- name: Configure lightweight Alpine appliance node
  hosts: appliance
  become: true

  vars:
    appliance_user: "maynard"
    appliance_packages:
      - bash
      - curl
      - dnsmasq
      - dosfstools
      - e2fsprogs
      - git
      - iptables
      - openssh
      - openssh-client
      - openssl
      - py3-pip
      - py3-virtualenv
      - python3
      - sudo

  tasks:
    - name: Ensure baseline Alpine packages are installed
      community.general.apk:
        name: "{{ appliance_packages }}"
        state: present
        update_cache: true

    - name: Ensure /etc/sudoers includes /etc/sudoers.d
      ansible.builtin.lineinfile:
        path: /etc/sudoers
        line: "#includedir /etc/sudoers.d"
        state: present
        validate: "visudo -cf %s"

    - name: Ensure maynard and wheel group have passwordless sudo
      ansible.builtin.copy:
        dest: /etc/sudoers.d/wheel
        owner: root
        group: root
        mode: "0440"
        content: |
          Defaults:maynard !requiretty
          maynard ALL=(ALL:ALL) NOPASSWD: ALL
          %wheel ALL=(ALL:ALL) NOPASSWD: ALL
        validate: "visudo -cf %s"

    - name: Ensure essential OpenRC services are enabled and started
      ansible.builtin.service:
        name: "{{ item }}"
        enabled: true
        state: started
      loop:
        - sshd
        - acpid
        - syslog
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Alpine Linux**: A lightweight Linux distribution designed for resource-constrained environments.
- **OpenRC**: An init system for Unix-like operating systems, similar to systemd but with a simpler design.
- **SSH**: Secure Shell, a network protocol providing secure encrypted communication between two networked computers.
- **dnsmasq**: A lightweight, easy-to-configure DNS forwarder and DHCP server.
- **iptables**: A user-space utility program that allows for configuration of IPv4 packet filter rules and NAT rules.
- **Ansible**: An automation tool that automates application deployment, configuration management, and application orchestration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:07 AM EST.*
