---
title: "How to Fix 'npm ERR! code EACCES' Permission Error on Linux and macOS"
date: "2026-12-18T10:56:50.801Z"
slug: "how-to-fix-npm-err-code-eacces-permission-error-on-linux-and-macos"
type: "how-to"
description: "Learn how to fix the npm ERR! code EACCES permission error on Linux and macOS permanently. Step-by-step guide avoiding dangerous sudo commands."
keywords: "npm error eacces, fix npm permission denied, nodejs eacces linux macos, npm install sudo error, change npm default directory"
---

## Problem Explanation

If you are a JavaScript developer working on Linux or macOS, you have likely run into a frustrating roadblock when trying to install packages globally. You type out a standard command like `npm install -g create-react-app` or `npm install -g typescript`, only to be greeted by a wall of red text ending in a crashing halt. 

The terminal outputs an error message that looks something like this:

```text
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/some-package
npm ERR! errno -13
npm ERR! EACCES: permission denied, mkdir '/usr/local/lib/node_modules/some-package'
npm ERR! 
npm ERR! The operation your running may require permissions.
npm ERR! fn -13
npm ERR! Error setup failed
npm ERR! Code -13
npm ERR! Please ownership and permissions of/usr/local/lib/node_modules/etc.
npm ERR! installer managers ecosystem directories.
npm ERR! Hobbies-user.g2xl/Key/Your/npm_v.
npm ERR! instructing type `-13` attempt:     Sodial5`
npm ERR! support filee-rors.h*プロジェクトdevelopment/directory*

npm Statusgeth command `npm ERR! Operation-z/Key/Your/npm_v`
npm ERR! permission denied, mkdir.

npm Statusg
```

This error stops your installation dead in its tracks. It prevents you from adding global tools to your development environment, bringing your workflow to a sudden halt.

## Why It Happens

The root cause of the `EACCES` error comes down to how Node.js and npm were originally installed on your system. 

When you install Node.js using an official installer on macOS or Linux, the default global installation directory is often set to a system-level directory, such as `/usr/local/lib/node_modules`. Writing files to these system directories requires administrative (root) privileges. However, when you run `npm install -g` as a standard, non-privileged user account, npm refuses to write to these protected folders for security reasons, throwing the `EACCES` (Error ACCess) permission denied message. 

Many developers attempt a quick fix by prefixing their command with `sudo` (e.g., `sudo npm install -g package`), but this creates a worse underlying problem. Running npm with `sudo` forces packages to be installed as the root user. This pollutes your system directories with root-owned files, creating severe permission conflicts down the road and leaving security vulnerabilities in your local environment.

## Step-by-Step Solution

To solve this issue permanently and securely, you should change npm's default directory to a directory inside your user home folder. This approach avoids needing `sudo` entirely.

### Step 1: Back Up Your Terminal
Before making changes to your environment variables or global configurations, open your terminal and make sure you are in your home directory by running:

```bash
cd ~
```

### Step 2: Create a Directory for Global Installations
Create a dedicated directory for your global npm packages inside your home folder. Run the following command in your terminal:

```bash
mkdir ~/.npm-global
```

### Step 3: Configure npm to Use the New Directory
Tell the npm client to use your newly created directory instead of the system-protected default path by running this configuration command:

```bash
npm config set prefix '~/.npm-global'
```

### Step 4: Update Your Profile Path
You need to tell your shell where to find the binaries for the packages you install globally. Open your profile configuration file in a text editor. 

If you are using modern macOS (Catalina or later) or a Linux distribution using Zsh, edit your `.zshrc` file:
```bash
nano ~/.zshrc
```

If you are using Bash, edit your `.bash_profile` or `.bashrc` file:
```bash
nano ~/.bash_profile
```

Scroll to the very bottom of the file and add the following line to update your `PATH` environment variable:

```bash
export PATH=~/.npm-global/bin:$PATH
```

Save the file and exit the editor (if using Nano, press `Ctrl+O`, then `Enter` to save, followed by `Ctrl+X` to exit).

### Step 5: Refresh Your Terminal Environment
Apply the changes you just made to your profile configuration by reloading your shell profile. Run the matching command for your shell:

If using Zsh:
```bash
source ~/.zshrc
```

If using Bash:
```bash
source ~/.bash_profile
```

### Step 6: Test the Fix
Verify that everything is working properly by installing a package globally without using `sudo`. Try installing a lightweight utility package:

```bash
npm install -g nodemon
```

If the installation completes successfully without throwing any `EACCES` errors, your permissions are properly configured!

## Common Mistakes

The most common mistake developers make when encountering this error is continuing to use `sudo` as a permanent workaround. While running `sudo npm install -g <package>` bypasses the immediate error, it is a dangerous anti-pattern. It alters file ownerships within your system directories, which eventually leads to broken updates, security risks, and bizarre dependency errors when running everyday node scripts. 

Another frequent mistake is editing the shell profile file (`.zshrc` or `.bash_profile`) without remembering to run the `source` command afterward. If you skip the sourcing step, your current terminal session will not recognize the new global bin path, leading to "command not found" errors when you try to run your newly installed global tools.

## Prevention Tips

To prevent permission errors from creeping back into your workflow, always avoid using `sudo` with any npm commands. Node.js and npm are designed to run entirely within user space. 

If you plan on managing multiple Node.js versions on the same machine, consider switching to a Node version manager like `nvm` (Node Version Manager). Version managers naturally install Node.js and all associated global packages within your home directory, entirely bypassing the system-level permission hurdles that trigger `EACCES` errors on Linux and macOS. Adopting a version manager is widely considered the gold standard for JavaScript development setup.