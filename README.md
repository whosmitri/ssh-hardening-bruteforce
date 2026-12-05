**English** | [Português](./README_pt-br.md)

# 🛡️ SSH Hardening & Brute Force Lab

> A hands-on Linux security lab focused on controlled SSH authentication attacks and the implementation of defensive measures to reduce the attack surface.

## 🗂️ Overview

This lab explores the security of an SSH service in an isolated Linux environment by simulating unauthorized access attempts through a brute-force attack.

Based on the findings, several hardening measures were implemented to strengthen SSH authentication, restrict network access, and reduce service exposure.

The project covers two complementary security perspectives:

* **Offensive Security:** reconnaissance, service enumeration, and controlled credential testing.
* **Defensive Security:** public key authentication, access restrictions, and firewall configuration.

## 🎯 Objectives

* Understand how the SSH service works and how its authentication mechanisms operate.
* Identify exposed services and open ports on a Linux machine.
* Perform controlled brute-force testing using wordlists.
* Identify weak credentials and insecure configurations.
* Implement SSH key-based authentication.
* Apply security hardening measures to the SSH server.
* Configure firewall rules using UFW.
* Compare the environment's behavior before and after implementing security controls.

## ⚙️ Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Network | Host-Only Adapter |
| Target Machine | Arch Linux |
| Attacker Machine | Kali Linux |
| SSH Service | OpenSSH |
| Network Scanning | Nmap |
| Brute-Force Testing | Medusa |
| Firewall | UFW |
| SSH Key Algorithm | Ed25519 |

### Network configuration:

* Initial target IP: 192.168.56.103
* Target IP after reboot: 192.168.56.104
* Host-Only Network: 192.168.56.0/24
* Default SSH port: 22
* Hardened SSH port: 24022

## 🪴 Environment Setup

The environment was prepared on the target machine (Arch Linux).

### 1. User Creation

A dedicated user account was created for authentication testing:

```bash
sudo useradd ssh_audit -c "SSH Audit Test" -s /bin/bash
sudo passwd ssh_audit
```

> Initial lab password: `qwerty`.

The account was checked in /etc/passwd and /etc/group, confirming that it was not a member of the wheel group.

### 2. Audit Directory

A dedicated directory was created to store audit-related data:

```bash
sudo mkdir -p /opt/audit_data
sudo chown -R ssh_audit:ssh_audit /opt/audit_data
sudo chmod 750 /opt/audit_data
```

Directory permissions were verified using:

```bash
ls -ld /opt/audit_data
```

### 3. SSH Service Verification

The SSH service was already installed on the system.

```bash
sudo systemctl status sshd
```

An initial connection test was performed from the attacker machine:

```bash
ssh ssh_audit@192.168.56.103
```

Authentication succeeded using the configured weak password.

![Creation of some garbage files, just for the lab](./images/ssh_audit-access-test.png)

## 🔍 Attack Methodology

All offensive activities were performed from the Kali Linux machine, exclusively against the virtual machine belonging to this lab.

### 1. Service Discovery

The SSH port and service version were identified using:

```bash
nmap -sV -p 22 192.168.56.103
```

The scan identified:
* Port: 22
* State: open
* Service: ssh
* And service version.

### 2. SSH Enumeration

The available authentication methods and the server's public host keys were investigated using:

```bash
nmap -p 22 --script ssh-auth-methods,ssh-hostkey 192.168.56.103 | tee ssh_info.txt
```

### 3. Wordlist Creation

A small username list was created:

```bash
echo -e "admin\nroot\nssh\nssh_audit\nsuport\nuser" > users.txt
```

A password list was also created for testing:

```bash
echo -e "admin\nqwerty\n123456\nWelcome123\npassword" > pass.txt
```

### 4. Brute-Force Simulation

Medusa was used to test combinations of usernames and passwords:

```bash
medusa -h 192.168.56.103 -U users.txt -P pass.txt -M ssh | tee ssh_attack.txt
```

Successful authentication attempts were identified using:

```bash
grep "SUCCESS" ssh_attack.txt
```

* Credentials successfully identified:
    * `root` / `admin`
    * `ssh_audit` / `qwerty`

```bash
2026-12-04 16:41:31 ACCOUNT FOUND: [ssh] Host: 192.168.56.103 User: root Password: admin [SUCCESS]

2026-12-04 16:41:48 ACCOUNT FOUND: [ssh] Host: 192.168.56.103 User: ssh_audit Password: qwerty [SUCCESS]
```

![](./images/ssh-attack-result.png)

The results demonstrated that predictable credentials allowed successful authentication to the SSH service, exposing an insecure configuration vulnerable to password-guessing attacks.

## 🛡️ SSH Hardening Configuration

After identifying the weak credentials, security controls were implemented on the target machine.

### 1. SSH Key Generation

An SSH key pair was generated using the Ed25519 algorithm:

```bash
ssh-keygen -t ed25519 -C "Hardening SSH"
```

