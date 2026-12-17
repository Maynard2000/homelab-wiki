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
| Storage & FS | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### Sudo & Access

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` under the hood. The playbook enables and starts three core services:

- **`sshd`** — remote SSH access
- **`acpid`** — ACPI event daemon (power button, lid events)
- **`syslog`** — system logging

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook runs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures the `includedir` directive exists in `/etc/sudoers`.
3. **Sudoers drop-in** — writes `/etc/sudoers.d/wheel` with passwordless sudo rules.
4. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies: select the node, prepare a directory under `/opt/<service>`, deploy service files, and configure the appropriate init system. On this node, that means **OpenRC init scripts** rather than `systemd` unit files.

### Ports

No services are currently registered in the node profile with defined ports. The `dnsmasq` service, if activated, would typically bind to port **53** (DNS) and **67/68** (DHCP). The `iptables` rules operate at the kernel netfilter level and do not bind application ports.

### Drift Status

The node reports **no drift**—defined state matches detected state. Both `defined` and `detected` roles confirm `diskless-alpine-node`. The `seaweedfs-volume` role is classified as `future` and excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that lets the OS manage power events like sleep, shutdown, and lid close. `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `BusyBox`. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared profile. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init system** | The first process (PID 1) that starts on boot and manages other services. This cluster uses `systemd` on most nodes but **OpenRC** on `appliance`. |
| **Netfilter** | The Linux kernel framework for packet filtering, NAT, and other packet processing. `iptables` is the user-space tool that configures it. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. It manages services via `rc-service` and `rc-update` commands instead of `systemctl`. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. The `appliance` node has a planned future role as a SeaweedFS volume server. |
| **Sudoers** | The configuration file (or drop-in directory) that defines which users can run which commands as which other users. |
| **Syslog** | The system logging facility. On Alpine with OpenRC, the `syslog` service runs a system logger (typically `busybox syslogd` or `syslog-ng`). |
| **SSH / SSHD** | Secure Shell — the protocol for encrypted remote terminal access. `sshd` is the server daemon that accepts incoming SSH connections. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:38 AM EST.*
