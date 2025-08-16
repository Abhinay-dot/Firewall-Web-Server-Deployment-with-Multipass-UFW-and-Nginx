# 🔹 Setting Up and Using Multipass with UFW & Nginx on macOS (M1/M2)

This guide documents the process of installing **Multipass** on macOS, launching an **Ubuntu VM**, configuring **UFW firewall rules**, and setting up **Nginx**.

---

## 1. Install Multipass via Homebrew

We begin by installing **Multipass** using `brew`.

```bash
brew install --cask multipass
multipass launch --name ubuntu --mem 4G --disk 20G 24.04
multipass shell ubuntu
```

### ✅ Output

```
==> Downloading ...
==> Installing Cask multipass
🍺  multipass was successfully installed!
Warning: the "--mem" long option is deprecated in favour of "--memory".
Launched: ubuntu
Welcome to Ubuntu 24.04.3 LTS (GNU/Linux 6.8.0-71-generic aarch64)

System load:             0.0
Usage of /:              9.2% of 18.33GB
Memory usage:            5%
IPv4 address for enp0s1: 192.168.64.2
```

---

## 2. Update & Upgrade Packages

Update repositories and upgrade packages.

```bash
sudo apt update
sudo apt upgrade -y
```

### ✅ Output

```
3 packages can be upgraded...
The following packages will be upgraded:
  python3-software-properties software-properties-common
Setting up python3-software-properties (0.99.49.3) ...
Setting up software-properties-common (0.99.49.3) ...
```

---

## 3. Install and Configure UFW

### Install UFW

```bash
sudo apt install ufw
```

Output:

```
ufw is already the newest version (0.36.2-6).
```

### Enable UFW

```bash
sudo ufw enable
```

Output:

```
Firewall is active and enabled on system startup
```

### Allow Common Services

```bash
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw allow 8080/tcp
```

Output confirms rules were added.

---

## 4. Working with Port Ranges

```bash
sudo ufw allow 1000:2000/tcp
```

Output:

```
Rule added
Rule added (v6)
```

---

## 5. Allow/Deny Specific IPs

```bash
sudo ufw allow from 192.168.1.100
sudo ufw allow from 192.168.1.0/24
```

---

## 6. Checking Firewall Rules

```bash
sudo ufw status verbose
```

Output:

```
Status: active
22/tcp     ALLOW IN    Anywhere
80/tcp     ALLOW IN    Anywhere
443        ALLOW IN    Anywhere
8080/tcp   ALLOW IN    Anywhere
1000:2000/tcp ALLOW IN Anywhere
192.168.1.100  ALLOW IN Anywhere
192.168.1.0/24 ALLOW IN Anywhere
```

---

## 7. Blocking Ports (Example: Telnet - 23)

```bash
sudo ufw deny 23/tcp
```

Output:

```
Rule added
Rule added (v6)
```

To delete:

```bash
sudo ufw delete deny 23/tcp
```

---

## 8. Default Policies

Set default rules for incoming/outgoing:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

---

## 9. Application Profiles

Check available UFW application profiles:

```bash
sudo ufw app list
```

Output:

```
Available applications:
  OpenSSH
```

---

## 10. Installing and Configuring Nginx

### Install Nginx

```bash
sudo apt install nginx
```

Output:

```
Setting up nginx-common (1.24.0-2ubuntu7.4) ...
Setting up nginx (1.24.0-2ubuntu7.4) ...
 * Upgrading binary nginx [ OK ]
```

### Enable Nginx Profile in UFW

```bash
sudo ufw allow 'Nginx Full'
```

Output:

```
Rule added
Rule added (v6)
```

Check profiles again:

```bash
sudo ufw app list
```

```
Available applications:
  Nginx Full
  Nginx HTTP
  Nginx HTTPS
  OpenSSH
```

---

## 11. Network Configuration

Show IP address of VM:

```bash
ip addr show
```

Output:

```
2: enp0s1: <BROADCAST,MULTICAST,UP,LOWER_UP>
    inet 192.168.64.2/24 brd 192.168.64.255 scope global dynamic enp0s1
```

---

# ✅ Summary

* Installed **Multipass** on macOS and launched **Ubuntu 24.04 VM**.
* Configured **UFW** with multiple rules (allow/deny, ranges, IP-based).
* Installed and enabled **Nginx**, added UFW application profile.
* Verified **network interface and IP address** of VM.
