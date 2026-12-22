---
title: "How to Fix Windows 10/11 Automatic Repair Loop (Preparing Automatic Repair / Diagnosing Your PC)"
date: "2026-12-22T17:23:48.007Z"
slug: "how-to-fix-windows-10-11-automatic-repair-loop-preparing-automatic-repair-diagnosing-your-pc"
type: "how-to"
description: "A comprehensive technical guide to fixing the Windows 10 and Windows 11 automatic repair loop, featuring command-line fixes, BCD rebuilds, and preventative maintenance."
keywords: "Windows automatic repair loop, preparing automatic repair fix, diagnosing your pc error windows 10 11, bootrec fixmbr bcd rebuild, windows boot repair"
---

## Problem Explanation

The Windows Automatic Repair loop is one of the most frustrating startup failures encountered in Windows 10 and Windows 11. When this error occurs, the computer boots past the initial manufacturer logo, only to display a black screen with the message "Preparing Automatic Repair" or "Diagnosing your PC." 

Instead of successfully repairing the system, the process stalls, the screen goes blank, and the computer either restarts automatically or drops into the Advanced Startup environment with a message stating that Automatic Repair couldn't repair your PC. Users find themselves trapped in an endless cycle of reboots, unable to access the desktop, launch applications, or retrieve local files through normal means.

## Why It Happens

This loop is triggered when the operating system detects a critical failure during the boot sequence and fails to self-correct. The root causes generally fall into three categories: corrupted system files, damaged boot configuration data (BCD), or faulty hardware. 

On the software side, incomplete Windows updates, aggressive third-party antivirus software, sudden power outages during write operations, or corrupted drivers can damage the Master Boot Record (MBR) or the GUID Partition Table (GPT). When Windows tries to load these corrupted structures, the built-in diagnostic tool launches, fails to find a valid boot path, and restarts the cycle. Hardware issues—such as a failing Solid State Drive (SSD), loose RAM sticks, or failing peripheral connections—can also corrupt read/write operations during startup, mimicking a software-based boot loop.

## Step-by-Step Solution

### Step 1: Access the Advanced Startup Environment
If your computer cannot boot normally, you must force it into the recovery environment. Turn on your PC, and as soon as the Windows logo or manufacturer splash screen appears, press and hold the physical power button for 5 to 10 seconds to force a hard shutdown. Repeat this process two to three times. On the third consecutive interruption, Windows will recognize that a boot failure is occurring and will automatically load the "Automatic Repair" screen, giving you access to troubleshooting tools. Click **Advanced options** to proceed.

### Step 2: Run Startup Repair from Advanced Options
From the Advanced options menu, navigate to **Troubleshoot** > **Advanced options** > **Startup Repair**. Select your user account, enter your administrator password if prompted, and let the diagnostic utility scan your system. This tool specifically targets missing or damaged system files required for booting. If Startup Repair successfully resolves the underlying file corruption, your computer will reboot normally into Windows. If it fails, proceed to the command-line troubleshooting steps.

### Step 3: Repair the Master Boot Record and BCD via Command Prompt
Corrupted Boot Configuration Data is the most frequent culprit behind the repair loop. Navigate back to **Troubleshoot** > **Advanced options** > **Command Prompt**. Type the following commands one by one, pressing **Enter** after each:

```cmd
bootrec /fixmbr
bootrec /fixboot
bootrec /scanos
bootrec /rebuildbcd
```

If the `/fixboot` command returns an "Access is denied" error, you will need to temporarily reassign a drive letter to the EFI system partition and format it. Run `diskpart`, type `list disk`, select your boot disk using `select disk X` (replace X with your disk number), type `list volume`, locate the EFI volume, select it using `select volume Y`, assign a letter with `assign letter=Z:`, and exit diskpart by typing `exit`. Then, run `format Z: /FS:FAT32` followed by a final `bcdboot C:\Windows /s Z: /f UEFI` command.

### Step 4: Check and Repair Corrupted System Files
If the boot records are intact, underlying operating system files may be damaged. Open the **Command Prompt** from the Advanced Startup options using the method in Step 3. To scan and repair system images and core files, execute the Deployment Image Servicing and Management (DISM) tool followed by the System File Checker:

```cmd
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

The DISM command uses Windows Update to replace damaged system image files, while SFC scans all protected system files and replaces corrupted files with a cached copy. Allow both scans to complete fully. This process may take 15 to 30 minutes depending on your drive speed.

### Step 5: Disable Automatic Startup Repair Permanently (Diagnostic Method)
If you need to bypass the loop temporarily to back up data or investigate specific log files, you can disable the automatic recovery trigger. Open the **Command Prompt** from the Advanced options menu and type the following command:

```cmd
bcdedit /set {default} recoveryenabled No
```

Press **Enter**. This command forces Windows to stop looping into the repair environment and instead display the exact Blue Screen of Death (BSOD) error code or fail to boot cleanly, providing you with a specific error code (such as `INACCESSIBLE_BOOT_DEVICE` or `CRITICAL_PROCESS_DIED`) that points directly to the failing driver or hardware component.

### Step 6: Perform a System Restore
If the automatic repair loop began immediately after installing a recent Windows update, driver, or software package, rolling back the system state will likely resolve the issue. Go to **Troubleshoot** > **Advanced options** > **System Restore**. Choose your user account, select a restore point created *before* the loop started, and follow the on-screen prompts to apply the rollback. System Restore does not affect personal files, but it will remove recently installed applications and drivers that caused the boot failure.

## Common Mistakes

A frequent error users make is blindly executing the `bootrec /fixboot` command without checking partition layouts, leading to frustration when access is repeatedly denied. Another common pitfall is formatting the wrong drive partition during manual BCD rebuilds, which can permanently wipe personal data or operating system files. Always verify your drive letters using the Diskpart utility before running formatting commands in the recovery environment. Finally, many users attempt to factory reset their PC immediately without first attempting a System Restore or running SFC/DISM scans, resulting in unnecessary data loss.

## Prevention Tips

To minimize the chances of encountering an automatic repair loop in the future, practice disciplined system maintenance. Always use a reliable Uninterruptible Power Supply (UPS) to prevent sudden power cuts during Windows updates, which are the primary cause of BCD corruption. Avoid force-shutting down your computer during shutdown or restart sequences unless the system is completely frozen. Regularly back up critical data to an external drive or cloud storage, and keep a bootable Windows installation USB flash drive on hand so you can easily run advanced recovery commands without relying on the built-in, and often fragile, local recovery partition.