### Permission Categories (Who)

Permissions are assigned to three levels of users in a fixed order: 
* **Owner (u):** Typically the user who created the file. They have the most control and can change the file's permissions.
* **Group (g):** A collection of users assigned to the file. All members of this group share the defined group permissions.
* **Others (o):** Often called "World," this includes every other user on the system who is not the owner or in the assigned group
<br><br>
### Permission Types (What)
**Read (r):**
* Files: View the contents (e.g., using cat or a text editor).
* Directories: List the files inside (e.g., using ls).

**Write (w):**
* Files: Modify or delete the file's contents.
* Directories: Add, remove, or rename files within the directory.

**Execute (x):**
* Files: Run the file as a program or script.
* Directories: Enter or "pass through" the directory (e.g., using cd)
<br><br>
### Representing Permissions

Permissions are viewed using the ls -l command and appear as a 10-character string (e.g., -rwxr-xr--). Letters are used to represent rights. The first character indicates the file type (- for file, d for directory), followed by three triplets for Owner, Group, and Others.

**Numeric (Octal) Notation:** Each type is assigned a value: Read = 4, Write = 2, Execute = 1.
* 7 (4+2+1): Full permissions
* 6 (4+2+0): Read and write only
* 5 (4+0+1): Read and execute only
* 4 (4+0+0): Read only
<br><br>
### Modifying Permissions

**chmod (Change Mode):** Used to change permissions
* Numeric example: chmod 755 filename (Owner=7, Group=5, Others=5).
* Symbolic example: chmod g+w filename (Adds write permission to the group).

**chown (Change Owner):** Used to change the file's owner or group.



