### Steps to Create a New Rule

1. **Access Advanced Settings:** Open the Start Menu, type wf.msc, and press Enter to open the Windows Defender Firewall with Advanced Security console.
2. **Select Rule Type:** In the left pane, click on Inbound Rules (for incoming traffic) or Outbound Rules (for outgoing traffic).
3. **Initiate New Rule:** In the right action pane, click _New Rule_.
4. Rule Wizard:
    * **Rule Type:** Select Port (for TCP/UDP ports) or Program (to block/allow a specific app).
    * **Protocol & Ports:** Choose TCP or UDP and specify the port number (e.g., 80, 443).
    * **Action:** Select Allow the connection or Block the connection.
    * **Profile:** Choose which network types this applies to: Domain, Private, or Public.
    * **Name:** Give your rule a name and description, then click Finish.