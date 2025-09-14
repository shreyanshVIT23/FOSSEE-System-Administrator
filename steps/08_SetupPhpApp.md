# Part 5: Generic PHP Application Deployment and SSO Integration

This guide demonstrates deploying a standard PHP application with Keycloak SSO using a generic OpenID Connect (OIDC) library. It covers a complete, secure multi-step OIDC authentication flow including initiation, callback processing, and SSO logout.

---

## 5.1 PHP Application Hosting and Security

### A. Deployment and Permissions

```bash
sudo mkdir /var/www/php_app
# Copy your PHP application files to this directory
sudo chown -R apache:apache /var/www/php_app
sudo chmod -R 755 /var/www/php_app
```

### B. Apache VirtualHost and SSL

Create the Apache configuration file:

```bash
sudo vi /etc/httpd/conf.d/php_app.conf
```

Add the standard VirtualHost configuration:

```apache
<VirtualHost *:80>
    ServerName phpapp.your_domain.com
    DocumentRoot /var/www/php_app

    <Directory /var/www/php_app>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog /var/log/httpd/php_app_error.log
    CustomLog /var/log/httpd/php_app_access.log combined
</VirtualHost>
```

Restart Apache and secure the site with Certbot:

```bash
sudo systemctl restart httpd
sudo certbot --apache -d phpapp.your_domain.com
```

> **Note:** If errors occur, verify that Apache modules for SSL (`mod_ssl`) and rewrite (`mod_rewrite`) are enabled.

---

## 5.2 Implementing a Full OIDC Authentication Flow

OIDC is a multi-step protocol requiring redirects between the app, the browser, and the identity provider. The logic is separated into distinct files for initiation, callback handling, and logout.

### A. Dependency Installation

Install the OIDC library using Composer:

```bash
cd /var/www/php_app
sudo composer require jumbojett/openid-connect-php
```

### B. Keycloak Client Configuration

In Keycloak Admin Console, create a new client:

* **Client ID:** php-app
* **Client authentication:** ON
* **Valid redirect URIs:** `https://phpapp.your_domain.com/callback.php`
* Save and copy the **Client Secret**.

This structured setup provides a complete, secure, and maintainable OIDC-based SSO implementation for a standard PHP application.

