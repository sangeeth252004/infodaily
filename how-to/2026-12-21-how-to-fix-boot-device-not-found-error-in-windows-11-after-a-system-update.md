---
title: "How to Fix \"Boot Device Not Found\" Error in Windows 11 After a System Update"
date: "2026-12-21T22:22:50.692Z"
slug: "how-to-fix-boot-device-not-found-error-in-windows-11-after-a-system-update"
type: "how-to"
description: "A comprehensive technical guide to fixing the \"Boot Device Not Found\" error in Windows 11 following a system update, complete with step-by-step troubleshooting instructions."
keywords: "Windows 11 boot device not found, fix boot error after update, Windows bootloader repair, UEFI boot settings, diskpart command, BCD rebuild"
---

## Problem Explanation

The "Boot Device Not Found" error in Windows 11 typically presents itself immediately after powering on the computer or restarting following the installation of a Windows cumulative or feature update. Instead of the standard Windows login screen or lock screen, the system halts during the early POST (Power-On Self-Test) phase or shortly thereafter. Users are generally greeted with a stark black screen displaying hard-coded motherboard text such as: *"Boot Device Not Found. Please install an operating system on your hard disk,"* or *"No bootable device found."* 

In some hardware implementations—particularly on HP, Dell, or Lenovo machines—the system may drop directly into a hardware diagnostics utility or loop continuously between the manufacturer splash screen and the storage error notification. This critical stop state indicates that the motherboard firmware (UEFI or BIOS) can no longer locate a valid bootloader, storage controller, or partition structure required to hand off control to the Windows 11 operating system kernel.

## Why It Happens

This specific error occurs predominantly because system updates in Windows 11 frequently modify or interact with low-level storage architecture, partition tables, and the EFI System Partition (ESP). During an update, Windows may attempt to update system drivers, modify the Windows Recovery Environment (WinRE), or rewrite aspects of the Boot Configuration Data (BCD). 

If the update process is interrupted, or if there is a conflict between the new update and legacy motherboard firmware settings, the UEFI boot entries stored in the non-volatile RAM (NVRAM) can become corrupted, reset, or accidentally deleted. Additionally, updates can occasionally trigger storage controller mode changes in the BIOS—such as switching dynamically between RAID, AHCI, or Intel VMD—rendering the primary NVMe or SSD invisible to the motherboard until the correct hardware communication protocol is restored.

## Step-by-Step Solution

### Step 1: Perform a Hard Reset and Disconnect External Peripherals
Before attempting complex software fixes, eliminate temporary hardware communication failures and static charge loops that can cause the motherboard to drop recognition of storage drives.
1. Shut down the computer completely by holding the physical power button for 10 seconds.
2. Disconnect all external USB drives, docking stations, external monitors, and non-essential peripherals.
3. Unplug the power cable (for desktop systems) or the power adapter and removable battery (for compatible laptops).
4. Press and hold the power button continuously for 30 seconds to drain residual electrical charge from the capacitors.
5. Reconnect only the primary power source, keyboard, and mouse, then power on the system to check if the drive is recognized.

### Step 2: Verify and Correct Boot Order in UEFI/BIOS Settings
System updates can sometimes reset motherboard NVRAM settings, causing the primary drive to fall out of the designated boot sequence.
1. Power on the system and immediately tap the designated BIOS/UEFI entry key repeatedly (commonly `F2`, `F12`, `Del`, or `Esc` depending on the motherboard manufacturer).
2. Navigate to the **Boot** or **Startup** tab using the arrow keys.
3. Check the **Boot Priority Order** or **UEFI Boot Order**. Ensure that **Windows Boot Manager** is set as the primary boot device, rather than the raw physical SSD or HDD name.
4. If using legacy storage modes, ensure that **Secure Boot** and **CSM (Compatibility Support Module)** settings match the configuration used when Windows 11 was originally installed (typically Secure Boot Enabled, CSM Disabled for native UEFI/GPT setups).
5. Save changes and exit (usually by pressing `F10`) and restart the computer.

