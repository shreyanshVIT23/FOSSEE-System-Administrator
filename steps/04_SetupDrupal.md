# README: Drupal 11 Deployment and SSO Integration with Keycloak

This guide explains how to deploy **Drupal 11** on Rocky Linux (or CentOS/RHEL), secure it with an Apache VirtualHost and SSL certificate, and prepare it for Single Sign-On (SSO) integration with Keycloak.

---

## 1. Why Use Composer for Drupal Installation?

The recommended way to install Drupal is through **Composer**:

* Ensures reproducible builds with a `composer.lock` file.
* Simplifies dependency and security updates.
* Provides a modern, maintainable project structure.

---

## 2. Database Setup for Drupal

1. Log into MariaDB as root:

   ```bash
   sudo mysql -u root -p
   ```

2. Create a database and user:

   ```sql
   CREATE DATABASE drupaldb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER 'drupaluser'@'localhost' IDENTIFIED BY 'drupal_secure_password';
   GRANT ALL PRIVILEGES ON drupaldb.* TO 'drupaluser'@'localhost';
   FLUSH PRIVILEGES;
   EXIT;
   ```

⚠️ Replace `drupal_secure_password` with a strong, unique password.

---

## 3. Installing Drupal with Composer

### A. Install Composer (if not installed)

```bash
sudo dnf install composer -y
```

### B. Install Drupal Project

**Recommended approach (non-root user):**

```bash
sudo mkdir -p /var/www/drupal
sudo chown -R $USER:$USER /var/www/drupal
cd /var/www
composer create-project drupal/recommended-project drupal
```

* `$USER` is your system user.
* This avoids running Composer as root, which can cause permission issues.

### C. Set Permissions for Apache

```bash
sudo chown -R apache:apache /var/www/drupal
sudo chmod -R 755 /var/www/drupal/web
```

* Ensures the `apache` process can manage updates, caching, and media uploads.

---

## 4. Apache VirtualHost Configuration

1. Create a VirtualHost config file:

   ```bash
   sudo vi /etc/httpd/conf.d/drupal.conf
   ```

2. Add the following configuration (replace domain with your own):

   ```apache
   <VirtualHost *:80>
       ServerName drupal.your_domain.com
       DocumentRoot /var/www/drupal/web

       <Directory /var/www/drupal/web>
           Options Indexes FollowSymLinks
           AllowOverride All
           Require all granted
       </Directory>

       ErrorLog /var/log/httpd/drupal_error.log
       CustomLog /var/log/httpd/drupal_access.log combined
   </VirtualHost>
   ```

3. Restart Apache:

   ```bash
   sudo systemctl restart httpd
   ```

---

## 5. Enabling SSL with Certbot

1. Run Certbot to secure the Drupal domain:

   ```bash
   sudo certbot --apache -d drupal.your_domain.com
   ```

2. Certbot will:

   * Install an SSL certificate.
   * Configure Apache to handle HTTPS.
   * Redirect HTTP → HTTPS.

3. Verify your site at:

   ```
   https://drupal.your_domain.com
   ```

---

## 6. Complete Drupal Installation

* Visit your site in a browser.
* Follow the Drupal web installer.
* Provide the database credentials:

  * Database name: `drupaldb`
  * Username: `drupaluser`
  * Password: `drupal_secure_password`

After installation, you will have a working Drupal 11 site running on HTTPS.

---

## 7. Preparing for SSO Integration with Keycloak

* Ensure your Keycloak instance is already running securely (see Keycloak setup guide).
* In the next steps (not covered here), you will:

  * Install the **Keycloak Drupal module**.
  * Configure Keycloak as an OpenID Connect provider.
  * Map Drupal users to Keycloak identities for SSO.

---

## 8. Troubleshooting Tips

* **Permission denied / file upload errors** → Recheck ownership:

  ```bash
  sudo chown -R apache:apache /var/www/drupal
  ```
* **Apache shows default test page** → Ensure `DocumentRoot` points to `/var/www/drupal/web`.
* **SSL certificate not issued** → Ensure your DNS `A`/`CNAME` record points correctly to the server and port 80/443 are open.
* **Composer memory issues** → Add PHP memory limit:

  ```bash
  COMPOSER_MEMORY_LIMIT=-1 composer create-project drupal/recommended-project drupal
  ```

---

## 9. Security Best Practices

* Use unique, strong passwords for the database and Drupal admin.
* Keep Drupal core and contributed modules updated via Composer.
* Regularly renew SSL certificates (Certbot handles this automatically via cron).
* Lock file permissions to minimize risk of code injection.

---

## Final Result
![Drupal Default Login Page](../images/brave_Cq62xS8Cub.png)
![Drupal Admin Login](../images/brave_bFRf0QCtRE.png)