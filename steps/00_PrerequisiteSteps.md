# 00 – Prerequisite Step

This section covers the necessary setup steps before proceeding with the main task of deploying Keycloak and applications on DigitalOcean.

---

## 1. Create a DigitalOcean Account

1. Go to [DigitalOcean](https://www.digitalocean.com/).
2. Create an account using **Google**, **GitHub**, or **Email** (I chose Email).
3. Enter your **Email**, **Password**, and **Full Name**.
4. You will receive an activation link in your email.
5. Click the link to activate your account.

---

## 2. Set Up Billing

1. Navigate to the **Billing** section in DigitalOcean.
2. Add a billing method.
   ⚠️ **Note**: Remember to use a **credit card** as RBI guidelines in India are strict. I used **PayPal** linked to my bank’s credit card.
3. An **initial deposit of \$5** will be made in your account.
   This appears as a **prepayment**.

---

## 3. Create a Droplet

1. Go to the **Droplets** section.
2. Click on **Create Droplet**.
3. Select the **closest data center** (I chose **Bangalore**).
4. Choose an operating system: I selected **Rocky Linux 10 (x64)**, as specified in the task.
5. Configure your SSH key:

   * Generate an SSH key on Windows:

     ```powershell
     ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
     ```
   * Press Enter to accept the default file location.
   * Enter a passphrase (optional).
   * Your public key will be saved in:
     `C:\Users\<YourUsername>\.ssh\id_rsa.pub`
   * Open the `.pub` file and copy its content.
   * Paste it into the **SSH Key** section in DigitalOcean.
6. Choose a plan: I selected the **\$6 plan** (2 GB RAM, 1 vCPU, 25 GB storage).
7. Click **Create Droplet**. Your droplet is now created.

---

## 4. Enable IPv6

1. Go to the **Networking** tab of your droplet.
2. Enable **IPv6**.
3. If prompted to shut down the droplet, click **OK**.
4. Reload the page and click **Enable** again if needed.
5. Ensure **IPv6 is turned on**.

---

## 5. Access the Droplet

1. Copy the **Public IPv4 address** of your droplet.
2. You can now proceed to the next step of the setup process.

---

## Final Result Example:
![Droplet Dashboard](../images/brave_GSwnAjgHaA.png)