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
| Shell & Tools | `bash`, `curl`, `git`, `sudo` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via `ansible.builtin.service` with OpenRC semantics. The following core services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook executes three logical stages:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache refresh.
2. **Sudo configuration** — ensures sudoers includes the drop-in directory and writes the `wheel` privilege file with validation via `visudo -cf`.
3. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` through OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies: select the node, prepare a directory under `/opt/<service>`, deploy secrets, and configure the service. However, because `appliance` runs OpenRC, any new service unit must be written as an OpenRC init script (placed in `/etc/init.d/`) rather than a `systemd` unit file. The standard `deploy_mapper.yml` pattern—which writes a `.service` file to `/etc/systemd/system/` and uses `ansible.builtin.systemd`—does **not** apply to this node.

### Ports & Network

No service ports are currently registered in the node's profile. The installed `dnsmasq` package will bind to UDP/TCP port 53 (DNS) and UDP port 67 (DHCP) when activated. `iptables` operates at the kernel netfilter layer and does not bind a user-space port. Any future service deployment on this node should verify port availability per the SOP pre-flight checklist.

### Drift Monitoring

The node's status is tracked in `profile_infra.yaml` with defined, detected, and future states all set to `active` with `drift: none`. The `loaded_models` list is empty, consistent with its role as an infrastructure node rather than an inference or compute node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power, sleep states, and hardware events. The `acpid` daemon listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote systems over SSH. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses and network configuration to devices on a network. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **Drift** | A divergence between the defined (intended) configuration and the detected (actual) state of a node. Zero drift means the node matches its declared profile. |
| **Iptables** | A user-space program to configure the Linux kernel's packet filtering rules (netfilter). Used for firewalls, NAT, and port forwarding. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, managed via `/etc/init.d/` scripts and the `rc-service` command. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for completing a task—in this case, bringing up a new service. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future role as a `seaweedfs-volume` node. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as superuser. Drop-in files in `/etc/sudoers.d/` extend it modularly. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Manages services via unit files (`.service`). Not used on `appliance`. |
| **Visudo** | A tool to validate sudoers file syntax. Used in the playbook to prevent misconfigured sudo rules from locking out access. |
| **Wheel group** | A Unix group traditionally granted administrative privileges. On this node, all `wheel` members receive passwordless sudo. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:31 AM EST.*
