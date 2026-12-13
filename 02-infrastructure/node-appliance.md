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

- **OpenRC**: Open-RC is a service management system for Unix-like operating systems, similar to systemd but with a different approach and configuration style.
- **dnsmasq**: dnsmasq is a lightweight, easy-to-configure DNS forwarder and DHCP server.
- **iptables**: iptables is a packet filtering system for the Linux kernel, used to configure network traffic rules.

## RAG Knowledge Hits

- **RAG**: RAG stands for Remote Agent Gateway, which is a component used for remote management and automation in the homelab.
- **Inventory**: Inventory refers to the list of all nodes and their properties in the homelab cluster.
- **Playbook**: A playbook is a script written in YAML that defines a series of tasks to be executed on one or more nodes.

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

This comprehensive guide provides a detailed overview of the `appliance` node, its architecture, configuration, and deployment process. By following these steps, homelab owners can effectively manage and utilize this lightweight, diskless node for essential services and future storage needs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:47 PM EST.*
