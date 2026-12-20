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
| Shell & scripting | `bash`, `python3`, `py3-pip`, `py3-virtualenv` |
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |
| Security & crypto | `openssl`, `sudo` |
| Tooling | `curl`, `git` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo rights. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible tasks over SSH without a TTY).

### OpenRC Services

Because the node runs OpenRC instead of `systemd`, service management uses the `ansible.builtin.service` module with OpenRC semantics. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the foundational services required for remote operability and basic system health monitoring.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without side effects.

### Service Bringup Procedure

Per the homelab Service Bringup SOP, deploying a new service on `appliance` follows these steps:

1. **Select node** — `appliance` is listed as a valid target in the inventory.
2. **Prepare directory** — Create the service directory (e.g., `/opt/<service>`).
3. **Deploy service files** — Place binaries, configs, and OpenRC init scripts.
4. **Enable and start** — Use `ansible.builtin.service` with OpenRC (not `systemd`).

> **Important:** Unlike other cluster nodes, do **not** use `ansible.builtin.systemd` or write `.service` unit files. The `appliance` node requires OpenRC `.conf` init scripts placed in `/etc/init.d/`.

### Drift Monitoring

The node's status in `profile_infra.yaml` tracks three states: `defined` (operator intent), `detected` (machine-observed reality), and `future` (planned work). Currently all three report `active` with `drift: none`, meaning the node matches its declared configuration exactly.

### Future Plans

The node has a `future` role designation as `seaweedfs-volume`, indicating a planned expansion into distributed object storage. No services are currently defined for this future role, so the specific port, unit name, and configuration remain TBD.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power events (sleep, shutdown on button press, thermal events). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` on Debian or `dnf` on Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the operator's declared configuration (`defined`) and what is actually running on the machine (`detected`). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The first process started at boot that manages all other processes. This cluster uses `systemd` on most nodes but `OpenRC` on `appliance`. |
| **iptables** | A user-space program to configure the Linux kernel packet filtering ruleset (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files with high throughput. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **TTY** | Teletypewriter — in modern Linux, refers to a text-based terminal session. `!requiretty` allows sudo without an interactive terminal. |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:31 PM EST.*
