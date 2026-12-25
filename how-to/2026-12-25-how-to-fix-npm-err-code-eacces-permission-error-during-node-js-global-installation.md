---
title: "How to Fix 'npm ERR! code EACCES' Permission Error During Node.js Global Installation"
date: "2026-12-25T04:41:41.442Z"
slug: "how-to-fix-npm-err-code-eacces-permission-error-during-node-js-global-installation"
type: "how-to"
description: "Learn how to permanently fix the npm EACCES permission error when installing global Node.js packages. Follow this step-by-step guide for a safe and clean solution."
keywords: "npm ERR code EACCES, fix npm permission error, Node.js global installation error, change npm default directory, npm access denied"
---

## Problem Explanation

If you have spent any time working with Node.js, chances are you have run smack into a frustrating wall of red terminal text ending with `npm ERR! code EACCES`. This dreaded error typically rears its head the moment you try to install a package globally using the `-g` flag, such as running `npm install -g create-react-app` or `npm install -g typescript`. 

Instead of a successful installation, your terminal fills with a wall of text that looks something like this:

```text
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/some-package
npm ERR! errno -13
npm ERR! 
npm ERR! your system administrator might need to fix it
npm ERR! EACCES: permission denied, mkdir '/usr/local/lib/node_modules/some-package'
```

When you see this, Node.js is attempting to write files into a system-owned directory (usually `/usr/local/` on macOS and Linux, or `C:\Program Files\nodejs\` on Windows), but your current user account does not have the necessary administrative privileges to write files there. 

## Why It Happens

The root cause of the `EACCES` error comes down to user permissions and security design. When Node.js is installed using the standard official installers, the default global installation directory is set to a protected system location. This is actually a security feature designed to prevent arbitrary scripts from modifying critical system files without explicit authorization.

However, when you run an `npm install -g` command, you are typically running it as a standard user, not as the system administrator or root user. Because your user account lacks write access to that specific system folder, npm throws an `EACCES` (Error ACCess) denied message. Understanding this helps clarify why quick-fix workarounds like `sudo` can sometimes cause even deeper headaches down the road.

## Step-by-Step Solution

While you might be tempted to slap a `sudo` in front of your command, that is generally considered a bad practice because it can mess up file ownership for future updates. Instead, the cleanest and safest way to fix this is to change npm's default directory to a hidden directory inside your home folder. 

### Step 1: Create a Directory for Global Installations
First, open your terminal and create a dedicated directory for your global npm packages within your user home directory. Run the following command:

```bash
mkdir ~/.npm-global
```

### Step 2: Configure npm to Use the New Directory
Next, tell the npm configuration engine to point to your newly created directory instead of the restricted system folders. Execute this command in your terminal:

```bash
npm config set prefix '~/.npm-global'
```

### Step 3: Update Your Environment Profile
Now you need to let your system (and your shell) know where to find the executables for the packages you install globally. Open your profile configuration file in a text editor. Depending on whether you use Bash or Zsh (Zsh is the default on modern macOS), this file will be `.bashrc`, `.bash_profile`, or `.zshrc`. 

For Zsh users, open the file with:
```bash
nano ~/.zshrc
```

### Step 4: Add the PATH Variable
Scroll to the very bottom of the file you opened in the previous step and add the following line to append your new global directory to your system's `PATH` environment variable:

```bash
export PATH=~/.npm-global/bin:$PATH
```

Save the file and exit the text editor (if using Nano, press `Ctrl + O`, `Enter`, then `Ctrl + X`).

### Step 5: Refresh Your Terminal Session
To apply the changes you just made to your profile configuration, reload your shell session by running the source command:

```bash
source ~/.zshrc
```
*(Note: Replace `.zshrc` with `.bashrc` or `.bash_profile` if you are using Bash).*

### Step 6: Test the Configuration
To verify that everything is working properly and that the permission issue is completely gone, try installing a small global package without using `sudo`:

```bash
npm install -g nodemon
```

If the installation completes successfully without throwing any `EACCES` errors, your fix was successful!

## Common Mistakes

The most common mistake developers make when encountering the `EACCES` error is blindly using `sudo` to bypass the permission wall, running commands like `sudo npm install -g <package>`. While this forces the installation to succeed by granting root privileges, it permanently alters file ownership in your global node modules folder. This means future updates or uninstalls run as a standard user will fail, and it can expose your system to security risks if a malicious package executes installation scripts with root access.

Another frequent mistake is forgetting to reload the terminal profile (`source ~/.zshrc` or restarting the terminal window) after changing the npm configuration prefix. If you skip this step, your system will not know where to look for the newly installed global binaries, leading to "command not found" errors even when packages install successfully.

## Prevention Tips

To prevent permission errors from popping up again in the future, consider using a Node Version Manager (like `nvm`) rather than the official direct installer from the Node.js website. NVM installs Node.js and npm entirely within your user directory, completely bypassing system-level permission issues without requiring manual configuration adjustments.

If you stick with the standard installation method, always remember to avoid using `sudo` with npm commands. Adopting a user-directory workflow keeps your development environment clean, secure, and entirely self-contained within your user profile.