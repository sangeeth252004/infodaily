---
title: "How to Fix 'npm ERR! code EACCES' Permission Error on macOS and Linux"
date: "2026-12-28T04:50:50.857Z"
slug: "how-to-fix-npm-err-code-eacces-permission-error-on-macos-and-linux"
type: "how-to"
description: "Learn how to permanently fix the npm ERR! code EACCES permission error on macOS and Linux. Follow this step-by-step guide to configure Node Version Manager or reset directory permissions safely."
keywords: "npm error EACCES, fix npm permission error, npm EACCES macOS Linux, node js permission denied, npm install error fix"
---

## Problem Explanation

When working with Node.js and the Node Package Manager (npm) on macOS or Linux, developers frequently run into a frustrating roadblock known as the `EACCES` permission error. Typically, this occurs when trying to install a global package using a command like `npm install -g create-react-app` or `npm install -g typescript`. 

Instead of a successful installation, the terminal outputs a wall of red text ending with an explicit failure message. The terminal output usually looks like this:

```bash
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/some-package
npm ERR! errno -13
npm ERR! EACCES: permission denied, mkdir '/usr/local/lib/node_modules/some-package'
npm ERR! The operation is currently restricted.
npm ERR! system owner or administrator system.
npm ERR! fnowner or directory installation paths.
npm ERR! Response configuration or ownership permissions.
```

This error signals that the current user account does not have the necessary write permissions to modify the system directories where npm attempts to store global packages. As a result, the installation process halts immediately.

## Why It Happens

The root cause of the `EACCES` error lies in how Node.js and npm are initially installed on a system. If Node.js was installed using the official installer from the website, or via a package manager like `apt` on Ubuntu, the default installation directory for global packages is typically set to a system-level directory, such as `/usr/local/lib/node_modules`. 

Writing to these system directories requires administrative (root) privileges. However, executing `npm` commands as a standard, non-privileged user is standard security practice. When a standard user attempts to write to a root-owned directory, the operating system denies the request to protect system integrity, triggering the `EACCES` (Error ACCess denied) code. 

## Step-by-Step Solution

To resolve this issue securely and permanently, avoid using `sudo` with npm. Using `sudo npm install` creates deeper security vulnerabilities and file ownership corruption. Instead, use one of the two best-practice methods below: configuring a Node Version Manager or changing the default npm directory.

## Step 1: Check Your Current Node and npm Setup
Before making any changes, verify how Node.js is currently installed on your system. Open your terminal and run the following commands:

```bash
which node
which npm
```

If the output points to system paths like `/usr/local/bin/node` or `/usr/bin/node`, your environment is vulnerable to the permission error. If you are using a version manager, the paths will point to your home directory (e.g., `~/.nvm/`).

## Step 2: Install a Node Version Manager (Recommended)
The absolute best way to avoid permission errors on macOS and Linux is to use a Node Version Manager (NVM). NVM installs Node.js and npm entirely within your user directory, bypassing system-level permission hurdles completely.

To install NVM, run the official installation script in your terminal:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

After the installation completes, restart your terminal or load the configuration into your current shell session by running:

```bash
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

## Step 3: Install a Clean Version of Node.js via NVM
Now that NVM is active, install the latest Long Term Support (LTS) version of Node.js. Because NVM operates within your user home directory, all subsequent global package installations will inherit your user permissions automatically.

Run the following command:

```bash
nvm install --lts
nvm use --lts
```

Verify the installation by running `npm install -g typescript` (or any other package). It should install successfully without requiring administrative privileges.

## Step 4: Alternative Fix - Change the npm Default Directory
If you cannot use NVM due to project constraints, you can configure npm to use a directory inside your home folder for global installations. 

First, create a directory for global installations:

```bash
mkdir ~/.npm-global
```

Next, configure npm to use this newly created directory path:

```bash
npm config set prefix '~/.npm-global'
```

## Step 5: Update Your Environment Variables
To ensure your terminal can locate the global packages installed in your custom directory, you must update your shell profile configuration file (such as `~/.bashrc`, `~/.zshrc`, or `~/.profile`).

Open your profile file in a text editor or append the path directly via the terminal:

```bash
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.zshrc
```
*(Note: If you use Bash instead of Zsh on macOS/Linux, replace `~/.zshrc` with `~/.bashrc`)*

## Step 6: Apply and Test the Configuration
Refresh your terminal environment to apply the updated path variables:

```bash
source ~/.zshrc
```

Test the new configuration by installing a package globally without `sudo`:

```bash
npm install -g eslint
```

The installation should complete successfully without triggering an `EACCES` error code.

## Common Mistakes

The most common mistake developers make when encountering this error is prefixing the command with `sudo`, running `sudo npm install -g <package>`. While this temporarily bypasses the permission error, it is a dangerous anti-pattern. Using `sudo` forces npm to run with root privileges, which can change file ownership of system directories, introduce severe security vulnerabilities, and cause cache permission breakages that are difficult to undo.

Another frequent mistake is manually changing the ownership of system directories using `sudo chown -R $(whoami) /usr/local`. While this allows a standard user to write to `/usr/local`, it compromises the security model of the operating system by granting user-level write access to shared system paths. Always prefer using NVM or changing the npm prefix to a user-owned directory.

## Prevention Tips

To prevent permission errors from resurfacing in future development cycles, adhere to a few core best practices. Always use a version manager like NVM, as-df, or Volta for managing Node environments on Unix-based operating systems. These tools isolate Node and npm environments entirely within user space.

Additionally, make it a habit to check how packages are invoked. If a global package installation fails, pause and evaluate whether the package actually needs to be installed globally. Often, tools like `npx` allow you to run packages without installing them globally at all (e.g., `npx create-react-app my-app`), which completely eliminates the risk of encountering global directory permission conflicts.