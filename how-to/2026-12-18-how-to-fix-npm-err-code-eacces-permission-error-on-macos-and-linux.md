---
title: "How to Fix 'npm ERR! code EACCES' Permission Error on macOS and Linux"
date: "2026-12-18T19:29:02.902Z"
slug: "how-to-fix-npm-err-code-eacces-permission-error-on-macos-and-linux"
type: "how-to"
description: "Learn how to permanently fix the npm EACCES permission error on macOS and Linux. Follow this step-by-step technical guide to configure npm correctly without using sudo."
keywords: "npm ERR code EACCES, fix npm permissions macOS Linux, npm permission denied error, change npm default directory, nvm installation guide"
---

## Problem Explanation

When working with Node.js packages on macOS or Linux, developers frequently encounter the frustrating `npm ERR! code EACCES` error. This error typically surfaces when attempting to install global packages using the command line interface, such as `npm install -g create-react-app` or `npm install -g typescript`. 

Instead of a successful installation, the terminal outputs a block of red text detailing a permission failure. The exact error message usually looks like this:

```text
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/<package-name>
npm ERR! errno -13
npm ERR! EACCES: permission denied, mkdir '/usr/local/lib/node_modules/<package-name>'
npm ERR! 
npm ERR! Zsh: permission denied: <command-name>
```

When this happens, the Node Package Manager halts the installation process because the currently logged-in user account lacks the necessary write permissions to modify the system directories where global packages are designated to live.

## Why It Happens

The root cause of the `EACCES` error stems from how Node.js and npm are initially installed on Unix-based operating systems (macOS and Linux). If Node.js was installed using the official installer from the Node.js website, npm defaults to placing global packages in a system-wide directory, typically `/usr/local/lib/node_modules`. 

Writing files to `/usr/local` requires administrative privileges. By default, standard user accounts do not own this directory and cannot write to it for security reasons. This separation prevents rogue scripts or applications from modifying core system files. 

A common, yet dangerous, knee-jerk reaction is to prefix the command with `sudo` (e.g., `sudo npm install -g <package>`). While this forces the installation to succeed, it introduces severe security vulnerabilities. Running npm with root privileges allows downloaded package scripts to execute arbitrary code with full system access, potentially compromising your machine. Furthermore, using `sudo` messes up file ownership inside your hidden `.npm` directory, compounding future permission problems.

## Step-by-Step Solution

The industry-standard approach to fixing this issue is to either change the default directory where npm stores global packages to a directory your user account owns, or use a Node version manager. The most robust solutions are detailed below.

### Step 1: Check Current npm Global Directory
Before making changes, verify where your system is currently trying to write global packages. Run the following command in your terminal:

```bash
npm config get prefix
```

If the output points to `/usr/local` or `/usr`, your system is using the default root-restricted paths, which triggers the `EACCES` error.

### Step 2: Create a Directory for Global Installations
Create a dedicated directory in your user home folder for global npm packages. Open your terminal and execute:

```bash
mkdir ~/.npm-global
```

This directory will be fully owned by your current user account, eliminating any need for administrative privileges during package installations.

### Step 3: Configure npm to Use the New Directory
Instruct npm to use your newly created directory instead of the system-wide path by running this configuration command:

```bash
npm config set prefix '~/.npm-global'
```

You can verify that the configuration took effect by running `npm config get prefix` again. It should now output `/Users/yourusername/.npm-global` on macOS or `/home/yourusername/.npm-global` on Linux.

### Step 4: Update Your Shell Profile Configuration
For your terminal to recognize executables installed in your new custom directory, you must update your shell's PATH environment variable. 

First, determine which shell you are using by running `echo $SHELL`. 

If you are using **Zsh** (the default on modern macOS), open your `.zshrc` file in a text editor or append the PATH directly via the terminal:

```bash
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.zshrc
source ~/.zshrc
```

If you are using **Bash** (common on older macOS and many Linux distributions), update your `.bashrc` or `.bash_profile` file:

```bash
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### Step 5: Test the Configuration
Verify that the permission issue is completely resolved by attempting to install a lightweight global package without using `sudo`:

```bash
npm install -g nodemon
```

If the package installs successfully without throwing an `EACCES` error, your configuration changes are working correctly.

### Step 6: (Alternative) Use a Node Version Manager (NVM)
If you prefer not to manually manage npm prefixes, the ultimate solution used by professional developers is Node Version Manager (NVM). NVM installs Node.js and npm inside your user home directory (`~/.nvm`), completely bypassing system-level permission structures.

To install NVM, run the official installation script:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

Restart your terminal, and install the latest stable version of Node.js:

```bash
nvm install node
nvm use node
```

Packages installed globally via `npm install -g` while using NVM will now write directly to your user-owned directory automatically.

## Common Mistakes

Many developers attempt to fix the `EACCES` error by using `sudo npm install -g`. This is a critical mistake. Not only does it leave your system vulnerable to malicious package lifecycle scripts, but it also changes the ownership of files inside your `~/.npm` cache directory to the `root` user. 

If you have used `sudo` with npm in the past, you may need to reset ownership of your hidden npm files before the steps above will work. You can fix this by running:

```bash
sudo chown -R $(whoami) ~/.npm
sudo chown -R $(whoami) ~/.config
```

Another frequent error is forgetting to run `source ~/.zshrc` (or `.bashrc`) after updating the PATH. If your terminal window does not load the updated configuration file, it will fail to find your newly installed global binaries, resulting in a `command not found` error.

## Prevention Tips

Moving forward, never use `sudo` in combination with `npm`. The package manager is designed to run entirely within the context of user-space environments. 

Adopt the practice of using a Node Version Manager (NVM) whenever setting up a new development machine. NVM isolates your Node environment from the operating system, allowing you to upgrade, downgrade, and manage packages safely without ever touching system directories or requiring root access. Regularly audit your global packages and keep your npm CLI updated to the latest version by running `npm install -g npm@latest` inside your user-configured directory.