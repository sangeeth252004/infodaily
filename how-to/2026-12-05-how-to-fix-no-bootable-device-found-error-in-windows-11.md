---
title: "How to Fix \"No Bootable Device Found\" Error in Windows 11"
date: "2026-12-05T14:00:00.968Z"
slug: "how-to-fix-no-bootable-device-found-error-in-windows-11"
type: "how-to"
description: "A comprehensive technical guide to resolving the 'No Bootable Device Found' error in Windows 11, featuring step-by-step BIOS adjustments, boot sector repair, and hardware troubleshooting."
keywords: "Windows 11, No Bootable Device Found, boot error, UEFI, BIOS settings, BCD repair, diskpart, command prompt"
---

## Problem Explanation

The "No Bootable Device Found" error in Windows 11 is a critical startup failure that halts the operating system long before the login screen appears. When users encounter this issue, their computer typically boots directly into the motherboard manufacturer's firmware interface (BIOS or UEFI) or displays a stark, text-based black screen reading messages such as "No bootable device," "Boot device not found," or "Reboot and Select proper Boot device." 

This error signifies that the computer's motherboard basic input/output system (BIOS) has successfully initialized the hardware components, but it cannot locate a valid storage drive containing a recognized bootloader or operating system. Because the firmware cannot find a pathway to load the Windows 11 kernel, the computer cannot proceed past the initial power-on self-test (POST) phase, rendering the system completely unusable until the underlying storage or configuration issue is resolved.

## Why It Happens

The root causes of the "No Bootable Device Found" error generally fall into two categories: hardware disconnections or software corruption. From a hardware perspective, the solid-state drive (SSD) or hard disk drive (HDD) hosting Windows 11 may have physically failed, become dislodged from its motherboard slot (common with M.2 NVMe drives), or suffered a catastrophic power failure. 

From a software standpoint, the error frequently stems from misconfigured BIOS settings. Windows 11 strictly requires a UEFI boot mode with Secure Boot and a GPT (GUID Partition Table) disk format. If a BIOS update resets settings to Legacy/CSM mode, or if the boot order changes accidentally, the system will look for an MBR (Master Boot Record) bootloader instead of the modern Windows Boot Manager, resulting in failure. Additionally, corrupted Boot Configuration Data (BCD) files, interrupted Windows updates, or failing master file tables can sever the operating system's connection to the boot sequence.

## Step-by-Step Solution

### Step 1: Check Physical Hardware Connections
Before modifying software settings, verify that your storage drive is physically detected by the motherboard. Shut down your computer completely, unplug the power cable, and open the chassis. If you are using an M.2 NVMe SSD, remove it, check the slot for dust, and reseat it firmly at a 30-degree angle before securing it with its screw. If you are using a 2.5-inch SATA SSD or traditional hard drive, ensure that both the SATA data cable and the SATA power cable are securely plugged into the drive and the motherboard ports. Power the system back on and enter the BIOS to see if the drive appears in the hardware list.

### Step 2: Access and Verify BIOS/UEFI Settings
Restart your computer and immediately tap the designated key (usually `F2`, `F12`, `Del`, or `Esc` depending on your motherboard manufacturer) to enter the BIOS/UEFI setup utility. Navigate to the **Boot** tab and verify that **Windows Boot Manager** is set as the primary boot device (`Boot Option #1`). If a specific physical drive is listed instead of the Windows Boot Manager, the bootloader pointer may have been erased. Ensure your storage controller mode is set correctly—typically to **AHCI** or **RAID**—depending on how Windows was originally installed.

### Step 3: Switch from Legacy/CSM to UEFI Mode
Windows 11 mandates a UEFI boot environment. If your motherboard has reverted to Compatibility Support Module (CSM) or Legacy boot mode, it will fail to recognize the Windows 11 installation. Inside the BIOS, locate the **Boot Mode** or **CSM Configuration** setting. Change this setting from **Legacy** or **CSM** to **UEFI**. Concurrently, locate the **Secure Boot** option and ensure it is enabled, as this is another strict prerequisite for the Windows 11 boot architecture. Save your changes (usually by pressing `F10`) and restart the computer.

