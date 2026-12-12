---
title: "How to Fix \"No Bootable Device Found\" Error in Windows 10/11"
date: "2026-12-12T07:23:31.092Z"
slug: "how-to-fix-no-bootable-device-found-error-in-windows-10-11"
type: "how-to"
description: "A comprehensive technical guide to diagnosing and fixing the 'No Bootable Device Found' error in Windows 10 and 11. Step-by-step troubleshooting included."
keywords: "No Bootable Device Found, Windows 10, Windows 11, boot error, fix bootable device, UEFI, BIOS settings, diskpart, bootrec"
---

## Problem Explanation

The "No Bootable Device Found" error is a critical startup failure that prevents Windows 10 and Windows 11 from launching. When this error occurs, the computer successfully passes the initial Power-On Self-Test (POST) executed by the motherboard, but it fails to find a storage medium containing a valid operating system and Master Boot Record (MBR) or GUID Partition Table (GPT). 

Users typically encounter a stark black or blue screen displaying textual warning messages such as "No bootable device found," "Reboot and Select proper Boot device," or "Default Boot Device Missing or Boot Failed." At this point, the system is completely inaccessible, halting all user operations until the hardware detection or software boot configuration issue is resolved.

## Why It Happens

This error stems from a disconnect between the computer's motherboard and the storage drive housing the operating system. Root causes generally fall into two categories: hardware failures and software corruption. On the hardware side, a physical storage drive may have failed, a SATA or NVMe connection might be loose, or the motherboard CMOS battery may have died, resetting the system configuration to factory defaults. 

On the software side, the motherboard's firmware (BIOS or UEFI) may have lost the correct boot order, forcing the system to look for an OS on a secondary data drive or a detached USB peripheral. Additionally, abrupt power outages, interrupted Windows updates, or malware infections can corrupt the boot sector, damage the BCD (Boot Configuration Data) store, or mismatch the storage controller mode between AHCI and RAID/Intel VMD.

## Step-by-Step Solution

### Step 1: Perform a Hard Power Reset
Shut down the computer completely by holding down the physical power button for 10 seconds. Disconnect the power cable, external USB drives, docking stations, and all other peripherals. If using a laptop, remove the external battery if the model permits. Press and hold the power button for 30 seconds to drain any residual electrical charge from the capacitors. Reconnect only the power cable and the primary display, then attempt to power the system back on to clear transient hardware communication glitches.

### Step 2: Verify Physical Drive Connections
Power off the system and open the computer chassis or laptop back panel. Locate the primary storage drive (SSD or HDD). For SATA drives, firmly disconnect and reconnect both the data cable and the power cable. For M.2 NVMe solid-state drives, loosen the retaining screw, gently pull the drive out of its slot at a 30-degree angle, reinsert it securely, and retighten the screw. Ensure there is no dust accumulation in the slots that could impede proper electrical contact.

### Step 3: Check Boot Order and Storage Detection in BIOS/UEFI
Restart the computer and repeatedly press the designated manufacturer key (F2, F12, Del, or Esc) during the initial splash screen to enter the BIOS or UEFI setup utility. Navigate to the "Main," "Storage," or "System Information" tab to verify whether the system recognizes the physical hard drive. If the drive is listed, navigate to the "Boot" tab. Ensure that "Windows Boot Manager" is set as the primary boot device, rather than a network adapter, CD/DVD drive, or secondary storage partition. Save changes and exit by pressing F10.

### Step 4: Adjust Legacy and UEFI Boot Settings
Some firmware updates or BIOS resets toggle the boot mode incorrectly. Within the BIOS/UEFI utility, locate the "Boot Mode" or "OS Selection" setting. If your Windows installation uses a modern GPT partition scheme, ensure the boot mode is set to **UEFI** rather than **Legacy** or CSM (Compatibility Support Module). Conversely, if running an older MBR installation, enable CSM or Legacy Boot. Additionally, if your motherboard utilizes Intel VMD (Volume Management Device) or RAID mode, switching the SATA controller mode to **AHCI** may reveal a hidden boot drive, though this requires registry modifications if Windows is already installed.

### Step 5: Repair the Master Boot Record and BCD Using Installation Media
Insert a bootable Windows 10/11 USB installation media drive and restart the computer, booting from the USB. On the setup screen, click **Next**, then select **Repair your computer** in the bottom-left corner. Navigate to **Troubleshoot** > **Advanced options** > **Command Prompt**. Execute the following commands sequentially to rebuild the boot configuration:

```cmd
bootrec /fixmbr
bootrec /fixboot
bootrec /scanos
bootrec /rebuildbcd
```
*Note: If `bootrec /fixboot` returns an "Access is denied" error, run `bootsect /nt60 sys` before retrying the command.*

### Step 6: Check Disk Integrity via Diskpart
While still inside the Command Prompt from the previous step, launch the partition utility by typing:

```cmd
diskpart
```
Once the `DISKPART>` prompt appears, type the following command to list all connected storage volumes:

```cmd
list disk
```
Identify your primary system disk (e.g., Disk 0) and select it:

```cmd
select disk 0
```
List the partitions to confirm the structure is intact:

```cmd
list volume
```
Type `exit` to close diskpart when finished. If the drive shows as "RAW" or completely unallocated, the partition table is severely damaged, necessitating a reinstallation of Windows or data recovery.

## Common Mistakes

A frequent mistake users make is attempting to reinstall Windows immediately without checking the BIOS boot order or physical connections, which wastes hours of time and risks data loss. Another common error is running `bootrec` commands without first verifying which disk or partition is active, which can result in writing boot files to a secondary storage drive rather than the primary OS drive. Additionally, blindly toggling UEFI and Legacy boot modes without knowing how the operating system was originally installed will only worsen the boot failure.

## Prevention Tips

To minimize the recurrence of this error, maintain regular backups of your system state and personal data using reliable imaging software. Ensure your motherboard BIOS/UEFI firmware is updated to the latest stable version provided by the manufacturer to prevent hardware communication bugs. Use a high-quality Uninterruptible Power Supply (UPS) to protect the system from sudden power cuts that corrupt the Master Boot Record during active disk write operations. Finally, periodically monitor the health status of your storage drives using S.M.A.R.T. monitoring tools to detect failing hardware long before it causes a complete boot failure.