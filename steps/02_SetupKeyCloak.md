# Keycloak Installation and Production Database Configuration

This guide outlines the steps to install Keycloak on Rocky Linux 10, configure a dedicated MariaDB database, and set up production-grade configuration.

## A. Installation and Ownership

1. **Install Java (JDK)**

   * Keycloak requires Java. Since JDK 17 is unavailable on Rocky Linux 10, JDK 21 LTS is used instead.

```bash
sudo dnf install java-21-openjdk-devel -y
```

2. **Download and setup Keycloak in /opt**

```bash
cd /opt
# Download Keycloak (verify latest version)
sudo wget https://github.com/keycloak/keycloak/releases/download/24.0.4/keycloak-24.0.4.zip
sudo unzip keycloak-24.0.4.zip
sudo mv keycloak-24.0.4 keycloak
```

3. **Create a dedicated Keycloak user and group**

```bash
sudo groupadd keycloak
sudo useradd -r -g keycloak -d /opt/keycloak -s /sbin/nologin keycloak
sudo chown -R keycloak:keycloak /opt/keycloak
```

*This adheres to the Principle of Least Privilege, improving server security.*

## B. Creating the Keycloak Database

1. **Log in to MariaDB:**

```bash
sudo mysql -u root -p
```

2. **Create database and user:**

```sql
CREATE DATABASE keycloak CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'keycloak'@'localhost' IDENTIFIED BY 'a_very_strong_password';
GRANT ALL PRIVILEGES ON keycloak.* TO 'keycloak'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

*Replace `a_very_strong_password` with a strong, generated password.*

## C. JDBC Driver Installation

Keycloak needs a JDBC driver for MariaDB:

```bash
sudo wget https://downloads.mariadb.com/Connectors/java/connector-java-3.3.3/mariadb-java-client-3.3.3.jar -O /opt/keycloak/providers/mariadb-java-client.jar
sudo chown keycloak:keycloak /opt/keycloak/providers/mariadb-java-client.jar
```

## D. Production Configuration (keycloak.conf)

1. **Create and edit the configuration file:**

```bash
sudo nano /opt/keycloak/conf/keycloak.conf
```

2. **Add the following content (replace password accordingly):**

```ini
# Database settings
db=mariadb
db-username=keycloak
db-password=a_very_strong_password
db-url=jdbc:mariadb://localhost:3306/keycloak

# Network settings for reverse proxy
hostname=keycloak.your_domain.com
http-enabled=true
http-port=8080
proxy-headers=xforwarded
```

3. **Ensure file ownership:**

```bash
sudo chown keycloak:keycloak /opt/keycloak/conf/keycloak.conf
```

*This configuration sets up Keycloak with a persistent MariaDB backend, internal HTTP port, and reverse proxy trust.*
