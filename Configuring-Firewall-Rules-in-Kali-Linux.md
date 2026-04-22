### Essential UFW Firewall Commands 
* **Install UFW:** sudo apt install ufw.
* **Enable/Start:** sudo ufw enable.
* **Check Status:** sudo ufw status verbose.
* **Set Default Policies:** 
    * sudo ufw default deny incoming (Block all incoming).
    * sudo ufw default allow outgoing (Allow all outgoing).
* **Allow Specific Connections:**
    * sudo ufw allow 22/tcp (Allow SSH).
    * sudo ufw allow 80/tcp (Allow HTTP).
    * sudo ufw allow from 192.168.1.50 (Allow IP).
* **Deny Specific Connections:**
    * sudo ufw deny 22 (Block SSH).
    * sudo ufw deny from 203.0.113.4 (Block IP).
* **Delete Rules:** sudo ufw delete allow 22/tcp.
* **Reload/Save:** sudo ufw reload.