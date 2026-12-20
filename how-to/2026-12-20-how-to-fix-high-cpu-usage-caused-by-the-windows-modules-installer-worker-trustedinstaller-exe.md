---
title: "How to Fix High CPU Usage Caused by the Windows Modules Installer Worker (TrustedInstaller.exe)"
date: "2026-12-20T23:03:31.118Z"
slug: "how-to-fix-high-cpu-usage-caused-by-the-windows-modules-installer-worker-trustedinstaller-exe"
type: "how-to"
description: "Learn how to troubleshoot and fix high CPU usage caused by TrustedInstaller.exe in Windows with this step-by-step technical guide."
keywords: "TrustedInstaller.exe, Windows Modules Installer Worker, high CPU usage Windows, fix high CPU Windows 10 11, Windows Update high CPU"
---

## Problem Explanation

When opening the Windows Task Manager, users experiencing performance degradation often notice a process named **Windows Modules Installer Worker**—or its underlying executable, **TrustedInstaller.exe**—consuming between 50% and 100% of the CPU resources. This spike typically coincides with a sluggish system response, heavy disk activity, and fan noise running at maximum capacity. 

The symptom manifests as a persistent background process that refuses to terminate, preventing the computer from entering an idle state. Users may also notice that attempts to shut down or restart the system take significantly longer than usual, as Windows hangs while trying to complete pending operations associated with this service.

## Why It Happens

The root cause of this behavior lies in the core architecture of the Windows Update ecosystem. `TrustedInstaller.exe` is a built-in Windows service responsible for installing, modifying, and removing Windows updates and optional components. It operates with elevated system privileges to ensure critical system files are altered safely. 

High CPU usage occurs when the Windows Modules Installer Worker gets stuck processing a backlog of updates, analyzing corrupted update cache files, or indexing system component stores (`WinSxS`). If an update installation is interrupted, fails silently, or encounters a conflict, the worker thread enters a continuous loop of retrying the operation. Consequently, the system continuously attempts to apply updates in the background, locking up hardware resources indefinitely.

## Step-by-Step Solution

### Step 1: Temporarily Change the Windows Update Service Startup Type
Switching the Windows Update service startup type forces the current hanging worker process to terminate, breaking the infinite processing loop.

1. Press `Win + R` to open the Run dialog box.
2. Type `services.msc` and press `Enter`.
3. Scroll down and locate **Windows Update**.
4. Right-click **Windows Update** and select **Properties**.
5. Change the **Startup type** dropdown menu from *Automatic* to *Manual*.
6. Click **Apply** and then click **Stop** if the service is currently running.
7. Click **OK** and restart your computer.

### Step 2: Run the Windows Update Troubleshooter
Windows includes a built-in diagnostic tool designed to automatically detect and repair corrupt update databases that frequently trigger runaway `TrustedInstaller.exe` behavior.

1. Open the Windows Start menu and type `Troubleshoot settings`, then press `Enter`.
2. Click on **Additional troubleshooters** (or *Other troubleshooters* in Windows 11).
3. Locate **Windows Update** in the list and click **Run the troubleshooter** (or *Run*).
4. Follow any on-screen prompts and allow the utility to apply recommended fixes.
5. Restart your computer once the process completes.

### Step 3: Clear the SoftwareDistribution Cache
Corrupted cache files inside the SoftwareDistribution directory are a primary catalyst for infinite installation loops. Resetting this folder forces Windows to download a fresh, uncorrupted copy of pending updates.

1. Press `Win + X` and select **Terminal (Admin)** or **Command Prompt (Admin)**.
2. Stop the update-related services by running the following commands sequentially:
   ```cmd
   net stop wuauserv
   net stop cryptSvc
   net stop bits
   net stop msiserver
   ```
3. Open File Explorer and navigate to `C:\Windows\SoftwareDistribution`.
4. Select all files and folders inside the `SoftwareDistribution` directory and delete them. (If a file is in use, reboot into Safe Mode and repeat this step).
5. Restart the services by executing these commands in your administrative terminal:
   ```cmd
   net start wuauserv
   net start cryptSvc
   net start bits
   net start msiserver
   ```

### Step 4: Run DISM and SFC Scans
Corrupted system files can prevent `TrustedInstaller.exe` from successfully verifying or applying package manifests, causing the process to hang indefinitely.

1. Open **Command Prompt as Administrator** via the Start menu search.
2. Type the following command to check and repair the system image, then press `Enter`:
   ```cmd
   DISM.exe /Online /Cleanup-image /Restorehealth
   ```
   *(Note: This process may take 10 to 20 minutes to complete).*
3. Once the DISM scan finishes, run the System File Checker utility by typing:
   ```cmd
   sfc /scannow
   ```
4. Allow the scan to complete and replace any corrupted files, then reboot your system.

### Step 5: Reset the Windows Update Service Startup Type
After clearing the cache and repairing system files, restore the update service to its default configuration so normal patch management can resume safely.

1. Press `Win + R`, type `services.msc`, and press `Enter`.
2. Find and right-click **Windows Update**, then select **Properties**.
3. Change the **Startup type** back to **Automatic**.
4. Click **Start** to restart the service, then click **OK**.

### Step 6: Install Pending Updates Manually
With the cache cleared and services reset, forcing a manual check ensures that any stalled updates install cleanly without hanging.

1. Open the Start menu and navigate to **Settings** (`Win + I`).
2. Click on **Windows Update** (or *Update & Security*).
3. Click **Check for updates**.
4. Allow Windows to download and install any pending updates completely, and perform any required reboots.

## Common Mistakes

A frequent error users make when troubleshooting this issue is forcefully terminating `TrustedInstaller.exe` or `TiWorker.exe` via Task Manager without stopping the underlying Windows Update service first. Doing this rarely solves the problem; Windows will simply respawn the process instantly, often resulting in further file corruption within the component store. 

Another mistake is disabling the Windows Update service permanently. While this stops the CPU spike temporarily, it leaves the operating system vulnerable to unpatched security exploits and breaks future software compatibility. Always use a manual reset approach rather than a permanent disablement.

## Prevention Tips

To prevent high CPU usage from recurring, configure your system to install updates during designated off-peak hours by setting active hours in the Windows Update settings menu. This ensures that heavy background installations do not interfere with active workflows. 

Additionally, avoid abruptly shutting down or hard-powering off the computer while a Windows update notification is displayed on the sign-in screen or shutdown menu. Allowing update sequences to finish completely preserves the integrity of the component store and keeps the Windows Modules Installer Worker operating efficiently.