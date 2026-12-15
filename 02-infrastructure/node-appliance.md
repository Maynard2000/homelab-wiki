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
| System / Shell | `bash`, `sudo`, `curl`, `git` |
| Disk & FS tools | `dosfstools`, `e2fsprogs` |
| Crypto | `openssl` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

The Python tooling stack (`python3`, `py3-pip`, `py3-virtualenv`) ensures the node can bootstrap Ansible itself and run Python-based utilities, which is critical for a diskless node that needs to be self-provisioning.

### Sudo & User Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It also ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` can run any command without a password or TTY requirement.
- All members of `wheel` inherit the same privilege.

This mirrors the access model used across the rest of the cluster, keeping automation and remote management consistent.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which abstracts the init system. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the minimum services required for a headless, remotely managed appliance node.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—running it repeatedly will converge the node to the defined state without side effects.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, network role).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service artifacts** and configure the init system.

Because this node runs OpenRC, any new service deployed here will require an OpenRC init script rather than a `systemd` unit file. This is a key operational difference from nodes like `maynard-Z170N-Gaming-5` or `agx-orin`, where services are managed via `systemd` unit files deployed to `/etc/systemd/system/`.

### Drift & State

The node's status profile shows:

- **Defined:** active
- **Detected:** active
- **Future:** active
- **Drift:** none

This clean state confirms the node matches its declared intent with no configuration divergence. The `loaded_models` list is empty, consistent with its role as an infrastructure node rather than an inference or compute node.

### Future Expansion

The `seaweedfs-volume` role is declared as a future assignment. When activated, this will require additional packages (SeaweedFS binaries), a new OpenRC service definition, and likely persistent storage mounts—representing a significant shift from the current diskless, ephemeral design.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that lets the OS manage power events like sleep, shutdown, and thermal alerts. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the declared (defined) configuration and the actual (detected) state of a node. Zero drift means the node matches its intent. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code. The practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | Initialization system. The first process started at boot that manages all other services. This node uses OpenRC; most others use systemd. |
| **IP** | Internet Protocol. The addressing system (e.g., `192.168.1.x`) that identifies devices on a network. |
| **iptables** | A user-space program to configure the Linux kernel's packet filtering rules (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to systemd. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for performing a task consistently. |
| **SSH** | Secure Shell. A protocol for encrypted remote terminal access to a machine. |
| **systemd** | The dominant init system and service manager on most modern Linux distributions. Manages unit files for services, mounts, timers, etc. |
| **TTY** | Teletypewriter. In Linux, refers to a terminal session. `!requiretty` allows sudo without an interactive terminal, enabling automation. |
| **Wheel** | A traditional Unix group name for administrative users. Membership typically grants sudo or root privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:16 PM EST.*
