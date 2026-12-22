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
| System / Shell | `bash`, `sudo`, `acpid`, `syslog` |
| Disk & FS tools | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security & VCS | `openssl`, `git`, `curl` |

### Sudoers Configuration

The playbook enforces two sudoers rules to ensure remote automation and interactive management can proceed without password prompts:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` set so Ansible and SSH sessions work without a TTY.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` under the hood. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—every task uses `state: present` or `state: started`, making it safe to re-run at any time.

### Service Bring-Up

Per the homelab's **Service Bring-Up SOP**, `appliance` is listed as a valid node selection when deploying new services. The standard procedure applies:

1. **Select node** — confirm `appliance` meets resource requirements.
2. **Prepare directory** — create `/opt/<service>` on the node.
3. **Deploy service files** — place binaries, configs, and unit files.
4. **Register in profile** — update `profile_infra.yaml` with the new service entry (name, port, unit, state).

Because `appliance` runs OpenRC, any new service must use an OpenRC init script (placed in `/etc/init.d/`) rather than a `systemd` unit file. This is a critical difference from nodes like `agx-orin` or `maynard-Z170N-Gaming-5`, where `systemd` units are deployed to `/etc/systemd/system/`.

### Port & Service Registry

Currently, no services are registered in the node's profile (`services.defined: []`). When `dnsmasq` or `iptables` are activated as persistent services, they should be registered in `profile_infra.yaml` with their port assignments and OpenRC unit names to maintain drift detection accuracy.

### Drift Monitoring

The node's status is tracked across three dimensions—`defined`, `detected`, and `future`—all currently showing `active` with `drift: none`. This means the live state matches the Ansible-defined intent exactly. Any manual changes to packages, services, or configuration will be flagged as drift on the next discovery cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power states, sleep, and hardware events. The `acpid` daemon listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `BusyBox`. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other Gentoo-derived distributions. An alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **Sudoers** | The configuration file(s) that control which users can run commands as root or other users via `sudo`. |
| **TTY** | Teletypewriter — in modern contexts, a terminal session. `!requiretty` allows `sudo` without an attached terminal. |
| **VCS** | Version Control System — software that tracks changes to files over time (e.g., `git`). |
| **VLAN** | Virtual Local Area Network — a logically segmented network within a larger physical network. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:14 AM EST.*
