# Compute Node: appliance

## Purpose & Architecture

The `appliance` node serves as a lightweight, diskless Alpine Linux machine in the homelab cluster. Its primary roles include providing essential services such as DNS/DHCP (via `dnsmasq`) and firewall rules (via `iptables`). The node is designed to be always available and ready for future roles, such as distributed storage using SeaweedFS.

### Architecture Highlights

- **Diskless**: The node runs a minimal operating system, relying on network access and remote management.
- **Alpine Linux**: Utilizes the lightweight Alpine Linux distribution.
- **OpenRC**: Uses OpenRC as its init system, distinguishing it from other nodes that use systemd.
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

## Learning Corner: Acronyms (TLAs)

- **OpenRC**: Open Run Control - A system and service manager for Unix-like operating systems, primarily used in Alpine Linux.
- **dnsmasq**: Domain Name System and Message Query protocol daemon - A lightweight, easy-to-configure DNS forwarder and DHCP server.
- **iptables**: IP Tables - A table-based firewall and network traffic control utility for Linux.
- **SSH**: Secure Shell - A network protocol for secure remote login and other secure network services.
- **APK**: Alpine Package Keeper - The package manager for Alpine Linux, similar to `apt` or `yum` in other distributions.
- **Ansible**: An automation tool for configuration management, application deployment, and task automation.
- **YAML**: YAML Ain't Markup Language - A human-readable data serialization standard for all programming languages.

## RAG Knowledge Hits

- **RAG**: Rapid Application Growth - A strategy for rapidly developing and deploying applications.
- **Inventory**: A list of all the resources in a system, including hardware, software, and network devices.
- **IAC**: Infrastructure as Code - The practice of managing infrastructure through code, allowing for automation and version control.

## Canonical Git Files

### profile_infra.yaml
```yaml
schema_version: '1.0'
inventory_source: ~/homelab-iac/inventory.json
iac_repo: ~/homelab-iac
inventory_snapshot: '2026-12-03T13:50:21Z'
state_semantics:
  defined: Operator-authored intent; authoritative.
  detected: Machine-observed reality; read-only, refreshed by discovery.
  future: Planned work; excluded from drift calculations.
nodes:
  appliance:
    registered: true
    endpoint:
      address: ${INVENTORY.appliance.ip}
      ssh_port: ${INVENTORY.appliance.ssh_port}
      fqdn: ${INVENTORY.appliance.fqdn}
    hardware_specs:
      model: ${INVENTORY.appliance.hardware}
      memory_gb: ${INVENTORY.appliance.ram_gb}
      os: ${INVENTORY.appliance.os}
      init: ${INVENTORY.appliance.init}
      docker: ${INVENTORY.appliance.docker}
    roles:
      defined:
      - diskless-alpine-node
      detected:
      - diskless-alpine-node
      future:
      - seaweedfs-volume
    services:
      defined: []
      detected: []
      future: []
    status:
      defined: active
      detected: active
      future: active
      drift: none
      loaded_models: []
```

### appliance.yml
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

### Node YAML (appliance)
```yaml
appliance:
  registered: true
  endpoint:
    address: ${INVENTORY.appliance.ip}
    ssh_port: ${INVENTORY.appliance.ssh_port}
    fqdn: ${INVENTORY.appliance.fqdn}
  hardware_specs:
    model: ${INVENTORY.appliance.hardware}
    memory_gb: ${INVENTORY.appliance.ram_gb}
    os: ${INVENTORY.appliance.os}
    init: ${INVENTORY.appliance.init}
    docker: ${INVENTORY.appliance.docker}
  roles:
    defined:
    - diskless-alpine-node
    detected:
    - diskless-alpine-node
    future:
    - seaweedfs-volume
  services:
    defined: []
    detected: []
    future: []
  status:
    defined: active
    detected: active
    future: active
    drift: none
    loaded_models: []
```

This document provides a comprehensive overview of the `appliance` node in the homelab cluster, detailing its purpose, architecture, configuration, and deployment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:50 PM EST.*
