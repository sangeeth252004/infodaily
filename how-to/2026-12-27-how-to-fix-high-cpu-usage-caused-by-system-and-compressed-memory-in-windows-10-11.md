---
title: "How to Fix High CPU Usage Caused by \"System and Compressed Memory\" in Windows 10/11"
date: "2026-12-27T04:23:25.738Z"
slug: "how-to-fix-high-cpu-usage-caused-by-system-and-compressed-memory-in-windows-10-11"
type: "how-to"
description: "Learn how to troubleshoot and fix high CPU usage caused by the System and Compressed Memory process in Windows 10 and Windows 11 with this step-by-step guide."
keywords: "System and Compressed Memory high CPU, Windows 10 high CPU usage, Windows 11 high CPU fix, Ntoskrnl.exe high CPU, reduce RAM usage Windows, fix NT kernel CPU spike"
---

## Problem Explanation

When opening the Windows Task Manager to investigate sluggish system performance, users frequently notice a core Windows process named **"System and Compressed Memory"** (or simply **"System"** on Windows 11) consuming an abnormally high percentage of CPU resources. Under normal operating conditions, this process should sit quietly in the background, utilizing minimal CPU and a predictable amount of RAM. 

However, when the issue strikes, this process can lock up 20% to 100% of the CPU capacity, causing the entire computer to freeze, fans to spin at maximum speed, and input responsiveness to drop significantly. The user experience degrades rapidly, making basic navigation, typing, and application launching nearly impossible. Looking deeper into the Details tab in Task Manager often reveals that this process is tied directly to the core NT Kernel (`ntoskrnl.exe`), indicating deep-level system management strain.

## Why It Happens

The root cause of this behavior lies in how Windows manages physical RAM. To improve efficiency on systems with limited memory, Windows utilizes a feature called memory compression. Instead of instantly paging inactive memory pages to the slower storage drive (pagefile.sys), the OS compresses them in RAM. When data needs to be read or written rapidly, the decompression and compression cycles can trap the CPU in an infinite loop of overhead processing.

Additionally, faulty device drivers—particularly older network interface card (NIC) drivers, storage controller drivers, or graphics drivers—frequently trigger memory leaks. When a driver fails to release allocated memory properly, the operating system aggressively attempts to compress the overflowing memory pool, overworking the CPU in the process. Improperly configured virtual memory pagefile settings and corrupted system files can further exacerbate this feedback loop.

## Step-by-Step Solution

### Step 1: Adjust Visual Effects for Performance
## Step 1: Optimize Visual Effects for Performance
Heavy graphical rendering animations can trigger unnecessary memory management cycles. Reducing visual load frees up resources allocated to the desktop window manager and memory compression sub-systems.
1. Press the **Windows Key + R**, type `sysdm.cpl`, and press **Enter**.
2. Navigate to the **Advanced** tab.
3. Under the **Performance** section, click the **Settings** button.
4. On the **Visual Effects** tab, select **Adjust for best performance** (or manually uncheck animations and fade effects).
5. Click **Apply**, then **OK**, and restart your computer.

### Step 2: Disable Fast Startup
## Step 2: Disable Fast Startup
Fast Startup saves a hybrid kernel image to disk upon shutdown to boot faster next time, but this feature frequently carries over corrupted memory states across reboots.
1. Press the **Windows Key + R**, type `control`, and press **Enter** to open the Control Panel.
2. Search for and open **Power Options**.
3. Click **Choose what the power buttons do** on the left-hand menu.
4. Click **Change settings that are currently unavailable** (administrator permissions required).
5. Uncheck the box next to **Turn on fast startup (recommended)** and click **Save changes**.

### Step 3: Modify Superfetch (SysMain) Service
## Step 3: Stop and Disable the SysMain (Superfetch) Service
The SysMain service preloads applications into RAM to speed up launch times, but it is a primary driver of the memory compression loop on many machines.
1. Press the **Windows Key + R**, type `services.msc`, and press **Enter**.
2. Scroll down the list to find **SysMain** (referred to as **Superfetch** in older builds of Windows 10).
3. Right-click **SysMain** and select **Properties**.
4. Change the **Startup type** dropdown to **Disabled**.
5. Click **Stop** under the Service status section, then click **Apply** and **OK**.

### Step 4: Update Device Drivers
## Step 4: Update Outdated Device Drivers
Memory leaks caused by faulty kernel-mode drivers are a frequent catalyst for high CPU usage in the system process.
1. Right-click the **Start Menu** and select **Device Manager**.
2. Expand categories, specifically looking for **Network adapters** and **Disk drives**.
3. Right-click your network card or storage controller and select **Update driver**.
4. Choose **Search automatically for drivers**.
5. Alternatively, visit your motherboard manufacturer's official support website to download and install the latest chipset and LAN drivers.

### Step 5: Reset Virtual Memory (Pagefile) Settings
## Step 5: Reset Virtual Memory (Pagefile) Settings
A corrupted pagefile forces the operating system to continuously recalculate and compress memory pages, overloading the CPU.
1. Press the **Windows Key + R**, type `sysdm.cpl`, and press **Enter**.
2. Go to the **Advanced** tab and click **Settings** under **Performance**.
3. Go to the **Advanced** tab in the Performance Options window and click **Change** under **Virtual memory**.
4. Uncheck **Automatically manage paging file size for all drives**.
5. Select your system drive, check **No paging file**, and click **Set**.
6. Reboot your computer, return to this menu, select **System managed size**, click **Set**, and reboot once more.

### Step 6: Run System File Checker and DISM
## Step 6: Run System File Checker and DISM Scans
Corrupted core system files can mismanage memory allocations, leading directly to kernel-level performance spikes.
1. Press the **Windows Key + X** and select **Terminal (Admin)** or **Command Prompt (Admin)**.
2. Type the following command to repair the Windows image and press **Enter**:
   `DISM.exe /Online /Cleanup-image /Restorehealth`
3. Once completed, type the following command to scan and replace corrupted system files, then press **Enter**:
   `sfc /scannow`
4. Wait for the verification to reach 100%, close the window, and restart the system.

## Common Mistakes

A frequent mistake users make when troubleshooting this issue is attempting to forcefully terminate the process through Task Manager. Because the "System and Compressed Memory" process is tied directly to the Windows kernel, ending it will immediately trigger a Blue Screen of Death (BSOD) or a forced reboot without saving open work. 

Another pitfall is using third-party registry cleaners or RAM-boosting software downloaded from unverified sources. These applications often clear caches aggressively, forcing Windows to work even harder to rebuild memory pools, which actually worsens the high CPU usage condition rather than resolving it.

## Prevention Tips

To keep this issue from returning, maintain a strict schedule of keeping Windows and hardware drivers updated through official channels. Avoid letting background bloatware auto-start with Windows, as managing dozens of idle background applications places continuous pressure on the memory compression subsystem. 

Additionally, if your computer regularly runs low on physical RAM due to modern software demands, consider upgrading your hardware. Adding an extra memory stick (RAM) removes the operational necessity for Windows to compress data constantly, ensuring the system remains responsive, cool, and efficient under daily workloads.