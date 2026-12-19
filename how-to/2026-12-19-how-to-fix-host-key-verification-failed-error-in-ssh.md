---
title: "How to Fix \"Host Key Verification Failed\" Error in SSH"
date: "2026-12-19T19:00:04.567Z"
slug: "how-to-fix-host-key-verification-failed-error-in-ssh"
type: "how-to"
description: "Learn how to troubleshoot and fix the SSH \"Host Key Verification Failed\" error step-by-step. Discover the root causes and best prevention practices."
keywords: "SSH error, host key verification failed, known_hosts, remote server connection, SSH troubleshooting, Linux command line"
---

## Problem Explanation

When attempting to connect to a remote server using the Secure Shell (SSH) protocol, users occasionally encounter a frustrating roadblock known as the "Host Key Verification Failed" error. This issue immediately halts the connection process, preventing any remote administration, file transfers, or command execution. 

Typically, the terminal output looks similar to this:
```text
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has changed.
The fingerprint for the ECDSA key sent by the remote server's IP address is
SHA256:AbC123XyZ789...
Please contact your administrator.
Add correct host key in your ~/.ssh/known_hosts file, or use `ssh-keygen` command to use keyprint Fingerprint.
Host key for [server_ip] has changed and you tried to connect to virtual development or_x/Key mismatch.
Offending RSA key in /(`/.ssh/known_hosts:14`)
Host key for [server_ip] cache mismatch.
Host key verification failed.
```

Instead of successfully logging into the remote machine, the client abruptly terminates the session. This behavior is an intentional security feature built into the SSH client designed to protect users from malicious network interception, but it can be triggered by completely benign administrative actions.

## Why It Happens

The root cause of this error lies in how SSH handles trust and cryptographic keys. When connecting to a remote server for the first time, the local SSH client records the server's unique public host key inside a local file named `known_hosts` (typically located in the user's `~/.ssh/` directory). Subsequent connections rely on this file to verify that the server hasn't changed its identity, ensuring the client is talking to the exact same machine.

However, the "Host Key Verification Failed" error occurs when the cryptographic fingerprint presented by the remote server does not match the fingerprint stored locally in the `known_hosts` file. This discrepancy happens under several normal scenarios:
* **Server Reinstallation:** The remote server underwent a complete operating system reinstallation or cloud instance rebuild, generating a brand-new SSH host key pair.
* **IP Address Reuse:** A cloud provider reassigned an IP address that previously belonged to a different server with a different host key.
* **Load Balancers:** The SSH connection was routed to a different backend node behind a load balancer that has a distinct host key.
* **Domain Name Changes:** The underlying DNS record changed, or multiple servers share the same alias.

## Step-by-Step Solution

### Step 1: Identify the Problematic IP or Hostname
Before modifying any configuration files, determine which server is causing the mismatch. Review the error message in the terminal, as it usually specifies the exact line number inside the `~/.ssh/known_hosts` file where the offending key is located. For example, if the error points to line 14, make note of that number to speed up the cleanup process.

### Step 2: Remove the Old Host Key Using `ssh-keygen`
The safest and most precise way to remove an outdated host key without editing text files manually is by utilizing the built-in `ssh-keygen` utility. Run the following command in your terminal, replacing `[server_ip_or_hostname]` with the actual IP address or domain of your remote server:

```bash
ssh-keygen -R [server_ip_or_hostname]
```

This command automatically searches your `~/.ssh/known_hosts` file, locates any entries matching the specified server, and deletes them. It also creates a backup file named `known_hosts.old` in the same directory just in case you need to revert the action.

### Step 3: Manually Edit the `known_hosts` File (Alternative)
If you prefer a manual approach or want to inspect the file directly, you can open the `known_hosts` file in a command-line text editor such as `nano` or `vim`:

```bash
nano ~/.ssh/known_hosts
```

Locate the line number referenced in the original error message (e.g., line 14). Delete that specific line entirely, save the file (in nano, press `Ctrl+O`, then `Enter`, followed by `Ctrl+X`), and exit the editor. Be careful not to delete entries belonging to other servers.

### Step 4: Reconnect to the Remote Server
With the outdated key removed from your local tracking file, initiate a fresh SSH connection to the remote machine:

```bash
ssh username@[server_ip_or_hostname]
```

Because the local client no longer has a record for this server, it will display a prompt asking you to verify the authenticity of the host. The output will look similar to this:

```text
The authenticity of host '[server_ip_or_hostname] (192.168.1.50)' can't be established.
ECDSA key fingerprint is SHA256:AbC123XyZ789...
Are you sure you want to continuing connecting (yes/no/[fingerprint])?
```

### Step 5: Verify and Accept the New Host Key
Before typing `yes`, confirm with your system administrator or verify via out-of-band communication (such as a cloud provider console) that the displayed fingerprint matches the legitimate server's new key. Once confirmed, type:

```text
yes
```

Press `Enter`. The SSH client will permanently append the new, valid public key to your `~/.ssh/known_hosts` file and proceed with the login authentication process.

## Common Mistakes

A frequent mistake made during troubleshooting is deleting the entire `known_hosts` file. While running `rm ~/.ssh/known_hosts` will clear the error, it forces your machine to forget the trusted keys of every other server you routinely access, creating unnecessary security prompts and manual verification work for your other environments. 

Another error involves ignoring the security warning entirely. If you receive this error unexpectedly—and you know the remote server has *not* been rebuilt or updated—do not simply bypass it. A sudden key change can indicate a malicious man-in-the-middle attack where an unauthorized entity is impersonating your target server. Always verify the context of the change before accepting a new key.

## Prevention Tips

To minimize future disruptions caused by host key mismatches, establish clear administrative protocols. When rebuilding virtual private servers or rotating cloud infrastructure, document the host key changes and notify team members who require access. 

If you manage a dynamic infrastructure utilizing frequent server rotations or elastic IP addresses, consider configuring your local SSH client config file (`~/.ssh/config`) to handle strict checking selectively. While disabling strict host key checking entirely via `StrictHostKeyChecking no` is discouraged due to security implications, targeted configuration rules for internal development environments can streamline workflows without exposing production infrastructure to unwarranted risks.