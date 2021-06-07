You can download the latest binary / executable for your operating system from the project's [repository](https://github.com/H4m5t3r/cses-cli/releases/latest).  

## Linux and macOS

1. Download (or build) the latest binary and rename it as `cses-cli`.  
`$ mv cses-cli* cses-cli`
2. Move the binary to the correct location and give it the correct permissions.  
**With sudo access (for all users):**  
`$ sudo mv cses-cli /usr/local/bin/`  
`$ sudo chmod 755 /usr/local/bin/cses-cli`  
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
Coming soon
