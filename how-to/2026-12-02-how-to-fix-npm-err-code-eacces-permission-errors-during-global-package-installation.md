---
title: "How to Fix `npm ERR! code EACCES` Permission Errors During Global Package Installation"
date: "2026-12-02T07:32:54.850Z"
slug: "how-to-fix-npm-err-code-eacces-permission-errors-during-global-package-installation"
type: "how-to"
description: "Learn how to resolve the npm EACCES permission error when installing global packages. Follow step-by-step instructions for a secure and permanent fix."
keywords: "npm error EACCES, permission denied, npm global install error, fix npm permissions, nodejs error EACCES"
---

## Problem Explanation

When working with Node.js and the Node Package Manager (npm), developers frequently attempt to install command-line tools globally using the `-g` or `--global` flag. For example, running a command like `npm install -g create-react-app` or `npm install -g typescript` is a standard part of setting up a development environment. However, many users—particularly those using macOS or Linux—will occasionally encounter a frustrating termination of their terminal process accompanied by a wall of red error text.

At the core of this failure is a prominent error message: `npm ERR! code EACCES`. The complete output typically reads something like `npm ERR! code EACCES` followed by `npm ERR! syscall mkdir` and `npm ERR! path /usr/local/lib/node_modules/...`. This error completely halts the installation process, preventing the tool from being downloaded or made accessible globally on the system path. The command fails because the terminal user lacks the necessary write permissions to modify the target directory where global packages are stored by default.

## Why It Happens

The root cause of the `EACCES` error stems from a conflict between default Node.js installation pathways and operating system security models. When Node.js is installed on macOS or Linux (often via a system package manager or the official installer), the default directory designated for global npm packages is often `/usr/local/lib/node_modules`. This is a system-level directory that belongs to the root user for security reasons. Standard user accounts do not have write access to this location.

When a user runs a global npm installation without `sudo`, npm attempts to write files into this root-owned directory. The operating system rejects the action, throwing an access violation. While running the command with administrator privileges (`sudo npm install -g <package>`) might seem like a quick fix, it introduces severe security risks. Using `sudo` grants downloaded package scripts—and any arbitrary code execution scripts inside them—full root access to the machine. Furthermore, it alters file ownership within your hidden `.npm` directory, leading to persistent, cascading permission breakages in the future.

## Step-by-Step Solution

The industry-standard, secure approach to resolving the `EACCES` error is to change the default directory where npm stores global packages. By reconfiguring npm to use a directory inside your home folder, you bypass the need for root permissions entirely.

### Step 1: Create a Directory for Global Installations
Open your terminal and create a new directory in your home folder to hold your global npm packages. Run the following command:

```bash
mkdir ~/.npm-global
```

### Step 2: Configure npm to Use the New Directory
Next, tell npm to use this newly created directory as the destination for all future global installations. Execute this command in your terminal:

```bash
npm config set prefix '~/.npm-global'
```

### Step 3: Update Your Profile Path
To ensure your operating system can locate the executables installed in your new directory, you must update your shell configuration file. Open your profile file (usually `~/.bashrc`, `~/.zshrc`, or `~/.profile` depending on your shell) using a text editor, or append the configuration directly via the command line.

If you are using Zsh (the default on modern macOS):
```bash
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.zshrc
source ~/.zshrc
```

If you are using Bash:
```bash
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### Step 4: Verify the New Configuration
Confirm that the configuration change took effect by checking your current global prefix setting:

```bash
npm config get prefix
```

The output should point directly to your home directory: `/Users/yourusername/.npm-global` (on macOS) or `/home/yourusername/.npm-global` (on Linux).

### Step 5: Test the Installation
Verify that the permission issue is completely resolved by installing a common global package without using `sudo`:

```bash
npm config set prefix '~/.npm-global'
npm install -g nodemon
```

The package should install successfully without any permission warnings or errors.

## Common Mistakes

The most frequent mistake developers make when encountering the `EACCES` error is resorting to `sudo npm install -g <package>`. While this temporarily forces the installation to succeed by overriding system restrictions, it ruins the file ownership structure of your local npm cache and configuration files. This inevitably leads to weirder, harder-to-debug permission errors down the line when running standard, non-global npm commands.

Another common pitfall is changing ownership of the system directories via `sudo chown -R $(whoami) $(npm config get prefix)`. While this grants your user account access to `/usr/local`, it compromises the security integrity of your entire operating system by leaving system-level directories vulnerable to modification by standard user processes and third-party libraries. Always keep user applications safely separated from system directories.

## Prevention Tips

To prevent permission errors from creeping back into your development workflow, adopt Node Version Manager (nvm) for managing your Node.js installations. Tools like `nvm` install Node.js and npm entirely within your user home directory rather than system-wide paths. Because the entire Node environment lives inside user-controlled space, global package installations never require elevated root privileges and never trigger `EACCES` errors.

Additionally, make it a habit to review your global modules periodically. Keeping your environment clean ensures that deprecated or poorly maintained global packages do not interfere with your system configurations. Whenever setting up a new development machine, configure the user-directory fallback method outlined above before running any global installations.