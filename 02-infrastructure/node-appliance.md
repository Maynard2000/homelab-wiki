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

### Privilege & Access

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory. This enables streamlined remote administration without interactive password prompts.

### OpenRC Services

Unlike the systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers directory** — ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.
3. **Sudoers drop-in** — writes `/etc/sudoers.d/wheel` granting `NOPASSWD: ALL` to `maynard` and `%wheel`, with `!requiretty` for non-interactive sessions.
4. **Service enablement** — loops over `sshd`, `acpid`, and `syslog` to enable and start each via `ansible.builtin.service`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, the standard procedure applies: select the node, prepare a directory under `/opt/<service>`, and deploy. However, because `appliance` uses OpenRC rather than systemd, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than systemd `.service` units. The standard `ansible.builtin.systemd` module used on other nodes will not work here—use `ansible.builtin.service` or `community.general.openrc` instead.

### Ports & Network

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` package, when activated, would typically bind to port **53** (DNS) and optionally **67/68** (DHCP). The `iptables` package operates at the kernel netfilter level and does not bind a user-space port. Verify port availability before enabling these services per the SOP pre-flight checklist.

### Drift Status

The node reports **no drift**: defined, detected, and future states are all aligned. The defined role `diskless-alpine-node` matches the detected role, and the future role `seaweedfs-volume` is planned but not yet active. No loaded models are associated with this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. The `acpid` daemon listens for ACPI events (e.g., power button presses). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. Zero drift means the node matches its declared profile. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init system** | The first process started at boot that manages all other services. This cluster uses `systemd` on most nodes but `OpenRC` on `appliance`. |
| **Netfilter** | The Linux kernel framework for packet filtering, NAT, and other packet-processing functions. `iptables` is the user-space tool for configuring it. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. It manages services via scripts in `/etc/init.d/`, unlike systemd's unit files. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The Service Bringup SOP defines how to deploy new services across the cluster. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a planned future role as a SeaweedFS volume server. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. Drop-in files in `/etc/sudoers.d/` extend it modularly. |
| **Syslog** | The system logging facility. On Alpine, the `syslog` service collects and stores log messages from the OS and applications. |
| **SSH / SSHD** | Secure Shell — a protocol for encrypted remote terminal access. `sshd` is the server daemon that accepts incoming SSH connections. |
| **TLS** | Transport Layer Security — the cryptographic protocol behind HTTPS. The `openssl` package provides TLS tooling and certificate management. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:29 PM EST.*
