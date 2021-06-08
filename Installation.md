You can download the latest binary / executable for your operating system from the project's [repository](https://github.com/H4m5t3r/cses-cli/releases/latest).  

## Linux and macOS

1. Download (or build) the latest binary and rename it as `cses-cli`.  
   `$ mv cses-cli* cses-cli`

2. Move the binary to the correct location and give it the correct permissions.  
   **With sudo access (for all users):**  
   ```
   $ sudo mv cses-cli /usr/local/bin/
   $ sudo chmod 755 /usr/local/bin/cses-cli
   ```
   **Without sudo access (for current user only):**  
   `$ mv cses-cli ~/.local/bin/`  
   (You may need to create the folder first with `$ mkdir ~/.local/bin` and possibly even `$ mkdir ~/.local` before that)  
   `$ chmod +x ~/.local/bin/cses-cli`  

3. Add the installation directory to the path (without sudo only)  
   Add the line `PATH=$PATH:~/.local/bin` to the end of your `~/.bashrc`, `~/.zshrc` (default on macOS) or similar file.

4. Allow apps from anywhere (macOS only, sometimes)  
   On macOS software from unidentified developers may be prevented from opening.  
   In this case you may need to disable the gatekeeper:  
   `$ sudo spctl --master-disable`  
   Now go to *System Preferences* -> *Security & Privacy* and under *Allow apps downloaded from:* select the option *Anywhere*.

You should now be able to use the command `cses-cli` on your command line (you probably need to reload the command line first).

---

## Windows
1. Download (or build) the latest executable and rename it as `cses-cli.exe`  

2. Create the folder `C:\Program Files\cses-cli\` and put the file `cses-cli.exe` inside.  
   The path of the file should now be `C:\Program Files\cses-cli\cses-cli.exe`.

3. Add the utility to your path through the Command Prompt or the PowerShell with the `setx` command.  
   `> setx Path "%Path%;C:\Program Files\cses-cli`  
   (Open the cmd or the shell as Administrator if you want to enable the command `cses-cli` for all users.)

   You can also edit the Path from *Settings* > *System* > *About* > *Advanced system settings* > *Environment Variables...*  
   *User variables* changes the path only for the **current user** and *System Variables* changes the path for **all users** on the computer.

You should now be able to use the command `cses-cli` in the Command Promt or the PowerShell after reopening it.
