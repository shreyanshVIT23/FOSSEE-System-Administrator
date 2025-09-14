# Generic Django Production Deployment with Apache + Gunicorn + Keycloak SSO

## Project Structure
- Django project root: `/var/www/django_project`
- Virtual environment: `/opt/django_project_venv`
- Gunicorn socket: `/run/gunicorn/gunicorn.sock`
- Apache configuration: `/etc/httpd/conf.d/django.conf` and `/etc/httpd/conf.d/django-le-ssl.conf`

---

### 1. `mysite/settings.py`
```python
from pathlib import Path
import environ
import os

BASE_DIR = Path(__file__).resolve().parent.parent

# Initialise environment reader
env = environ.Env(DEBUG=(bool, False))

# Load .env if present
if (BASE_DIR / ".env").is_file():
    environ.Env.read_env(BASE_DIR / ".env")

SECRET_KEY = env("SECRET_KEY", default="django-insecure-placeholder")
DEBUG = env("DEBUG", default=False)
ALLOWED_HOSTS = env.list("ALLOWED_HOSTS", default=["django.example.com", "127.0.0.1", "localhost"])

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'mozilla_django_oidc',
    'tailwind',
    'theme',
    'core',
    'django_extensions',
]

TAILWIND_APP_NAME = 'theme'
SITE_ID = 1

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'mysite.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / 'templates'],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

WSGI_APPLICATION = 'mysite.wsgi.application'

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': env("DB_NAME", default="djangodb"),
        'USER': env("DB_USER", default="djangouser"),
        'PASSWORD': env("DB_PASSWORD", default="securepassword"),
        'HOST': env("DB_HOST", default="localhost"),
        'PORT': env("DB_PORT", default="3306"),
        'OPTIONS': { 'charset': 'utf8mb4' },
    }
}

AUTH_PASSWORD_VALIDATORS = [
    {"NAME": "django.contrib.auth.password_validation.UserAttributeSimilarityValidator"},
    {"NAME": "django.contrib.auth.password_validation.MinimumLengthValidator"},
    {"NAME": "django.contrib.auth.password_validation.CommonPasswordValidator"},
    {"NAME": "django.contrib.auth.password_validation.NumericPasswordValidator"},
]

AUTHENTICATION_BACKENDS = [
    'mozilla_django_oidc.auth.OIDCAuthenticationBackend',
    'django.contrib.auth.backends.ModelBackend',
]

OIDC_RP_CLIENT_ID = env("OIDC_RP_CLIENT_ID", default="django")
OIDC_RP_CLIENT_SECRET = env("OIDC_RP_CLIENT_SECRET", default="client-secret")
OIDC_OP_AUTHORIZATION_ENDPOINT = env("OIDC_OP_AUTHORIZATION_ENDPOINT", default="https://keycloak.example.com/realms/myrealm/protocol/openid-connect/auth")
OIDC_OP_TOKEN_ENDPOINT = env("OIDC_OP_TOKEN_ENDPOINT", default="https://keycloak.example.com/realms/myrealm/protocol/openid-connect/token")
OIDC_OP_USER_ENDPOINT = env("OIDC_OP_USER_ENDPOINT", default="https://keycloak.example.com/realms/myrealm/protocol/openid-connect/userinfo")
OIDC_OP_JWKS_ENDPOINT = env("OIDC_OP_JWKS_ENDPOINT", default="https://keycloak.example.com/realms/myrealm/protocol/openid-connect/certs")
OIDC_OP_LOGOUT_ENDPOINT = env("OIDC_OP_LOGOUT_ENDPOINT", default="https://keycloak.example.com/realms/myrealm/protocol/openid-connect/logout")

OIDC_RP_SIGN_ALGO = "RS256"
OIDC_STORE_ID_TOKEN = True
OIDC_STORE_REFRESH_TOKEN = True
OIDC_STORE_ACCESS_TOKEN = False

LOGIN_REDIRECT_URL = "/"
LOGOUT_REDIRECT_URL = "/"

OIDC_CREATE_USER = True

STATIC_URL = "static/"
STATICFILES_DIRS = [BASE_DIR / "static"]
STATIC_ROOT = BASE_DIR / "staticfiles"

DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"
```

### 2. `.env`
```env
DB_NAME=djangodb
DB_USER=djangouser
DB_PASSWORD=securepassword
DB_HOST=localhost
DB_PORT=3306
SECRET_KEY=your_production_secret_key
DEBUG=False
ALLOWED_HOSTS=django.example.com,127.0.0.1,localhost

OIDC_RP_CLIENT_ID=django
OIDC_RP_CLIENT_SECRET=your-client-secret
OIDC_OP_AUTHORIZATION_ENDPOINT=https://keycloak.example.com/realms/myrealm/protocol/openid-connect/auth
OIDC_OP_TOKEN_ENDPOINT=https://keycloak.example.com/realms/myrealm/protocol/openid-connect/token
OIDC_OP_USER_ENDPOINT=https://keycloak.example.com/realms/myrealm/protocol/openid-connect/userinfo
OIDC_OP_JWKS_ENDPOINT=https://keycloak.example.com/realms/myrealm/protocol/openid-connect/certs
OIDC_OP_LOGOUT_ENDPOINT=https://keycloak.example.com/realms/myrealm/protocol/openid-connect/logout
```

### 3. `gunicorn.socket`
```ini
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn/gunicorn.sock

[Install]
WantedBy=sockets.target
```

### 4. `gunicorn.service`
```ini
[Unit]
Description=gunicorn daemon for Django project
After=network.target

[Service]
User=apache
Group=apache
WorkingDirectory=/var/www/django_project
ExecStart=/opt/django_project_venv/bin/gunicorn \
          --access-logfile - \
          --workers 3 \
          --bind unix:/run/gunicorn/gunicorn.sock \
          mysite.wsgi:application
Restart=always

[Install]
WantedBy=multi-user.target
```
Make sure to run the following for this:
```
sudo mkdir -p /run/gunicorn
sudo touch /run/gunicorn/gunicorn.sock
```

### 5. `django.conf` (Apache HTTP, port 80)
```apache
<VirtualHost *:80>
    ServerName django.example.com

    Alias /static /var/www/django_project/staticfiles
    <Directory /var/www/django_project/staticfiles>
        Require all granted
        Options -Indexes +FollowSymLinks
    </Directory>

    ProxyPass /static !
    ProxyPreserveHost On
    ProxyPass / unix:/run/gunicorn/gunicorn.sock|http://127.0.0.1/
    ProxyPassReverse / http://127.0.0.1/

    ErrorLog /var/log/httpd/django_error.log
    CustomLog /var/log/httpd/django_access.log combined

    RewriteEngine on
    RewriteCond %{SERVER_NAME} =django.example.com
    RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>
```

### 6. `django-le-ssl.conf` (Apache HTTPS with Let's Encrypt)
```apache
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName django.example.com

    Alias /static /var/www/django_project/staticfiles
    <Directory /var/www/django_project/staticfiles>
        Require all granted
        Options -Indexes +FollowSymLinks
    </Directory>

    ProxyPass /static !
    ProxyPreserveHost On
    ProxyPass / unix:/run/gunicorn/gunicorn.sock|http://localhost/
    ProxyPassReverse / http://localhost/

    ErrorLog /var/log/httpd/django_error.log
    CustomLog /var/log/httpd/django_access.log combined

    SSLCertificateFile /etc/letsencrypt/live/django.example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/django.example.com/privkey.pem
    Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
</IfModule>