### Step 4: Boot into Windows Recovery Environment (WinRE)
If the hardware and BIOS settings are correct but the software is damaged, you will need an external tool to repair it. Insert a bootable Windows 11 installation USB media into your computer, restart the system, and press your boot menu key to select the USB drive. Once the Windows Setup screen appears, click **Next**, and then select **Repair your computer** in the bottom-left corner. From the options menu, navigate to **Troubleshoot** > **Advanced options** > **Command Prompt**.

### Step 5: Rebuild the Boot Configuration Data (BCD)
Once inside the Command Prompt from the recovery environment, you must rebuild the missing or corrupted boot files. Type the following commands sequentially, pressing `Enter` after each line:

```cmd
bootrec /fixmbr
bootrec /fixboot
bootrec /scanos
bootrec /rebuildbcd
```

The `/fixmbr` command writes a master boot record to the system partition, `/fixboot` writes a new boot sector, `/scanos` scans all disks for installations compatible with Windows 11, and `/rebuildbcd` prompts you to add the discovered installations to the boot menu. When prompted to add the installation to the boot list, type `Y` or `All` and press `Enter`.

### Step 6: Assign a Drive Letter to the EFI System Partition (If Needed)
Sometimes the EFI system partition loses its drive letter, preventing the bootloader from executing. In the same Command Prompt window, launch the disk partitioning utility by typing:

```cmd
diskpart
```

Next, list your available disks and select the disk containing Windows by typing:

```cmd
list disk
select disk 0
```
*(Note: Replace `0` with your actual Windows disk number if it differs).* 

List the partitions on that disk to find the EFI partition (usually formatted as FAT32, sized around 100MB to 500MB):

```cmd
list partition
select partition X
```
*(Note: Replace `X` with the number of the EFI partition).* 

Assign a temporary drive letter (for example, `S:`) to the EFI partition, exit diskpart, and repair the boot files manually:

```cmd
assign letter=s:
exit
```

### Step 7: Format the EFI Partition and Copy New Boot Files
After assigning the drive letter in the previous step, recreate the BCD store manually for UEFI systems. In the Command Prompt, execute the following commands:

```cmd
cd /d s:\EFI\Microsoft\Boot\
bootrec /fixboot
ren BCD BCD.bak
bcdboot C:\Windows /l en-us /s s: /f UEFI
```

This sequence navigates to the EFI boot directory, backs up the old corrupted BCD file, and generates a fresh set of boot files pointing directly to your Windows installation directory (assumed to be on drive `C:`). Type `exit` to close the Command Prompt, remove the USB drive, and restart your computer normally.

## Common Mistakes

A frequent error users make when troubleshooting this issue is panicking and immediately formatting their primary drive or reinstalling Windows from scratch. This drastic measure is rarely necessary and results in total data loss if backups are not available. 

Another common pitfall is changing multiple BIOS settings simultaneously without keeping a record of the original configurations. This makes it difficult to revert changes if the system behavior worsens. Furthermore, running `bootrec /fixboot` often results in an "Access is Denied" error if the user skips the step of assigning a drive letter to the EFI partition or fails to run the command prompt with administrator privileges from an external recovery media.

## Prevention Tips

To minimize the chances of encountering the "No Bootable Device Found" error in the future, maintain a proactive maintenance routine. Regularly back up your system image and personal files to an external drive or cloud storage provider. Ensure your motherboard's CMOS battery is functioning correctly; a failing coin-cell battery on the motherboard causes the BIOS to reset to factory defaults, wiping out custom boot sequences and UEFI configurations during unexpected power losses.

Always apply BIOS updates cautiously, and export your BIOS settings profile before updating the firmware so you can easily restore them if the update resets your boot parameters. Finally, protect your hardware from power surges by using an Uninterruptible Power Supply (UPS) or a high-quality surge protector, which prevents sudden shutdowns from corrupting drive sectors and the delicate partition tables required for modern operating systems.