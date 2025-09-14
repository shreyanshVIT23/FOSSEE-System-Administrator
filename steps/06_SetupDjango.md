# Django + Gunicorn + Apache + Keycloak SSO Setup Guide (Rocky Linux 10)

This guide contains all the commands needed to deploy a Django project with Gunicorn, Apache reverse proxy, and Keycloak SSO on Rocky Linux 10. It includes SELinux considerations, database setup, and troubleshooting tips.

---

## 1️⃣ System Preparation

```bash
# Update system
sudo dnf update -y

# Install EPEL repository and development tools
sudo dnf install -y epel-release gcc gcc-c++ make python3-devel mariadb mariadb-devel httpd mod_ssl policycoreutils-python-utils

# Install Certbot for SSL
sudo dnf install -y certbot python3-certbot-apache
```

---

## 2️⃣ Project Directory & Virtual Environment

```bash
# Create project directory
sudo mkdir -p /var/www/django_project
sudo chown $USER:$USER /var/www/django_project
cd /var/www/django_project

# Create Python virtual environment
python3 -m venv /opt/django_project_venv
source /opt/django_project_venv/bin/activate

# Upgrade pip
pip install --upgrade pip

# Install Django, Gunicorn, MySQL client, and OIDC
pip install django gunicorn mozilla-django-oidc mysqlclient

# Optional: install other packages as needed
# pip install <package_name>
```

**Note:** Make sure gcc and mariadb-devel are installed; mysqlclient needs compilation.

---

## 3️⃣ Django Project Setup

```bash
# Start Django project
django-admin startproject mysite .

# Apply initial migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Collect static files
python manage.py collectstatic
```

**Note:** Always run `python manage.py migrate` after changing `INSTALLED_APPS`.

Deactivate venv after setup:

```bash
deactivate
```

---

## 4️⃣ Database Setup (MariaDB)

```bash
sudo mysql -u root -p

CREATE DATABASE djangodb;
CREATE USER 'djangouser'@'localhost' IDENTIFIED BY 'secure_password';
GRANT ALL PRIVILEGES ON djangodb.* TO 'djangouser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

**Reminder:** Replace `secure_password` with a strong password.

---

## 5️⃣ Environment Variables (.env)

Create `.env` in project root:

```
DB_NAME=djangodb
DB_USER=djangouser
DB_PASSWORD=secure_password
DB_HOST=localhost
DB_PORT=3306
OIDC_CLIENT_SECRET=your_client_secret_from_keycloak
DEBUG=False
ALLOWED_HOSTS=django.your_domain.com
SECRET_KEY=your_secret_key
```

---

## 6️⃣ Gunicorn Systemd Service

```bash
# Create socket directory
sudo mkdir -p /run/gunicorn
sudo chown apache:apache /run/gunicorn
# Always make sure apache has read and execute permission 
# Ootherwise later it may cause permission issues
# Gunicorn systemd service file
sudo vi /etc/systemd/system/gunicorn.service
```

Paste the content of file and update it accordingly from 06_SetupDjangoFiles.md

```bash
# Reload systemd and start Gunicorn
sudo systemctl daemon-reload
sudo systemctl start gunicorn
sudo systemctl enable gunicorn

# Test socket
curl --unix-socket /run/gunicorn/gunicorn.sock http://localhost/
```

---

## 7️⃣ Apache Reverse Proxy

```bash
sudo vi /etc/httpd/conf.d/django.conf
```
Copy the file from 06_SetupDjangoFiles.md

```bash
# Test Apache config and restart
sudo apachectl configtest
sudo systemctl restart httpd
```

**Note:** If you get `503 Service Unavailable`, SELinux is likely blocking socket access.

---

## 8️⃣ SELinux Fixes for Gunicorn Socket

```bash
# Set correct file context
sudo semanage fcontext -a -t httpd_var_run_t "/run/gunicorn(/.*)?"
sudo restorecon -Rv /run/gunicorn

# Allow Apache network connections
sudo setsebool -P httpd_can_network_connect on
sudo setsebool -P httpd_can_network_connect_db on
```

Verify:

```bash
ls -Z /run/gunicorn
```

---

## 9️⃣ SSL with Certbot

```bash
sudo certbot --apache -d django.your_domain.com
```

---

## 🔟 Keycloak SSO Integration

1. Create Keycloak client: `django`

   * Client authentication: ON
   * Valid redirect URI: `https://django.your_domain.com/oidc/callback/`
   * Copy `Client Secret`

2. Update `settings.py` with OIDC settings:

```python
INSTALLED_APPS += ['django.contrib.sites', 'mozilla_django_oidc']
SITE_ID = 1
AUTHENTICATION_BACKENDS += ['mozilla_django_oidc.auth.OIDCAuthenticationBackend']
OIDC_RP_CLIENT_ID = 'django'
OIDC_RP_CLIENT_SECRET = 'your_client_secret_from_keycloak'
OIDC_OP_AUTHORIZATION_ENDPOINT = 'https://keycloak.your_domain.com/realms/master/protocol/openid-connect/auth'
OIDC_OP_TOKEN_ENDPOINT = 'https://keycloak.your_domain.com/realms/master/protocol/openid-connect/token'
OIDC_OP_USER_ENDPOINT = 'https://keycloak.your_domain.com/realms/master/protocol/openid-connect/userinfo'
OIDC_RP_SIGN_ALGO = 'RS256'
OIDC_OP_JWKS_ENDPOINT = 'https://keycloak.your_domain.com/realms/master/protocol/openid-connect/certs'
LOGIN_REDIRECT_URL = '/'
LOGOUT_REDIRECT_URL = '/'
```

3. Include URLs in `urls.py`:

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('oidc/', include('mozilla_django_oidc.urls')),
]
```

---

## 1️⃣1️⃣ Final Steps

```bash
# Apply migrations for OIDC and other apps
source /opt/django_project_venv/bin/activate
cd /var/www/django_project
python manage.py migrate

# Restart Gunicorn
sudo systemctl restart gunicorn
sudo systemctl restart httpd

# Test URL
curl -H "Host: django.your_domain.com" https://127.0.0.1/ -k -v
```

---

## 💡 Notes & Reminders

* Always ensure the virtual environment ownership allows your user to install packages: `sudo chown -R $USER:$USER /opt/django_project_venv`
* For SELinux issues, check logs: `sudo ausearch -m avc -ts recent` and `sudo journalctl -xe | grep httpd`
* If Gunicorn points to the wrong project, stop all processes: `sudo pkill -f gunicorn`
* Use `python manage.py showmigrations` to verify applied migrations.
* Ensure ProxyPass syntax in Apache is exactly: `ProxyPass "/" "unix:/run/gunicorn/gunicorn.sock|http://localhost/"`
* Adjust `workers` in Gunicorn depending on server CPU cores.
* Always secure `.env` and keep `SECRET_KEY` secret.

## Final Result

![Django Website Final](../images/brave_4r29tz5gMq.png)
![Django After Login](../images/brave_Pr4bbj5cF2.png)