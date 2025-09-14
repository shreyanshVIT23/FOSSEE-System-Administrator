# 01 – Prerequisite Step

This guide provides detailed steps to secure Rocky Linux 10 server and install the core stack required for web applications, including Apache, PHP, MariaDB, and Python.

## 1. Advanced Server Hardening

### A. User and SSH Management

Connecting as the root user for daily tasks is risky. Follow these steps to create a non-root administrative user:

1. **Connect as root:**

```bash
ssh root@your_droplet_ip
```

2. **Create a new user and set a strong password:**

```bash
adduser your_username
passwd your_username
```

3. **Grant administrative privileges:**

```bash
usermod -aG wheel your_username
```

4. **Enable passwordless SSH login (optional, using local machine):**

```bash
ssh-copy-id your_username@your_droplet_ip
```

5. **Disable root SSH login:**

```bash
sudo vi /etc/ssh/sshd_config
# Change 'PermitRootLogin yes' to 'PermitRootLogin no'
sudo systemctl restart sshd
```

6. **Log in as the new user:**

```bash
ssh your_username@your_droplet_ip
```

*All subsequent commands should use `sudo`.*

### B. Firewall Configuration

Use `firewalld` to control network traffic. The default policy is deny all, only allowing necessary services.

1. **Install and enable firewalld:**

```bash
sudo dnf install firewalld -y
sudo systemctl enable --now firewalld
```

2. **Allow essential services:**

| Service/Port | Protocol | Purpose                    | Firewall Command                                    | Security Note               |
| ------------ | -------- | -------------------------- | --------------------------------------------------- | --------------------------- |
| ssh (22)     | TCP      | Remote admin access        | `sudo firewall-cmd --permanent --add-service=ssh`   | Monitor for failed logins   |
| http (80)    | TCP      | Web traffic, SSL challenge | `sudo firewall-cmd --permanent --add-service=http`  | Traffic redirected to HTTPS |
| https (443)  | TCP      | Secure web traffic         | `sudo firewall-cmd --permanent --add-service=https` | Only public-facing port     |
| 8080         | TCP      | Keycloak backend           | `sudo firewall-cmd --permanent --add-port=8080/tcp` | Restricted to localhost     |

3. **Restrict port 8080 to localhost only:**

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=127.0.0.1 port port=8080 protocol=tcp accept'
sudo firewall-cmd --reload
```

## 2. Core Stack Installation and MariaDB Security

### A. Update System Packages

```bash
sudo dnf update -y
```

### B. Install Repositories and Packages

```bash
# Repositories
sudo dnf install epel-release -y
sudo dnf install https://rpms.remirepo.net/enterprise/remi-release-10.rpm -y
sudo dnf module reset php -y
sudo dnf module enable php:remi-8.3 -y

# Core Stack
sudo dnf install httpd php php-cli php-mysqlnd php-gd php-xml php-mbstring php-json php-fpm mariadb-server python3 python3-pip unzip wget certbot python3-certbot-apache -y

# Enable and start services
sudo systemctl enable --now httpd
sudo systemctl enable --now php-fpm
sudo systemctl enable --now mariadb
```

### C. Secure MariaDB

Run the security script and follow the prompts:

```bash
sudo mysql_secure_installation
```

Recommended answers:

* Enter current password for root: Press Enter
* Set root password?: Y
* Remove anonymous users?: Y
* Disallow root login remotely?: Y
* Remove test database?: Y
* Reload privilege tables now?: Y

This completes the foundational setup, making your server secure and ready for deploying Keycloak and other applications.



## Final Result Example:
![Final Terminal Showcase After following this Guide](../images/WindowsTerminal_nDRSXTbtfd.png)
![Final Terminal Showcase After following this Guide](../images/WindowsTerminal_MDbsNVkLVF.png)
![Final Terminal Showcase After following this Guide](../images/WindowsTerminal_q7xIsN5R1v.png)