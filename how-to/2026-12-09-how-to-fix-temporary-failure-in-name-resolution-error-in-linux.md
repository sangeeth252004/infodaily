---
title: "How to Fix 'Temporary failure in name resolution' Error in Linux"
date: "2026-12-09T09:42:59.433Z"
slug: "how-to-fix-temporary-failure-in-name-resolution-error-in-linux"
type: "how-to"
description: "Learn how to troubleshoot and fix the 'Temporary failure in name resolution' error in Linux step-by-step. Practical solutions for DNS, network, and systemd-resolved issues."
keywords: "temporary failure in name resolution, linux dns error, resolvectl, /etc/resolv.conf, network troubleshooting linux, fix name resolution error"
---

## Problem Explanation

Have you ever tried to run `apt update`, `curl`, or `ping google.com` on your Linux machine, only to be greeted by the frustrating message: `temporary failure in name resolution`? This is one of the most common network-related errors encountered by Linux users, whether they are running Ubuntu, Debian, CentOS, or Fedora. 

When this error pops up, it means your operating system knows *what* it wants to reach (like a domain name), but it has completely lost its ability to translate that human-readable address into a machine-readable IP address. Your web browser, package manager, and command-line utilities suddenly stop working for external sites, even though your physical network cable might be plugged in and your local network connection seems otherwise fine.

## Why It Happens

At its core, the "temporary failure in name resolution" error is a DNS (Domain Name System) issue. Your Linux system relies on a DNS resolver to look up domain names. When you type a web address, your system asks a DNS server for the corresponding IP address. If this query fails—either because your network interface is down, your local DNS configuration file is corrupted, the DNS servers are unreachable, or the local caching service has crashed—you get this exact error message.

Common triggers include a misconfigured `/etc/resolv.conf` file, a dropped Wi-Fi or Ethernet connection, issues with `systemd-resolved` (the network name resolution service used by many modern Linux distributions), or network manager conflicts. Because Linux relies heavily on text-based configuration files and modular networking services, a single typo or a dropped daemon can break the entire name resolution chain.

## Step-by-Step Solution

Let's troubleshoot and fix this issue systematically. Open your terminal and follow these steps.

### Step 1: Test Your Internet Connection via IP Address

Before diving into DNS settings, verify whether your system can actually reach the outside world. Try pinging a public IP address directly, such as Google's primary DNS server (`8.8.8.8`):

```bash
ping -c 4 8.8.8.8
```

If this command succeeds and returns packets, your internet connection is working, which confirms the issue is strictly related to DNS name resolution. If this fails, your underlying network connection or gateway is down, and you should check your physical cables or Wi-Fi settings first.

### Step 2: Check and Update `/etc/resolv.conf`

The `/etc/resolv.conf` file tells your Linux system which DNS servers to use. Sometimes this file gets wiped out, points to a dead local loopback address, or becomes misconfigured.

Open the file in a text editor with sudo privileges:

```bash
sudo nano /etc/resolv.conf
```

Look for the `nameserver` entries. If they are missing, incorrect, or pointing to an invalid address, add reliable public DNS servers like Google's or Cloudflare's. Add these lines to the file:

```text
nameserver 8.8.8.8
nameserver 1.1.1.1
```

Save and exit the file. *Note: On many modern systems managed by NetworkManager or systemd-resolved, editing this file directly is only a temporary fix because the file gets overwritten on reboot.*

### Step 3: Restart the Networking or NetworkManager Service

If your network settings became out of sync, restarting your network management daemon often resolves the problem instantly. 

Depending on your Linux distribution, run one of the following commands:

For systems using NetworkManager (Ubuntu, Fedora, Debian, Mint):
```bash
sudo systemctl restart NetworkManager
```

For server systems using traditional networking:
```bash
sudo systemctl restart networking
```

Once the service restarts, try pinging a domain name again to see if name resolution has been restored.

### Step 4: Fix and Restart `systemd-resolved`

Modern systemd-based Linux distributions use `systemd-resolved` to handle local name resolution. If this service crashes or loses its configuration symlink, name resolution breaks completely.

First, check the status of the service:
```bash
sudo systemctl status systemd-resolved
```

If it is stopped or failed, restart it:
```bash
sudo systemctl restart systemd-resolved
```

Next, ensure that the resolv.conf symlink is properly configured. Many systems expect `/etc/resolv.conf` to be a symlink pointing to the systemd stub resolver. Recreate this link by running:

```bash
sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

### Step 5: Verify DNS Settings with `resolvectl`

If your system uses `systemd-resolved`, you can check which DNS servers your network interfaces are currently using with the `resolvectl` command:

```bash
resolvectl status
```

Look at the output under your active network interface (such as `eth0` or `wlan0`). If no DNS servers are listed, or if they are pointing to incorrect local addresses, you can manually assign DNS servers to that interface. For example, to set Cloudflare DNS on an interface named `eth0`, run:

```bash
sudo resolvectl dns eth0 1.1.1.1 8.8.4.4
sudo resolvectl domain eth0 ~.
```

### Step 6: Flush the DNS Cache

Stale or corrupted DNS records stored in your local cache can sometimes trigger resolution failures. Clearing the cache forces your system to fetch fresh data.

If you are running `systemd-resolved`, flush the cache with this command:

```bash
sudo systemd-resolve --flush-caches
```

*(On newer distributions, you can use `sudo resolvectl flush-caches` instead).* If you have `dnsmasq` or another caching daemon installed, restart that specific service as well.

## Common Mistakes

When trying to fix the "temporary failure in name resolution" error, people often make a few critical errors. 

The most common mistake is editing `/etc/resolv.conf` manually on an Ubuntu or Fedora desktop without realizing that NetworkManager or `systemd-resolved` will overwrite those changes the moment the network reconnects or the system reboots. Always configure your DNS settings through your network GUI manager, Netplan, or NetworkManager configuration profiles rather than relying solely on manual edits to `resolv.conf`.

Another mistake is forgetting to restart network daemons after making configuration changes. Simply editing a file is not enough; the networking stack must reload the new parameters to apply them.

## Prevention Tips

To keep this error from ruining your workflow in the future, follow these preventative best practices:

Always configure a reliable fallback DNS server (such as `1.1.1.1` or `8.8.8.8`) in your network connection settings, rather than relying exclusively on your router's default local DNS proxy, which can frequently hang or drop requests. 

If you manage servers or static environments, use Netplan or NetworkManager configuration files to explicitly define static DNS servers so they persist through reboots and system updates. Regularly check your system logs (`journalctl -u systemd-resolved`) if you notice intermittent DNS hiccups, as early warnings can help you address failing network hardware or upstream resolver issues before they result in total downtime.