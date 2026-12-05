---
title: "How to Fix 'host key verification failed' Error in SSH"
date: "2026-12-05T22:08:41.972Z"
slug: "how-to-fix-host-key-verification-failed-error-in-ssh"
type: "how-to"
description: "Learn how to fix the SSH 'host key verification failed' error with clear, step-by-step instructions. Understand root causes and prevent future occurrences."
keywords: "ssh host key verification failed, fix ssh error, known_hosts file, ssh warning remote host identification has changed, ssh troubleshooting"
---

## Problem Explanation

When connecting to a remote server via Secure Shell (SSH), you may occasionally encounter the frustrating `Host key verification failed.` error message. Depending on your operating system and the SSH client version you are running, the full output typically looks like this:

```text
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)
or the host key for the server you are trying to connect to has changed.
...
Host key verification failed.
```

When this error triggers, the SSH connection is immediately terminated. You cannot run commands, transfer files via SCP/SFTP, or access the remote environment until the underlying host key mismatch is resolved.

## Why It Happens

The SSH protocol relies on cryptographic host keys to verify the identity of the remote server. When you connect to a server for the first time, your local machine stores the server's public key in a file named `known_hosts` (typically located in the `~/.ssh/` directory). 

Every subsequent time you connect, your SSH client compares the server's current public key against the fingerprint saved in your local `known_hosts` file. If the keys match, the connection proceeds. If they do not match, SSH halts the connection and throws the "host key verification failed" error to protect you. 

This mismatch usually happens for legitimate administrative reasons:
* The remote server was rebuilt, reformatted, or its operating system was reinstalled.
* You are connecting to a new server that happens to have the exact same IP address or domain name as an older server you previously accessed.
* The server's SSH daemon configuration was regenerated.

However, it can also indicate a malicious man-in-the-middle (MitM) attack, which is why the SSH client treats the mismatch with extreme caution.

## Step-by-Step Solution

### Step 1: Verify the Cause of the Key Change
Before blindly deleting or editing configuration files, confirm why the key changed. If you recently rebuilt the target server, performed a cloud migration, or changed network hardware, the key change is expected and safe to bypass. If you have not changed anything on the server end, investigate potential network spoofing or unauthorized access before proceeding.

### Step 2: Remove the Outdated Key Using ssh-keygen
The cleanest way to remove an offending host key from your local machine without editing files manually is to use the built-in `ssh-keygen` utility. Run the following command in your terminal, replacing `your_server_ip` with the actual IP address or hostname of your target server:

```bash
ssh-keygen -R your_server_ip
```

This command automatically searches your `~/.ssh/known_hosts` file, locates the entry matching the specified IP or hostname, and deletes it.

### Step 3: Manually Edit the known_hosts File (Alternative)
If the automated command fails or you need to inspect the file directly, open the `known_hosts` file in a text editor:

```bash
nano ~/.ssh/known_hosts
```

Locate the line number corresponding to the offending server (the warning message from SSH often specifies the exact line number, such as `Offending ECDSA key in /home/user/.ssh/known_hosts:14`). Delete that specific line, save the file, and exit the editor.

### Step 4: Reconnect to the Remote Server
Once the old key has been removed from your `known_hosts` file, attempt to connect to the server again using your standard SSH command:

```bash
ssh username@your_server_ip
```

Because the server is no longer in your `known_hosts` file, the SSH client will treat this as a first-time connection. 

### Step 5: Accept the New Host Key Fingerprint
Upon reconnecting, you will see a prompt asking if you want to continue connecting:

```text
The authenticity of host 'your_server_ip (your_server_ip)' can't be established.
ED25519 key fingerprint is SHA256:AbCdEfGhIjKlMnOpQrStUvWxYz1234567890.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Type `yes` and press Enter. This action saves the new, updated cryptographic public key to your `~/.ssh/known_hosts` file, restoring normal access.

### Step 6: Test Non-Interactive Scripts or Automation
If this error was breaking an automated script, CI/CD pipeline, or backup routine, run a test execution of your script now. Ensure that automated keys (such as those used by Ansible, Jenkins, or cron jobs) also have access to the updated host keys under their respective service user accounts.

## Common Mistakes

A frequent mistake is using the `StrictHostKeyChecking no` setting globally as a permanent fix. While disabling strict checking stops the errors from appearing, it completely removes the security safeguards designed to protect your network traffic, leaving your connections vulnerable to interception. 

Another pitfall is editing the wrong `known_hosts` file. Remember that SSH configurations are user-specific. If you are running commands as a standard user (`~/.ssh/known_hosts`) but executing automated scripts via root (`/root/.ssh/known_hosts`), updating one will not fix errors originating from the other.

## Prevention Tips

To minimize future disruptions caused by changing host keys, avoid frequently reinstalling operating systems on servers with static IP addresses unless necessary. If you manage a dynamic cloud infrastructure where servers are routinely spun up and destroyed behind the same load balancers or floating IPs, implement proper configuration management tools to handle key rotation automatically.

If you control the remote servers, back up your SSH host keys (`/etc/ssh/ssh_host_*_key`) before performing routine maintenance or migrations. Restoring these existing keys to a newly deployed server prevents the fingerprint mismatch entirely, eliminating the need to update client-side configurations.