### Step 3: Access the Windows Recovery Environment (WinRE)
If the system still fails to boot automatically, you must access advanced troubleshooting tools using installation media.
1. Create a bootable Windows 11 USB installer using the official Media Creation Tool on a working computer.
2. Insert the USB into the affected machine and boot from it by pressing your system's boot menu key (e.g., `F12`).
3. On the Windows Setup screen, select your language preferences and click **Next**.
4. Click **Repair your computer** in the bottom-left corner of the window instead of installing.
5. Navigate to **Troubleshoot** > **Advanced options** > **Command Prompt**.

### Step 4: Run Hardware and Drive Checks via Diskpart
Verify that the operating system drive is still physically and logically visible to the environment.
1. In the Command Prompt window, type `diskpart` and press **Enter**.
2. Type `list disk` to view all connected storage drives. Verify that your primary system disk is listed with the correct capacity.
3. Type `list volume` to view all partitions. Look for the EFI system partition (usually formatted as FAT32, roughly 100MB to 500MB in size) and your main Windows partition (usually NTFS).
4. Note the drive letter assigned to your Windows partition (e.g., `C:` or `D:`) and the EFI partition.
5. Type `exit` to leave the diskpart utility.

### Step 5: Rebuild the Boot Configuration Data (BCD)
Corrupted boot files must be deleted and regenerated to re-establish the link between the UEFI firmware and Windows 11.
1. In the Command Prompt, execute the following command to scan for installed operating systems and fix basic storage issues:
   `chkdsk C: /f /r` (Replace `C:` with your actual Windows drive letter if different).
2. Rebuild the BCD store by running the following command:
   `bootrec /rebuildbcd`
3. If the utility prompts you to add the installation to the boot list, type `Y` or `All` and press **Enter**.
4. To completely repair the EFI boot sector manually, run the following commands sequentially:
   - `bcdboot C:\Windows /s S: /f UEFI` (Assuming `S:` is your EFI partition letter; if your EFI partition does not have a letter, use diskpart to assign one temporarily using the `assign letter=s:` command).
5. Close the Command Prompt window and restart the computer normally.

### Step 6: Roll Back the Problematic Update via WinRE
If the bootloader repair fails, uninstalling the update that triggered the issue will restore stability.
1. Re-enter the Windows Recovery Environment using the steps outlined in Step 3.
2. Navigate to **Troubleshoot** > **Advanced options** > **Uninstall Updates**.
3. Select **Uninstall latest quality update** (for minor cumulative updates) or **Uninstall latest feature update** (for major OS upgrades).
4. Follow the on-screen prompts, enter your administrator account credentials if requested, and allow the uninstallation process to complete.
5. Restart the computer.

## Common Mistakes

A frequent error users make when encountering this issue is immediately formatting the primary drive or performing a clean reinstallation of Windows 11 before verifying whether the data can be preserved. Formatting erases all personal files and installed programs unnecessarily. 

Another common misstep is attempting to run `bootrec /fixboot` on modern UEFI systems without properly targeting the EFI System Partition. On UEFI installations, running `bootrec /fixboot` frequently results in an "Access is Denied" error because modern partition layouts do not rely on the legacy Master Boot Record (MBR). Users often abandon the repair process at this exact error message, unaware that fixing a UEFI boot failure requires the `bcdboot` command instead. Finally, changing multiple BIOS settings—such as toggling between AHCI and RAID modes blindly—without checking the original configuration will prevent the operating system from reading the storage controller entirely, compounding the issue.

## Prevention Tips

To minimize the likelihood of encountering boot device failures during future Windows 11 updates, establish a routine of preventive maintenance. Always ensure that your motherboard UEFI/BIOS firmware is updated to the manufacturer's recommended stable version, as outdated firmware frequently struggles to parse updates applied to modern NVMe storage controllers. 

Before applying major operating system upgrades, create a reliable system image or ensure that critical personal files are backed up to an external drive or cloud storage provider. Furthermore, avoid interrupting the update process; never force-shutdown or power off a computer while it displays update progress percentages or states "Working on updates." Allowing the system uninterrupted access to write low-level system files guarantees that the partition architecture and BCD files remain fully intact and synchronized with the underlying hardware.