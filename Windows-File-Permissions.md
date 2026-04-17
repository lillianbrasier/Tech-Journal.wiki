### Steps to Change File Permissions (GUI)

1. Open Properties: Right-click the file or folder and select Properties.
2. Access Security Tab: Click the Security tab.
3. Edit Permissions: Click the Edit button to open the permissions dialog.
4. Select User: Select the user or group from the list.
5. Modify Permissions: Check the "Allow" or "Deny" boxes for specific permissions (e.g., Read, Write, Full Control).
6. Save Changes: Click Apply and then OK
<br><br>
### Changing Permissions via Command Prompt (icacls)

**Key Permission Components:**
* **Basic Rights:** F (Full), M (Modify), RX (Read/Execute), R (Read), W (Write).
* **Inheritance:** OI (Object Inherit), CI (Container Inherit)
    * **OI (Object Inherit):** This flag ensures that files created within the directory will inherit the specified permissions. In technical terms, "objects" refer to non-container items like files.
    * **CI (Container Inherit):** This flag ensures that subdirectories (folders) created within the parent directory will inherit the permissions. "Containers" refer to items that can hold other items, such as folders.

**Common icacls Command Examples:**
* **Grant Full Control:** icacls "C:\path\to\file" /grant Username:F
* **Grant Read/Execute (with Inheritance):** icacls "C:\folder" /grant Username:(OI)(CI)RX
* **Deny Write Access:** icacls "C:\folder" /deny Username:W
* **Reset Permissions (Inherit from Parent):** icacls "C:\folder" /reset /t /c
* **Remove Permission:** icacls "C:\path\to\file" /remove Username


