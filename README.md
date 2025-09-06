# DigitalOcean Server Setup with Keycloak SSO

This repository contains the work for the **FOSSEE Internship Task**: setting up a **DigitalOcean droplet** running **Rocky Linux 10**, configuring **Keycloak** for Single Sign-On (SSO), and deploying three applications:

* **Drupal 11**
* **Django Project**
* **Generic PHP Application**

Each application will be integrated with **Keycloak SSO** to provide a unified authentication mechanism.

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

## 📂 Repository Structure (Planned)

* `README.md` → Base project overview (this file).
* `01-server-setup.md` → Droplet creation, hardening, firewall, core packages.
* `02-keycloak.md` → Keycloak installation and configuration.
* `03-drupal.md` → Drupal deployment and SSO integration.
* `04-django.md` → Django deployment and SSO integration.
* `05-php-app.md` → PHP application deployment and SSO integration.
* `screenshots/` → Proof of setup and successful SSO flows.

---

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

## 🚀 Next Steps

* Begin with droplet setup and hardening.
* Document each step in dedicated `.md` files.
* Add screenshots for firewall rules, service status, Keycloak configuration, and SSO login pages.
* Update this `README.md` with live links once deployment is complete.

---

## 🔖 Notes

* Replace placeholders (`your_droplet_ip`, `your_domain.com`, etc.) with actual values.
* Use SSL and MariaDB integration with Keycloak for a production-grade setup.
* This file will evolve as documentation progresses.

---

## 👤 Author

This repository documents the work completed as part of the **FOSSEE Internship Task**. All steps, notes, and proofs of setup will be added progressively.

