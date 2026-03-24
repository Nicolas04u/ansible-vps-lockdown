# ansible-vps-lockdown

An Ansible Playbook for Infrastructure as Code (IaC) deployment of critical security hardening on freshly provisioned Linux VPS (targeted for RHEL-based systems like Rocky Linux or AlmaLinux 8/9).

I use this playbook to standardise security and provide immediate "peace of mind" for client servers, ensuring they aren't low-hanging fruit for automated attacks.

## 🛡️ Hardening Features

This playbook automates the following security baseline:

1.  **System Update:** Ensures all packages are at the latest security patch level.
2.  **Sudoer User:** Creates a dedicated non-root user for administration.
3.  **SSH Key Deployment:** Uploads your public SSH key to the new user.
4.  **SSH Hardening:**
    * Disables Root Login.
    * Disables Password Authentication (enforces SSH keys only).
    * (Optional) Changes default SSH port.
5.  **Firewall Configuration:** Sets up `firewalld` to allow only essential traffic (SSH, HTTP, HTTPS).
6.  **Intrusion Prevention:** Deploys and configures `fail2ban` to ban IPs exhibiting malicious behavior.

## 🛠️ Usage

1.  **Install Ansible** on your control machine.
2.  **Configure Inventory:** Create a `hosts` file with your target VPS IP.
3.  **Run Playbook:**
    ```bash
    ansible-playbook -i hosts lockdown.yml -u root --ask-pass
    ```
    *(Note: The first run requires root password access, subsequent runs will use SSH keys via the new user).*

---
**Developed by Nicolas Schirosi**
*Freelance Linux SysAdmin based in Pisa (IT), relocating to Prague (CZ).*
*Currently studying for RHCSA certification.*
