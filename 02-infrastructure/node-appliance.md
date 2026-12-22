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
| Shell & Tools | `bash`, `curl`, `git`, `sudo`, `openssl` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |
| Disk & FS | `dosfstools`, `e2fsprogs` |

### Sudoers Configuration

The playbook enforces two sudoers rules to ensure remote management is frictionless:

1. **`/etc/sudoers`** includes the line `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** grants passwordless sudo to both the `maynard` user and the `wheel` group, with `!requiretty` set so that non-interactive sessions (e.g., Ansible, SSH scripts) work without a TTY.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via `ansible.builtin.service` with OpenRC semantics. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes three task groups in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers hardening** — ensures the `sudoers.d` include directory exists and writes the `wheel` sudoers drop-in.
3. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for deploying new services. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Create the service directory on the node (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units, which are used on other nodes).

### Port Considerations

No ports are currently registered in the node's profile. When `dnsmasq` is activated, it will bind to standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before enabling any new service, per the SOP pre-flight checklist.

### Future Role: SeaweedFS Volume

The node's `future` role is `seaweedfs-volume`, indicating a planned expansion into distributed object storage. This role is not yet defined or detected and is excluded from drift calculations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events (e.g., power button presses). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **drift** | A state where the actual configuration of a node diverges from its defined intent. `none` means no divergence. |
| **dnsmasq** | A lightweight, combined DNS forwarder and DHCP server commonly used in small networks. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **init system** | The first process started at boot that manages all other processes. This node uses OpenRC; most others use `systemd`. |
| **iptables** | A user-space program to configure the Linux kernel packet filtering ruleset (firewall). |
| **musl libc** | A lightweight, standards-compliant C standard library used by Alpine Linux as an alternative to glibc. |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SeaweedFS** | A distributed file system optimized for storing large amounts of small files. Planned as a future role for this node. |
| **sudoers** | The configuration file(s) that control which users can run which commands as superuser. |
| **TTY** | Teletypewriter — a text-based terminal session. `!requiretty` allows sudo without an interactive terminal. |
| **visudo** | A safe editor for sudoers files that validates syntax before saving. |
| **wheel** | A traditional Unix group name for privileged/administrative users. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:59 PM EST.*
