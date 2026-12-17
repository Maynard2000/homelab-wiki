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

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory. The `maynard` user is set as the primary operational account (`appliance_user: "maynard"`).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module with OpenRC semantics. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for root-level operations. The playbook executes three core tasks:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers configuration** — ensures the drop-in directory is included and writes the passwordless sudo rules.
3. **Service enablement** — loops over `sshd`, `acpid`, and `syslog` to enable and start each via OpenRC.

### Service Bringup

Per the cluster's Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, since the node uses OpenRC rather than `systemd`, any new service unit files must be written as OpenRC init scripts rather than `systemd` unit files. The standard `deploy_mapper.yml` pattern (which writes `.service` units to `/etc/systemd/system/`) does **not** apply to this node.

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` service, once activated, will bind to standard DNS ports (53/UDP, 53/TCP). The `iptables` rules operate at the kernel netfilter level and do not require a dedicated port.

### Drift Status

The node reports zero drift: defined, detected, and future states are all consistent. The defined role `diskless-alpine-node` matches the detected state, confirming the node is operating as intended.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events like power button presses. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. Zero drift means the node matches its declared profile. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init system** | The first process (PID 1) that starts on boot and manages other services. This cluster uses `systemd` on most nodes but OpenRC on `appliance`. |
| **Netfilter** | The kernel-level packet filtering framework in Linux that `iptables` provides a user-space interface for. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It manages services differently from `systemd`. |
| **PID 1** | The first process started by the kernel at boot. It is the ancestor of all other processes and is responsible for system initialization. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future planned role as a `seaweedfs-volume` node. |
| **Sudoers** | The configuration file (or drop-in directory) that defines which users can run commands as root and under what conditions. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The cluster maintains a Service Bringup SOP for deploying new services. |
| **Syslog** | The system logging facility. The `syslog` daemon collects and stores log messages from the OS and applications. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:38 AM EST.*
