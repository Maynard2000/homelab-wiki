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
| Python | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.

### OpenRC Services

Unlike the `systemd`-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Sudoers drop-in** — deploys `/etc/sudoers.d/wheel` with passwordless sudo rules.
4. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via `ansible.builtin.service`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, since `appliance` uses OpenRC rather than `systemd`, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. The standard `deploy_mapper.yml` pattern—which writes to `/etc/systemd/system/` and uses `ansible.builtin.systemd`—does **not** apply to this node.

### Ports

No services are currently registered with defined ports in the node profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When `dnsmasq` is activated, it will bind to the standard DNS port (53/UDP+TCP) and DHCP port (67/UDP), but these are not yet declared in the profile.

### Drift Status

The node reports **no drift**: defined, detected, and future states all align at `active`. The detected role matches the defined role (`diskless-alpine-node`), confirming the node is operating as intended.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events (e.g., power button presses). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Known for its small footprint, making it ideal for resource-constrained or diskless setups. |
| **Ansible** | An automation tool that provisions and manages nodes via YAML playbooks executed over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **dnsmasq** | A lightweight, combined DNS forwarder and DHCP server commonly used on small networks. |
| **Drift** | A mismatch between the defined (intended) state and the detected (actual) state of a node. Zero drift means the node matches its configuration exactly. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. It manages services via scripts in `/etc/init.d/`, unlike `systemd` which uses unit files. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions. Uses unit files in `/etc/systemd/system/`. |
| **Syslog** | The system logging facility. On Alpine, the `syslog` service collects and stores log messages from the OS and applications. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:53 AM EST.*
