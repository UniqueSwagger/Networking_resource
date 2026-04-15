# SSH & SFTP File Transfer Guide

## Example Connection

    sftp -P 2369 tawratnibir@172.17.100.25

Explanation:

  Part            Meaning
  --------------- --------------------------------------
  sftp            Secure File Transfer Protocol client
  -P 2369         Port number (uppercase P)
  tawratnibir     Username on remote machine
  172.17.100.25   Remote server IP address

------------------------------------------------------------------------

# 1. Basic SSH Connection

Default port (22):

``` bash
ssh username@ip
```

Custom port:

``` bash
ssh -p 2369 username@ip
```

Example:

``` bash
ssh -p 2369 tawratnibir@172.17.100.25
```

------------------------------------------------------------------------

# 2. Start SFTP Session

``` bash
sftp -P 2369 tawratnibir@172.17.100.25
```

After login you will see:

    sftp>

This is the SFTP interactive shell.

------------------------------------------------------------------------

# 3. Basic SFTP Commands

## List files in remote directory

    ls

## Show current remote directory

    pwd

## Change remote directory

    cd foldername

Example:

    cd Documents

------------------------------------------------------------------------

# 4. Local Machine Commands

These commands start with **l** (local).

## Show local directory

    lpwd

## List local files

    lls

## Change local directory

    lcd /path/to/local/folder

Example:

    lcd ~/Downloads

------------------------------------------------------------------------

# 5. Download Files From Remote

Download a single file:

    get filename

Example:

    get notes.txt

Download and rename:

    get notes.txt newname.txt

------------------------------------------------------------------------

# 6. Download Entire Folder

    get -r foldername

Example:

    get -r Documents

The **-r** flag means recursive copy.

------------------------------------------------------------------------

# 7. Upload Files to Remote

Upload a file:

    put filename

Example:

    put report.pdf

Upload and rename:

    put report.pdf newreport.pdf

------------------------------------------------------------------------

# 8. Upload Entire Directory

    put -r foldername

Example:

    put -r project

------------------------------------------------------------------------

# 9. Remove Files

Delete remote file:

    rm filename

Delete remote directory:

    rmdir foldername

------------------------------------------------------------------------

# 10. Create Remote Directory

    mkdir foldername

Example:

    mkdir backup

------------------------------------------------------------------------

# 11. Exit SFTP

    exit

or

    bye

------------------------------------------------------------------------

# 12. Quick Workflow Example

Connect:

    sftp -P 2369 tawratnibir@172.17.100.25

Change local folder:

    lcd ~/Downloads

Download a file:

    get labreport.pdf

Upload a file:

    put assignment.txt

Download entire directory:

    get -r project_folder

Exit:

    exit

------------------------------------------------------------------------

# 13. Using SCP for File Transfer

Download file:

``` bash
scp -P 2369 username@ip:/path/to/file .
```

Example:

``` bash
scp -P 2369 tawratnibir@172.17.100.25:/home/tawratnibir/file.txt .
```

Upload file:

``` bash
scp -P 2369 file.txt username@ip:/home/username/
```

Example:

``` bash
scp -P 2369 report.pdf tawratnibir@172.17.100.25:/home/tawratnibir/
```

------------------------------------------------------------------------

# 14. Copy Entire Folder with SCP

Download:

``` bash
scp -r -P 2369 username@ip:/home/user/folder .
```

Upload:

``` bash
scp -r -P 2369 folder username@ip:/home/user/
```

------------------------------------------------------------------------

# 15. Check SSH Port Listening (Linux)

    ss -tln

or

    sudo lsof -i -n

------------------------------------------------------------------------

# 16. Find IP Address

Linux:

    ip a

Windows:

    ipconfig

------------------------------------------------------------------------

# 17. Delete Old SSH Host Keys

Linux:

    rm ~/.ssh/known_hosts

Or remove a specific host:

    ssh-keygen -R 172.17.100.25

------------------------------------------------------------------------

# 18. Example Complete File Transfer

Download everything from remote directory:

    get -r *

Or using scp:

``` bash
scp -r -P 2369 tawratnibir@172.17.100.25:/home/tawratnibir/* .
```

------------------------------------------------------------------------

# 19. Useful SSH Tips

Check SSH version:

    ssh -V

Check SSH server status:

    sudo systemctl status ssh

Restart SSH:

    sudo systemctl restart ssh

------------------------------------------------------------------------

# Summary

Main tools:

  Tool    Purpose
  ------- --------------------------------
  ssh     Remote terminal login
  sftp    Secure file transfer
  scp     Direct file copy
  rsync   Efficient file synchronization

Example connection:

    sftp -P 2369 tawratnibir@172.17.100.25
