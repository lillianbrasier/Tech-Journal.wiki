Firewall rules are administrator-defined security policies that permit or deny traffic based on source/destination IP, port, and protocol, evaluated in sequential top-down order. Network-based firewalls protect network perimeters, while host-based firewalls (e.g., Windows Firewall) protect individual devices.
<br><br>
### Firewall Rules: Anatomy and Structure

Rules are instructions that act as a security barrier. They consist of key components:

* **Source:** Where the traffic originates (IP address, network).
* **Destination:** Where the traffic is headed (IP address, network).
* **Protocol:** Type of traffic, such as TCP, UDP, or ICMP.
* **Port:** Specific port numbers associated with services, such as port 80 for HTTP or 22 for SSH.
* **Action:** Whether the traffic is allowed, dropped, or denied.
* **Order:** Rules are generally processed from top to bottom; the first rule that matches the traffic determines the action taken

For example, a rule could allow SSH (port 22) traffic from a specific admin IP to a web serve
<br><br>
### Host-Based vs. Network-Based Firewalls
<br><br>
<img width="872" height="430" alt="image" src="https://github.com/user-attachments/assets/38bf879e-9674-45d8-9df2-2d31e606efea" />





