---
title: "How to Fix 'npm ERR! code EACCES' Permission Error on macOS and Linux"
date: "2026-12-19T03:54:21.372Z"
slug: "how-to-fix-npm-err-code-eacces-permission-error-on-macos-and-linux"
type: "how-to"
description: "Learn how to permanently fix the npm ERR! code EACCES permission error on macOS and Linux with this step-by-step technical guide."
keywords: "npm ERR code EACCES, npm permission error, fix npm permissions macOS Linux, change npm default directory, nvm node version manager"
---

## Problem Explanation

When working with Node.js and the Node Package Manager (npm) on macOS or Linux, you will occasionally run into a frustrating roadblock known as the `EACCES` permission error. This error typically occurs when you attempt to install a Node package globally using a command like `npm install -g <package-name>`. 

Instead of a successful installation, your terminal outputs a wall of red text ending with an explicit failure notice:

```bash
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/<package-name>
npm ERR! errno -13
npm ERR! EACCES: permission denied, mkdir '/usr/local/lib/node_modules/<package-name>'
```

When you see this, npm is trying to write files into a system-owned directory (such as `/usr/local/lib/node_modules`) but lacks the necessary write permissions to do so. Your user account is restricted from altering system directories without elevated privileges, halting your workflow entirely.

## Why It Happens

The root cause of the `EACCES` error lies in how Node.js and npm are initially installed on your system. If you installed Node.js using the standard installer from the official website on macOS, or via your Linux distribution's package manager (`apt`, `yum`, etc.), the default global installation directory is set to a system-level folder like `/usr/local`. 

On Unix-based operating systems, standard user accounts do not have write access to system directories by default. This is a crucial security feature designed to prevent unauthorized software from modifying core system files. However, because npm tries to drop global packages directly into these protected system folders, the operating system blocks the operation and throws the `EACCES` (Error Access) denial. 

## Step-by-Step Solution

There are two primary ways to fix this issue: changing npm's default directory to a folder you own, or using a Node Version Manager. The recommended approach to avoid security risks is changing the default directory or using a version manager. Here is how to implement the directory change method.

### Step 1: Back Up Your Current Global Packages (Optional)
If you already have global packages installed that you need to keep, make a note of them. Run the following command to list your currently installed global packages so you can reinstall them later:
```bash
npm list -g --depth=0
```

### Step 2: Create a Directory for Global Installations
Create a new directory for your global packages within your home directory. This ensures that your user account has complete ownership and write permissions without needing administrative access. Run this command in your terminal:
```bash
mkdir ~/.npm-global
```

### Step 3: Configure npm to Use the New Directory
Tell the npm configuration system to point to your newly created directory for all future global installations. Execute the following command:
```bash
npm config set prefix '~/.npm-global'
```

### Step 4: Update Your Profile Environment Variables
You need to inform your shell where to find the binaries for the packages you install globally. Open your profile file in a text editor. 

If you are on modern macOS (Catalina or later) or a Linux distribution using Zsh, open `~/.zshrc`:
```bash
nano ~/.zshrc
```
If you are using Bash, open `~/.bashrc` (or `~/.bash_profile` on older macOS systems):
```bash
nano ~/.bashrc
```

Add the following line to the very end of the file:
```bash
export PATH=~/.npm-global/bin:$PATH
```
Save the file and exit the editor (in nano, press `Ctrl+O`, `Enter`, then `Ctrl+X`).

### Step 5: Refresh Your Terminal Environment
To apply the changes you just made to your profile configuration, reload your shell configuration file by running:
```bash
source ~/.zshrc
```
*(Note: Replace `.zshrc` with `.bashrc` or `.bash_profile` depending on which file you edited in the previous step).*

### Step 6: Test the New Configuration
Verify that the fix worked by installing a common global package without using `sudo`. For example, try installing `create-react-app` or `typescript`:
```bash
npm install -g typescript
```
If the installation completes successfully without throwing an `EACCES` error, your permissions are properly configured.

## Common Mistakes

The most common mistake developers make when encountering this error is prefixing the install command with `sudo`, running `sudo npm install -g <package>`. While `sudo npm install -g` forces the installation to succeed by bypassing system restrictions using root privileges, it is a dangerous anti-pattern. 

Running npm with `sudo` changes file ownership of generated files in your local cache and project directories to the `root` user. This creates severe downstream permission conflicts, leading to even more complex `EACCES` errors later when you attempt to run regular, non-privileged npm commands. Always avoid using `sudo` with npm.

Another frequent mistake is editing the profile configuration file (`.zshrc` or `.bashrc`) but forgetting to run the `source` command or restart the terminal window, leading to confusion when the system still cannot locate the newly installed global binaries.

## Prevention Tips

To prevent permission errors from ever happening again on future development machines or server setups, abandon system-wide Node installations entirely. Instead, adopt the industry best practice of using a Node Version Manager, such as `nvm` (Node Version Manager) or `fnm` (Fast Node Manager).

A version manager installs Node.js and npm entirely within your user home directory (typically under `~/.nvm`). Because the entire Node environment lives inside user-owned space, global packages install cleanly without ever touching protected system directories, completely eliminating `EACCES` errors without requiring manual directory reconfiguration. 

To install `nvm`, use the official installation script:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```
Once installed, you can safely manage Node versions and global packages without administrative privileges, ensuring a smooth development workflow across all your macOS and Linux environments.