The public key was transferred to the server using:

```bash
ssh-copy-id ssh_audit@192.168.56.103
```

An authentication test was then performed:

```bash
ssh ssh_audit@192.168.56.103
```

The connection was successfully established using SSH key authentication, without requiring the account password.

### 2. SSH Configuration

A dedicated configuration file was created for the hardening settings at: `/etc/ssh/sshd_config.d/01-hardening.conf`

The main configuration applied was:

```bash
Port 24022
PermitRootLogin no
MaxAuthTries 3
PasswordAuthentication no
PubkeyAuthentication yes
KbdInteractiveAuthentication no
```

The purpose of each directive is described below:

| Directive | Security Purpose |
| - | - |
| `Port 24022` | Changes the default SSH listening port |
| `PermitRootLogin no` | Prevents direct remote root login |
| `MaxAuthTries 3` | Limits authentication attempts per connection |
| `PasswordAuthentication no` | Disables password-based authentication |
| `PubkeyAuthentication yes` | Enables public key authentication |
| `KbdInteractiveAuthentication no` | Disables keyboard-interactive authentication |

Before applying the configuration, the main SSH configuration file was checked to ensure that the sshd_config.d directory was included.

The configuration syntax was validated before restarting the service:

```bash
sudo sshd -t && sudo systemctl restart sshd
```

## 🧱 Firewall Configuration

UFW (Uncomplicated Firewall) was used to control incoming and outgoing traffic on the target machine.

### 1. Installation

```bash
sudo pacman -S ufw
```

### 2. Default Policies

Deny incoming connections:

```bash
sudo ufw default deny incoming
```

Allow outgoing connections:

```bash
sudo ufw default allow outgoing
```

### 3. SSH Access Restriction

A firewall rule was created to allow TCP connections on port 24022 exclusively from the lab's internal subnet:

```bash
sudo ufw allow from 192.168.56.0/24 to any port 24022 proto tcp
```

This configuration restricts SSH access to devices within the network range designated for administrative access in the lab.

### 4. Firewall Activation

```bash
sudo systemctl enable --now ufw
sudo ufw enable
```

The applied rules were verified using:

```bash
sudo ufw status verbose
```

![](./images/firewall-status.png)

## 🔬 Validation and Results

After implementing the hardening measures, additional tests were performed to evaluate the environment's behavior.

### 1. Network Address Verification

After a reboot, the target machine received a new IP address through DHCP: `192.168.56.104`

Since the UFW rule applies to the entire 192.168.56.0/24 subnet, the IP address change did not require any firewall rule updates.

### 2. Brute-Force Test - Default SSH Port

The test was repeated against the default SSH port:

```bash
medusa -h 192.168.56.104 -U users.txt -P pass.txt -M ssh | tee ssh_attack_after_22.txt
```

![](./images/ssh-attack-result-after-22.png)

### 3. Brute-Force Test — Custom SSH Port

A second test was performed against the custom port configured during the hardening process:

```
medusa -h 192.168.56.104 -n 24022 -U users.txt -P pass.txt -M ssh | tee ssh_attack_after_24022.txt
```

![](./images/ssh-attack-result-after-24022.png)

These tests made it possible to examine the difference between the service's exposure on the default port and its behavior after the new security settings were implemented.

The absence of successful authentication attempts should be evaluated alongside the firewall and SSH configuration evidence. Changing the SSH port alone does not provide effective protection against brute-force attacks.

## 🍃 Before vs. After Hardening

The comparison below summarizes the security changes implemented throughout the lab.

| Security Aspect | Before | After |
| - | - | - |
| SSH Port | 22 | 24022 |
| Root Login | Permitted | Disabled |
| Password Authentication | Enabled | Disabled |
| Public Key Authentication | Not configured for the test account | Enabled |
| Authentication Attempts | Default configuration | Maximum of 3 per connection |
| Incoming Connections | Default firewall behavior | Denied by default |
| SSH Network Access | Available under the original configuration | Restricted to 192.168.56.0/24 |

## 📖 Lessons Learned

Throughout this lab, several important Linux administration and cybersecurity concepts were explored:

* **SSH Security:** authentication mechanisms, public keys, and remote access configuration.
* **Network Reconnaissance:** identifying ports, services, and authentication methods using Nmap.
* **Brute-Force Analysis:** identifying weak credentials through controlled testing with Medusa.
* **Linux Administration:** managing users, groups, permissions, and system services.
* **Security Hardening:** reducing the attack surface through more restrictive configurations.
* **Firewall Management:** applying traffic policies and subnet-based access restrictions.
* **Security Validation:** comparing system behavior before and after implementing defensive controls.

## ⚠️ Scope and Disclaimer

This lab was developed strictly for educational purposes in an isolated virtual environment under my control.

Reconnaissance and brute-force techniques were performed exclusively against virtual machines belonging to this lab.

All credentials and wordlists used are fictional and intended solely for testing purposes.
