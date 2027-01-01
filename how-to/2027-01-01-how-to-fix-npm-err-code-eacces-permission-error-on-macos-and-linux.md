---
title: "How to Fix 'npm ERR! code EACCES' Permission Error on macOS and Linux"
date: "2027-01-01T01:12:03.967Z"
slug: "how-to-fix-npm-err-code-eacces-permission-error-on-macos-and-linux"
type: "how-to"
description: "Learn how to permanently fix the npm ERR! code EACCES permission error on macOS and Linux. Follow this step-by-step guide to configure npm correctly without using sudo."
keywords: "npm error EACCES, fix npm permission error, macOS linux node js, npm install error, change npm default directory"
---

## Problem Explanation

If you are a JavaScript or Node.js developer working on macOS or Linux, running into the `npm ERR! code EACCES` error is a rite of passage. This frustrating error typically appears when you try to install a Node.js package globally using a command like `npm install -g <package-name>` or occasionally when running local project installations. 

When the error strikes, your terminal will flood with a wall of red text ending with a message similar to this:

```text
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/<package-name>
npm ERR! errno -13
npm ERR! Error: EACCES: permission denied, mkdir '/usr/local/lib/node_modules/<package-name>'
    [nested stack trace lines...]
npm ERR! A complete log of this log file is distributed as:
npm ERR!     #<path-to-user>/.npm/_logs/<timestamp>-debug.log
```

This output tells you that the Node Package Manager (npm) attempted to write files or create directories in a system-level folder (such as `/usr/local/lib/node_modules`), but the currently logged-in user account lacks the necessary write permissions to do so.

## Why It Happens

The root cause of the `EACCES` error lies in how Node.js and npm are initially installed on your system. If you installed Node.js using the official installer from the website, or via certain package managers, the default global installation directory is set to a system directory like `/usr/local/lib/node_modules`. 

On Unix-based operating systems (macOS and Linux), system directories are strictly protected. They require administrative (`root`) privileges to modify. By default, your terminal runs under your standard user account for security reasons. When npm tries to drop global packages into protected system directories without root access, the operating system blocks the operation, throwing an Access Error (`EACCES`).

A common bad habit is to prefix the command with `sudo` (e.g., `sudo npm install -g <package-name>`). While this forces the installation to succeed by borrowing root privileges, it fundamentally breaks file ownership within your global node directories. This practice creates severe security vulnerabilities and guarantees future permission conflicts.

## Step-by-Step Solution

The industry-standard, secure way to fix this problem is to change npm's default directory to a directory inside your home folder. Because your user account fully owns your home directory, npm will never need `sudo` privileges to install global packages again.

## Step 1: Back Up Your Global Packages (Optional)
If you have previously installed global packages using `sudo`, you might want to make a quick note of them so you can reinstall them cleanly. Run the following command to list your currently installed global packages:
```bash
npm list -g --depth=0
```

## Step 2: Create a Directory for Global Installations
Open your terminal and create a new directory for your global npm packages inside your home directory. You can name this directory anything you like, but `.npm-global` is the community convention:
```bash
mkdir ~/.npm-global
```

## Step 3: Configure npm to Use the New Directory
Next, you need to instruct the npm configuration engine to point to your newly created directory instead of the system-level directory. Run this command in your terminal:
```bash
npm config set prefix '~/.npm-global'
```

## Step 4: Update Your Environment Variables
For your operating system to know where to find the binaries and executables for your globally installed packages, you must update your shell profile file. 

First, determine which shell you are using by running `echo $SHELL`. If you are using Zsh (the default on modern macOS), open your `~/.zshrc` file. If you are using Bash (common on Linux and older macOS), open your `~/.bashrc` or `~/.bash_profile` file using a text editor or the following command:
```bash
nano ~/.zshrc
```

Scroll to the very bottom of the file and add the following line to append your new global path to your system `$PATH`:
```bash
export PATH=~/.npm-global/bin:$PATH
```

Save the file and exit the editor (if using `nano`, press `Ctrl+O`, `Enter`, then `Ctrl+X`).

## Step 5: Refresh Your Terminal Profile
To apply the changes you just made to your shell configuration, reload your profile file by running:
```bash
source ~/.zshrc
```
*(Note: Replace `.zshrc` with `.bashrc` or `.bash_profile` if you are using Bash).*

## Step 6: Test the Configuration
To ensure everything is working correctly and that you no longer trigger the `EACCES` error, try installing a package globally without `sudo`. For example, try installing `jshint` or updating npm itself:
```bash
npm install -g npm@latest
```
The command should execute successfully without asking for a password or throwing an access denied error.

## Common Mistakes

The most critical mistake developers make when encountering this error is resorting to `sudo npm install -g`. Using `sudo` makes npm create files owned by the `root` user inside your user-owned directories. This mixes ownership credentials, causing future updates to fail and forcing you to run `sudo chown` commands to fix ownership corruption. 

Another common pitfall is editing the shell profile file (`.zshrc` or `.bashrc`) without reloading it via the `source` command or opening a new terminal window. If you skip this step, your terminal will not recognize where your global packages are located, leading to "command not found" errors when you try to run tools you just installed.

## Prevention Tips

To avoid running into permission issues on future machines or fresh development environments, consider using a Node Version Manager (such as `nvm`) instead of installing Node.js directly from the official website installer. 

Tools like `nvm` install Node.js and npm entirely within your user directory structure by default. This completely bypasses system-level directories and eliminates `EACCES` errors entirely, while also making it trivial to switch between different versions of Node.js for different projects. Additionally, always make it a strict rule never to use `sudo` with npm commands.