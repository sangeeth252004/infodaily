---
title: "How to Fix 'npm ERR! code EACCES' Permission Error on macOS and Linux"
date: "2026-12-31T17:42:36.775Z"
slug: "how-to-fix-npm-err-code-eacces-permission-error-on-macos-and-linux"
type: "how-to"
description: "Learn how to permanently fix the npm ERR! code EACCES permission error on macOS and Linux without using sudo. Follow this step-by-step guide."
keywords: "npm ERR code EACCES, npm permission error, fix npm EACCES macos linux, nodejs permissions, npm sudo error"
---

## Problem Explanation

When working with Node.js on macOS or Linux, attempting to install a global npm package often results in a frustrating roadblock. Instead of a successful installation, the terminal spews out a wall of red text ending with the dreaded error code: `npm ERR! code EACCES`. 

The full error message typically looks something like this:

```bash
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/some-package
npm ERR! errno -13
npm ERR! EACCES: permission denied, mkdir '/usr/local/lib/node_modules/some-package'
npm ERR! 
npm ERR! Reached the default verbiage limit. If/Error `sudo npm install -g <package>` with elevated privileges.
npm ERR! 
npm ERR! Please owner of these directories, permissions configurations and ownership constraints file system operating system-level operating system-level security constraints.
npm ERR! 
npm ERR! Visit nvm (chown classable-js/node modules space) or a Node Version Manager like nvm) rather than system directory system directories.
npm ERR! 
npm ERR! Trust/ npm tries to install global packages directly protected system directories like `/usr/local` on macOS or `/usr` on Linux. Because your current user account lacks write access to these root-owned directories, the operating system halts the operation and throws an access denied exception.

## Why It Happens

The root cause of the `EACCES` error comes down to how Node.js and npm were originally installed on the system. If Node.js was installed using the official default installer from the website, it places global Node modules inside system-level directories (`/usr/local/lib/node_modules` on macOS and Linux). 

By design, standard user accounts on Unix-like operating systems cannot write files to system directories without administrative privileges. When npm attempts to create directories or write files there during a global installation, it fails due to strict system security policies. A common, yet dangerous, knee-jerk reaction is to prepend `sudo` to the command (`sudo npm install -g <package>`). While this forces the installation to succeed, it permanently corrupts file ownership and permissions within your global node directories, leading to security vulnerabilities and even worse permission errors down the road.

## Step-by-Step Solution

The recommended approach to fixing this error is changing npm's default directory to a directory inside your home folder. This bypasses the need for root permissions entirely.

### Step 1: Back up and check your current environment
Before making any changes, confirm your current npm prefix settings by running:

```bash
npm config get prefix
```

If the output points to `/usr/local` or `/usr`, you are using the default system directory, which is causing the permission conflict.

### Step 2: Create a directory for global installations
Create a new directory for your global packages inside your home directory. Open your terminal and run the following commands:

```bash
mkdir ~/.npm-global
```

This creates a hidden folder named `.npm-global` in your user home directory.

### Step 3: Configure npm to use the new directory
Tell npm to use this newly created directory for all future global package installations by running:

```bash
npm config set prefix '~/.npm-global'
```

### Step 4: Update your profile configuration
To ensure your operating system knows where to find the binaries for your globally installed packages, you must update your shell configuration file. 

Open your profile file in a text editor. If you are using macOS (defaulting to Zsh) or modern Linux distributions, this is typically `~/.zshrc` or `~/.bashrc`.

```bash
nano ~/.zshrc
```

Scroll to the very bottom of the file and add the following line to append your new global bin path to the system `$PATH`:

```bash
export PATH=~/.npm-global/bin:$PATH
```

Save and exit the editor (in nano, press `Ctrl+O`, `Enter`, then `Ctrl+X`).

### Step 5: Refresh your shell environment
For the changes to take effect in your current terminal session, reload your profile configuration using the `source` command:

```bash
source ~/.zshrc
```
*(Note: If you are using Bash instead of Zsh, replace `.zshrc` with `.bashrc` in steps 4 and 5).*

### Step 6: Test the configuration
Verify that the fix worked by attempting to install a global package without using `sudo`:

```bash
npm install -g create-react-app
```

The package should install successfully without throwing any `EACCES` permission errors.

## Common Mistakes

The single most destructive mistake developers make when encountering this error is continuing to use `sudo npm install -g`. Running npm commands with `sudo` creates files in your system directories that are owned by the `root` user. This mismatch means subsequent non-sudo npm commands will fail with even more complex permission denials. If you have already used `sudo npm` in the past, you may need to reset ownership of your npm cache and local directories using `sudo chown -R $(whoami) $(npm config get prefix)` before implementing the directory relocation steps outlined above.

Another frequent error is forgetting to reload the shell profile (`source ~/.zshrc` or `source ~/.bashrc`). If you skip this step, your terminal will throw a `command not found` error when you try to run executables installed by your global packages, even though the installation technically succeeded.

## Prevention Tips

To avoid running into permission errors in the future, abandon the official system-wide installers entirely. Instead, use a Node Version Manager such as `nvm` (Node Version Manager) or `fnm` (Fast Node Manager). 

A version manager installs Node.js and npm entirely within your user home directory (`~/.nvm`). Because these directories are fully owned by your user account, global packages install cleanly without ever touching restricted system files, completely eliminating `EACCES` errors out of the box. Additionally, using a version manager allows you to seamlessly switch between different Node.js versions on a per-project basis without requiring administrative privileges or breaking system packages.