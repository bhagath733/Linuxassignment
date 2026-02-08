# Linux System Administration Assignment - EV4
**Student Name:** Bhagath Krishna  
**Roll Number:** 19  
**Username:** bhagath  

---

## 1. Directory Setup and Navigation
I initiated the environment by creating a structured hierarchy for the assignment.

* **mkdir ev4**: Creates a directory named `ev4` in the current location.
* **cd ev4**: Changes the working directory to the newly created `ev4`.
* **mkdir 19**: Creates a subdirectory using my roll number (19).
* **cd 19**: Enters the directory `19`.
* **pwd**: Displays `/home/bhagath/ev4/19`. This confirms my current absolute location in the file system.

---

## 2. Navigation Shorthands & System Paths
Understanding how to move quickly through the file system using shortcuts.

* **cd -**: Returns to the **previous** working directory (`/home/bhagath/ev4`).
* **cd -**: Toggles back again to `/home/bhagath/ev4/19`. This command is useful for jumping between two active folders.
* **cd .**: Stays in the current directory. `.` represents "here."
* **cd ..**: Moves up one level to the parent directory (`/home/bhagath/ev4`).
* **cd ~**: Jumps directly to the current user's **Home** directory (`/home/bhagath`).
* **cd /**: Moves to the **Root** directory, the very top of the Linux hierarchy.
* **ls -l**: Lists files in the root directory with detailed information (permissions, size, owner).
* **cd media**: Moves into the `/media` folder (used for external drives).
* **cd**: Without arguments, this command defaults to taking the user back to their **Home** directory.
* **pwd**: Confirms I am back at `/home/bhagath`.
* **cd media**: This results in an **error** because there is no folder named `media` inside my home directory.
* **cd /media**: Success. The forward slash indicates an **absolute path**, starting from the root.
* **ls -l**: Displays long-format details of the contents in `/media`.
* **ls -al**: Shows **all** files, including hidden ones (those starting with a dot), in a detailed list.

---

## 3. File and Directory Manipulation
Managing file lifecycles and directory contents.

* **cd ~/ev4/19**: Uses the tilde shortcut to jump straight to my roll number folder.
* **mkdir emptydummy**: Creates a new, empty directory.
* **mkdir dummy**: Creates another directory.
* **cd dummy**: Enters the `dummy` folder.
* **touch file1**: Creates an empty file named `file1`.
* **touch file2**: Creates an empty file named `file2`.
* **ls -l**: Lists the two new files and their default permissions.
* **rm -i file2**: **Interactive Remove**: The system prompts for confirmation before deleting `file2`.
* **ls -l**: Confirms `file2` has been removed.
* **cd ..**: Returns to the parent folder.
* **rm emptydummy**: **Error**: The `rm` command is for files; it cannot remove directories without specific flags.
* **rmdir emptydummy**: Successfully removes the directory because it is empty.
* **rmdir dummy**: **Error**: `rmdir` fails because the directory `dummy` is not empty (it contains `file1`).
* **rm -r dummy**: **Recursive Remove**: Deletes the `dummy` folder and all its contents (files and subfolders) completely.

---

## 4. Working with Text and Redirection
Using `cat` and `grep` for file creation and manipulation.

* **cat > file1.txt**: Creates `file1.txt` and allows direct text input. (Input: *My first line* + CTRL+D).
* **cat > file2.txt**: Creates `file2.txt`. (Input: *Hello Second line* + CTRL+D).
* **cat > file3.txt**: Creates `file3.txt`. (Input: *Hello line* + CTRL+D).
* **cat file1.txt file2.txt > file_combined.txt**: **Redirection**: Concatenates file1 and file2 into a new file. The `>` symbol overwrites any existing data.
* **cat file_combined.txt**: Displays the merged text. Typing `file_c` and pressing **Tab** uses autocomplete to finish the filename.
* **cat file3.txt >> file_combined.txt**: **Append**: Adds the content of file3 to the end of the combined file without erasing the previous content.
* **grep -i hello file***: Searches for the string "hello" in all files starting with "file". The `-i` flag makes the search case-insensitive.
* **cp file1.txt ~/ev4**: Copies `file1.txt` into the parent `ev4` folder.
* **mv file_combined.txt combined**: **Renames** the file from `file_combined.txt` to `combined`.

---

## 5. Permissions (chmod)
Permissions are controlled using Symbolic (u, g, o) or Numeric (r=4, w=2, x=1) modes.



* **chmod u+x combined**: Adds **Execute** (x) permission specifically for the **User** (owner).
* **chmod g-r combined**: Removes **Read** (r) permission from the **Group**.
* **chmod 777 combined**: Grants full **Read, Write, and Execute** permissions to the User, Group, and Others (Numeric 7 = 4+2+1).

> **Permission Reference for Directories:**
> - **r**: List files (`ls`)
> - **w**: Create/Delete files
> - **x**: Enter directory (`cd`)

---

## 6. User Management & Communication
Administrative tasks requiring `sudo` (SuperUser Do) privileges.

* **sudo useradd alice**: Creates a new user account named `alice`.
* **sudo passwd alice**: Sets or updates the login password for `alice`.
* **sudo userdel alice**: Deletes the user `alice` from the system.
* **write alice**: Sends a real-time message to `alice`'s terminal session (requires both users to be logged in).
* **mesg n**: Blocks other users from sending `write` messages to your terminal.
* **mesg y**: Re-enables the receipt of incoming messages.
