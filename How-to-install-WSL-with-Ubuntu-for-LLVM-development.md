Start the Powershell and type:

```PowerShell
wsl --install
```

After reboot enter your username/password and viola, you have your Ubuntu.\
Unfortunately it is on drive C.

## Moving the Linux machine to another drive

If you need it somewhere else, there is a way:

1.  Make a backup for your newly created image (in Powershell):
    ```PowerShell
    wsl --export Ubuntu D:\u.tar
    ```

2.  Delete your original Ubuntu distribution from drive C.
    ```PowerShell
    wsl --unregister Ubuntu
    ```
3.  Create a directory for a new Ubuntu home.
    ```PowerShell
    d:
    mkdir wsl
    cd wsl
    ```
4.  Install Ubuntu in a new location, remove the intermediate file and switch the default user from `root` to the desired name.
    ```PowerShell
    wsl --import Ubuntu D:\wsl\ D:\u.tar
    rm D:\u.tar
    cd $env:USERPROFILE\AppData\Local\Microsoft\WindowsApps
    ubuntu config --default-user <MY ACCOUNT NAME>
    wsl
    ```
5. Profit!

## Memory!

For some reason WSL allocates only 7 GB of RAM for Linux machines.\
LLVM build requires much much more. Let's fix it. 

1.  Shut down the current Ubuntu from Powershell:
    ```PowerShell
    wsl --shutdown
    ```

2.  Edit/create file `$env:USERPROFILE\.wslconfig` (in my case it's in `c:\Users\ak\.wslconfig`).
    There should be:

    ```ini
    [wsl2]
    memory=14GB
    ```
3.  Restart Ubuntu and check memory with `htop`.

Congrats! You have your Ubuntu working on your preferred drive, packed with RAM and game ready.