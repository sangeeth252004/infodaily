---
title: "How to Fix 'npm install' Fails with EACCES Error"
date: "2026-12-17T19:31:02.099Z"
slug: "how-to-fix-npm-install-fails-with-eacces-error"
type: "how-to"
description: "A technical guide to resolving the npm EACCES permission error during package installations on macOS and Linux systems."
keywords: "npm install, EACCES error, permission denied, node.js, fix npm permissions, nvm"
---

## Problem Explanation

When running package management commands in Node.js environments, developers frequently encounter the frustrating `EACCES: permission denied` error. This specific failure typically presents itself when executing an `npm install` command—either locally within a project directory or globally using the `-g` flag. 

In the terminal, the error output typically resembles the following block:

```bash
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/some-package
npm ERR! errno -13
npm ERR! EACCES: permission denied, mkdir '/usr/local/lib/node_modules/some-package'
npm ERR! 
npm ERR! Version npm 8.19.2
npm ERR! EACCES: permission denied, cache
```

When this occurs, the installation process halts completely. No files are written to the target directory, leaving developers unable to build, test, or deploy their Node.js applications until the underlying access control barrier is removed.

## Why It Happens

The root cause of the `EACCES` error is a mismatch in file system permissions. This almost exclusively happens on Unix-like operating systems (macOS and Linux) when Node.js and npm are installed via the default system installers or package managers like Homebrew or Aptitude. 

By default, these system installers place global Node packages and system directories (such as `/usr/local/lib/node_modules`) under the ownership of the `root` superuser. However, everyday development work is executed under a standard, non-privileged user account. 

When npm attempts to write files, create cache directories, or modify global modules inside these protected system directories, the operating system blocks the operation for security reasons, resulting in the permission denied (`EACCES`) exit code.

## Step-by-Step Solution

To resolve the `EACCES` error permanently and securely, follow these specific technical steps.

### Step 1: Avoid Using 'sudo'
Never prefix your installation commands with `sudo` (e.g., `sudo npm install -g package`). While `sudo npm install` bypasses the permission check by granting root access, it creates severe security vulnerabilities, corrupts file ownership inside your user home directory, and leads to harder-to-debug permission issues down the line.

### Step 2: Check Current Node and npm Ownership
Verify who currently owns the global npm directories by running the following diagnostic command in your terminal:

```bash
ls -la $(npm config get prefix)
```

If the output lists `root` as the owner for directories like `lib`, `bin`, or `share`, you need to change ownership to your current user account.

### Step 3: Change npm's Default Directory to Another Directory
The safest and officially recommended approach by the npm team is to change the default directory for global packages to a directory inside your home directory. This completely bypasses the need for root privileges.

First, create a directory for global installations:
```bash
mkdir ~/.npm-global
```

Next, configure npm to use the new directory path:
```bash
npm config set prefix '~/.npm-global'
```

### Step 4: Update Your Environment Variables
Open your profile configuration file (typically `~/.bashrc`, `~/.zshrc`, or `~/.bash_profile` depending on your shell) using a text editor:

```bash
nano ~/.zshrc
```

Add the following line to the end of the file to ensure your system knows where to find globally installed binaries:
```bash
export PATH=~/.npm-global/bin:$PATH
```

Save the file and refresh your terminal session to apply the changes:
```bash
source ~/.zshrc
```

### Step 5: Fix Permissions for Existing Directories (Alternative)
If you prefer not to change the npm prefix and must keep the default system directories, you can safely change the ownership of the existing npm cache and node_modules directories to your current user:

```bash
sudo chown -R $(whoami) $(npm config get prefix)/lib/node_modules
sudo chown -R $(whoami) ~/.npm
sudo chown -R $(whoami) ~/.config
```

*Note: This is the only acceptable context for using `sudo` in relation to npm, as it restores proper user ownership rather than forcing root operations.*

### Step 6: Use a Node Version Manager (Recommended)
For the most robust long-term development environment, uninstall your system-wide Node.js installation and use a Node Version Manager like `nvm`. Nvm installs Node.js entirely within your user home directory (`~/.nvm`), which entirely prevents `EACCES` permission errors without requiring any manual configuration tweaks.

Install `nvm` via curl:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
```

Then, install your desired Node version:
```bash
node install --lts
node use --lts
```

## Common Mistakes

A frequent mistake developers make when encountering the `EACCES` error is blindly copying and pasting `sudo npm install` from outdated forum posts. While this forces the package to install, it forces subsequent local updates to also require `sudo`, ultimately messing up file ownership and breaking automatic updates. 

Another common error is changing the file permissions of the entire root system directory (`/usr/local`) instead of targeting strictly the `node_modules` or npm cache subdirectories. Modifying root system permissions broadly compromises the security integrity of the entire operating system.

## Prevention Tips

To prevent `EACCES` errors from ever returning to your workflow, adopt modern Node.js management best practices. Always use a version manager like `nvm`, `fnm`, or `asdf` rather than relying on official system-wide binary installers. 

Additionally, avoid running standard project-level `npm install` commands with elevated privileges. Local project dependencies (installed without the `-g` flag) should always write directly to the project's local `node_modules` folder, which should be owned entirely by your standard user account. If a local `node_modules` folder throws an `EACCES` error, check your project directory ownership using `ls -la` and rectify it with a quick `chown` command before proceeding.