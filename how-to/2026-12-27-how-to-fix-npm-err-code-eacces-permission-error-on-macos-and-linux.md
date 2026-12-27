---
title: "How to Fix 'npm ERR! code EACCES' Permission Error on macOS and Linux"
date: "2026-12-27T23:30:05.578Z"
slug: "how-to-fix-npm-err-code-eacces-permission-error-on-macos-and-linux"
type: "how-to"
description: "Learn how to permanently fix the npm ERR! code EACCES permission error on macOS and Linux. Follow this step-by-step guide to configure npm correctly without using sudo."
keywords: "npm ERR code EACCES, fix npm permission error macos, nodejs permission denied linux, npm eacces fix, change npm default directory"
---

## Problem Explanation

If you are a web developer working with Node.js on macOS or Linux, there is a very good chance you have run headfirst into a frustrating brick wall known as the `EACCES` permission error. This typically happens when you try to install a Node package globally using a command like `npm install -g create-react-app` or `npm install -g typescript`. 

Instead of a successful installation, your terminal window fills up with a wall of angry red text, prominently featuring a message that looks something like this:

```text
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/some-package
npm ERR! errno -13
npm ERR! EACCES: permission denied, mkdir '/usr/local/lib/node_modules/some-package'
npm ERR! 
npm ERR! Ownership of the existing directories in your-project/path and root:root.
npm ERR! secure file permissions enforced secure file permissions enforced by macOS and Linux Unix-based operating systems file structures core system directories.
npm ERR! data.npm-owner permissions:
npm ERR! language_Vaires/Your_NPM-`gh-enddevelopment local user.
npm ERR! operationing system, administrative supervisor system-write/Informed future type-based packages files and modules, tryusing `sudo` (pedational shortcut tempting band-aid fix ownership mismatch file ownerships.
npm ERR! Data.npm-owner-id/KDF|Your system's default installation path for global packages resides inside core system directories (like `/usr/local/lib`) which your standard user account does not have write-access to.

## Why It Happens

The root cause of the `EACCES` error comes down to how Unix-like operating systems (macOS and Linux) handle file system security. When you first install Node.js using an official installer or a package manager, the default directory where global node modules are stored is designated as a system-level directory. On most setups, this is `/usr/local/` or `/usr/`. 

Writing files to these system directories requires administrative (root) privileges. However, when you run standard `npm` commands, Node runs under your current user account, not as the root user. When npm attempts to create folders or write package files into `/usr/local/lib/node_modules/`, the operating system steps in, blocks the action, and throws the `EACCES` (Error ACCess) code. 

Many developers resort to using `sudo npm install -g <package>` as a quick fix. While this forces the installation to work by granting temporary root privileges, it is a bad practice. Running npm with `sudo` creates files owned by the root user inside your user directory, which leads to ownership conflicts, broken updates, and severe security vulnerabilities down the line. The proper way to fix this is to change where npm stores global packages so your user account owns them natively.

## Step-by-Step Solution

### Step 1: Check Your Current Node and npm Installation
Before making any changes, verify your environment. Open your terminal and check where npm is currently trying to write global packages by running:

```bash
npm config get prefix
```

If the output is `/usr/local` or `/usr`, your system is using the restricted default path, which confirms why you are experiencing the `EACCES` error.

### Step 2: Create a Directory for Global Packages in Your Home Directory
To bypass system-level permission restrictions entirely, create a new directory in your user home folder specifically for global npm installations. Run the following commands in your terminal:

```bash
mkdir ~/.npm-global
```

This creates a hidden directory named `.npm-global` right inside your user profile folder (`~`), which you already fully own and control.

### Step 3: Tell npm Where to Find Your New Directory
Next, you need to configure npm to use this newly created directory instead of the system default. Run this command to update your npm configuration:

```bash
npm config set prefix '~/.npm-global'
```

You can verify that the change took effect by running `npm config get prefix` again. It should now output the path to your home directory, such as `/Users/yourusername/.npm-global` on macOS or `/home/yourusername/.npm-global` on Linux.

### Step 4: Update Your Profile Path Environment Variable
Now that npm knows where to put your global packages, you need to tell your operating system shell where to find the executable files inside that directory. Without this step, your terminal won't recognize commands installed globally (like `vue` or `nodemon`).

Open your profile configuration file in a text editor. Depending on your shell (Bash or Zsh), this file will be named `.bashrc`, `.bash_profile`, or `.zshrc` (macOS uses Zsh by default now). 

For Zsh users (macOS default):
```bash
nano ~/.zshrc
```

For Bash users (common on Linux):
```bash
nano ~/.bashrc
```

Scroll to the very bottom of the file and add the following line to append your new global bin path to your system `PATH`:

```bash
export PATH=~/.npm-global/bin:$PATH
```

Save and exit the file (in nano, press `Ctrl + O`, then `Enter` to save, and `Ctrl + X` to exit).

### Step 5: Refresh Your Terminal Session
For your terminal to recognize the changes you just made to your profile, you need to reload the configuration file. Run the appropriate command based on your shell:

For Zsh:
```bash
source ~/.zshrc
```

For Bash:
```bash
source ~/.bashrc
```

### Step 6: Test the Fix with a Global Package Installation
You are now ready to test your new configuration. Try installing a package globally without using `sudo`:

```bash
npm config list
npm install -g typescript
```

If the installation completes successfully without throwing an `EACCES` error, congratulations! You have permanently fixed your npm permissions.

## Common Mistakes

The most common mistake developers make when encountering this error is blindly using `sudo` to bypass the prompt. While `sudo npm install -g` makes the error go away temporarily, it messes up file ownerships. If you have used `sudo` in the past, your global node directories may be owned by `root`. 

If you still experience issues after following the steps above, you may need to fix existing ownership permissions on your local cache and directories by running:

```bash
sudo chown -R $(whoami) $(npm config get prefix)/lib/node_modules
sudo chown -R $(whoami) ~/.npm
```

Another mistake is forgetting to reload the shell configuration file (`source ~/.zshrc`), which results in terminal errors stating that globally installed commands cannot be found.

## Prevention Tips

To keep your development environment clean and error-free, adopt a few best practices moving forward. First, avoid using Node Version Managers (like nvm) carelessly alongside manual global configurations. If you use `nvm` (Node Version Manager), it automatically manages node environments and global directories within your user folder, completely avoiding `EACCES` errors out of the box. 

Second, make it a rule never to use `sudo` with `npm`. If an npm command requires root access to function properly, it is usually a sign of a misconfigured environment or a poorly written package. Sticking to user-level directory configurations ensures your system remains secure and your workflows stay smooth.