# Compute Node: appliance

## Purpose & Architecture

The `appliance` node is a lightweight, diskless Alpine Linux machine within the homelab cluster. It fulfills a focused operational niche: providing essential infrastructure services—specifically DNS/DHCP resolution via `dnsmasq` and packet filtering via `iptables`—while maintaining a minimal footprint. The node is intentionally designed to be always-on and resource-efficient, making it ideal for foundational network tasks that demand high availability without heavy compute overhead.

Architecturally, the node diverges from the rest of the cluster in two key ways. First, it runs **Alpine Linux**, a security-oriented, minimal distribution that reduces attack surface and resource consumption. Second, it uses **OpenRC** as its init system rather than `systemd`, which is standard on the other nodes. This distinction requires separate service management workflows and is reflected in the Ansible automation.

The node is currently registered and active with no configuration drift. Its defined role is `diskless-alpine-node`, and it has a planned future role as a `seaweedfs-volume` node for distributed storage. No services are currently registered in the profile, though `dnsmasq` and `iptables` are installed and available for use.

---

## Configuration & Components

### Node Profile

| Property | Value |
|---|---|
| Hostname | `appliance` |
| Defined role | `diskless-alpine-node` |
| Future role | `seaweedfs-volume` |
| OS | Alpine Linux |
| Init system | OpenRC |
| Status | active, no drift |
| Registered services | none |

### Installed Packages

The `appliance.yml` Ansible playbook provisions the node using `community.general.apk` to install a curated set of baseline packages. These packages are grouped by function below:

| Category | Packages |
|---|---|
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### Sudoers Configuration

The playbook enforces two sudoers rules to ensure remote automation can execute privileged tasks:

1. **`/etc/sudoers`** is patched to include the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** is deployed (mode `0440`) granting passwordless sudo to both the `maynard` user and the `wheel` group. The `!requiretty` default is set so Ansible can run commands over non-interactive SSH sessions.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` under the hood. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event daemon |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for root escalation. The playbook is idempotent—every task uses `state: present` or declarative file content, making repeated runs safe.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, the standard procedure applies:

1. **Select node** — confirm `appliance` meets resource requirements.
2. **Prepare directory** — create `/opt/<service>` on the node.
3. **Deploy service files** — place binaries, configs, and OpenRC init scripts.
4. **Enable and start** — use `ansible.builtin.service` with `enabled: true` and `state: started`.

Note: because this node runs OpenRC, service unit files follow the OpenRC script format (`#!/sbin/openrc-run`) rather than `systemd` unit syntax. The `deploy_mapper.yml` playbook's `systemd`-based service installation pattern does **not** apply here.

### Ports

No service ports are currently registered in the node's profile (`services.defined: []`). When `dnsmasq` is activated, it will bind to standard ports:

| Service | Port | Protocol |
|---|---|---|
| `dnsmasq` (DNS) | 53 | UDP/TCP |
| `dnsmasq` (DHCP) | 67 | UDP |
| `sshd` | 22 | TCP |

### Drift Status

The node's status block confirms zero drift: `defined: active`, `detected: active`, `future: active`, `drift: none`. The `loaded_models` list is empty, consistent with its role as a non-compute infrastructure node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power states and hardware events. `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `BusyBox`. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelabs. |
| **Drift** | In this homelab's state model, drift means the machine's detected (observed) state differs from its defined (intended) state. Zero drift = perfect alignment. |
| **Iptables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, managed via `rc-service` and `rc-update`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **Sudoers** | The configuration file(s) that define which users can run which commands as which other users, typically via `sudo`. |
| **Systemd** | The dominant init system and service manager on most modern Linux distributions. Uses unit files (`.service`, `.timer`, etc.). Not used on this node. |
| **Wheel group** | A traditional Unix group whose members are permitted to use `sudo`. On Alpine, membership grants administrative access. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:32 PM EST.*
