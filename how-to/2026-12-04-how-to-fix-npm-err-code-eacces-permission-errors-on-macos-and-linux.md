---
title: "How to Fix npm ERR! code EACCES Permission Errors on macOS and Linux"
date: "2026-12-04T08:42:55.494Z"
slug: "how-to-fix-npm-err-code-eacces-permission-errors-on-macos-and-linux"
type: "how-to"
description: "Learn how to permanently fix the npm ERR! code EACCES permission error on macOS and Linux without using sudo. Follow this step-by-step guide for Node.js users."
keywords: "npm error eacces, fix npm permissions, nodejs permission denied, npm eacces macos linux, change npm default directory"
---

## Problem Explanation

If you are a Node.js developer working on macOS or Linux, encountering the `npm ERR! code EACCES` error is a familiar and frustrating experience. This error typically occurs when you attempt to install a Node package globally (using the `-g` flag) or, less commonly, when running local project scripts that try to write to system directories. 

When the issue strikes, your terminal window will display a wall of red text ending with a message similar to this:

```text
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/some-package
npm ERR! errno -13
npm ERR! error Canceled
npm ERR! 
npm ERR! The operation is important root privileges
npm ERR! command failed /usr/local/lib/node_modules/...
```

This error halts your installation process immediately. It prevents you from installing essential command-line tools, updating global packages, or managing your development environment effectively, forcing you to find a reliable solution.

## Why It Happens

The root cause of the `npm ERR! code EACCES` error is a mismatch in file system permissions. By default, when Node.js and npm are installed via standard installers on macOS or Linux, the global directory (`/usr/local/lib/node_modules` or similar system paths) is owned by the `root` system administrator account. 

However, best practices dictate that you should run your terminal and package manager under your standard user account, not as the `root` superuser. When your standard user account attempts to write, create directories, or modify files within a system-owned directory like `/usr/local/`, the operating system denies the request for security reasons. The `EACCES` error is simply a shorthand for "Error ACCess denied," indicating that your user account lacks the required write permissions for the target directory.

## Step-by-Step Solution

While a quick search might suggest prefixing your command with `sudo` (e.g., `sudo npm install -g <package>`), **this is a dangerous anti-pattern** that introduces security vulnerabilities and ownership corruption. Instead, follow these steps to properly fix the underlying permission issue.

### Step 1: Check Your Current npm Prefix
Before changing anything, identify where npm is currently trying to install global packages. Run the following command in your terminal:

```bash
npm config get prefix
```

On macOS or Linux, this will typically return `/usr/local` or `/usr`. This output confirms that npm is targeting a system-wide directory requiring administrator privileges.

### Step 2: Back Up Your System (Optional but Recommended)
Before modifying file permissions or system configurations, ensure your current project dependencies are safe. If you have any critical global packages installed, you can make a quick mental note of them so you can reinstall them cleanly afterward.

### Step 3: Change the npm Default Directory to Another Directory
The cleanest and most robust solution recommended by the Node.js team is to configure npm to use a directory inside your home directory. Because you already own your home directory, npm will never need `sudo` to write files there.

Create a directory for global installations in your home directory:

```bash
mkdir ~/.npm-global
```

### Step 4: Configure npm to Use the New Directory Path
Next, instruct npm to use your newly created directory as the default path for global packages. Run this command:

```bash
npm config set prefix '~/.npm-global'
```

You can verify that the change took effect by running `npm config get prefix` again. It should now output `/Users/yourusername/.npm-global` (on macOS) or `/home/yourusername/.npm-global` (on Linux).

### Step 5: Update Your Environment Variables
To ensure your terminal can find the executables installed in your new global directory, you must add the path to your shell's configuration file. 

Open your profile configuration file (usually `~/.bashrc`, `~/.zshrc`, or `~/.profile`) in a text editor:

```bash
nano ~/.zshrc
```
*(Note: Replace `.zshrc` with `.bashrc` if you are using Bash).*

Add the following line to the very end of the file:

```bash
export PATH=~/.npm-global/bin:$PATH
```

Save the file and exit the editor (in Nano, press `Ctrl+O`, `Enter`, then `Ctrl+X`). 

### Step 6: Refresh Your Terminal Session
For your terminal to recognize the new environment variable, you need to reload your profile configuration. Run the following command:

```bash
source ~/.zshrc
```
*(Again, use `source ~/.bashrc` if you are using Bash).*

### Step 7: Test the Configuration
Verify that the fix worked by installing a common global package without using `sudo`. For example, try installing `create-react-app` or `typescript`:

```bash
npm install -g typescript
```

The installation should complete successfully without throwing any `EACCES` errors.

## Common Mistakes

The most common mistake developers make when encountering this error is blindly using `sudo` to bypass it (e.g., running `sudo npm install -g`). While `sudo npm` forces the installation to succeed, it changes the ownership of files within your `.npm` cache and global directories to `root`. This leads to permission conflicts later, breaking local installations and requiring complex troubleshooting.

Another common pitfall is changing the ownership of the system directories using `sudo chown -R $(whoami) /usr/local/lib/node_modules`. While this grants your user write access to `/usr/local`, it compromises system security by allowing any Node package you install to modify core system files freely. Always prefer relocating the npm prefix to your user home directory instead.

## Prevention Tips

To prevent permission errors from creeping back into your development workflow, adopt modern Node.js management practices. 

First, consider using a Node Version Manager (such as `nvm` or `fnm`) instead of installing Node.js directly from the official installer. Version managers automatically install Node and npm within your user home directory, completely bypassing the system-level permission hurdles that trigger `EACCES` errors out of the box.

Second, make it a strict rule never to use `sudo` with `npm`. If an npm command fails due to permissions, stop and investigate the directory structure rather than forcing it with elevated privileges. Keeping your global packages isolated within your user space ensures a secure, smooth, and error-free development environment.