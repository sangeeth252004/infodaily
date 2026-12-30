---
title: "How to Fix 'npm ERR! code EACCES' Permission Error During Node.js Global Installation"
date: "2026-12-30T04:58:59.010Z"
slug: "how-to-fix-npm-err-code-eacces-permission-error-during-node-js-global-installation"
type: "how-to"
description: "Learn how to permanently fix the npm ERR! code EACCES permission error when installing Node.js packages globally on macOS, Linux, and Windows."
keywords: "npm ERR code EACCES, permission error npm, fix npm EACCES, node js global installation error, change npm default directory"
---

## Problem Explanation

When working with Node.js, developers frequently need to install packages globally using the `-g` or `--global` flag so that command-line tools are available system-wide. However, this common workflow often grinds to a halt when the terminal outputs a frustrating block of red text. 

The issue manifests as the `npm ERR! code EACCES` error, usually accompanied by a message stating that the system lacks the necessary permissions to write files to the default Node directory. 

A typical error log looks like this:

```bash
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/some-package
npm ERR! errno -13
npm ERR! ESCOUT; missing permission
npm ERR! 
npm ERR! Please try running this command again as root/administrator.
```

When users encounter this issue, they cannot install essential command-line interfaces (CLIs) like `create-react-app`, `typescript`, or `nodemon` globally, blocking their development workflow.

## Why It Happens

The root cause of the `npm ERR! code EACCES` error is a mismatch between user permissions and system-level directory permissions. 

When Node.js is installed using the default installer on macOS or Linux, the global directory (`/usr/local/lib/node_modules` or a similar system path) is owned by the root system administrator. However, developers typically run terminal commands under a standard, non-privileged user account for security reasons. 

When npm attempts to write new files into a system directory that requires root privileges, the operating system blocks the write operation to protect system integrity. This triggers the `EACCES` (Error ACCess) code. 

While some troubleshooting guides suggest using `sudo npm install -g <package>` to bypass this restriction, this is widely considered a bad practice. Running npm with `sudo` changes file ownership, creates security vulnerabilities, and leads to permission complications down the road. The proper fix involves either changing npm's default directory to a folder owned by the current user or using a Node version manager.

## Step-by-Step Solution

### Step 1: Check Your Current Node and npm Setup
Before making any changes, verify your environment to ensure you understand where npm is currently trying to install global packages. Open your terminal and run the following command:

```bash
npm config get prefix
```

On macOS or Linux, this usually returns `/usr/local`. This output indicates that global packages are targeted at system-protected directories, which explains the permission errors.

### Step 2: Create a Directory for Global Installations
To avoid needing root privileges, create a dedicated directory for global npm packages within your user home directory. Open your terminal and run:

```bash
mkdir ~/.npm-global
```

This command creates a hidden directory named `.npm-global` right inside your home folder (`~`), which is fully owned and controlled by your current user account.

### Step 3: Configure npm to Use the New Directory
Next, instruct npm to use this newly created directory as the default path for all future global installations. Run the following command in your terminal:

```bash
npm config set prefix '~/.npm-global'
```

This updates your local npm configuration file (usually located at `~/.npmrc`) to point to your user-owned directory instead of the system directory.

### Step 4: Update Your Environment Variables
For your operating system to recognize commands installed in this new directory, you must update your shell configuration file. 

Open your profile file in a text editor. Depending on your shell (Bash or Zsh), this will be `~/.bashrc`, `~/.bash_profile`, or `~/.zshrc`. For example, if you use Zsh on macOS, open the file:

```bash
nano ~/.zshrc
```

Scroll to the very bottom of the file and add the following line to update your `PATH` environment variable:

```bash
export PATH=~/.npm-global/bin:$PATH
```

Save and close the file (in nano, press `Ctrl+O`, `Enter`, then `Ctrl+X`).

### Step 5: Refresh Your Terminal Session
For the system to register the updated `PATH` variable, you need to reload your shell configuration. Run the following command:

```bash
source ~/.zshrc
```
*(Note: Replace `.zshrc` with `.bashrc` or `.bash_profile` depending on which file you modified in the previous step).*

### Step 6: Test the New Configuration
To ensure everything is working correctly, try installing a package globally without using `sudo`. For example, try installing `jshint` or `typescript`:

```bash
npm install -g typescript
```

The installation should complete successfully without throwing any `EACCES` permission errors. You can verify the installation by checking the version:

```bash
tsc -v
```

## Common Mistakes

The most common mistake developers make when encountering this error is prefixing their installation command with `sudo` (e.g., `sudo npm install -g package-name`). While `sudo npm` forces the installation to succeed by temporarily granting root privileges, it creates severe permission ownership issues. Files written by `sudo` belong to the root user, which causes subsequent non-root npm updates or installations to fail with even more complex permission bugs.

Another frequent mistake is editing the system environment variables incorrectly. Typing a typo into the `PATH` export statement can temporarily break terminal commands, requiring the user to reopen the configuration file and fix the path string.

## Prevention Tips

To prevent permission errors from ever returning, adopt the best practice of never using `sudo` with npm commands. Managing global packages inside a user-owned directory, as outlined in the steps above, isolates Node packages from system files and ensures smooth updates.

Alternatively, consider using a Node version manager such as **nvm** (Node Version Manager). Nvm installs Node.js and npm entirely within your user directory by default, completely sidestepping system-level permission issues without requiring manual directory reconfiguration. Using a version manager also makes it effortless to switch between different Node versions on the same machine.