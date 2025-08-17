# 🔐 Ubuntu Hardening Role

Ansible role to harden Ubuntu 24.04 systems based on security best practices. This includes GRUB protection, AppArmor enforcement, audit rules, GNOME lockdowns, and more.

---

## 🚀 Features

- System updates and package cleanup
- GRUB password protection
- AppArmor profile enforcement
- Auditd configuration for `/tmp` and `/home`
- GNOME screensaver and session lockdown
- Privacy settings and crash reporting disablement
- Firewall activation (UFW)
- Secure user creation and shell restrictions

---

## 📦 Requirements

- Ansible 2.10+
- Ubuntu 24.04 target system
- Root privileges (`become: yes`)
- SSH access to target host

---

## 🔧 Role Variables

| Variable           | Description                              | Default       |
|--------------------|------------------------------------------|---------------|
| `admin_user`       | Existing admin user                      | `""`          |
| `primary_user`     | New standard user to be created          | `""`          |
| `grub_superuser`   | GRUB superuser name                      | `"sysadmin"`  |
| `grub_passphrase`  | GRUB password (plaintext)                | `""`          |

---

## 📋 Example Playbook

```yaml
- name: Harden Ubuntu 24.04 system
  hosts: all
  become: yes
  vars:
    admin_user: "admin"
    primary_user: "standarduser"
    grub_passphrase: "securepassphrase"
  roles:
    - ubuntu_hardening