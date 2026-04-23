Remote Desktop Protocol (RDP) is a Microsoft-developed protocol used to provide a full graphical user interface (GUI) for remotely accessing and managing Windows workstations and servers. Operating primarily on TCP port 3389 (and sometimes UDP 3389), RDP allows users to interact with a remote computer as if they were sitting directly in front of it.

### What RDP is Used For

* **Remote Work:** Connecting to office workstations from remote locations.
* **Administrative Tasks:** IT support remotely troubleshooting and configuring systems.
* **Virtualization:** Accessing Virtual Machines (VMs) and RemoteApp sessions.
<br><br>
### Key Differences: RDP vs. SSH

* **Interface:** RDP provides a full Graphical User Interface (GUI), while SSH is a Command Line Interface (CLI).
* **Operating System:** RDP is mainly for Windows, while SSH is the standard for Linux/Unix systems.
* **Performance:** SSH is generally faster, lightweight, and efficient for slow connections. RDP requires higher bandwidth for screen streaming.
* **Security:** SSH is known for high security using key pairs. RDP requires proper configuration (e.g., VPNs) to be truly secure due to historical vulnerabilities.
<br><br>
### RDP Port Information

* **Default Port:** RDP uses TCP 3389 and often UDP 3389 for faster rendering.
<br><br>
### How to Set Up RDP
1. **Enable RDP on Host:** Go to Settings > System > Remote Desktop and toggle "Enable Remote Desktop".
2. **Configure Firewall:** Ensure port 3389 is open in the Windows Firewall for inbound traffic.
3. **Find IP Address:** Determine the host machine's IP address.
4. **Connect:** On another computer, search for "Remote Desktop Connection," enter the IP address, and provide credentials.

