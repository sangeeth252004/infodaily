---
title: "How to Fix 'No Bootable Device Found' Error in Windows 10/11"
date: "2026-12-03T12:16:34.476Z"
slug: "how-to-fix-no-bootable-device-found-error-in-windows-10-11"
type: "how-to"
description: "A practical technical guide to troubleshooting and fixing the \"No Bootable Device Found\" error on Windows 10 and 11 PCs."
keywords: "No bootable device found, Windows 10 error, Windows 11 boot error, UEFI boot fix, command prompt bootrec, missing boot drive"
---

## Problem Explanation

The "No Bootable Device Found" error is one of the most frustrating startup failures you can encounter on a Windows 10 or Windows 11 PC. When you power on your computer, instead of the familiar login screen, you are greeted with a stark black or blue screen displaying a variation of the message: "No bootable device found," "Default Boot Device Missing or Boot Failed," or "Reboot and Select Proper Boot Device." 

At this point, the system is completely locked down. The motherboard is actively searching for an operating system to load into memory, but it cannot locate valid boot files or, in more severe cases, it cannot detect the hard drive or SSD itself. The computer is essentially running blind, unable to bridge the gap between hardware initialization and the Windows operating system.

## Why It Happens

This error stems from a disconnect between the motherboard's firmware (BIOS or UEFI) and your storage drive. There are three primary root causes for this behavior. First, your boot order may have been scrambled after a system update, a power surge, or a dead CMOS battery, causing the motherboard to look for Windows on a secondary storage drive, a wiped USB thumb drive, or a network adapter instead of your primary SSD. 

Second, the partition table or the Master Boot Record (MBR) / GUID Partition Table (GPT) housing your Windows bootloader may have become corrupted due to an abrupt shutdown, failed update, or malware. Finally, physical hardware failure is a frequent culprit. If the M.2 NVMe drive, SATA SSD, or traditional mechanical hard drive has physically disconnected from its slot or suffered complete hardware failure, the system behaves as if no drive exists at all.

## Step-by-Step Solution

### Step 1: Check Physical Hardware Connections
Before modifying software or firmware settings, verify that your storage drive is physically connected to your motherboard. If you are using a desktop PC, power down the system, unplug the power cable, and open the chassis. Locate your storage drives and ensure the SATA data and power cables are firmly seated. If you are using an M.2 NVMe SSD, remove the securing screw, gently pull the drive out of its slot, re-insert it at a 30-degree angle, press it down flat, and secure the screw. For laptops, internal hardware checking can be more complex, but a loose drive connection can still occur after a heavy drop or bump. Once verified, power the machine back on.

### Step 2: Access BIOS/UEFI Settings to Verify Boot Order
If the hardware is secure, you need to check if the motherboard can actually "see" the drive. Restart your computer and repeatedly tap the designated BIOS entry key—usually `F2`, `F12`, `Del`, or `Esc` (depending on your motherboard manufacturer) during the initial splash screen. 
1. Navigate to the **Boot** tab using your keyboard or mouse.
2. Look for the **Boot Priority Order** or **Boot Options**.
3. Ensure that **Windows Boot Manager** is set as Boot Option #1, *not* your physical hard drive brand name or another peripheral. 
4. Press `F10` to save changes and exit.

### Step 3: Switch Between UEFI and Legacy Boot Modes
Modern Windows 10 and 11 installations require the UEFI (Unified Extensible Firmware Interface) boot mode paired with a GPT partition style. If your BIOS accidentally reverted to Legacy (or CSM - Compatibility Support Module) mode, it will fail to read a UEFI-formatted Windows drive.
1. Re-enter your BIOS/UEFI settings.
2. Locate the **Boot Mode**, **OS Selection**, or **CSM** setting.
3. If it is set to Legacy or CSM, switch it to **UEFI**. Conversely, if your older installation relied on Legacy, switch it to Legacy.
4. Save and exit (`F10`). 

### Step 4: Rebuild the BCD (Boot Configuration Data) via Command Prompt
If the drive is detected and the boot mode is correct, the underlying Windows bootloader may be corrupted. You will need a Windows installation media USB drive to access the recovery environment.
1. Insert a bootable Windows 10/11 installation USB and boot from it.
2. On the setup screen, click **Next**, then select **Repair your computer** in the bottom-left corner.
3. Navigate to **Troubleshoot** > **Advanced options** > **Command Prompt**.
4. Type the following commands one by one, pressing `Enter` after each:
   ```cmd
   bootrec /fixmbr
   bootrec /fixboot
   bootrec /scanos
   bootrec /rebuildbcd
   ```
5. If prompted to add the installation to the boot list, press `Y` or `Yes`.

### Step 5: Run a Disk Check for File System Errors
Corrupted file systems can prevent the operating system from loading its core components. While still inside the Command Prompt from the previous step, you can scan and repair drive corruption.
1. Type the following command to check your primary drive (assuming `C:` is your Windows partition) and press `Enter`:
   ```cmd
   chkdsk C: /f /r
   ```
2. Allow the utility to scan the disk for bad sectors and repair logical file system errors. This process can take anywhere from a few minutes to over an hour depending on drive size.
3. Once completed, type `exit` and restart your computer normally.

### Step 6: Reset BIOS to Factory Defaults
Sometimes, corrupted NVRAM data within the motherboard's firmware can cause persistent boot failures. Resetting the BIOS clears out erroneous hardware maps.
1. Enter your BIOS/UEFI settings menu.
2. Look for an option labeled **Load Optimized Defaults**, **Reset to Default**, or **Factory Reset**.
3. Select it, confirm the action, and then re-enable any critical settings like AHCI mode for storage.
4. Save changes and reboot.

## Common Mistakes

One of the most frequent mistakes users make when tackling this error is attempting to reinstall Windows entirely before checking the physical hardware or BIOS settings. Wiping your drive or buying a replacement SSD is completely unnecessary if the original drive is merely loose or if the boot order was accidentally changed by a secondary USB device plugged into the machine. 

Another pitfall is running `bootrec /fixboot` and blindly accepting an "Access is Denied" error without formatting the EFI partition first, or failing to realize that mismatched UEFI and Legacy settings will render all command-line repair attempts useless. Always verify your BIOS settings and partition types before running low-level repair commands.

## Prevention Tips

To keep this error from recurring, always practice safe system shutdown habits—avoid holding down the physical power button to force a shutdown unless the system is completely frozen. Sudden power cuts during critical background updates are the primary catalyst for corrupted boot configurations. 

Additionally, if your PC takes longer than usual to remember the time or regularly forgets your BIOS configurations, replace the coin-sized CR2032 CMOS battery on your motherboard; a dying battery resets your BIOS to default settings every time the computer loses AC power. Finally, create a Windows recovery USB drive and keep it in a safe place so you always have immediate access to diagnostic tools if storage communication errors pop up in the future.