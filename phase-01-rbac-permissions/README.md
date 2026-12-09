# Phase 1: Identity, RBAC & Collaborative Storage Architecture

## Executive Summary
This phase establishes the foundational identity, Role-Based Access Control (RBAC), password lifecycle governance, and secure departmental workspace architecture on a **Red Hat Enterprise Linux 9 (RHEL 9)** server. Every configuration adheres strictly to the **Principle of Least Privilege** using native RH124 command-line administration tools.

---

## Architecture & Access Control Matrix

### 1. Departmental Users & Lifecycle Policies
Three primary departmental groups and corresponding user accounts were provisioned with explicit Group IDs (GIDs) and enforced password/account expiration rules via `chage`:

| User | Primary Group | GID | Minimum Password Age | Maximum Password Age | Expiration Warning | Inactivity Lock | Account Expiration | Next Login Action |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `alice` | `devops` | `2000` | `1 day` | `90 days` | `7 days` | `14 days` | Never | Normal login |
| `bob` | `developers` | `3000` | `1 day` | `90 days` | `7 days` | `14 days` | Never | Normal login |
| `charlie` | `auditors` | `4000` | `1 day` | `90 days` | `7 days` | `14 days` | `2026-12-31` | Mandatory password reset (`-d 0`) |

### 2. Shared Workspace Security Model (`/srv/projects`)
Each department operates inside a dedicated directory configured with octal permissions `3770` (`drwxrws--T`):

| Directory | Owner | Group | Octal Mode | Symbolic Mode | Security Enforcement |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/srv/projects/devops` | `root` | `devops` | `3770` | `drwxrws--T` | Group inheritance + owner-only deletion + non-member isolation |
| `/srv/projects/developers` | `root` | `developers` | `3770` | `drwxrws--T` | Group inheritance + owner-only deletion + non-member isolation |
| `/srv/projects/auditors` | `root` | `auditors` | `3770` | `drwxrws--T` | Group inheritance + owner-only deletion + non-member isolation |

* **SGID (`2000`):** Guarantees that all newly created files and subdirectories inherit the parent directory's departmental group ownership regardless of the creator's active group.
* **Sticky Bit (`1000`):** Prevents team members from deleting or renaming files owned by other users inside a shared writable directory.
* **Strict Isolation (`0770`):** Grants full read, write, and traverse (`rwx`) permissions to `root` and group members while completely denying access (`---`) to users outside the department.

---

## Implementation Steps & Commands

### Step 1: Group & User Provisioning
```bash
# Create departmental groups with standardized GIDs
groupadd -g 2000 devops
groupadd -g 3000 developers
groupadd -g 4000 auditors

# Provision user accounts with departmental primary groups
useradd -g devops alice
useradd -g developers bob
useradd -g auditors charlie

# Assign initial passwords
passwd alice
passwd bob
passwd charlie
```

### Step 2: Password Aging & Contractor Expiration Policies
```bash
# Enforce 90-day password rotation, 1-day minimum age, 7-day warning, and 14-day inactivity lock
chage -m 1 -M 90 -W 7 -I 14 alice
chage -m 1 -M 90 -W 7 -I 14 bob

# Apply identical password aging to external auditor plus account expiration and forced initial reset
chage -m 1 -M 90 -W 7 -I 14 -E 2026-12-31 -d 0 charlie
```

### Step 3: Collaborative Directory Configuration
```bash
# Create parent and departmental workspace directories
mkdir -p /srv/projects/{devops,developers,auditors}

# Assign root ownership and departmental group ownership
chown root:devops /srv/projects/devops
chown root:developers /srv/projects/developers
chown root:auditors /srv/projects/auditors

# Apply SGID (2) + Sticky Bit (1) + rwxrwx--- (770)
chmod 3770 /srv/projects/{devops,developers,auditors}
```

### Step 4: Modular `sudo` Delegation (`/etc/sudoers.d/`)
Instead of modifying `/etc/sudoers` directly, modular drop-in files were created and syntax-validated using `visudo -f`:

#### `./configs/sudoers.d/devops`
```sudoers
%devops ALL=(ALL:ALL) ALL
```

#### `./configs/sudoers.d/developers`
```sudoers
%developers ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart httpd, /usr/bin/systemctl status httpd
```

#### `./configs/sudoers.d/auditors`
```sudoers
%auditors ALL=(ALL) /usr/bin/cat /var/log/secure, /usr/bin/less /var/log/secure
```

---

## Verification & Validation Outputs

### 1. User UID & Group Membership Verification (`id`)
```text
[root@rhel-server01 ~]# id alice bob charlie
uid=1001(alice) gid=2000(devops) groups=2000(devops)
uid=1002(bob) gid=3000(developers) groups=3000(developers)
uid=1003(charlie) gid=4000(auditors) groups=4000(auditors)
```

### 2. Password Aging & Expiration Verification (`chage -l`)
```text
[root@rhel-server01 ~]# chage -l charlie
Last password change					: password must be changed
Password expires					: password must be changed
Password inactive					: password must be changed
Account expires						: Dec 31, 2026
Minimum number of days between password change		: 1
Maximum number of days between password change		: 90
Number of days of warning before password expires	: 7
```

### 3. Workspace Ownership & Special Permission Bits (`ls -ld`)
```text
[root@rhel-server01 ~]# ls -ld /srv/projects/*
drwxrws--T. 2 root auditors   6 Dec  9 16:29 /srv/projects/auditors
drwxrws--T. 2 root developers 6 Dec  7 07:37 /srv/projects/developers
drwxrws--T. 2 root devops     6 Dec  7 07:37 /srv/projects/devops
```

### 4. Effective `sudo` Privileges (`sudo -l -U`)
```text
[root@rhel-server01 ~]# sudo -l -U alice
User alice may run the following commands on localhost:
    (ALL : ALL) ALL

[root@rhel-server01 ~]# sudo -l -U bob
User bob may run the following commands on localhost:
    (ALL) NOPASSWD: /usr/bin/systemctl restart httpd, /usr/bin/systemctl status httpd

[root@rhel-server01 ~]# sudo -l -U charlie
User charlie may run the following commands on localhost:
    (ALL) /usr/bin/cat /var/log/secure, /usr/bin/less /var/log/secure
```

### 5. Positive & Negative Security Testing
| Test Case | User | Command / Action | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Mandatory Password Reset** | `charlie` | `su - charlie` | Prompted immediately to set a new password before shell access | Verified |
| **Passwordless Service Control** | `bob` | `sudo systemctl status httpd` | Executes without password prompt | Verified |
| **Privilege Boundary Enforcement** | `bob` | `sudo cat /var/log/secure` | Rejected (`Sorry, user bob is not allowed to execute...`) | Verified |
| **Audit Log Read Access** | `charlie` | `sudo cat /var/log/secure` | Prompts for password and displays authentication logs | Verified |
| **Cross-Department Isolation** | `bob` | `ls /srv/projects/devops` | Rejected (`Permission denied`) | Verified |
| **SGID Group Inheritance** | `bob` | `touch /srv/projects/developers/app.conf` | File created with group ownership automatically set to `developers` | Verified |

---

## Next Phase
Proceed to **[Phase 2: Network Configuration & Host Resolution](../phase-02-networking)** to configure persistent static IPv4 addressing via `nmcli`, system hostnames via `hostnamectl`, and local DNS mapping.