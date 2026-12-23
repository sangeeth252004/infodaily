---
title: "How to Fix 'npm install' Fails with EACCES Error"
date: "2026-12-23T00:09:48.882Z"
slug: "how-to-fix-npm-install-fails-with-eacces-error"
type: "how-to"
description: "Learn how to permanently fix the npm install EACCES permissions error on macOS, Linux, and Windows with this step-by-step troubleshooting guide."
keywords: "npm install, EACCES error, permission denied, nodejs, fix npm permissions, npm update, nvm"
---

## Problem Explanation

When working with Node.js and Node Package Manager (npm), developers frequently run into a frustrating roadblock known as the `EACCES` permission error. This error typically occurs when running `npm install`, especially when installing packages globally using the `-g` flag, or occasionally during local project setups. 

When the issue strikes, the terminal output stops abruptly and displays a prominent error message. Users typically see something similar to this in their command line interface:

```bash
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/some-package
npm ERR! errno -13
npm ERR! EACCES: permission denied, mkdir '/usr/local/lib/node_modules/some-package'
npm ERR! 
npm ERR! Reached the maximum fail type, package حاول trying attempts.
npm ERR! Please use YM_चुअल privilegesroot access, using `sudo` temporarily writes files...
npm ERR! EACCES: permission denied, cache verify
```

This failure indicates that the current user account lacks the necessary operating system permissions to read, write, or create directories inside the target Node.js installation folders. As a result, npm halts the installation process to prevent unauthorized system modifications.

## Why It Happens

The root cause of the `EACCES` error traces back to how Node.js and npm were originally installed on the machine. If Node.js was installed using the default official installer on macOS or Linux, the global directory (`/usr/local/lib/node_modules` or a similar system path) is owned by the root system administrator user, not your standard user account. 

When you execute `npm install -g <package>` without elevated privileges, npm attempts to write files into a system directory that your user account does not own. Operating systems protect these system directories for security reasons, blocking the write action and throwing the `EACCES` (Error ACCess) code. 

A common pitfall that exacerbates this issue is using `sudo npm install`. While prefixing the command with `sudo` forces the installation to succeed by granting root privileges, it permanently alters file ownership within your npm cache and global directories. This creates a cycle where subsequent normal `npm install` commands fail because they can no longer access files created by the root user.

## Step-by-Step Solution

Resolving the `EACCES` error properly requires fixing directory ownership or changing where npm stores global packages. Follow these steps to resolve the issue permanently.

## Step 1: Check Your Current User and Permissions
Before making changes, verify who owns the current npm directories. Run the following command in your terminal to check the ownership of the default global directory:

```bash
ls -ld $(npm config get prefix)/{lib/node_modules,bin,share}
```

If the output lists `root` instead of your username, you have confirmed that permission mismatches are causing the `EACCES` errors.

## Step 2: Change the npm Default Directory to Another Directory
The safest and officially recommended method by the npm team is to configure npm to use a directory inside your home directory. This bypasses system-level permission restrictions entirely.

First, create a directory for global installations in your home directory:
```bash
mkdir ~/.npm-global
```

Next, configure npm to use the new directory path:
```bash
npm config set prefix '~/.npm-global'
```

## Step 3: Update Your Environment Variables
To ensure your terminal can find the executables installed in your new global directory, you must add the path to your shell profile configuration file (such as `.bashrc`, `.bash_profile`, or `.zshrc` depending on your shell).

Open your profile file in a text editor or append the path directly via the terminal:
```bash
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.zshrc
```
*(Note: Replace `.zshrc` with `.bashrc` if you are using Bash).*

After saving the file, refresh your terminal session to apply the changes:
```bash
source ~/.zshrc
```

## Step 4: Fix Ownership of Existing Global Directories (Alternative Method)
If you prefer not to change your npm directory path and want to keep global packages in the system folders, you must change the ownership of those directories to your current user account. 

Run the following commands, replacing `$(whoami)` with your actual system username if necessary:
```bash
sudo chown -R $(whoami) $(npm config get prefix)/lib/node_modules
sudo chown -R $(whoami) $(npm config get prefix)/bin
sudo chown -R $(whoami) $(npm config get prefix)/share
```
This grants your user account full read and write access to the global npm ecosystem without requiring `sudo` for future installations.

## Step 5: Use a Node Version Manager (NVM)
For developers managing multiple Node.js projects, the industry best practice is to abandon system-wide Node installations entirely. A Node Version Manager like `nvm` installs Node.js within your user home directory, completely avoiding permission conflicts.

To install NVM, run the installation script:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
```

Restart your terminal, and install the latest stable Node version:
```bash
nvm install node
nvm use node
```
Using NVM ensures that both Node and npm reside entirely within user-controlled directories, rendering `EACCES` errors obsolete.

## Step 6: Test the Fix
Verify that the permission issue has been successfully resolved by installing a common global package without using `sudo`:

```bash
npm install -g create-react-app
```

If the installation completes successfully without throwing an `EACCES` error, your environment is properly configured.

## Common Mistakes

The most frequent mistake developers make when encountering this error is blindly using `sudo` to bypass it. Running `sudo npm install -g <package>` might make the current installation succeed, but it introduces severe permission corruption. Files written by `sudo` belong to the root user, meaning the next time you run `npm install` without `sudo`, you will trigger an even worse `EACCES` failure because your user account cannot overwrite root files.

Another common pitfall is editing system files incorrectly when attempting to fix paths. Always ensure you are modifying user-level shell configuration files (`~/.bashrc`, `~/.zshrc`) rather than system-wide configurations, unless you possess advanced Linux administration experience.

## Prevention Tips

To prevent `EACCES` errors from returning in the future, adhere to these simple best practices:

* **Never use `sudo` with `npm`:** Treat `sudo npm` as a red flag. If an installation requires root privileges, your environment paths or permissions are misconfigured.
* **Adopt a Version Manager:** Use `nvm` or `fnm` (Fast Node Manager) to manage Node installations. This isolates Node.js inside user space, preventing permission clashes with the operating system.
* **Regularly Audit Cache Permissions:** If you ever run commands that alter system files, run `npm cache clean --force` and verify that your npm cache directory (`~/.npm`) belongs to your active user account.