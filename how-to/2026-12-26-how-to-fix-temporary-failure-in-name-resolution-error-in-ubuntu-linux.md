---
title: "How to Fix \"Temporary failure in name resolution\" Error in Ubuntu Linux"
date: "2026-12-26T23:24:01.568Z"
slug: "how-to-fix-temporary-failure-in-name-resolution-error-in-ubuntu-linux"
type: "how-to"
description: "Learn how to troubleshoot and fix the frustrating 'Temporary failure in name resolution' error in Ubuntu Linux with this step-by-step technical guide."
keywords: "temporary failure in name resolution, ubuntu fix dns error, resolvectl, netplan dns ubuntu, ubuntu network troubleshooting"
---

## Problem Explanation

When working in Ubuntu Linux, encountering the `temporary failure in name resolution` error can instantly halt your workflow. This frustrating message typically appears when you attempt to use network utilities like `ping`, `apt update`, `curl`, or `wget` to reach an external domain name, but your system cannot translate that human-readable address into a machine-readable IP address. 

For instance, running a basic command to update your package lists might output an error block resembling this:

```bash
$ sudo apt update
Err:1 http://archive.ubuntu.com/ubuntu focal InRelease
  Temporary failure in name resolution
Err:2 http://security.ubuntu.com/ubuntu focal-security InRelease
  Temporary failure in name resolution
Reading package lists... Done
Building dependency awareness... Done
Reading state information... Done
Building dependency tree... Done
Reading state information... Done
Calculating service tables, building dependency lists and parameters.
W: Some archives may fail to get a package updates or resolution.
```

Similarly, trying to test your internet connection with `ping google.com` will immediately return: `ping: google.com: Temporary failure in name resolution`. Yet, if you try to ping a raw IP address directly (such as `ping 8.8.8.8`), the connection might succeed. This stark contrast is the definitive signature of a Domain Name System (DNS) configuration failure rather than a total loss of internet connectivity.

## Why It Happens

The root cause of this error is a breakdown in the Domain Name System (DNS) lookup chain on the local operating system. When you type a web address into your terminal or browser, your Ubuntu machine queries a DNS server to translate that domain into an IP address. If your system cannot reach a valid DNS server, if the local resolver daemon crashes, or if your network interface configuration lacks proper nameserver definitions, the lookup fails.

Modern Ubuntu distributions (versions 18.04 and newer) rely heavily on `systemd-resolved` and Netplan to manage network connections and local DNS resolution. If Netplan configuration files are malformed, if the symbolic link for `/etc/resolv.conf` becomes broken, or if your network manager overwrites your DNS settings with invalid local gateway configurations, the system loses its ability to resolve names. Consequently, even though your physical network interface might be up and connected, the operating system remains functionally isolated from the broader internet because it has lost its directory assistance.

## Step-by-Step Solution

### Step 1: Test Local Network and IP Connectivity
Before modifying DNS configurations, confirm whether your network stack has a basic connection to the outside world by pinging a known public IP address.

```bash
ping -c 4 8.8.8.8
```

If this command succeeds, your physical connection and routing tables are intact, and the issue is strictly isolated to DNS resolution. If it fails, your problem is a deeper network interface or gateway issue.

### Step 2: Check the Status of `systemd-resolved`
Ubuntu uses `systemd-resolved` to manage local name resolution. Verify that this service is active and running properly.

```bash
sudo systemctl status systemd-resolved
```

If the service is stopped or inactive, start and enable it with the following commands:

```bash
sudo systemctl enable --now systemd-resolved
```

### Step 3: Inspect and Fix `/etc/resolv.conf`
The `/etc/resolv.conf` file tells your system which nameservers to use. In modern Ubuntu, this file should ideally be a symbolic link pointing to `/run/systemd/resolve/stub-resolv.conf`. Check its status:

```bash
ls -l /etc/resolv.conf
```

If the link is broken or missing, you can manually recreate it or assign a temporary public DNS server (like Google or Cloudflare) to test functionality. To temporarily bypass systemd-resolved interference for testing purposes, back up the existing file and write a reliable nameserver directly:

```bash
sudo rm /etc/resolv.conf
echo "nameserver 1.1.1.1" | sudo tee /etc/resolv.conf
echo "nameserver 8.8.8.8" | sudo tee -a /etc/resolv.conf
```

After executing this, test your domain resolution again using `ping ubuntu.com`. If it succeeds, you know the issue lies within your upstream DNS assignment.

### Step 4: Configure Netplan Correctly
Permanent DNS configurations on Ubuntu are handled via Netplan YAML files located in `/etc/netplan/`. 

1. List the files in that directory to find your configuration file:
   ```bash
   ls /etc/netplan/
   ```
2. Open your configuration file (e.g., `01-netcfg.yaml` or `50-cloud-init.yaml`) using a text editor like nano:
   ```bash
   sudo nano /etc/netplan/01-netcfg.yaml
   ```
3. Ensure your `nameservers` block is properly formatted under your network interface. Indentation is critical in YAML files. Example configuration:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: true
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
```

4. Save the file and apply the changes using the Netplan apply command:
```bash
sudo netplan apply
```

### Step 5: Verify DNS Settings with `resolvectl`
Use the `resolvectl` utility to inspect which DNS servers your interfaces are currently querying.

```bash
resolvectl status
```

Review the output to ensure that a valid DNS server address is assigned to your active network interface. If you see local loopback addresses pointing to misconfigured routers (such as `127.0.0.53` failing to forward properly), you can override them directly via Netplan or by specifying upstream servers in the systemd-resolved configuration file located at `/etc/systemd/resolved.conf`.

### Step 6: Flush the DNS Cache
Sometimes cached negative responses cause persistent name resolution failures even after the underlying network issue has been corrected. Flush the local DNS cache to clear out stale entries:

```bash
sudo resolvectl flush-caches
```

Verify that the command executes without error, then attempt your package updates or web queries again.

## Common Mistakes

A frequent error administrators make when troubleshooting this problem is editing `/etc/resolv.conf` directly without realizing that `systemd-resolved` or NetworkManager will automatically overwrite their manual edits upon the next reboot or network restart. Always configure persistent DNS settings through Netplan or NetworkManager rather than relying on manual file edits to `/etc/resolv.conf`, unless you are intentionally troubleshooting and breaking out of the default management stack.

Another common pitfall is introducing syntax errors—specifically improper tab indentation—when modifying Netplan YAML configuration files. Because Netplan strictly requires spaces instead of tabs, a single indentation mistake will cause `sudo netplan apply` to fail completely, leaving your network configuration in a broken state.

## Prevention Tips

To minimize the chances of encountering name resolution failures in the future, always use reliable, highly available public DNS providers (such as Cloudflare's `1.1.1.1` or Google's `8.8.8.8`) as secondary or fallback nameservers in your Netplan configurations, rather than relying exclusively on potentially unstable local router DNS forwarding. 

Additionally, avoid modifying network configurations while running critical remote SSH sessions without a fallback mechanism, and always test Netplan changes using `sudo netplan try` instead of `sudo netplan apply`. The `try` command automatically reverts network changes if you lose connectivity, protecting you from locking yourself out of remote servers.