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
| Networking & Security | `dnsmasq`, `iptables`, `openssl` |
| Core Utilities | `bash`, `curl`, `git`, `openssh`, `openssh-client` |
| Disk & Filesystem | `dosfstools`, `e2fsprogs` |
| Python Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Privilege & Access | `sudo` |

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory. This enables seamless Ansible automation and interactive administration without repeated password prompts.

### OpenRC Services

Unlike the systemd-based nodes in the cluster, `appliance` manages services through **OpenRC**. The playbook enables and starts three essential services at provisioning time:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are managed via `ansible.builtin.service` with `enabled: true` and `state: started`, ensuring they persist across reboots.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs three core tasks:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers hardening** — writes the `/etc/sudoers.d/wheel` drop-in with `visudo` validation.
3. **Service enablement** — loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` as the target node.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, as used on other nodes).

### Port & Service Registration

Currently, no services are registered in the node's profile under `services.defined`. When new services are added, they should be registered in the node YAML with name, port, unit, and state fields to maintain drift detection parity with the rest of the cluster.

### Drift Status

The node reports `drift: none`—defined state matches detected state. Both `defined` and `detected` roles confirm `diskless-alpine-node`. The `future` role of `seaweedfs-volume` is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that handles these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and busybox. Common in containers and minimal deployments. |
| **Ansible** | An automation tool that provisions and manages nodes via YAML playbooks over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `homelab.local`) to IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks. |
| **Drift** | The difference between a node's defined (intended) state and its detected (actual) state. Zero drift means the node matches its configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **Iptables** | A user-space utility for configuring Linux kernel packet filtering, NAT, and port forwarding. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to systemd. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. Planned as a future role for this node. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **Sudoers** | The configuration file(s) that control which users can run commands as superuser (root). |
| **Systemd** | The init system and service manager used by most mainstream Linux distributions (Debian, Fedora, etc.). |
| **Visudo** | A tool for validating sudoers file syntax before applying changes. |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:32 PM EST.*
