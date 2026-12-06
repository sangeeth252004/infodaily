---
title: "How to Fix 'npm ERR! code EACCES' Permission Error on macOS and Linux"
date: "2026-12-06T05:52:28.099Z"
slug: "how-to-fix-npm-err-code-eacces-permission-error-on-macos-and-linux"
type: "how-to"
description: "Learn how to permanently fix the npm ERR! code EACCES permission error on macOS and Linux. Step-by-step guide using Node Version Manager (NVM)."
keywords: "npm ERR code EACCES, fix npm permissions macOS Linux, EACCES error Node.js, npm permission denied fix, change npm default directory"
---

## Problem Explanation

When working with Node.js and the Node Package Manager (npm) on macOS or Linux, developers frequently encounter a frustrating roadblock known as the `EACCES` permission error. This error typically surfaces when attempting to install global packages using a command such as `npm install -g <package-name>`. 

Instead of a successful installation, the terminal abruptly halts execution and outputs a dense block of error logs. At the center of this output, users will see a message resembling the following:

```bash
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/<package-name>
npm ERR! errno -13
npm ERR! EACCES: permission denied, mkdir '/usr/local/lib/node_modules/<package-name>'
```

This error indicates that the current user account lacks the necessary write permissions to modify the system directories where npm attempts to store global packages. As a result, the operation is blocked by the operating system's security architecture.

## Why It Happens

The root cause of the `EACCES` error stems from how Node.js and npm are initially installed on Unix-based operating systems. If Node.js was installed using the official default installer from the website, the package manager configures its global directory inside system-protected directories, such as `/usr/local/lib/node_modules`. 

Writing to these system directories requires administrative privileges (`root`). However, running everyday development commands as the `root` user introduces severe security risks and alters file ownerships within your home directory. When npm executes under a standard user account, it attempts to write to `/usr/local/lib/` but is rejected by the kernel because the directory ownership belongs to `root`. Fixing this issue requires either changing the default directory for global npm packages or utilizing a Node version manager that isolates installations within the user profile.

## Step-by-Step Solution

### Step 1: Check Current Node and npm Ownership
Before making any system modifications, verify where npm is currently looking and check the ownership of the affected directories. Run the following command to check your global node directory path:

```bash
npm config get prefix
```

If the output points to `/usr/local`, your system is using the default global path that triggers permission conflicts. 

### Step 2: Install a Node Version Manager (NVM)
The most robust and officially recommended method to avoid permission errors is to use Node Version Manager (NVM). NVM installs Node.js and npm entirely within your user home directory, bypassing system directories altogether. Download and install NVM by running the installation script in your terminal:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

After the installation completes, restart your terminal or load the configuration profile using:

```bash
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

### Step 3: Install a Fresh Version of Node.js via NVM
With NVM installed, download and use a clean version of Node.js. This ensures that all subsequent global npm packages will reside securely inside your user directory where you have full read and write permissions.

```bash
nvm install --node
nvm use --node
```

Verify that the active node environment now points to your user directory by running:

```bash
which node
```

The output should point to a path inside your home directory, such as `~/.nvm/versions/node/...`, rather than `/usr/local/bin/node`.

### Step 4: Alternative Method: Change npm's Default Directory
If you prefer not to use NVM, you can configure npm to use a directory inside your home directory for global installations. First, create a directory for global installations:

```bash
mkdir ~/.npm-global
```

Next, configure npm to use the new path:

```bash
npm config set prefix '~/.npm-global'
```

### Step 5: Update Your Environment Profile
If you chose the directory redirection method in Step 4, you must inform your shell where to find the newly placed binaries. Open your profile configuration file (`~/.bashrc`, `~/.zshrc`, or `~/.bash_profile`) using a text editor, or append the path directly via the terminal:

```bash
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.zshrc
```

Reload your profile changes to apply the new environment variables immediately:

```bash
source ~/.zshrc
```

### Step 6: Test the Configuration
Verify that the permission issue is completely resolved by attempting a global installation without administrative privileges. Install a common package, such as `typescript` or `create-react-app`, to test the setup:

```bash
npm install -g typescript
```

If the installation completes successfully without throwing an `EACCES` error, your npm environment is correctly configured.

## Common Mistakes

A frequent mistake developers make when encountering the `EACCES` error is prefixing global installation commands with `sudo`, such as `sudo npm install -g <package>`. While this temporarily forces the installation to succeed by borrowing root privileges, it creates severe long-term complications. Running npm with `sudo` changes file ownership of cache and module directories to the root user, which compounds future permission errors and introduces security vulnerabilities by allowing third-party build scripts to execute with administrative rights.

Another common pitfall is attempting to fix the error by blindly running `sudo chown -R $(whoami) /usr/local` to change system directory ownership. This alters default macOS or Linux system paths, potentially breaking other software packages managed outside of Node.js. Always isolate npm packages to the user home directory rather than modifying global operating system paths.

## Prevention Tips

To prevent permission errors from returning in future development cycles, adhere to standard environment management practices. Always manage Node.js versions through user-scoped tools like NVM, Volta, or ASDF rather than utilizing the monolithic system installer packages downloaded directly from the web. 

Additionally, incorporate routine checks into your local setup scripts to ensure that global prefix paths continue to point to user-controlled directories. Maintaining strict separation between system-level binaries and user-level development dependencies ensures a stable, error-free workflow across all projects.