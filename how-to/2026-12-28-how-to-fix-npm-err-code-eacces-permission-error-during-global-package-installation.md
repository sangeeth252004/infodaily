---
title: "How to Fix 'npm ERR! code EACCES' Permission Error During Global Package Installation"
date: "2026-12-28T13:55:24.696Z"
slug: "how-to-fix-npm-err-code-eacces-permission-error-during-global-package-installation"
type: "how-to"
description: "Learn how to fix the npm ERR! code EACCES permission error when installing global packages. Step-by-step troubleshooting guide for Node.js developers."
keywords: "npm ERR! code EACCES, permission error npm, fix npm EACCES, npm install global permission denied, change npm default directory"
---

## Problem Explanation

When working with Node.js and attempting to install a package globally using the `-g` flag (for example, `npm install -g typescript` or `npm install -g create-react-app`), developers frequently run into a frustrating roadblock. Instead of a successful installation, the terminal abruptly stops and outputs a dense block of error logs starting with `npm ERR! code EACCES`. 

Users typically see an error message that looks similar to this:

```text
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/<package-name>
npm ERR! errno -13
npm ERR! access denied: an attempt was made to access a path where it does not have access
```

This error halts the installation process entirely, preventing you from adding essential command-line tools to your development environment. It is one of the most common onboarding hurdles for developers transitioning into Node.js development, particularly on macOS and Linux operating systems.

## Why It Happens

The root cause of the `EACCES` error is a system permissions mismatch. By default, Node.js and npm install global packages into a system-level directory (typically `/usr/local/lib/node_modules/` on Unix-based systems). Writing files to this protected directory requires root or administrator privileges. 

However, running the `npm install` command as a standard user—which is the recommended security best practice—means your user account lacks the write permissions required to modify that system folder. When npm attempts to create the directory for the new package and fails due to insufficient permissions, it throws the `EACCES` (Error Access) code. 

## Step-by-Step Solution

While a quick search might suggest using `sudo npm install -g`, doing so introduces severe security risks and file ownership complications. Instead, the industry-standard approach is to change the default directory where npm stores global packages to a directory that your local user account naturally controls.

### Step 1: Create a Directory for Global Installations
Open your terminal and create a dedicated directory for your global npm packages within your home directory. Run the following command:

```bash
mkdir ~/.npm-global
```

### Step 2: Configure npm to Use the New Directory
Next, you need to instruct npm to point to this newly created directory instead of the system-protected default path. Update your npm configuration by running:

```bash
npm config set prefix '~/.npm-global'
```

### Step 3: Update Your Environment Variables
To ensure your terminal can find the executables installed in your new global directory, you must update your shell's configuration file (such as `.bashrc`, `.zshrc`, or `.profile`). Open your profile file in a text editor or append the path directly via the command line. 

If you are using Zsh (the default on modern macOS), run:

```bash
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.zshrc
```

If you are using Bash, run:

```bash
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bash_profile
```

### Step 4: Refresh Your Terminal Session
For the changes to take effect, you must reload your shell profile. Run the following command to apply the updates immediately:

```bash
source ~/.zshrc
```
*(Note: Replace `.zshrc` with `.bash_profile` or `.bashrc` depending on the shell you use).*

### Step 5: Test the Configuration
Verify that the fix was successful by attempting to install a package globally without using `sudo`. For example, try installing an npm checker utility:

```bash
npm install -g npm-check-updates
```

The installation should complete successfully without triggering any `EACCES` errors.

## Common Mistakes

The most critical and widespread mistake developers make when encountering the `EACCES` error is prefixing their command with `sudo` (e.g., `sudo npm install -g <package>`). While `sudo npm install` bypasses the permission wall by forcing the installation as the root user, it permanently messes up file ownership inside your hidden `.npm` directory. This creates a cascade of deeper permission issues down the line, often causing future package updates or installations to fail silently or throw cryptic permission errors.

Another common mistake is updating the environment PATH variable without restarting the terminal or running the `source` command. If you skip this step, your terminal will continue looking in the old system directories, leading you to believe the configuration failed when it simply hasn't loaded yet.

## Prevention Tips

To avoid running into permission issues on future machines or fresh development environments, adopt a Node Version Manager (NVM) right from the start. Tools like NVM (`nvm`) allow you to install Node.js and npm entirely within your user directory rather than system-wide. Because NVM installs Node inside your home folder, global packages automatically inherit your user permissions, completely bypassing the `EACCES` error vector without requiring manual directory reconfiguration.

Additionally, make it a habit to audit your global packages periodically. Keeping your development environment clean minimizes the need to run frantic global installations, ensuring your local setup remains secure, stable, and error-free.