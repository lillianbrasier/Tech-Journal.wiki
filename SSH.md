SSH (Secure Shell) is the industry-standard cryptographic network protocol for operating network services securely over an unsecured network.

### How SSH Provides Secure Remote Access

* **End-to-End Encryption:** SSH creates an encrypted "tunnel" using strong cryptographic algorithms (like AES) to scramble all transmitted data, ensuring privacy and protection against eavesdropping.
* **Server Authentication:** When you connect, the SSH Server presents a host key to prove its identity, preventing "man-in-the-middle" attacks where an attacker impersonates the target server.
    * **SSH host key:** A digital "fingerprint" used to verify that the server you are connecting to is actually the correct machine and not an impostor.
* **Data Integrity:** SSH uses hashing algorithms (like SHA-2) to verify that data has not been altered or tampered with during transmission.
<br><br>
### Authentication: Passwords vs. Keys
SSH supports two primary methods for verifying user identity, often managed through the OpenSSH suite:

<img width="876" height="454" alt="image" src="https://github.com/user-attachments/assets/281f5114-a703-4bc1-bf97-5ddc904980fb" />
<br><br>

### What an SSH Session Allows You to Do

* **Remote Command Execution:** Access a remote machine's terminal to run commands, manage files, and install software as if you were physically present.
* **Secure File Transfer:** Move files securely between systems using associated protocols like SFTP (SSH File Transfer Protocol) or SCP (Secure Copy).
* **Port Forwarding (Tunneling):** Route other application traffic (like database queries or web traffic) through the secure SSH tunnel to bypass firewalls or access private network services.
<br><br>
### How to Set Up an SSH Session

1. **On the Server:** Ensure the SSH service is installed and running. On Linux, use _sudo apt install openssh-server_ and start it with _sudo systemctl enable --now sshd_.
2. On the Client:
    * **Windows:** Use the built-in command line or a GUI tool like PuTTY.
    * **Linux:** Use the terminal and the command: _ssh username@remote_host_ip_