A web shell is a file that will be parsed and executed as code by a webserver, which sends the results of back to the originator of the web request. They are written in web programming languages such as PHP, Java, Perl and others.
<br><br>
### What is a PHP Web Shell?
* **Definition:** A script written in PHP (or other languages) uploaded to a web server to provide remote administration.
* **Purpose:** To create a persistent backdoor, allowing attackers to control the server, often masking their activity within normal web traffic.
<br><br>
### **How Web Shells are Placed on a Server:** 
* **Insecure File Uploads:** The most common method, where attackers upload a .php file through a form intended for images or documents.
* **Remote Code Execution (RCE):** Exploiting bugs that let attackers execute code, allowing them to download a shell from a remote location.
* **Compromised Credentials:** Using stolen FTP/SSH credentials to directly upload the file.
<br><br>
### What Attackers Can Do With Access
* **Execute System Commands:** Run operating system commands with the permissions of the web server user (e.g., www-data or apache).
* **File Management:** Read, modify, delete, or download sensitive files (configurations, databases, source code).
* **Database Access:** Query databases to exfiltrate user data or credentials.
* **Privilege Escalation:** Use the shell to exploit local vulnerabilities to gain root/administrative privileges.
* **Lateral Movement:** Use the compromised server as a pivot point to attack other systems within the internal network.
* **Persistence:** Install additional malware, such as ransomware, or create new user accounts to retain access.
<br><br>
### Detection and Mitigation
* **Detection:** Look for unusual .php files, unfamiliar POST requests in logs, and monitor for unexpected file system modifications.
* **Mitigation:** [Validate file uploads rigorously], disable execution of scripts in upload directories, keep software patched, and use web application firewalls (WAFs).
<br><br>
### Examples
The following is an example web shell, written in PHP:

<img width="377" height="593" alt="image" src="https://github.com/user-attachments/assets/c7ef9a53-d927-4810-a408-d9ead1eab391" />

* system($_GET['cmd']); is a dangerous PHP one-liner that functions as a web shell, allowing remote attackers to execute arbitrary operating system commands on a server. It accepts any command via a web request (e.g., ?cmd=whoami or ?cmd=ls -la) and runs it via the server's command-line shell (like bash on Linux or cmd.exe on Windows).

Assuming this script was placed in the web root directory of example.com, a request to “https://example.com/example_webshell.php?cmd=ls” would execute the “ls” command on the host and return results.

<img width="1180" height="432" alt="image" src="https://github.com/user-attachments/assets/292f3c4f-5322-46db-856c-148f1e6bb7cf" />
