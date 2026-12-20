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
| Security | `openssl` |
| System utilities | `bash`, `curl`, `git`, `sudo` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory and deploys a drop-in file at `/etc/sudoers.d/wheel` granting:

- `maynard` full NOPASSWD sudo
- `wheel` group full NOPASSWD sudo
- `!requiretty` for `maynard` (allows non-interactive sudo)

All sudoers changes are validated with `visudo -cf` to prevent syntax errors.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module with OpenRC semantics. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, targeting `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—running it repeatedly will not duplicate packages or sudoers entries.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, port availability).
2. **Prepare directory** at `/opt/<service>` on the node.
3. **Deploy service files** and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).

### Key Considerations

- **No systemd units.** All service unit files must use OpenRC init script format (`/etc/init.d/<service>`), not `/etc/systemd/system/`.
- **No registered services yet.** The profile shows `services.defined: []`, meaning no ports or units are formally tracked. Any new service must be added to the profile YAML.
- **Future seaweedfs role.** When the `seaweedfs-volume` role is activated, expect additional packages, data directories, and an OpenRC service for the SeaweedFS volume server.
- **Diskless operation.** The node is designed to run without persistent local storage, so stateful services should write to remote mounts or tmpfs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard for power management and hardware event reporting (e.g., lid close, power button). |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. `none` means the node matches its profile exactly. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name of a host, including hostname and domain (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code. Managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The first process started at boot that manages all other processes. This cluster uses `systemd` on most nodes but `OpenRC` on `appliance`. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. Alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, often used for object storage in homelabs. |
| **SOP** | Standard Operating Procedure. A documented set of step-by-step instructions for routine operations. |
| **sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as superuser. |
| **tmpfs** | A temporary filesystem that resides in RAM. Data is lost on reboot, making it suitable for ephemeral workloads. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:29 AM EST.*
