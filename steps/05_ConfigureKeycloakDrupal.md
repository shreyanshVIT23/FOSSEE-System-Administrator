# Drupal 11 with Keycloak SSO (miniOrange)

This guide walks through integrating **Drupal 11** with **Keycloak** using the **miniOrange OAuth Client module**. 
---

## 1. Pre‑Installation Setup

Before starting Drupal installation, make sure these directories and permissions exist:

```bash
# Create files directory
sudo mkdir -p /var/www/drupal/web/sites/default/files
sudo chown -R apache:apache /var/www/drupal/web/sites/default/files
sudo chmod -R 755 /var/www/drupal/web/sites/default/files

# Copy and set permissions for settings.php
cd /var/www/drupal/web/sites/default
sudo cp default.settings.php settings.php
sudo chown apache:apache settings.php
sudo chmod 644 settings.php

# Adjust later for security
sudo chmod 444 settings.php

# Ensure ownership of all Drupal files
sudo chown -R apache:apache /var/www/drupal

# SELinux adjustment (Rocky Linux/CentOS/RHEL)
sudo chcon -R -t httpd_sys_rw_content_t /var/www/drupal/web/sites/default/files
```

Now complete the Drupal installation via:

```
https://drupal.your_domain.com/core/install.php
```

Enter the database credentials created earlier.

---

## 2. Install miniOrange OAuth Client

The **Keycloak module** is not fully compatible with Drupal 11. Use the **miniOrange OAuth Client** instead:

```bash
cd /var/www/drupal
sudo -u apache composer require drupal/miniorange_oauth_client
```

Then, in the Drupal admin UI:

* Go to **Extend**
* Enable **miniOrange OAuth Client**

---

## 3. Configure Keycloak Client

1. Log into **Keycloak Admin Console** → Select your realm (e.g., `master`).
2. Go to **Clients → Create Client**.
3. Enter details:

   * **Client ID**: `drupal`
   * **Protocol**: `openid-connect`
   * **Root URL**: `https://drupal.your_domain.com/`
   * **Access Type**: `Confidential`
4. Click **Save**.

### Keycloak Settings to Adjust

* **Valid Redirect URIs**:

  ```
  https://drupal.your_domain.com/mo-oauth-client/callback/idp
  ```
* **Web Origins**:

  ```
  https://drupal.your_domain.com
  ```
* **Credentials tab** → Copy the **Client Secret**.

---

## 4. Configure miniOrange in Drupal

In the Drupal admin UI:

* Go to **Configuration → Web services → miniOrange OAuth Client**
* Enter:

  * **Client ID**: `drupal`
  * **Client Secret**: (paste from Keycloak)
  * **Callback URL**:

    ```
    https://drupal.your_domain.com/mo-oauth-client/callback/idp
    ```
  * **Server URL**:

    ```
    https://keycloak.your_domain.com/realms/your-realm-name
    ```

Save the configuration.

---

## 5. Testing the Integration

* On the Drupal login page, you should now see **“Login with Keycloak”**.
* Try logging in with a Keycloak user account.

### Important Limitation

The free/community version of miniOrange **does not support automatic user creation**. If a Keycloak user logs in and does not exist in Drupal, you will see an error like:

```
Feature unavailable: The user could not be created because this functionality is not available in the community version.
```

#### Workaround

Manually create the user in Drupal:

1. Go to **People → Add User** in Drupal.
2. Use the **same email/username** as in Keycloak.
3. Now login with Keycloak will map correctly to this existing Drupal account.

For automatic provisioning, a paid miniOrange license is required.

---

## 6. Final Notes

* Always use a **Confidential client** in Keycloak, not Public or Bearer-only.
* Ensure Apache permissions and SELinux settings allow Drupal to write to its required directories.
* If you face 403/503 issues, double-check Apache logs and SELinux (`getenforce`).
* For production, secure `settings.php` and database credentials properly.

✅ At this point, Drupal 11 and Keycloak should be integrated with SSO using miniOrange.
 
---

## 7. Final Result
![Drupal Configuration Admin](../images/brave_ZpNN7nikDT.png)
![Drupal MiniOrange Config](../images/brave_VX7EUWZwxN.png)
![Drupal MiniOrange Example Test Configuration Output](../images/brave_SN0e5tdD4m.png)

### MiniOrange Config:
![MiniOrange Config1](../images/brave_4lGojAO5BD.png)
![MiniOrange Config2](../images/brave_EUnjOdHtA6.png)
![MiniOrange Config3](../images/brave_MlolDmftR5.png)

### Keycloak Client Config
![Keycloak Client Config1](../images/brave_EZLV7uZNhR.png)
![Keycloak Client Config2](../images/brave_ky2WK9yAS0.png)
![Keycloak Client Config3](../images/brave_ZufV3eNN6o.png)
![Keycloak Client Config4](../images/brave_kkJ1Mr7qXs.png)