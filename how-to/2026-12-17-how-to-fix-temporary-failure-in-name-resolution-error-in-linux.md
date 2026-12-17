---
title: "How to Fix 'Temporary failure in name resolution' Error in Linux"
date: "2026-12-17T01:17:04.871Z"
slug: "how-to-fix-temporary-failure-in-name-resolution-error-in-linux"
type: "how-to"
description: "Learn how to troubleshoot and fix the 'Temporary failure in name resolution' error in Linux with this step-by-step technical guide."
keywords: "temporary failure in name resolution, linux dns error, fix linux network error, resolve, resolv.conf, networkmanager, systemd-resolved"
---

## Problem Explanation

The `Temporary failure in name resolution` is one of the most frustrating and common network-related errors encountered in Linux environments. When this issue occurs, your system is unable to translate human-readable domain names (such as `google.com` or `github.com`) into machine-readable IP addresses (such as `142.250.190.46`). 

You will typically see this error message when attempting to run package managers, fetch updates, clone repositories, or ping external servers. For example, running `sudo apt update` or `ping archive.ubuntu.com` will immediately return:
`ping: archive.ubuntu.com: Temporary failure in name resolution`
Despite the error implying a temporary glitch, it will often persist indefinitely until the underlying networking configuration, DNS resolver, or local routing table is repaired.

## Why It Happens

The root cause of this error almost always points to a breakdown in the Domain Name System (DNS) resolution chain. When you request a domain name, your Linux system queries a configured nameserver (like a local router, Google's `8.8.8.8`, or Cloudflare's `1.1.1.1`) to find the corresponding IP address. 

This failure can happen due to several distinct layers of the operating system. Most commonly, the local resolver configuration file (`/etc/resolv.conf`) is corrupted, missing, or pointing to an invalid nameserver. It can also occur if the local networking daemon (such as `NetworkManager` or `systemd-resolved`) crashes, if the network interface itself is down, or if a local firewall is inadvertently blocking outbound DNS queries on UDP/TCP port 53.

## Step-by-Step Solution

### Step 1: Verify Network Connectivity and Interface Status
Before troubleshooting DNS, ensure your machine actually has a physical or virtual link to the network. If the interface is down, name resolution is impossible.

Run the following command to check your network interfaces:
```bash
ip a
```
Look for your active interface (e.g., `eth0`, `enp3s0`, or `wlan0`) and ensure it has an assigned IP address and shows `state UP`. 

Next, test if you can reach a known public IP address directly, bypassing DNS entirely:
```bash
ping -c 3 8.8.8.8
```
If this ping succeeds, your hardware and basic routing are fine; the issue is strictly DNS resolution. If it fails, you have a broader network connection problem to fix first.

### Step 2: Check and Repair `/etc/resolv.conf`
The `/etc/resolv.conf` file tells your Linux system which nameservers to query. If this file is empty or points to a dead local gateway, resolution fails.

Inspect the contents of the file:
```bash
cat /etc/resolv.conf
```
You should see at least one nameserver entry, such as:
```text
nameserver 8.8.8.8
nameserver 1.1.1.1
```
If the file is empty or incorrect, you can temporarily add reliable public DNS servers by editing the file with root privileges:
```bash
sudo nano /etc/resolv.conf
```
Add the following lines:
```text
nameserver 8.8.8.8
nameserver 8.8.4.4
```
Save and exit the file. Note that modern Linux distributions using NetworkManager or `systemd-resolved` may overwrite this file upon reboot, but this step will instantly restore connectivity for immediate troubleshooting.

### Step 3: Restart the Local Networking Service
If your network daemon has hung or crashed, restarting the service will reinitialize the network stack and reload configurations.

On systems utilizing NetworkManager (common on Ubuntu, Fedora, and Debian workstations):
```bash
sudo systemctl restart NetworkManager
```

On headless servers utilizing `systemd-networkd`:
```bash
sudo systemctl restart systemd-networkd
```

After restarting the service, check its status to ensure it is running cleanly:
```bash
sudo systemctl status NetworkManager
```

### Step 4: Configure and Restart `systemd-resolved`
Many modern Linux distributions manage DNS via `systemd-resolved`. If this service encounters a conflict, name resolution breaks.

Check the status of the resolver:
```bash
sudo systemctl status systemd-resolved
```

If it is stopped or failed, start and enable it:
```bash
sudo systemctl enable --now systemd-resolved
```

Ensure that the symlink for `/etc/resolv.conf` points correctly to the systemd stub resolver. Run this command to fix the symlink if it was manually broken:
```bash
sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

### Step 5: Check Local Firewall Rules
Sometimes strict firewall rules or security modules block outbound DNS traffic on port 53. If you recently modified `iptables`, `nftables`, or `UFW`, this may be the culprit.

To check if UFW is blocking traffic, temporarily disable it for testing purposes:
```bash
sudo ufw disable
```
Test your DNS resolution again (e.g., `ping google.com`). If it works, your firewall rules are dropping DNS packets. Re-enable UFW (`sudo ufw enable`) and inspect your rules to ensure outbound traffic on port 53 (UDP and TCP) is permitted.

### Step 6: Test Name Resolution Directly with `dig` or `nslookup`
To verify that your fixes are working and to bypass local application caches, use diagnostic tools to query a DNS server directly.

Run `dig` against a reliable public resolver:
```bash
dig @8.8.8.8 google.com
```
If this command returns a valid IP address under the `ANSWER SECTION`, your system can successfully query external nameservers. You can also test the local resolver using:
```bash
nslookup google.com
```

## Common Mistakes

A frequent mistake administrators make when encountering this error is manually editing `/etc/resolv.conf` without realizing that tools like NetworkManager will overwrite the file during the next network state change. Permanent changes must be made through your network manager's configuration profile or netplan configuration, rather than hacking the resolv.conf file directly.

Another error is ignoring local caching issues. Sometimes the DNS configuration is completely correct, but a stale entry remains in a local caching daemon like `nscd` or `dnsmasq`. Failing to flush local caches after fixing a DNS issue can lead to prolonged troubleshooting of a problem that is already solved. Flush caches when in doubt.

## Prevention Tips

To prevent the "Temporary failure in name resolution" error from recurring, always configure multiple redundant nameservers in your network settings (e.g., primary to a local gateway or enterprise DNS, and secondary to a public provider like Cloudflare or Google). This ensures failover if a primary local DNS server goes offline.

Implement configuration management best practices. If you manage servers via configuration management tools (Ansible, Puppet, Chef), ensure your DNS templates are explicitly defined and tested. Finally, avoid making ad-hoc, manual modifications to networking files on production systems without updating your centralized configuration source of truth.