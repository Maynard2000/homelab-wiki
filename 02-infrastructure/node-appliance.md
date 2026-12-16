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
| Networking & security | `dnsmasq`, `iptables`, `openssl`, `openssh`, `openssh-client` |
| Shell & tooling | `bash`, `curl`, `git`, `sudo` |
| Python runtime | `python3`, `py3-pip`, `py3-virtualenv` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |

### User & Privilege Configuration

The playbook configures the `maynard` user as the primary operator account. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated sudoers file granting passwordless sudo to both `maynard` and the `wheel` group. The `!requiretty` default is set so that Ansible and scripted tasks can execute sudo commands without a TTY.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—every task uses `state: present` or declarative content blocks, so re-runs produce no changes on an already-configured node.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, port availability).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure the init system.

Because `appliance` runs OpenRC, any new service must use an OpenRC init script (placed in `/etc/init.d/` and enabled via `rc-update add`) rather than a `systemd` unit file. This is a critical distinction—playbooks targeting other nodes that deploy `systemd` unit files to `/etc/systemd/system/` will not work on `appliance`.

### Ports & Network

No services are currently registered in the node profile with specific port bindings. The installed `dnsmasq` package, when activated, would typically bind to port **53** (DNS) and optionally **67/68** (DHCP). The `iptables` package provides packet filtering but does not bind ports itself. Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Drift Status

The node's status block confirms alignment between defined, detected, and future states—all three report `active` with `drift: none`. This means the node matches its intended configuration exactly, with no unplanned changes detected by discovery.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that lets the OS manage power events like sleep, shutdown, and thermal alerts. The `acpid` daemon listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on musl libc and BusyBox. Known for its small size and minimal attack surface—ideal for appliance-style roles. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `wiki.home`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its blueprint. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It replaces `systemd` and manages services via `rc-service` and `rc-update` commands. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process—in this case, the Service Bringup SOP for deploying new services across the cluster. |
| **sudoers** | The configuration file (and drop-in directory) that defines which users can run commands as root or other users, and under what conditions. |
| **TTY** | Teletypewriter—a terminal session. The `!requiretty` sudoers setting allows commands to run without an interactive terminal, which is necessary for automated tools like Ansible. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:54 AM EST.*
