---
title: "How to Fix 'npm ERR! code EACCES' Permission Error During Global Package Installation"
date: "2026-12-23T20:27:40.057Z"
slug: "how-to-fix-npm-err-code-eacces-permission-error-during-global-package-installation"
type: "how-to"
description: "Learn how to permanently fix the npm ERR! code EACCES permission error when installing global packages. Step-by-step troubleshooting guide for macOS and Linux."
keywords: "npm error code EACCES, npm permission denied, fix npm global install error, npm EACCES solution, nodejs permissions linux macos"
---

## Problem Explanation

When working with Node.js and attempting to install a package globally using the command `npm install -g <package-name>`, you may suddenly encounter a frustrating roadblock. Instead of a successful installation, your terminal outputs a wall of red text ending with a specific failure code. The output typically looks similar to this:

```bash
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/<package-name>
npm ERR! errno -13
npm ERR! EACCES: permission denied, mkdir '/usr/local/lib/node_modules/<package-name>'
npm ERR! 
npm ERR! The operation restricted access-level settings file system directory system folders.
npm ERR! In macOS and Linux operating systems, modifying system-owned directories requires administrative privileges that the current standard user account lacks.
```

This error halts your workflow immediately, preventing you from installing essential command-line tools like create-react-app, typescript, or nodemon globally. The terminal indicates that Node Package Manager lacks the necessary read and write permissions to create directories inside the default system directory where global packages are stored.

## Why It Happens

The root cause of the `EACCES` (Error ACCess) code lies in how Node.js and npm were originally installed on your system, combined with default operating system security policies. 

When you install Node.js using standard system installers on macOS or Linux, the default directory for global packages is set to a system-owned location, usually `/usr/local/lib/node_modules`. Writing to this directory requires root (administrator) privileges. However, executing `npm install -g` runs under your standard, unprivileged user account for security reasons. 

A common pitfall that triggers this is using `sudo npm install -g`. While running the command with `sudo` bypasses the immediate permission barrier, it changes the ownership of files within your `.npm` directory to the `root` user. This creates cascading permission conflicts in the future, meaning subsequent standard npm commands will fail because your regular user account can no longer modify those hidden configuration and cache directories.

## Step-by-Step Solution

The industry-standard and most secure way to fix this issue is to change npm's default global directory to a directory inside your user profile. This eliminates the need for administrative privileges (or `sudo`) entirely.

### Step 1: Create a Directory for Global Installations
Open your terminal and create a new directory for your global packages within your home directory. This directory will be entirely owned by your user account.

```bash
mkdir ~/.npm-global
```

### Step 2: Configure npm to Use the New Directory
Next, inform npm where to find this newly created directory by updating its global configuration setting. Run the following command in your terminal:

```bash
npm config set prefix '~/.npm-global'
```

### Step 3: Update Your Environment Profile
You must now tell your command-line shell where to look for the executables installed in your new global directory. Open your profile configuration file in a text editor. Depending on your shell (Bash or Zsh), this will usually be `.bashrc`, `.bash_profile`, or `.zshrc`. 

For standard macOS (Zsh):
```bash
nano ~/.zshrc
```

For standard Linux (Bash):
```bash
nano ~/.bashrc
```

### Step 4: Add the PATH Environment Variable
Scroll to the very bottom of the open profile file and append the following line to update your system `PATH` variable, ensuring your terminal can locate globally installed binaries:

```bash
export PATH=~/.npm-global/bin:$PATH
```

Save the file and exit the editor (in Nano, press `Ctrl+O`, `Enter`, then `Ctrl+X`).

### Step 5: Refresh Your Terminal Environment
To apply the changes immediately without restarting your computer, source your profile configuration file using the appropriate command for your shell:

For macOS (Zsh):
```bash
source ~/.zshrc
```

For Linux (Bash):
```bash
source ~/.bashrc
```

### Step 6: Test the Configuration
Verify that the fix was successful by attempting to install a package globally without using `sudo`. For example, try installing a popular utility package:

```bash
npm install -g nodemon
```

If the installation completes successfully without throwing an `EACCES` error, your environment is correctly configured.

## Common Mistakes

Many developers attempt to fix the `EACCES` error by using `sudo npm install -g`. While this forces the installation to complete by borrowing administrator privileges, it is a bad practice. Using `sudo` causes npm to write cache and module files with root permissions inside your user home directory. This breaks future package updates and installations, leading to a recurring cycle of permission denied errors that become increasingly difficult to debug.

Another frequent mistake is modifying the permissions of the system directories directly using `sudo chmod -R 777 /usr/local/lib/node_modules`. Altering permissions on core system directories compromises the security of your operating system, leaving your machine vulnerable to malicious scripts that execute with global read/write access. Always prefer changing npm's prefix directory to a user-owned path instead of altering system folder permissions.

## Prevention Tips

To prevent permission errors from resurfacing in the future, avoid running any npm commands with `sudo`. If a command requires root privileges to run, it usually indicates a misconfiguration in your local environment.

Consider using a Node Version Manager (like `nvm`) for managing your Node.js installations. Nvm installs Node.js and its associated global packages entirely within your user home directory by design, completely bypassing system-level permission structures. This eliminates `EACCES` errors entirely, allows you to switch between different Node versions effortlessly, and represents the modern best practice for Node.js development environments.