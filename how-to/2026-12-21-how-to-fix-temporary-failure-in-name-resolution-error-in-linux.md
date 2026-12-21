---
title: "How to Fix 'Temporary failure in name resolution' Error in Linux"
date: "2026-12-21T03:59:43.818Z"
slug: "how-to-fix-temporary-failure-in-name-resolution-error-in-linux"
type: "how-to"
description: "A practical, step-by-step technical guide to troubleshooting and fixing the 'Temporary failure in name resolution' error in Linux systems."
keywords: "Linux error fix, temporary failure in name resolution, DNS resolution Linux, resolv.conf, network troubleshooting Linux, systemd-resolved"
---

## Problem Explanation

The `Temporary failure in name resolution` error is one of the most common network-related issues encountered by Linux administrators and users alike. It typically manifests when attempting to use command-line utilities that rely on external domains, such as `ping`, `curl`, `wget`, or package managers like `apt`, `yum`, and `dnf`. 

When a user runs a command like `ping google.com`, instead of receiving a continuous stream of ICMP replies, the terminal immediately returns:
```bash
ping: google.com: Temporary failure in name resolution
```
This error indicates that the operating system knows it needs to reach a specific destination, but it cannot translate (resolve) the human-readable domain name into an IP address. Interestingly, if you bypass the Domain Name System (DNS) and ping the IP address directly (for example, `ping 8.8.8.8`), the connection often succeeds. This stark contrast immediately points the finger away from your physical network connection and squarely at your DNS resolution configuration.

## Why It Happens

At its core, this error occurs because the Linux system cannot successfully query a DNS server to translate a domain name into an IP address. There are several underlying triggers for this breakdown. Most frequently, the local resolver configuration file (`/etc/resolv.conf`) points to a non-responsive, incorrect, or unreachable nameserver IP address. 

Another common catalyst is a malfunctioning local DNS resolver daemon, such as `systemd-resolved` or `NetworkManager`, which manages network interfaces and automatically populates DNS settings. If the local daemon crashes, hangs, or encounters a configuration conflict, name resolution grinds to a halt. Finally, incorrect network interface configurations, disabled network cards, or misconfigured firewall rules blocking UDP port 53 (used for DNS queries) can also prevent name resolution requests from leaving or returning to the machine.

## Step-by-Step Solution

### Step 1: Verify Physical Connectivity and IP Routing
Before troubleshooting DNS, ensure your machine actually has a working connection to the local network and the internet. 

Test connectivity to a known public IP address using the `ping` command:
```bash
ping -c 4 8.8.8.8
```
If this command succeeds, your network interface is active and routing traffic properly, meaning the issue is strictly DNS-related. If it fails with "Network is unreachable," you must first fix your local network interface or gateway settings.

### Step 2: Test Direct DNS Resolution with Dig or Nslookup
Determine whether your system can reach a specific DNS server directly by bypassing the local resolver cache. Use `dig` to query Google's public DNS server (`8.8.8.8`) explicitly:
```bash
dig @8.8.8.8 google.com
```
If this returns a valid IP address under the "ANSWER SECTION," it proves your network can successfully communicate with external DNS servers, confirming that the problem lies solely within your local system's DNS configuration or resolver service.

### Step 3: Inspect and Fix `/etc/resolv.conf`
The `/etc/resolv.conf` file tells your Linux system which nameservers to use. View the contents of this file:
```bash
cat /etc/resolv.conf
```
Look for `nameserver` entries. If the file is empty, missing, or points to an outdated local IP (like `127.0.0.53` when `systemd-resolved` is inactive), name resolution will fail. 

You can temporarily fix this by adding reliable public nameservers (such as Cloudflare or Google) to the file:
```bash
sudo nano /etc/resolv.conf
```
Add the following lines:
```text
nameserver 1.1.1.1
nameserver 8.8.8.8
```
Save and close the file. *Note: On modern systemd-based distributions, `/etc/resolv.conf` is often a symlink and might be overwritten upon reboot. This step serves as an immediate diagnostic test.*

### Step 4: Restart the NetworkManager Service
If your distribution uses NetworkManager to manage network connections, restarting the service often clears out corrupted states and regenerates proper configuration files.

Run the following command to restart NetworkManager:
```bash
sudo systemctl restart NetworkManager
```
On distributions that manage networking via legacy network scripts or dedicated interface configurations, restart the networking service instead:
```bash
sudo systemctl restart networking
```

### Step 5: Check and Restart `systemd-resolved`
Many modern Linux distributions use `systemd-resolved` as a local network name resolution stub. If this service encounters an error, name resolution fails system-wide.

Check the status of the service:
```bash
sudo systemctl status systemd-resolved
```
If it is stopped or failed, restart it:
```bash
sudo systemctl restart systemd-resolved
```
To ensure that the systemd-resolved stub file is properly linked to `/etc/resolv.conf`, run:
```bash
sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

### Step 6: Flush the DNS Cache
Stale or corrupted DNS records residing in your local cache can cause persistent resolution failures. Flush the cache using the systemd resolver utility:
```bash
sudo resolvectl flush-caches
```
If your system uses an alternative caching daemon like `nscd` or `dnsmasq`, restart that specific service instead to clear out old records.

## Common Mistakes

A frequent mistake administrators make when encountering this error is aggressively editing `/etc/resolv.conf` without checking whether NetworkManager or `systemd-resolved` automatically overwrites that file. If you manually add nameservers to `/etc/resolv.conf` on a system managed by `systemd-resolved`, your changes will likely vanish the next time the network restarts or the system reboots. Always fix the upstream configuration in your network manager GUI, netplan configuration files, or systemd configuration files rather than relying solely on manual edits to symlinked system files.

Another pitfall is assuming the problem is hardware-related and unnecessarily reinstalling network drivers or replacing network interface cards. Always perform a ping test to an IP address (Step 1) before altering physical or kernel-level network settings.

## Prevention Tips

To prevent the "Temporary failure in name resolution" error from recurring, adopt robust network management practices. Always configure at least one secondary or backup nameserver (such as a secondary public DNS provider or a local secondary router IP) in your network configuration settings. If your primary DNS provider experiences an outage, a secondary nameserver ensures your system automatically fails over without breaking name resolution.

Additionally, avoid making ad-hoc manual changes to critical system networking files unless managed through persistent configuration management tools (like Netplan on Ubuntu or NetworkManager connection profiles). Regularly update your system packages to ensure that network daemon bugs residing in `systemd` or `NetworkManager` are patched promptly.