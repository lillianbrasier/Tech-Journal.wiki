### Steps to Change File Permissions (GUI)

1. Open Properties: Right-click the file or folder and select Properties.
2. Access Security Tab: Click the Security tab.
3. Edit Permissions: Click the Edit button to open the permissions dialog.
4. Select User: Select the user or group from the list.
5. Modify Permissions: Check the "Allow" or "Deny" boxes for specific permissions (e.g., Read, Write, Full Control).
6. Save Changes: Click Apply and then OK
<br><br>
### Changing Permissions via Command Prompt (icacls)

* Grant Full Control: icacls "C:\path\to\file" /grant Username:F
* Grant Read/Execute (with Inheritance): icacls "C:\folder" /grant Username:(OI)(CI)RX
* Deny Write Access: icacls "C:\folder" /deny Username:W

* Remove Permission: icacls "C:\path\to\file" /remove Username


