# Enterprise RHEL 9 Server Provisioning, Hardening & Operations Lab

An end-to-end Red Hat Enterprise Linux (RHEL 9) systems administration lab built strictly using RH124 (RHCSA I) core competencies. This project simulates taking a bare RHEL server from initial identity and access control provisioning through networking, OpenSSH hardening, backup automation, and operational log auditing.

## Project Architecture & Phases

| Phase | Module | Core RHEL 9 Technologies | Status |
| :--- | :--- | :--- | :--- |
| **Phase 1** | [Identity, RBAC & Collaborative Storage](./phase-01-rbac-permissions) | `useradd`, `groupadd`, `chage`, `chmod`/`chown` (SGID + Sticky Bit), `visudo` (`/etc/sudoers.d/`) | Completed |
| **Phase 2** | [Network Configuration & Host Resolution](./phase-02-networking) | `nmcli`, `hostnamectl`, `/etc/hosts`, `ip`, `ss` | Completed |
| **Phase 3** | [OpenSSH Hardening & Backup Pipeline](./phase-03-ssh-hardening&backup) | `ssh-keygen`, `/etc/ssh/sshd_config`, `tar`, `rsync` | Completed |
| **Phase 4** | Service Management, Process Tuning & Log Auditing | `dnf`, `systemctl`, `nice`/`renice`, `journalctl`, `grep`/`awk` | Planned |

## Environment
* **OS:** Red Hat Enterprise Linux 9 (RHEL 9)
* **Administration Method:** 100% CLI (no GUI utilities)
