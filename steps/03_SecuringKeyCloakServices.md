# README: Securing and Running Keycloak Behind Apache with SSL/TLS on Rocky Linux

This guide walks through setting up Keycloak behind an Apache reverse proxy with SSL/TLS encryption, managing it with **systemd**, and addressing common issues that may arise on Rocky Linux (or CentOS/RHEL-based distributions).

---

## 1. Why Use Apache as a Reverse Proxy for Keycloak?

Exposing Keycloak directly to the internet is not recommended. Instead, we use Apache HTTP Server as a **reverse proxy** that:

* Handles SSL/TLS termination (encryption).
* Forwards requests securely to the Keycloak backend (running locally on `127.0.0.1:8080`).
* Provides logging and better integration with Let's Encrypt certificates.

---

## 2. Apache Reverse Proxy Setup

### A. Create the Apache VirtualHost

1. Create a new Apache config file:

   ```bash
   sudo vi /etc/httpd/conf.d/keycloak.conf
   ```

2. Add the following configuration (replace `keycloak.your_domain.com` with your domain):

   ```apache
   <VirtualHost *:80>
       ServerName keycloak.your_domain.com

       ProxyRequests Off
       ProxyPreserveHost On

       ProxyPass / http://127.0.0.1:8080/
       ProxyPassReverse / http://127.0.0.1:8080/

       ErrorLog /var/log/httpd/keycloak_error.log
       CustomLog /var/log/httpd/keycloak_access.log combined
   </VirtualHost>
   ```

3. Restart Apache:

   ```bash
   sudo systemctl restart httpd
   ```

### B. Enable SSL with Certbot

1. Install and run Certbot:

   ```bash
   sudo certbot --apache -d keycloak.your_domain.com
   ```

2. Follow the prompts. Certbot will:

   * Install an SSL certificate.
   * Redirect HTTP → HTTPS.
   * Update your Apache config.

✅ After this step, your site should be accessible at `https://keycloak.your_domain.com`.

---

## 3. Handling Common Issues with Apache & SSL

### Issue 1: Default SSL Config Blocking Certbot

* Rocky Linux includes a default `ssl.conf` with a self-signed cert.
* Disable it:

  ```bash
  sudo mv /etc/httpd/conf.d/ssl.conf /etc/httpd/conf.d/ssl.conf.disabled
  ```

### Issue 2: Cloudflare or DNS Errors

* Ensure your DNS record points to your server.
* Avoid nested subdomains (Cloudflare may reject them).
* Use a standard subdomain like `keycloak.your_domain.com`.

### Issue 3: Apache Cannot Connect to Keycloak (503 Error)

* Check Apache logs:

  ```bash
  sudo tail -f /var/log/httpd/keycloak_error.log
  ```
* If you see `Permission denied`, SELinux is blocking the proxy.

Fix it by allowing Apache network connections:

```bash
sudo setsebool -P httpd_can_network_connect 1
sudo systemctl restart httpd
```

### Issue 4: HTTPS Awareness in Keycloak

* Ensure Apache passes headers:

  ```apache
  ProxyPreserveHost On
  RequestHeader set X-Forwarded-Proto "https"
  RequestHeader set X-Forwarded-Port "443"
  ```

* Ensure Keycloak trusts these headers by setting:

  ```bash
  Environment="KC_PROXY=edge"
  ```

  in the systemd service (explained below).

---

## 4. Managing Keycloak with systemd

### A. Build Optimized Keycloak

Run once to optimize startup:

```bash
sudo -u keycloak /opt/keycloak/bin/kc.sh build
```

### B. Create systemd Service File

1. Create service file:

   ```bash
   sudo vi /etc/systemd/system/keycloak.service
   ```

2. Add the following configuration:

   ```ini
   [Unit]
   Description=Keycloak Authorization Server
   After=network.target

   [Service]
   Type=idle
   User=keycloak
   Group=keycloak
   ExecStart=/opt/keycloak/bin/kc.sh start --optimized
   WorkingDirectory=/opt/keycloak
   LimitNOFILE=102400
   LimitNPROC=102400
   TimeoutStartSec=600
   Restart=on-failure
   RestartSec=30

   # Initial setup (remove after first successful start)
   Environment="KEYCLOAK_ADMIN=admin"
   Environment="KEYCLOAK_ADMIN_PASSWORD=your_secure_password"

   # Hostname & Proxy settings
   Environment="KC_HOSTNAME=https://keycloak.your_domain.com"
   Environment="KC_HOSTNAME_STRICT=true"
   Environment="KC_PROXY=edge"

   [Install]
   WantedBy=multi-user.target
   ```

3. Reload systemd and enable service:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now keycloak
   ```

4. Check status and logs:

   ```bash
   sudo systemctl status keycloak
   sudo journalctl -u keycloak -f
   ```

⚠️ **Important**: After the first successful start, remove the `KEYCLOAK_ADMIN` lines for security.

---

## 5. Database Troubleshooting

If you misconfigured MariaDB and Keycloak cannot log in:

1. Reset the database:

   ```sql
   DROP DATABASE keycloak;
   CREATE DATABASE keycloak CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   GRANT ALL PRIVILEGES ON keycloak.* TO 'keycloak'@'localhost' IDENTIFIED BY 'your_db_password';
   FLUSH PRIVILEGES;
   ```

2. Restart Keycloak to reinitialize the database:

   ```bash
   sudo -u keycloak /opt/keycloak/bin/kc.sh start --optimized
   ```

---

## 6. Final Checklist

* ✅ Apache proxy works with SSL (via Certbot).
* ✅ SELinux configured (`httpd_can_network_connect=1`).
* ✅ Keycloak systemd service optimized and secured.
* ✅ Database properly initialized.
* ✅ Cloudflare/DNS records point correctly to your domain.

---

## 7. Useful Commands

* Restart Apache:

  ```bash
  sudo systemctl restart httpd
  ```
* Check Keycloak logs:

  ```bash
  sudo journalctl -u keycloak -f
  ```
* Test HTTPS proxy:

  ```bash
  curl -vk https://127.0.0.1/
  ```
* Check SELinux status:

  ```bash
  getenforce
  ```

---

## 8. Security Best Practices

* Use strong admin and database passwords.
* Remove `KEYCLOAK_ADMIN` credentials from systemd after setup.
* Keep Apache, Certbot, and Keycloak updated.
* Regularly check logs for suspicious activity.

---

## Final Result
![Keycloak Login Page](../images/brave_uKSrvPTw83.png)
![Keycloak Admin Panel](../images/brave_WVCBCi23zU.png)