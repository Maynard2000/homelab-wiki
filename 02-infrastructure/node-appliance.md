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
| System utilities | `bash`, `curl`, `git`, `sudo`, `openssl` |
| Disk/filesystem | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set so that automated Ansible tasks can execute sudo commands without a TTY.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module (which abstracts the init system). The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true`. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers configuration** — `lineinfile` ensures the include directive exists; `copy` writes the wheel drop-in file with `visudo` validation.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, as on other nodes).

### Port & Network Considerations

No services are currently registered in the node profile with defined ports. When `dnsmasq` is activated for DNS/DHCP, it will bind to the standard ports:

| Service | Port | Protocol |
|---|---|---|
| DNS | 53 | UDP/TCP |
| DHCP | 67 | UDP |

### Drift Status

The node reports zero drift: defined, detected, and future states are all consistent. The `loaded_models` list is empty, confirming no ML workloads are running on this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Known for its small footprint, making it ideal for containers and minimal appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. Idempotent by design. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. `dnsmasq` provides lightweight DNS forwarding and caching. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Designed for small networks; commonly used in homelabs and routers. |
| **Drift** | In this homelab's state model, drift is the difference between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). Zero drift means the node matches its declared configuration. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (here, YAML playbooks and profiles) rather than manual configuration. |
| **IPTables** | A user-space utility for configuring the Linux kernel packet filtering ruleset. Used for firewalling, NAT, and network address translation. |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password. Used here for automation convenience. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other Gentoo-derived distributions. An alternative to `systemd`, managed via the `rc-service` command. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future role as a `seaweedfs-volume` server. |
| **SSHD** | Secure Shell Daemon — the server component of the SSH protocol, enabling encrypted remote terminal access. |
| **Sudo** | "Superuser Do" — allows permitted users to execute commands as another user (typically root) with controlled privileges. |
| **TTY** | Teletypewriter — in modern Linux, refers to a text terminal session. `!requiretty` disables the requirement that sudo commands run from a real terminal. |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges. Membership in `wheel` here confers full root access without a password. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:56 PM EST.*
