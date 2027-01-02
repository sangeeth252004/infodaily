---
title: "How to Fix \"This Device Cannot Start (Code 10)\" Error in Windows Device Manager"
date: "2027-01-02T11:57:30.904Z"
slug: "how-to-fix-this-device-cannot-start-code-10-error-in-windows-device-manager"
type: "how-to"
description: "Learn how to troubleshoot and fix the Windows Device Manager Code 10 error with this step-by-step guide for hardware and driver issues."
keywords: "Code 10 error, This device cannot start, Device Manager error, Windows hardware troubleshooting, fix driver error Code 10"
---

## Problem Explanation

If you have ever opened the Windows Device Manager only to be greeted by a yellow exclamation mark next to a piece of hardware, you might have run into the infamous **Code 10 error**. When you double-click the affected device—whether it is an external hard drive, a webcam, a Bluetooth adapter, or an audio card—and check its properties under the **General** tab, you will see the exact status message: *"This device cannot start. (Code 10)"*. 

This error is a generic notification telling you that Windows knows a piece of hardware is connected, but it cannot communicate with it properly. As a result, the device simply refuses to function. You might notice your webcam failing to turn on during a video call, your mouse lagging or disconnecting entirely, or your USB Wi-Fi adapter failing to detect local networks. Because Code 10 is a catch-all notification, it does not immediately point to a single culprit, leaving many users scratching their heads on how to get their hardware working again.

## Why It Happens

The root cause of a Code 10 error almost always boils down to a driver or hardware communication breakdown. Specifically, the error usually occurs because the device driver is outdated, corrupted, or incompatible with your current version of Windows. When the operating system tries to load the software instructions required to operate the hardware, a failure or timeout occurs, triggering the Code 10 safety stop.

In other scenarios, the issue is physical. A faulty USB port, an underpowered hub, or a loose internal connection can prevent the device from initializing correctly during the startup handshake. Occasionally, corrupted Windows registry keys—specifically upper and lower filters related to storage or optical drives—can scramble the communication lines between the OS and the hardware, making the system falsely believe the device is incapable of starting.

## Step-by-Step Solution

### Step 1: Perform a Simple System Restart
Before diving into complex registry edits or driver rollbacks, start with the easiest and surprisingly most effective fix: a full system reboot. When you shut down Windows normally, it often uses Fast Startup, which saves a kernel snapshot to disk rather than performing a fresh boot. 

To bypass Fast Startup, hold down the **Shift** key on your keyboard while you click **Restart** from the Start menu. This forces Windows to execute a complete power cycle, clearing out temporary glitches in the hardware cache that might be triggering the Code 10 error.

### Step 2: Disconnect and Reconnect the Hardware
If the error involves an external device—such as a USB mouse, a flash drive, or an external capture card—physical disconnection can reset the handshake. 
1. Unplug the device from its current port.
2. Wait approximately 30 seconds to let the system register the disconnection.
3. Plug the device back in. 
4. **Pro tip:** Try plugging it into a different port. If you were using a USB 3.0 port (blue inside), try a USB 2.0 port, or vice versa. Avoid using unpowered USB hubs, as they often lack the wattage required to initialize power-hungry peripherals.

### Step 3: Update the Device Driver
Outdated or corrupted drivers are the primary catalyst for Code 10 errors. You will need to fetch the latest software for your hardware.
1. Right-click the Windows Start button and select **Device Manager**.
2. Locate the device displaying the yellow exclamation mark, right-click it, and select **Update driver**.
3. Choose **Search automatically for drivers**. Windows will scan your computer and the internet for the newest available software.
4. If Windows reports that the best driver is already installed, visit the official website of your hardware manufacturer (such as Realtek, Logitech, or Intel) to download and install the dedicated driver package manually.

### Step 4: Uninstall and Reinstall the Device
Sometimes the driver installation becomes so deeply corrupted that an update loop will not fix it. Completely removing and reinstalling the device forces Windows to build a fresh communication profile.
1. Open **Device Manager**, right-click the malfunctioning device, and select **Uninstall device**.
2. In the confirmation pop-up window, check the box that says **Attempt to remove the driver for this device** (if available), then click **Uninstall**.
3. Disconnect the physical device from your computer.
4. Restart your Windows PC.
5. Reconnect the device. Windows will automatically detect the hardware and install a fresh, clean set of default drivers.

### Step 5: Roll Back the Driver
If the Code 10 error started appearing immediately after you installed a Windows Update or manually updated a driver, the latest software package is likely flawed. Rolling back to a previous version will restore stability.
1. Open **Device Manager**, right-click the problematic device, and select **Properties**.
2. Navigate to the **Driver** tab at the top of the window.
3. Click the **Roll Back Driver** button (if it is not grayed out).
4. Select a reason for rolling back, click **Yes**, and let Windows restore the previous working driver. Restart your computer when prompted.

### Step 6: Clear Corrupt Registry Filters (Advanced)
If this error affects a storage drive, DVD drive, or virtual device, corrupted upper and lower registry filters are often to blame. 
1. Press **Windows Key + R**, type `regedit`, and press **Enter** to open the Registry Editor.
2. Navigate to the following key:
   `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class`
3. Under the `Class` folder, you will see a long list of GUID subkeys (long strings of characters inside curly braces). You will need to check these subkeys for values named **UpperFilters** and **LowerFilters**.
4. Once you find the subkey that corresponds to your device category (you can check the `(Default)` name on the right side to identify the device type, such as *DVD/CD-ROM Drives*), right-click **UpperFilters** and select **Delete**. Do the same for **LowerFilters** if it exists.
5. Close the Registry Editor and restart your computer.

## Common Mistakes

When troubleshooting a Code 10 error, a frequent mistake is relying entirely on third-party "driver updater" software found through random web searches. Many of these programs are scams, advertise false positives, or install generic drivers that worsen hardware conflicts. Always source your drivers directly from the official hardware manufacturer. 

Another pitfall is skipping the physical troubleshooting steps. Users often spend hours tweaking the Windows registry or reinstalling the operating system when the actual issue is simply a dusty USB port or a failing cable. Always verify your physical connections first.

## Prevention Tips

To keep Code 10 errors at bay, make it a habit to keep your operating system updated through official Windows Update channels, as Microsoft frequently patches underlying hardware communication bugs. When updating hardware-specific drivers for graphics cards, audio chips, or network adapters, use the manufacturer's official utility software (such as NVIDIA GeForce Experience or Intel Driver & Support Assistant) rather than forcing generic Windows alternatives. Finally, always safely eject external storage drives using the taskbar notification area before unplugging them to prevent data corruption and driver initialization failures.