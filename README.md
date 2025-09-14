# DigitalOcean Server Setup with Keycloak SSO

This repository contains the work for the **FOSSEE Internship Task**: setting up a **DigitalOcean droplet** running **Rocky Linux 10**, configuring **Keycloak** for Single Sign-On (SSO), and deploying three applications:

* **Drupal 11**
* **Django Project**
* **Generic PHP Application**

Each application will be integrated with **Keycloak SSO** to provide a unified authentication mechanism.

---

## Overview

This project demonstrates authentication and logout behavior using **Keycloak with OIDC (OpenID Connect)** across three applications:

* **Drupal 11**
* **Django**
* **Generic PHP Application**

Each application is hosted under a dedicated domain and integrated with a shared Keycloak server to enable **Single Sign-On (SSO)**.
The Applications are hosted in a Digital Ocean VPS whose IP4 address is: `64.227.136.132`
---

## Application Domains

* **Drupal 11**: [https://drupal.shreyanshpande.work/](https://drupal.shreyanshpande.work/)
* **Django**: [https://django.shreyanshpande.work/](https://django.shreyanshpande.work/)
* **PHP Application**: [https://phpapp.shreyanshpande.work/](https://phpapp.shreyanshpande.work/)
* **Keycloak (OIDC Authentication Server)**: [https://keycloak.shreyanshpande.work/](https://keycloak.shreyanshpande.work/)

---

## Test User Credentials

A test account has been created for demonstration purposes:

* **Username**: `testuser`
* **Password**: `CqrzjaGXAXC7ov`

---

## Authentication

All applications are authenticated using **OIDC via Keycloak**, enabling **Single Sign-On (SSO)**.

* Once a user logs in to any one of the applications, they can seamlessly access the others without re-entering credentials (as long as the Keycloak session remains valid).

---

## Logout Behavior

The applications are configured differently to highlight variations in session management:

### Drupal 11 and PHP Application

* Use **local logout only**.
* Logging out ends the session **only for the application itself** but leaves the **Keycloak session active**.
* As a result, the user can immediately log in again without re-entering credentials—even after long periods—due to the active SSO session.

### Django Application

* Implements **global logout**.
* Logging out from Django terminates the **central Keycloak session**, which also prevents automatic login across Drupal and PHP applications.
* This replicates behavior expected in **security-sensitive applications** where ending a session must revoke all connected SSO sessions.

> **Note:** The stricter logout in Django is a **deliberate security feature**, not a bug.

---

## Usage Instructions

### 1. Initial Login

1. Navigate to any application domain (e.g., Drupal).
2. Log in using the **test credentials** provided.
3. After successful login, try accessing another application (e.g., PHP app or Django) — you will be logged in automatically due to SSO.

### 2. Logout from Drupal or PHP Application

1. Log out from either Drupal or PHP Application.
2. You will be logged out locally from that application.
3. However, your **Keycloak session remains active**, so logging in again (even after a long time) does not require re-entering credentials.

### 3. Logout from Django

1. Log in to Django and then log out.
2. This action will **terminate the Keycloak session globally**.
3. Attempting to access Drupal or PHP applications afterward will require you to log in again.

---

## 📌 Task Objectives

1. **Infrastructure Setup**

   * Create and configure a DigitalOcean droplet.
   * Perform initial security hardening (non-root user, firewall, SSH key setup).
   * Install required services: Apache, PHP, MariaDB, Python, etc.

2. **Keycloak Deployment**

   * Install and configure Keycloak on the server.
   * Secure Keycloak with a systemd service.
   * Prepare for SSO integration with applications.

3. **Application Deployment**

   * Deploy **Drupal 11**, configure Apache vhost, and integrate Keycloak.
   * Deploy a **Django project** using Gunicorn and Apache reverse proxy with Keycloak integration.
   * Deploy a **PHP application** and configure Keycloak SSO using an OIDC client library.

4. **Final Submission**

   * Provide a live, functional demo environment.
   * Maintain clear documentation with screenshots.
   * Submit the public GitHub repository link with all deliverables.

---

## 📂 Repository Structure 

```
FOSSEE/
├── .gitignore
├── README.md
├── images/
├── steps/
│   ├── 00_PrerequisiteSteps.md
│   ├── 01_PrequisiteSteps2.md
│   ├── 02_SetupKeyCloak.md
│   ├── 03_SecuringKeyCloakServices.md
│   ├── 03.5_ImportantNoteOnKeycloak.md
│   ├── 04_SetupDrupal.md
│   ├── 05_ConfigureKeycloakDrupal.md
│   ├── 06_SetupDjango.md
│   ├── 07_SetupDjangoFiles.md
│   ├── 07.5_ExtraDjangoSteps.md
│   ├── 08_SetupPhpApp.md
│   ├── 08.5_SetupPhpTailwind.md
│   └── 09_SetupPhpFiles.md
```

## ✅ Evaluation Criteria

* **Correctness & Functionality:**

  * Secure server setup with working Keycloak instance.
  * All three applications functional and integrated with Keycloak SSO.

* **Documentation Quality:**

  * Clear and step-by-step instructions.
  * Screenshots embedded at important steps.

* **Live Demo:**

  * Accessible droplet and application domains for verification.

---

## 📌 Deliverables

* Public GitHub repository (this one).
* Complete documentation (`.md` files).
* Embedded screenshots in documentation.
* Live URLs to access the deployed applications.

---

## 🔖 Notes

* Replace placeholders (`your_droplet_ip`, `your_domain.com`, etc.) with actual values.
* Use SSL and MariaDB integration with Keycloak for a production-grade setup.

---

## 👤 Author

**Shreyansh Pande** – Computer Science Student

This repository documents the **pre-task project submitted for the FOSSEE Internship application**. It showcases the deployment and configuration of **Drupal 11, Django, and PHP applications** with **Keycloak SSO** on a **Digital Ocean Rocky Linux 10** server.

* **Email:** [shreyansh.pande24@gmail.com](mailto:shreyansh.pande24@gmail.com)
* **GitHub:** [github.com/shreyanshVIT23](https://github.com/shreyanshVIT23)
* **LinkedIn:** [linkedin.com/in/shreyansh-pande-04713728a/](https://www.linkedin.com/in/shreyansh-pande-04713728a/)

The repository contains detailed setup instructions, configuration notes, screenshots, and live demo links to demonstrate the full setup and Single Sign-On functionality.

