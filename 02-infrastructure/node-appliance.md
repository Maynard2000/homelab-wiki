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

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

These are the foundational services required for remote management, power management, and log visibility on a headless appliance.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—running it repeatedly will converge the node to the defined state without side effects.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies:

1. **Select node** based on service requirements (low-resource, network-facing).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** appropriate for OpenRC (not `systemd` unit files).
4. **Enable and start** via `rc-service` or the Ansible `service` module.

> **Important:** Because this node uses OpenRC, do **not** deploy `systemd` unit files or use `ansible.builtin.systemd`. Use `ansible.builtin.service` with OpenRC-compatible init scripts placed in `/etc/init.d/`.

### Drift Monitoring

The node's status is tracked in the profile with three-state semantics:

- **Defined:** `active` — operator-authored intent.
- **Detected:** `active` — machine-observed reality.
- **Future:** `active` — planned state.
- **Drift:** `none` — no divergence between defined and detected.

The node is clean. Any future service additions should be registered in the node's `services.defined` list to maintain drift visibility.

### Future Plans

The `seaweedfs-volume` role is marked as a future assignment. When activated, this will require:

- Installing SeaweedFS binaries or packages compatible with Alpine/musl.
- Creating an OpenRC init script for the volume server.
- Registering the service in the node profile with appropriate port and unit metadata.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on musl libc and BusyBox. Commonly used in containers and minimal deployments. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **Drift** | A divergence between the operator-defined desired state and the machine-detected actual state. Zero drift means the system matches its intended configuration. |
| **Iptables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **Musl** | A lightweight C standard library, an alternative to glibc. Used by Alpine Linux for its small size and simplicity. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, managed via `rc-service` and `rc-update`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. Planned as a future role for this node. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **Systemd** | The dominant init system and service manager on most modern Linux distributions. Uses unit files (`.service`) for service definitions. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:50 AM EST.*
